# 02 — Spring Batch: Chunk vs Tasklet, Restartability & Scaling

> **Tracker ID:** `S-07` | **Prerequisites:** `S-02` (Spring Boot 3.x), `S-04` (Spring Data JPA & `@Transactional`)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Batch 5.2.x · PostgreSQL (JobRepository)

---

## 1. Concept / Mental Model

Spring Batch is **not** a cron scheduler (use K8s `CronJob`, Quartz, or Airflow to trigger it). It is a **restartable, transactional, state-persisting ETL/batch execution engine** designed to process millions of records safely under failure.

Every job runs as an explicit state machine persisted to a `JobRepository` database:
- **`Job`:** Logical workflow blueprint (e.g., `settlementJob`), composed of one or more `Step`s.
- **`JobInstance`:** A logical run identified by `Job` name + **identifying `JobParameters`** (e.g., `settlementJob` for `settlementDate=2026-12-21`). Once a `JobInstance` reaches `COMPLETED`, Spring Batch **refuses to run it again** with the same identifying parameters (built-in duplicate-run protection!).
- **`JobExecution`:** A physical execution attempt of a `JobInstance`. If attempt #1 fails (`FAILED`), attempt #2 creates a **new `JobExecution` under the same `JobInstance`** and resumes from the last committed checkpoint.
- **`StepExecution`:** Per-step attempt tracking `READ_COUNT`, `WRITE_COUNT`, `COMMIT_COUNT`, `SKIP_COUNT`, and its persistent **`ExecutionContext`**.

```text
JobLauncher.run(settlementJob, params[settlementDate=2026-12-21])
       │
       ▼
  JobInstance (settlementJob + settlementDate=2026-12-21)
       ├── JobExecution #1 (FAILED at item 15,000)
       │      ├── StepExecution (settlementStep: commitCount=30, ExecutionContext={readCount: 15000})
       └── JobExecution #2 (RESTARTED with SAME params ──▶ COMPLETED!)
              └── StepExecution (resumes from readCount=15000!)
```

---

## 2. How It Works (Internals)

### A. `JobRepository` Metadata Schema (`BATCH_*` Tables)
Spring Batch persists execution state across 6 relational tables (plus 3 sequence tables):

| Table | Purpose |
|-------|---------|
| `BATCH_JOB_INSTANCE` | Maps `(JOB_NAME, JOB_KEY)` where `JOB_KEY` is an MD5 hash of **identifying** `JobParameters`. Enforces uniqueness per logical run. |
| `BATCH_JOB_EXECUTION` | Physical attempts (`START_TIME`, `END_TIME`, `STATUS`, `EXIT_CODE`, `EXIT_MESSAGE`). |
| `BATCH_JOB_EXECUTION_PARAMS` | Parameter name, type, value, and `IDENTIFYING` flag (`Y`/`N`). |
| `BATCH_STEP_EXECUTION` | Per-step counters (`READ_COUNT`, `FILTER_COUNT`, `WRITE_COUNT`, `COMMIT_COUNT`, `ROLLBACK_COUNT`, `READ_SKIP_COUNT`, `WRITE_SKIP_COUNT`). |
| `BATCH_JOB_EXECUTION_CONTEXT` | Serialized key-value state shared across steps in a job. |
| `BATCH_STEP_EXECUTION_CONTEXT` | Serialized per-step checkpoints (e.g., `JdbcPagingItemReader` last page/offset, `FlatFileItemReader` line number). |

### B. Chunk-Oriented Processing vs `Tasklet`
A `Step` uses one of two execution models:
1. **`Tasklet`:** Single unit of work executed inside one transaction until it returns `RepeatStatus.FINISHED` (ideal for acquiring/archiving files, acquiring a distributed lock, calling a stored procedure, or publishing a summary event).
2. **Chunk-Oriented Step (`chunk(N, transactionManager)`):** Reads items one-by-one, processes them, buffers up to `N` items in memory, and writes the entire chunk in **one database transaction**.

```text
Begin Transaction
  ├── Repeat up to chunkSize (e.g., 500):
  │     ├── item = ItemReader.read()        (returns null when exhausted)
  │     └── out  = ItemProcessor.process(item) (returns null to filter/skip item)
  ├── ItemWriter.write(Chunk<out>)          (batch INSERT/UPDATE of 500 items)
  └── JobRepository updates StepExecution + ExecutionContext (checkpoint!)
Commit Transaction
```

### C. Restartability & Fault Tolerance Internals
- **Restartability (`ExecutionContext`):** Built-in stateful readers (`FlatFileItemReader`, `JdbcPagingItemReader`, `JpaCursorItemReader`) implement `ItemStream`:
  - `open(ExecutionContext)` restores cursor/line/offset if restarting.
  - `update(ExecutionContext)` is called **inside the chunk transaction right before commit**, persisting the exact checkpoint to `BATCH_STEP_EXECUTION_CONTEXT`.
