# 04 — DB Scaling & Zero-Downtime Migrations

> **Tracker ID:** `D-05`  
> **Prerequisites:** [`02-transactions-isolation-mvcc-and-locking.md`](02-transactions-isolation-mvcc-and-locking.md) *(Locks, MVCC)*, [`03-indexing-and-query-optimization.md`](03-indexing-and-query-optimization.md) *(Indexes, Partition keys)*  
> **Pinned Stack:** PostgreSQL 16 · PgBouncer · HikariCP · Flyway 10.x · Liquibase 4.x · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Scaling a relational database is rarely about jumping straight to distributed sharding. Senior engineers scale along a **strict ladder of complexity**, exhausting cheaper operational layers before taking on distributed-data pain:

1. **Query & Index Tuning** *(10x–100x gain, zero architecture change)* → `D-03`
2. **Connection Pooling (HikariCP + PgBouncer)** *(Prevents CPU/RAM collapse from idle app connections)*
3. **Vertical Scaling + Read Replicas** *(Scales reads; introduces replication lag & read-your-own-writes challenges)*
4. **Declarative Table Partitioning** *(Single-node scalability: smaller B-Trees, instant partition drops for retention)*
5. **Horizontal Sharding** *(Last resort for write/storage limits: breaks cross-shard joins, FKs, and single-DB ACID)*

Meanwhile, every schema evolution across these tiers must ship via **Zero-Downtime Migrations (Expand-and-Contract)**—because in Kubernetes/Cloud Foundry rolling deploys, **old (`v1`) and new (`v2`) app pods talk to the same database simultaneously**.

```text
  Scaling Ladder (Complexity & Operational Cost ──►)
  [1. Indexes/SQL] ─► [2. Pooling] ─► [3. Read Replicas] ─► [4. Partitioning] ─► [5. Sharding]
        │                  │                  │                     │                  │
   Free 10x wins     PgBouncer Tx      Replication Lag       Partition Key       Cross-Shard Joins
                     mode + Hikari     Read-Your-Writes      Pruning / Drop      Consistent Hashing
```

---

## 2. How It Works (Internals)

### 2.1 Connection Pooling: HikariCP vs. PgBouncer

PostgreSQL uses a **process-per-connection** architecture (not threads). Each backend process consumes ~5–10 MB RAM, competes for CPU context switches, and scans the global `ProcArray` on every snapshot acquisition! Allowing 50 microservice pods × 30 HikariCP connections = **1,500 PG connections** will cripple throughput even when queries are fast.

```text
  App Pods (50 pods × 20 Hikari conns = 1,000 client conns)
         │
         ▼
  [ PgBouncer (Transaction Pooling Mode) ]  ──► Keeps only 40–80 real PG backend processes!
         │
         ▼
  [ PostgreSQL 16 Primary ]  (Optimal active connections ≈ 2×–4× CPU cores + SSD I/O factor)
```

