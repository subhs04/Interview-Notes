# 07 — Databases Patterns Cheatsheet, Failure Playbooks & Interview Q&A

> **Tracker ID:** `D-01`–`D-07` *(Closing Synthesis)*  
> **Prerequisites:** `01` through `06` *(and `D-04` in `Spring/Spring JPA/`)*  
> **Pinned Stack:** PostgreSQL 16 · MySQL 8.4 (InnoDB) · MongoDB 7.x · AWS DynamoDB · OpenSearch 2.x · Flyway 10.x · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

At a Senior / Staff / Principal backend interview (14 YoE), database questions rarely stop at syntax. Interviewers test whether you can trace **how a SQL query or NoSQL request behaves down to pages, WAL, locks, replication, and failure modes**—and pick the simplest storage architecture that satisfies consistency, latency, and operational cost.

```text
                       ┌──────────────────────────────────────────┐
                       │    E-Commerce Order & Ledger Platform    │
                       └────────────────────┬─────────────────────┘
                                            │
         ┌──────────────────────────────────┼──────────────────────────────────┐
         ▼                                  ▼                                  ▼
┌─────────────────────┐          ┌─────────────────────┐          ┌─────────────────────┐
│   PostgreSQL 16     │          │ DynamoDB / MongoDB  │          │   OpenSearch 2.x    │
│  (System of Record) │          │  (High-Scale KV/Doc)│          │ (Search Projection) │
├─────────────────────┤          ├─────────────────────┤          ├─────────────────────┤
│ • customers, orders │          │ • Shopping carts /  │          │ • product_catalog   │
│ • ledger_entries    │          │   idempotency locks │          │   BM25 + facets     │
│ • ACID, FK, MVCC    │──CDC────►│ • Single-table PK/SK│          │ • Read-only CQRS    │
│ • Range Partitioned │ Outbox   │ • Predictable ~5ms  │          │ • search_after +    │
│ • PgBouncer + Replicas         │   at massive scale  │          │   version=external  │
└─────────────────────┘          └─────────────────────┘          └─────────────────────┘
```

---

## 2. Master Data Architecture Decision Cheatsheet

| Decision Area | Option A | Choose A When... | Option B | Choose B When... |
|---------------|----------|------------------|----------|------------------|
| **Primary Data Store** (`D-01`, `D-06`) | **PostgreSQL 16** | Complex queries, relational integrity, ACID ledger/inventory, evolving access patterns | **DynamoDB / MongoDB** | Known fixed access patterns, massive write/partition scale, single-digit ms SLA |
| **Primary Key Type** (`D-01`, `D-03`) | **`BIGINT` Identity / TSID / UUIDv7** | Sequential B-Tree appends, compact index pages, zero page splits | **Random UUIDv4** | Never as clustered PK on large tables (causes B-Tree page fragmentation & I/O bloat) |
| **Concurrency Control** (`D-02`) | **Optimistic (`@Version` CAS)** | Low/medium contention, avoids holding DB locks across app/network work | **Pessimistic (`FOR UPDATE` / `SKIP LOCKED`)** | High-contention inventory/queues where retries would thrash |
| **Isolation Level** (`D-02`) | **`READ COMMITTED` + Explicit Guard** | Default OLTP throughput + explicit `FOR UPDATE` / atomic `UPDATE ... WHERE` | **`REPEATABLE READ` / `SERIALIZABLE`** | Multi-row invariants vulnerable to Write Skew (e.g., double-entry balance checks) |
| **Pagination** (`D-03`) | **`OFFSET / LIMIT`** | Shallow admin UIs (`page <= 20`) needing arbitrary page jumps | **Keyset / Cursor (`WHERE (created_at, id) < ...`)** | Infinite scroll, APIs, deep pages ($O(\log N)$ constant time) |
| **Scaling Strategy** (`D-05`) | **Read Replicas + Declarative Partitioning** | Read-heavy load or time-series retention (`DROP PARTITION` vs slow `DELETE`) | **Horizontal Sharding (or DynamoDB)** | Single primary write CPU/IOPS or storage limit genuinely saturated |
| **Schema Changes** (`D-05`) | **Direct `ALTER`** | Metadata-only ops (`ADD COLUMN ... NULL` in PG 11+) with `lock_timeout` | **Expand-and-Contract** | Renames, type changes, `NOT NULL` constraints on live tables without downtime |
| **Full-Text Search** (`D-07`) | **PostgreSQL `tsvector` + `GIN`** | <5M rows, simple search, must stay strongly consistent with DB | **OpenSearch 2.x (via Outbox/CDC)** | BM25 ranking, typo tolerance, multi-facet aggregations, OLTP isolation |