- **Retry vs Skip:**
  - **Retry (`retryLimit` + `retry(TransientException.class)`):** Re-runs the failing processor/writer call (and if a write fails, Spring Batch **rolls back the chunk** and re-processes/writes items **one-by-one** in chunk-scan mode to isolate the single poison item!).
  - **Skip (`skipLimit` + `skip(ValidationException.class)`):** After retries exhaust (or on non-retryable skippable errors), increments `SKIP_COUNT`, invokes `SkipListener.onSkipInRead/Process/Write` (to write to a dead-letter table/file), and continues the job.
  - **`noRollback`:** Prevents rolling back the entire chunk transaction for expected business skips during processing.

### D. Scaling Patterns (From Single JVM to Distributed)

| Pattern | How It Works | Throughput Bottleneck Solved | Key Constraint |
|---------|-------------|----------------------------|----------------|
| **1. Multi-Threaded Step** | Adds `taskExecutor(VirtualThreadTaskExecutor / ThreadPool)` to chunk step; each thread runs its own chunk transaction | Slow `ItemProcessor` (e.g., HTTP/CPU work) | **Loses restartability!** Readers must be synchronized (`SynchronizedItemStreamReader`), and `ExecutionContext` offsets become non-deterministic across threads |
| **2. AsyncItemProcessor / Writer** | `ItemProcessor` returns `Future<O>`, `AsyncItemWriter` unwraps & writes synchronously | High-latency I/O per item in processor | Preserves ordered single-thread reader/writer checkpoints! |
| **3. Local / Remote Partitioning** | `Partitioner` splits data into disjoint slices (e.g., `merchantId % 8` or `id BETWEEN min AND max`); workers run independent `StepExecution`s | Large DB tables (10M–100M+ rows) | **Restartable!** Each partition has its own `StepExecution` and `ExecutionContext` |
| **4. Remote Chunking** | Manager reads & sends chunks over Kafka/RabbitMQ; Workers process & write (or return processed items) | CPU-heavy processing when reading is fast | Network serialization overhead; harder error/transaction coordination than Partitioning |

---

## 3. Practical Code / Config Example

Using our **`settlement-batch-job`** (end-of-day merchant payout reconciliation):

```yaml
# application.yml
spring:
  batch:
    jdbc:
      initialize-schema: never   # Use Flyway/Liquibase in prod — never auto-DDL!
    job:
      enabled: false             # Trigger via K8s CronJob / REST / CommandLine with explicit params
```