| Layer | Role | Key Sizing & Mode Rules |
|-------|------|-------------------------|
| **HikariCP** *(App-side)* | Eliminates TCP/TLS/auth handshake per query inside each Spring Boot pod. | Keep `maximum-pool-size` modest (e.g., `10–20` per pod, or lower when using Virtual Threads to bound DB concurrency—never 500!). |
| **PgBouncer** *(DB-side proxy)* | Multiplexes thousands of mostly-idle app connections onto a small pool of real PostgreSQL backend processes. | **Session Mode:** Server conn held for entire TCP lifetime (doesn't reduce idle Hikari pools). **Transaction Mode (Prod standard):** Server conn assigned **only during an active transaction** and returned on `COMMIT`/`ROLLBACK`. |

> **PgBouncer Transaction-Mode Gotcha:** Session-level features (`SET search_path`, `LISTEN/NOTIFY`, temp tables, advisory session locks, and legacy server-side **prepared statements**) leak or break when transactions bounce across different physical backends. PgBouncer 1.21+ added `max_prepared_statements` protocol tracking; on older setups, set `prepareThreshold=0` on the PostgreSQL JDBC driver.

### 2.2 Read Replicas & Replication Lag

PostgreSQL physical streaming replication continuously ships **WAL records** from Primary → Read Replicas. Replicas replay WAL to stay up to date and serve read-only `SELECT` traffic (e.g., analytics, order history, catalog browsing).

**The Core Failure Mode — Replication Lag (Eventual Consistency):**
1. Customer places an order → `POST /orders` writes to **Primary** and commits.
2. Client immediately redirects to `GET /orders/{orderId}` → routed to **Read Replica**.
3. If the replica is **150 ms behind** on WAL replay, `GET /orders/{orderId}` returns **`404 Not Found`**!

**4 Production Mitigations for Read-Your-Own-Writes:**
1. **Return Created State in Write Response:** `POST /orders` returns the full order payload so the UI renders immediately without re-querying.
2. **Sticky-to-Primary Window:** After a user mutates data, set a short-lived cookie/Redis flag (`primary_read_until = now + 2s`) so `AbstractRoutingDataSource` routes that customer's reads to Primary briefly.
3. **Causal Consistency via WAL LSN:** Write returns `pg_current_wal_lsn()`; reader checks `pg_last_wal_replay_lsn() >= target_lsn` on the replica (falling back to Primary if lagged).
4. **Workload Isolation:** Route *explicitly tolerant* queries (dashboards, search exports, catalog feeds) to replicas; keep transactional checkout reads on Primary.

### 2.3 Table Partitioning (PostgreSQL 16 Declarative)

Partitioning splits **one logical table** on a **single database node** into smaller physical child tables (`orders_2026_11`, `orders_2026_12`).

| Strategy | Partition Key Example | Best For |
|----------|-----------------------|----------|
| **Range** *(Most common)* | `orders` partitioned by `RANGE (created_at)` (monthly/weekly) | Time-series, orders, ledger entries. Enables **instant `DROP TABLE` / `DETACH PARTITION`** for data retention without `VACUUM` bloat! |
| **Hash** | `ledger_entries` partitioned by `HASH (customer_id)` (16/32 buckets) | Spreading huge non-time-series tables evenly across smaller B-Trees so active indexes fit in RAM. |
| **List** | `orders` partitioned by `LIST (region)` (`'US'`, `'EU'`, `'APAC'`) | Multi-region residency or tenant tiers. |

**Why Partitioning Speeds Up Ops (Not Always Single-Key Lookups):**
- **Partition Pruning:** Queries with `WHERE created_at >= '2026-12-01'` skip all older partitions at planning/execution time.
- **Index Size Control:** A B-Tree over 10M rows in this month's partition stays hot in `shared_buffers`, whereas a B-Tree over 2B historical rows thrashes RAM.
- **Structural Constraint:** In PostgreSQL 16, **every `PRIMARY KEY` and `UNIQUE` constraint on a partitioned table MUST include the partition key** (`PRIMARY KEY (order_id, created_at)`). Why? Because PostgreSQL enforces uniqueness per-partition, not via a single global index! (Workaround: UUIDv7 embeds timestamp, or enforce global uniqueness in an unpartitioned lookup table.)

### 2.4 Horizontal Sharding & Resharding

When a **single Primary** hits ceiling on **write IOPS, WAL throughput, or storage**, you split data across **independent database clusters (shards)**—either at the application layer, proxy layer (Vitess for MySQL), or distributed PG extension (Citus).

```text
  Logical Shard Map (Consistent Hashing / Virtual Shards = 4096)
  hash(customer_id) % 4096 ──► [Virtual Shards 0..2047] ──► Shard Cluster A (Primary + Replica)
                           ──► [Virtual Shards 2048..4095] ─► Shard Cluster B (Primary + Replica)
```

| Sharding Decision | Good Choice | Bad Choice & Failure Mode |
|-------------------|-------------|---------------------------|
| **Shard Key** | `customer_id` (high cardinality, co-locates `customers`, `orders`, `ledger_entries` for single-shard joins & ACID!) | `status` (low cardinality → 2 hot shards), `created_at` (all writes hit **only** the newest shard!), `order_id` (customer order history requires **scatter-gather** across all shards!). |
| **Resharding** | **Consistent Hashing / Virtual Shards** (e.g., 4,096 logical shards mapped in a directory; adding Node C moves only ~1/3 of virtual shards with zero hash formula change). | Naive `customer_id % N` (changing `N` from 4 → 5 relocates ~80% of all rows!). |
| **Hot Shards** *(VIP / Mega-Merchant)* | Compound shard key (`customer_id` + bucket suffix for mega-tenants) or dedicated isolated shard for enterprise tenants. | Assuming uniform distribution—one whale tenant with 40% of orders melts one shard's CPU/disk. |
| **Cross-Shard Queries & Joins** | Avoid on OLTP hot paths; replicate small reference tables (`product_catalog`) to all shards, or read from Search/Data Warehouse. | Distributed 2PC across shards (high latency, brittle availability). Use Saga / Outbox (`MS-03`). |

### 2.5 Zero-Downtime Migrations: Expand-and-Contract

In rolling deployments, `v1` pods and `v2` pods run concurrently against the same schema. **Never** run destructive DDL (`RENAME COLUMN`, `DROP COLUMN`, `ALTER TYPE`) in a single release!

Use the **4-Phase Expand-and-Contract** pattern (e.g., splitting `customers.full_name` → `first_name` + `last_name`, or migrating `total_amount` → `total_cents`):

```text
  Phase 1: EXPAND (v1 live)       Phase 2: DUAL-WRITE & BACKFILL     Phase 3: CUTOVER (v2 live)       Phase 4: CONTRACT (v2 only)
  ─────────────────────────       ──────────────────────────────     ──────────────────────────       ───────────────────────────
  Add nullable new column         Deploy v1.5/v2: writes BOTH        v2 reads new column;             Once v1 pods are 100% gone,
  (or new constraint NOT VALID)   old & new; backfill old rows       verify parity & metrics          DROP old column / trigger
                                  in small throttled batches!
```

**Lock-Safe DDL Rules for PostgreSQL 16 (Preventing Outage Lock Queues):**
In PostgreSQL, `ALTER TABLE` acquires an **`ACCESS EXCLUSIVE` lock**, which blocks **all reads (`SELECT`) and writes**. Worse: if a long `SELECT` is running, `ALTER TABLE` waits in the queue—and **every new `SELECT` piles up behind the waiting `ALTER TABLE`**, taking down the entire service in seconds!

1. **Always set `SET LOCAL lock_timeout = '2s';`** before DDL so a blocked migration fails safely instead of queuing behind a long query and causing a total outage.
2. **Adding Columns:** `ALTER TABLE orders ADD COLUMN channel VARCHAR(20) DEFAULT 'WEB';` is **instant metadata-only** in PostgreSQL 11+ (no table rewrite, even with a constant `DEFAULT`!). Avoid volatile defaults (`DEFAULT random()`), which rewrite the table.
3. **Adding `NOT NULL` or `CHECK` / `FK` Constraints Safely:**
   - Step A: `ALTER TABLE orders ADD CONSTRAINT chk_total CHECK (total_cents >= 0) NOT VALID;` (brief metadata lock; validates new writes only!).
   - Step B: `ALTER TABLE orders VALIDATE CONSTRAINT chk_total;` (takes only `SHARE UPDATE EXCLUSIVE` lock—does **not** block concurrent `SELECT`/`INSERT`/`UPDATE`!).
   - For `NOT NULL` in PG 12+: add `CHECK (col IS NOT NULL) NOT VALID`, validate it, then `ALTER TABLE ... SET NOT NULL` (PG sees the validated check constraint and skips the full table scan!).
4. **Creating/Dropping Indexes:** Always `CREATE INDEX CONCURRENTLY` / `DROP INDEX CONCURRENTLY` (outside a transaction block).

---

## 3. Practical Code / Config Example

### 3.1 Flyway 10.x Expand-and-Contract + Lock-Safe DDL (`V12__expand_orders_channel.sql`)

```sql
-- Flyway script: V12__expand_orders_channel.sql
-- Purpose: Add validated check constraint & index without blocking OLTP traffic.
-- Note: For CONCURRENTLY statements, place in a separate migration with Flyway
--       mixed=true / executeInTransaction=false (V13__idx_orders_channel_concurrent.sql).

SET LOCAL lock_timeout = '2s';
SET LOCAL statement_timeout = '10s';

-- 1. Expand: Instant metadata-only column add in PostgreSQL 16 (no table rewrite)
ALTER TABLE orders
    ADD COLUMN IF NOT EXISTS sales_channel VARCHAR(20) DEFAULT 'WEB';

-- 2. Add constraint as NOT VALID (fast metadata lock; enforces on new writes immediately)
ALTER TABLE orders
    ADD CONSTRAINT chk_orders_sales_channel
    CHECK (sales_channel IN ('WEB', 'MOBILE', 'B2B_API')) NOT VALID;

-- 3. Validate existing rows without blocking concurrent reads or writes
ALTER TABLE orders
    VALIDATE CONSTRAINT chk_orders_sales_channel;
```

```sql
-- V13__idx_orders_channel_concurrent.sql
-- Flyway config/annotation: executeInTransaction=false (required for CONCURRENTLY)
SET lock_timeout = '2s';

CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_channel_created
ON orders (sales_channel, created_at DESC);
```

### 3.2 PostgreSQL 16 Range Partitioning DDL (`orders` by Month)

```sql
-- Note: Partitioned PK MUST include the partition key (created_at)
CREATE TABLE orders (
    order_id        UUID NOT NULL,
    customer_id     UUID NOT NULL,
    idempotency_key VARCHAR(64) NOT NULL,
    status          VARCHAR(20) NOT NULL,
    total_cents     BIGINT NOT NULL,
    currency        CHAR(3) NOT NULL,
    version         BIGINT NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (order_id, created_at)
) PARTITION BY RANGE (created_at);

-- Monthly partitions (managed in prod via pg_partman or scheduled Flyway/cron job)
CREATE TABLE orders_2026_12 PARTITION OF orders
    FOR VALUES FROM ('2026-12-01 00:00:00+00') TO ('2027-01-01 00:00:00+00');

CREATE TABLE orders_2027_01 PARTITION OF orders
    FOR VALUES FROM ('2027-01-01 00:00:00+00') TO ('2027-02-01 00:00:00+00');

-- Creates local indexes automatically on every existing & future partition
CREATE INDEX idx_orders_customer_created ON orders (customer_id, created_at DESC);
```

### 3.3 Spring Boot 3.4 + HikariCP + Read-Replica Routing Sketch

```yaml
# application.yml — tuned for PgBouncer Transaction Mode + Read Replica split
spring:
  datasource:
    writer:
      jdbc-url: jdbc:postgresql://pgbouncer-primary.internal:6432/orders_db?prepareThreshold=0
      hikari:
        maximum-pool-size: 15        # Modest per pod; PgBouncer multiplexes across pods
        connection-timeout: 2000     # Fail fast (2s) under saturation
        max-lifetime: 1800000
    reader:
      jdbc-url: jdbc:postgresql://pgbouncer-replica.internal:6432/orders_db?prepareThreshold=0
      hikari:
        maximum-pool-size: 20
        read-only: true
  flyway:
    enabled: true
    baseline-on-migrate: false
    # Always point Flyway directly at the Primary (bypass PgBouncer transaction pool if using advisory locks)
```

```java
/**
 * Routes @Transactional(readOnly = true) methods to the Read Replica DataSource,
 * unless the current request/user is inside a post-write "read-your-own-writes" window.
 */
public class ReadWriteRoutingDataSource extends AbstractRoutingDataSource {

    public enum DbRoute { WRITER, READER }

    @Override
    protected Object determineCurrentLookupKey() {
        boolean isReadOnly = TransactionSynchronizationManager.isCurrentTransactionReadOnly();
        boolean forcePrimary = ReadConsistencyContext.requiresPrimary(); // e.g., cookie/header/ThreadLocal after recent write
        return (isReadOnly && !forcePrimary) ? DbRoute.READER : DbRoute.WRITER;
    }
}
```

---

## 4. Trade-Offs & Comparisons

### 4.1 Table Partitioning vs. Horizontal Sharding

| Dimension | Declarative Partitioning *(1 Node)* | Horizontal Sharding *(N Nodes)* |
|-----------|-------------------------------------|---------------------------------|
| **Solves** | Index bloat, `VACUUM` overhead, fast archival drops | **Write throughput**, CPU, RAM, and disk limits of a single Primary |
| **ACID / FKs / Joins** | **Full single-node ACID** across all partitions | **Broken across shards**; requires shard-key discipline or Sagas |
| **Global Uniqueness** | Requires partition key in `PK`/`UNIQUE` | Cannot enforce globally across shards without external index/coordinator |
| **Operational Complexity** | Low (native PostgreSQL 16 + `pg_partman`) | High (routing, resharding, cross-shard observability, schema rollout sync) |

### 4.2 Flyway 10.x vs. Liquibase 4.x

| Dimension | Flyway 10.x | Liquibase 4.x |
|-----------|-------------|---------------|
| **Primary Authoring Style** | Plain versioned SQL (`V12__desc.sql`) — closest to native engine DDL | Declarative XML/YAML/JSON (DB-agnostic) or formatted SQL |
| **Strengths** | Zero magic, full PG16 syntax (`CONCURRENTLY`, `NOT VALID`, `BRIN`), trivial code review | Rich preconditions, contexts/labels, `rollback` tags, diff generation |
| **Caution** | **Do not rely on automated rollback** in production—always **roll forward** with a new Expand-and-Contract migration! | XML abstractions can hide expensive table rewrites if you don't inspect generated SQL |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Spring `determineCurrentLookupKey()` Runs *Before* `@Transactional` Starts if Not Wrapped in `LazyConnectionDataSourceProxy`:**  
> Spring's `DataSourceTransactionManager` grabs a connection **before** `TransactionSynchronizationManager.isCurrentTransactionReadOnly()` is fully bound—or eagerly acquires a connection even for cached hits! Always wrap `ReadWriteRoutingDataSource` inside **`LazyConnectionDataSourceProxy`** so the physical connection (Writer vs. Reader) is picked lazily on the first actual SQL statement.

> **⚠️ Gotcha 2 — Flyway Migrations Through PgBouncer Transaction Mode:**  
> Flyway uses PostgreSQL **session-level advisory locks** (`pg_advisory_lock`) to prevent two pods from migrating simultaneously. In PgBouncer **transaction pooling** mode, advisory session locks can fail or leak across backend connections! Point Flyway's dedicated datasource directly at the **Primary** (or a PgBouncer session-mode port).

> **⚠️ Gotcha 3 — `ALTER TABLE` Lock Queue Starvation Outage:**  
> Even if your migration only changes metadata (`ADD COLUMN`, `DROP DEFAULT`), if a single 30-second reporting `SELECT` holds `ACCESS SHARE`, your `ALTER TABLE` waits for `ACCESS EXCLUSIVE`—and blocks **every subsequent `SELECT` and `INSERT`** behind it. Always run DDL with `SET LOCAL lock_timeout = '2s'` and retry in a loop if it times out!

> **⚠️ Gotcha 4 — No Default Partition Trap in PostgreSQL:**  
> If `orders_2027_02` wasn't created before `2027-02-01 00:00:00Z`, every `INSERT` into `orders` **fails with `no partition of relation "orders" found for row`**! Always pre-create future partitions with automation and add monitoring alerts, or attach a `DEFAULT` partition carefully (noting that detaching/splitting a populated `DEFAULT` partition later requires scanning/moving rows under locks).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Don't Jump to Sharding on Question #1:**  
> *"Before sharding PostgreSQL, I exhaust four cheaper levers: query/index optimization (covering & partial indexes), PgBouncer in transaction mode so 1,000 pod connections map to ~50 backends, read replicas with causal/sticky-primary handling for read-your-own-writes, and range partitioning to keep active B-Trees in RAM and drop old data in milliseconds. I shard only when single-Primary write IOPS or storage truly saturates."*

> **🎯 Interview Tip 2 — Explaining Expand-and-Contract Crispness:**  
> *"In rolling deployments, `v1` and `v2` pods coexist, so breaking schema changes must be split across releases: Expand (add nullable column / `NOT VALID` constraint), Dual-write + throttled batch backfill, Cutover reads to `v2`, and Contract (drop old column only after `v1` is decommissioned)—always with `lock_timeout` and `CONCURRENTLY` so we never trigger an `ACCESS EXCLUSIVE` lock queue."*

> **🎯 Interview Tip 3 — Choosing a Shard Key:**  
> *"A good shard key maximizes query locality and write distribution simultaneously. In our e-commerce domain, `customer_id` beats `order_id` or `created_at` because co-locating `customers`, `orders`, and `ledger_entries` by `customer_id` keeps checkout transactions and customer-history queries single-shard—while avoiding the monotonic write hot-spot of `created_at`."*