---

## 3. Production Incident Playbooks (War-Room Scenarios)

| Production Symptom | Root Cause (Internals) | Immediate Mitigation & Permanent Fix |
|--------------------|------------------------|--------------------------------------|
| **1. PostgreSQL `orders` table slows down 5x over 3 months despite stable row count** | **MVCC Dead Tuple Bloat / Stale `AUTOVACUUM`:** Frequent status updates (`PENDING`→`PAID`→`SHIPPED`) plus long-running analytics queries prevented `VACUUM` from reclaiming old tuple versions. | Kill long-running idle-in-transaction queries (`idle_in_transaction_session_timeout = 30s`), tune per-table `autovacuum_vacuum_scale_factor` (e.g., `0.02` on hot tables), run `pg_repack` if severely bloated. |
| **2. Sudden spike in `Deadlock found` errors on MySQL InnoDB under normal checkout load** | **Gap / Next-Key Lock Contention:** `REPEATABLE READ` + range queries or `INSERT ... ON DUPLICATE KEY UPDATE` locked index gaps between keys in opposite orders. | Ensure queries hit exact indexed equality keys, keep transactions tiny, order multi-row locks deterministically (e.g., sort `product_id` ascending before `FOR UPDATE`), or evaluate `READ COMMITTED`. |
| **3. `EXPLAIN ANALYZE` shows query ignoring your composite index `(customer_id, created_at)`** | **Non-Sargable Predicate or Leading Column Mismatch:** Query wrapped column (`DATE(created_at) = ...`), filtered only on `created_at` (skipping leftmost `customer_id`), or planner chose `Seq Scan` due to low selectivity / stale stats. | Rewrite as half-open range (`created_at >= '2026-12-01' AND created_at < '2026-12-02'`), run `ANALYZE`, check index column order (**equality columns before range columns**). |
| **4. App pods exhaust PostgreSQL `max_connections` (500) during a traffic burst** | **Missing Connection Multiplexer / Oversized Pools:** 50 Spring pods × HikariCP `maximum-pool-size=15` = 750 connections fighting for 16 DB vCPUs (context-switch thrashing). | Size HikariCP small per pod (`5–10`), deploy **PgBouncer in Transaction Pooling mode** in front of PostgreSQL, and avoid session-level state (`PREPARE`, `SET` without `LOCAL`). |
| **5. Flyway deployment causes 4-minute total API outage on `orders` table** | **Lock Queue Pile-up:** `ALTER TABLE orders ADD CONSTRAINT ...` waited for `ACCESS EXCLUSIVE` lock behind a 30s reporting query, blocking every `SELECT`/`INSERT` queued behind it. | Always set `SET lock_timeout = '2s';` and `statement_timeout`, use `CREATE INDEX CONCURRENTLY`, add constraints `NOT VALID` then `VALIDATE CONSTRAINT`, and use **Expand-and-Contract**. |
| **6. Customer checks out and immediately gets `404` on `/orders/{id}`** | **Async Read-Replica Lag:** Write committed on Primary; immediate `GET` routed to a lagging read replica (200ms–2s behind). | Enforce **Read-Your-Writes**: route reads within a short session window after mutation (or critical checkout status checks) to the **Primary**, or return the created representation from `POST`. |
| **7. DynamoDB table throttles (`ProvisionedThroughputExceeded`) at only 15% total provisioned WCU** | **Hot Partition Skew:** Partition key was low-cardinality (`PK = "STATUS#PENDING"` or `"2026-12-21"`), hammering 1 physical storage partition (>1,000 WCU limit). | Redesign `PK` with high cardinality (`CUST#id` or `ORDER#id`), or apply **Write Sharding** (`STATUS#PENDING#<0..N-1>`) for skewed aggregate buckets. |
| **8. OpenSearch cluster crashes with OOM / `products` index stops accepting writes** | **Mapping Explosion or Deep `from/size`:** Unbounded dynamic keys in `attributes` bloated cluster state, or callers paginated past `from=10000`. | Lock mappings with `"dynamic": "strict"` + `"type": "flattened"`, replace `from/size` with **`search_after` + PIT**, and cap JVM heap at $\le 31$ GB. |