```java
// Spring Batch 5.2 + Boot 3.4: DO NOT add @EnableBatchProcessing (it disables Boot's BatchAutoConfiguration!)
@Configuration
public class SettlementJobConfig {

    @Bean
    public Job settlementJob(JobRepository jobRepository,
                             Step prepareManifestStep,
                             Step reconcilePayoutsStep,
                             Step publishLedgerStep) {
        return new JobBuilder("settlementJob", jobRepository)
            .incrementer(new RunIdIncrementer()) // Optional if you want re-runs; omit for strict date-based idempotency
            .start(prepareManifestStep)
            .next(reconcilePayoutsStep)
            .next(publishLedgerStep)
            .build();
    }

    // 1. Tasklet Step: pre-flight check / manifest download
    @Bean
    public Step prepareManifestStep(JobRepository jobRepository,
                                    PlatformTransactionManager txManager) {
        return new StepBuilder("prepareManifestStep", jobRepository)
            .tasklet((contribution, chunkContext) -> {
                String date = (String) chunkContext.getStepContext().getJobParameters().get("settlementDate");
                // Validate cutoff readiness; fail fast if upstream payment feed isn't sealed
                return RepeatStatus.FINISHED;
            }, txManager)
            .build();
    }

    // 2. Chunk Step: Fault-tolerant, restartable reconciliation
    @Bean
    public Step reconcilePayoutsStep(JobRepository jobRepository,
                                     PlatformTransactionManager txManager,
                                     JdbcPagingItemReader<CapturedOrder> orderReader,
                                     SettlementProcessor processor,
                                     JdbcBatchItemWriter<MerchantPayout> payoutWriter,
                                     SkipListener<CapturedOrder, MerchantPayout> dlqSkipListener) {
        return new StepBuilder("reconcilePayoutsStep", jobRepository)
            .<CapturedOrder, MerchantPayout>chunk(500, txManager) // Batch 5 requires explicit txManager
            .reader(orderReader)
            .processor(processor)
            .writer(payoutWriter)
            .faultTolerant()
            .retryLimit(3)
            .retry(TransientDataAccessException.class)
            .skipLimit(100)
            .skip(InvalidSettlementException.class)
            .noRollback(InvalidSettlementException.class)
            .listener(dlqSkipListener)
            .build();
    }

    // 3. @StepScope binds JobParameters lazily at step execution time (requires proxy!)
    @Bean
    @StepScope
    public JdbcPagingItemReader<CapturedOrder> orderReader(
            DataSource dataSource,
            @Value("#{jobParameters['settlementDate']}") String settlementDate) throws Exception {

        PostgresPagingQueryProvider queryProvider = new PostgresPagingQueryProvider();
        queryProvider.setSelectClause("order_id, merchant_id, gross_amount_cents, fee_bps");
        queryProvider.setFromClause("from captured_orders");
        queryProvider.setWhereClause("where settlement_date = :settlementDate and status = 'CAPTURED'");
        queryProvider.setSortKeys(Map.of("order_id", Order.ASCENDING)); // MUST be unique & deterministic for paging!

        return new JdbcPagingItemReaderBuilder<CapturedOrder>()
            .name("capturedOrderPagingReader") // Name is the ExecutionContext key prefix — required for restartability!
            .dataSource(dataSource)
            .queryProvider(queryProvider)
            .parameterValues(Map.of("settlementDate", LocalDate.parse(settlementDate)))
            .pageSize(500)                     // Match chunk size to avoid wasted queries
            .saveState(true)                   // Persists page/key checkpoint into BATCH_STEP_EXECUTION_CONTEXT
            .rowMapper((rs, rowNum) -> new CapturedOrder(
                rs.getLong("order_id"),
                rs.getString("merchant_id"),
                rs.getLong("gross_amount_cents"),
                rs.getInt("fee_bps")))
            .build();
    }

    // 4. Idempotent UPSERT writer (safe even if a chunk replays after a crash!)
    @Bean
    public JdbcBatchItemWriter<MerchantPayout> payoutWriter(DataSource dataSource) {
        return new JdbcBatchItemWriterBuilder<MerchantPayout>()
            .dataSource(dataSource)
            .sql("""
                INSERT INTO merchant_payouts (order_id, merchant_id, net_amount_cents, settlement_date)
                VALUES (:orderId, :merchantId, :netAmountCents, :settlementDate)
                ON CONFLICT (order_id) DO NOTHING
                """)
            .beanMapped()
            .build();
    }
}
```

### Partitioning Sketch (Scaling `reconcilePayoutsStep` Across 8 Partitions)
```java
@Bean
public Partitioner merchantRangePartitioner(JdbcTemplate jdbc) {
    return gridSize -> {
        Long minId = jdbc.queryForObject("SELECT COALESCE(MIN(order_id), 0) FROM captured_orders", Long.class);
        Long maxId = jdbc.queryForObject("SELECT COALESCE(MAX(order_id), 0) FROM captured_orders", Long.class);
        long targetSize = Math.max(1, (maxId - minId) / gridSize + 1);

        Map<String, ExecutionContext> partitions = new HashMap<>();
        long start = minId;
        for (int i = 0; i < gridSize && start <= maxId; i++) {
            long end = Math.min(start + targetSize - 1, maxId);
            ExecutionContext ctx = new ExecutionContext();
            ctx.putLong("minId", start);
            ctx.putLong("maxId", end);
            partitions.put("partition-" + i, ctx);
            start = end + 1;
        }
        return partitions;
    };
}

@Bean
public Step partitionedSettlementStep(JobRepository jobRepository,
                                      Step reconcilePayoutsStep,
                                      Partitioner merchantRangePartitioner) {
    return new StepBuilder("partitionedSettlementStep", jobRepository)
        .partitioner("reconcilePayoutsStep", merchantRangePartitioner)
        .step(reconcilePayoutsStep)
        .gridSize(8)
        .taskExecutor(new VirtualThreadTaskExecutor("batch-part-")) // Java 21 Virtual Threads or bounded pool
        .build();
}
```

---

## 4. Trade-offs & Comparisons

### A. Chunk vs Tasklet

| Dimension | Chunk-Oriented Step | Tasklet Step |
|-----------|--------------------|--------------|
| **Transaction Scope** | One transaction per `N` items (`commit-interval`) | Single transaction for the whole `execute()` call |
| **Memory Footprint** | Bounded ($O(\text{chunkSize})$) — streams millions of rows safely | Unbounded if you load all records into a `List` |
| **Restartability** | Mid-stream resume via `ExecutionContext` checkpoints | Step-level only (re-runs entire tasklet unless manually tracked) |
| **Best For** | DB/File/Kafka ETL, ledger reconciliation, migrations | S3 download/upload, schema/file cleanup, single REST/stored-proc call |

### B. `JdbcPagingItemReader` vs `JdbcCursorItemReader` vs `JpaPagingItemReader`

| Reader | Mechanism | Memory & DB Impact | Trade-off |
|--------|-----------|-------------------|-----------|
| `JdbcCursorItemReader` | Single streaming JDBC `ResultSet` (`fetchSize`) | Fastest & lowest query overhead | Holds one open DB connection/cursor for the entire step; must **not** mutate rows read in the same table without care; not thread-safe |
| `JdbcPagingItemReader` | Keyset / `LIMIT` SQL per page using unique `sortKeys` | Releases connection between pages; ideal for Partitioning | **Requires deterministic unique `sortKey`**; avoid OFFSET-based paging on huge tables (use keyset/range partitioning!) |
| `JpaPagingItemReader` | JPQL `setFirstResult` + `setMaxResults` | Easy entity mapping | **Slowest & risky** — Hibernate 1st-level cache retains/clears entities per page, N+1 risk, and `OFFSET` degrades at depth |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Adding `@EnableBatchProcessing` in Spring Boot 3.x Breaks Auto-Configuration:**  
> In Spring Boot 2.x, `@EnableBatchProcessing` was standard. In **Boot 3.x / Batch 5.x**, `BatchAutoConfiguration` uses `@ConditionalOnMissingBean(BatchConfiguration.class)`. Adding `@EnableBatchProcessing` **disables** Boot's auto-configuration: jobs stop running automatically at startup, `BATCH_*` schema initialization stops, and `spring.batch.job.enabled` stops working. Only add `@EnableBatchProcessing` if you intentionally want full manual configuration.

> **⚠️ Gotcha 2 — Offset-Shift Bug When Updating the Table You're Paging Over:**  
> If `orderReader` queries `WHERE status = 'CAPTURED'` with `JdbcPagingItemReader` and `writer` updates `status = 'SETTLED'`, page 2 (`OFFSET 500`) **skips 500 rows** because the previously settled rows disappeared from the result set! Fix: use **keyset pagination** (`WHERE order_id > :lastSeenId`) or **`Partitioning` by immutable `id` range**.

> **⚠️ Gotcha 3 — Non-Thread-Safe `JdbcCursorItemReader` in Multi-Threaded Steps:**  
> Enabling `taskExecutor` on a chunk step without wrapping a stateful reader in `SynchronizedItemStreamReader` causes race conditions, duplicate reads, or `SQLException`s—and even when synchronized, `ExecutionContext` checkpoints become unsafe across threads. Use **Partitioning** whenever you need both parallelism and restartability.

> **⚠️ Gotcha 4 — `JobParameters` Identifying vs Non-Identifying in Batch 5:**  
> In Spring Batch 5, `JobParametersBuilder.addString("runTs", ts, false)` marks a parameter **non-identifying** (not hashed into `BATCH_JOB_INSTANCE.JOB_KEY`). Passing a random `timestamp` as an **identifying** parameter (`true`, the default) creates a brand-new `JobInstance` every run — silently defeating duplicate-run protection and restartability!

> **⚠️ Gotcha 5 — Calling `JobRepository` DB and Business DB Without Transaction Alignment:**  
> If `settlement-batch-job` writes business data to `Database B` while `JobRepository` lives in `Database A`, a crash right after `Database B` commits but before `JobRepository` updates `BATCH_STEP_EXECUTION` causes a chunk replay on restart. Always make `ItemWriter` **idempotent** (`ON CONFLICT DO NOTHING` / `MERGE` / idempotency key) rather than relying on fragile XA/2PC distributed transactions.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explain Why Spring Batch Beats a `@Scheduled` Method:**  
> *"For 5,000 rows, `@Scheduled` + a loop is fine. For 20 million settlement rows, a naive `@Scheduled` job either OOMs, holds a giant transaction that blows up Postgres WAL/undo logs, or restarts from row 0 after a pod eviction at row 19M. Spring Batch gives you bounded-memory chunk transactions, `ExecutionContext` checkpoints in `BATCH_STEP_EXECUTION_CONTEXT`, `JobInstance` idempotency, and built-in skip/retry isolation."*

> **🎯 Interview Tip 2 — Partitioning Over Multi-Threaded Steps:**  
> *"In production, I strongly prefer **Partitioning** (by ID range or shard key) over multi-threaded steps. Multi-threaded steps share one reader and break restartability checkpoints, whereas Partitioning gives every worker an isolated `StepExecution` and independent checkpoint—and scales seamlessly from local threads to Kubernetes/Kafka remote workers."*

> **🎯 Interview Tip 3 — Highlight Keyset/Idempotent Design:**  
> *"Two invariants I enforce on every Spring Batch job: (1) **JDBC over JPA** for high-volume readers/writers to avoid Hibernate persistence-context overhead, and (2) **idempotent writers (`ON CONFLICT` / upsert)** so chunk replays on restart never double-pay a merchant."*