---

## 4. Senior / Staff Interview Q&A (`D-01` – `D-07`)

### Q1 (`D-01`, `D-03`): "Why does using random UUIDv4 as a PostgreSQL or InnoDB primary key hurt write performance at 100M rows?"
- **Strong Answer:** Both B-Tree secondary indexes (PostgreSQL) and clustered primary indexes (MySQL InnoDB) store keys in sorted order. Random **UUIDv4** inserts land on arbitrary leaf pages across the entire tree, causing **50%-full page splits**, heavy **random disk I/O**, **WAL full-page-image amplification**, and **buffer pool cache misses** (the working set of hot pages no longer fits in RAM). Switching to **UUIDv7** (time-ordered prefix + random suffix) or `BIGINT` sequences keeps new inserts appending to the rightmost B-Tree leaf pages sequentially.

### Q2 (`D-02`): "Compare how PostgreSQL and MySQL InnoDB implement MVCC and handle Phantom Reads."
- **Strong Answer:**
  - **PostgreSQL** uses **append-style heap tuples** stamped with `xmin`/`xmax` transaction IDs; updates write a new tuple version in the heap (requiring `AUTOVACUUM` to clean dead tuples and prevent `txid` wraparound). Under `REPEATABLE READ`, PostgreSQL uses Snapshot Isolation, which **prevents Phantom Reads** automatically without range locks—though **Write Skew** is still possible unless you upgrade to `SERIALIZABLE` (SSI).
  - **MySQL InnoDB** stores the latest row in a **Clustered Primary Index** and writes older versions into an **Undo Log** rollback segment (no vacuum bloat in the main table, though long transactions grow undo history). Under `REPEATABLE READ`, InnoDB prevents Phantoms on locking reads (`SELECT ... FOR UPDATE`) using **Gap Locks and Next-Key Locks**—which eliminates Write Skew in locking paths at the cost of much higher deadlock frequency.

### Q3 (`D-03`): "Explain a Covering Index (`INCLUDE`) and why PostgreSQL still sometimes hits the heap during an Index-Only Scan."
- **Strong Answer:** A covering index (`CREATE INDEX idx ON orders (customer_id, created_at DESC) INCLUDE (status, total_cents)`) stores non-key payload columns in the B-Tree leaf pages so queries don't need random heap lookups. However, PostgreSQL stores **MVCC visibility (`xmin`/`xmax`) on the heap tuple, not inside the B-Tree**! For an Index-Only Scan to skip the heap, the page must be marked **all-visible in the Visibility Map** (maintained by `VACUUM`). If `AUTOVACUUM` lags on a high-churn table, PostgreSQL falls back to checking heap pages anyway.

### Q4 (`D-05`): "Walk me through renaming a heavily queried column (`customers.full_name` → `display_name`) with zero downtime across a rolling app deployment."
- **Strong Answer:** Use the **4-phase Expand-and-Contract** pattern across separate deploys:
  1. **Expand:** Add nullable `display_name` (`ADD COLUMN` is instant metadata-only in PG 11+).
  2. **Dual-Write + Backfill:** Deploy app v2 writing *both* `full_name` and `display_name` (reading `COALESCE(display_name, full_name)`), then backfill historical rows in throttled batches (`LIMIT 5000`) to avoid lock/replication lag.
  3. **Switch Reads:** Once backfill completes and all old pods are drained, deploy app v3 reading solely from `display_name` (still dual-writing if rollback safety is needed). Add `NOT NULL` safely via `CHECK (display_name IS NOT NULL) NOT VALID` + `VALIDATE CONSTRAINT`.
  4. **Contract:** Drop writes to `full_name`, then `DROP COLUMN full_name` in a final migration.

### Q5 (`D-06`): "Explain LSM-Trees vs. B-Trees, and why deletes can actually slow down Cassandra reads."
- **Strong Answer:** B-Trees update fixed 8–16 KB pages in place ($O(\log N)$ predictable reads, higher random write amplification). **LSM-Trees** (Cassandra, RocksDB) append writes sequentially to a CommitLog + in-memory MemTable and flush immutable **SSTables** to disk—achieving massive write throughput at the cost of background **compaction** and multi-SSTable read checks (mitigated by Bloom Filters). Because SSTables are immutable, a `DELETE` writes a **Tombstone** marker rather than erasing bytes. Until compaction purges expired tombstones, range scans must read and skip potentially thousands of tombstones in memory, causing severe read tail-latency spikes or query failures.

### Q6 (`D-06`, `D-07`): "When would you move a workload off PostgreSQL to DynamoDB or OpenSearch?"
- **Strong Answer:** Stay on **PostgreSQL** as long as possible—vertical scaling, read replicas, partial indexes, and partitioning carry most systems far beyond 10k+ TPS.
  - Introduce **DynamoDB** only when you have **predictable key-based access patterns** requiring massive horizontal write scale or single-digit ms SLA without shard management (e.g., high-volume shopping carts, idempotency stores, session/event logs).
  - Introduce **OpenSearch** when users need **BM25 full-text relevance, fuzzy typo tolerance, or sub-50ms multi-facet aggregations** across millions of documents—fed asynchronously via **Transactional Outbox + CDC**, never as the primary database.

---

## 5. ⚠️ Cross-Cutting Anti-Patterns & Gotchas

1. **Premature Sharding / Premature NoSQL:** Sharding PostgreSQL or migrating to DynamoDB before exhausting query tuning, composite/covering indexes, read replicas, and table partitioning trades simple ACID joins for permanent distributed complexity.
2. **`SELECT *` & `OFFSET` Pagination in Production APIs:** `SELECT *` defeats covering indexes (`Index-Only Scan`) and drags toasted `JSONB` blobs across the wire; `OFFSET 50000` forces the DB to scan and discard 50,000 rows per request.
3. **Dual-Writing PostgreSQL + OpenSearch / Redis Inside `@Transactional`:** Network timeouts or crashes after DB commit leave search indexes permanently out of sync. Use **Transactional Outbox + CDC** with **external versioning**.
4. **Ignoring `lock_timeout` in Flyway/Liquibase:** Even a "fast" `ALTER TABLE` can take down production if queued behind one long-running analytics query, blocking every incoming OLTP request behind its `ACCESS EXCLUSIVE` lock request.
5. **Unbounded Thread/Connection Pools:** Giving 40 microservices 30 HikariCP connections each starves PostgreSQL with 1,200 active backends. Keep pools small (`5–10`) and use **PgBouncer**.

---

## 6. 🎯 Closing Interview Framing Tips (14 YoE Senior / Staff Positioning)

- **Default to Boring, Proven Simplicity First:** Open system design discussions with *"I'd start with PostgreSQL 16 as the single system of record—with `UUIDv7` keys, proper composite covering indexes, `PgBouncer`, and read replicas—and only split out DynamoDB or OpenSearch for specific access patterns that demonstrably break RDBMS economics."*
- **Speak in Storage & Lock Mechanics, Not Buzzwords:** Mention **`xmin`/`xmax` + `AUTOVACUUM` vs InnoDB Undo/Gap Locks**, **B-Tree page splits vs LSM tombstones**, **`EXPLAIN (ANALYZE, BUFFERS)`**, **`lock_timeout` + `CONCURRENTLY` + `NOT VALID`**, and **Lucene segment merges + `search_after`**. That mechanical precision immediately signals 14 years of hands-on production depth.
