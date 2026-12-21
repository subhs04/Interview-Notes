# 01 — Relational DB Fundamentals

> **Tracker ID:** `D-01`  
> **Prerequisites:** None *(Foundation for `D-02`, `D-03`, `D-05`, `D-06`)*  
> **Pinned Stack:** PostgreSQL 16 · MySQL 8.4 (InnoDB) · Java 21 · Spring Boot 3.4.x (`JdbcClient`)

---

## 1. Concept / Mental Model

A relational database is not just "tables and SQL"—it is a **durability engine, constraint enforcer, and cost-based query planner** designed to preserve invariants under concurrency and crashes.

1. **ACID:** Guarantees that multi-statement business invariants (e.g., placing an order *and* inserting a debit ledger entry) survive concurrent writers and sudden power loss.
2. **Normalization vs. Denormalization:** Normalization eliminates **update, insert, and delete anomalies** by storing each fact once; intentional denormalization trades write amplification and sync complexity for predictable, join-free reads.
3. **Keys & Constraints:** Push structural invariants (`PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `CHECK`, `NOT NULL`) into the database rather than relying solely on application code—because multiple services, ad-hoc scripts, and race conditions bypass app-layer checks.
4. **Join Algorithms:** Logical SQL `JOIN`s are executed physically by the planner using one of three strategies (**Nested Loop**, **Hash Join**, **Sort-Merge Join**), each with dramatically different memory, I/O, and latency profiles.

```text
Application SQL ──► Parser ──► Rewriter ──► Cost-Based Planner (Stats + Indexes)
                                                    │
         ┌──────────────────────────────────────────┴──────────────────────────────────────────┐
         ▼                                          ▼                                          ▼
  [Nested Loop Join]                          [Hash Join]                              [Sort-Merge Join]
  Small outer + indexed inner            Large unsorted inputs                     Pre-sorted (B-Tree) or
  Low memory, O(N log M)                 Builds hash table in work_mem             huge equijoins; streams
```

---

## 2. How It Works (Internals)

### 2.1 ACID Internals: How Databases Actually Guarantee It

| Property | Real Engine Mechanism | What Actually Breaks in Production |
|----------|----------------------|------------------------------------|
| **Atomicity** *(All or nothing)* | **WAL (Write-Ahead Log)** / InnoDB Undo Log. Uncommitted changes are rolled back using undo records (MySQL) or marked aborted via commit log `pg_xact` (PostgreSQL). | Calling an external HTTP API (Stripe/Kafka) inside a DB transaction—DB rollback cannot undo external side effects. |
| **Consistency** *(Invariants hold)* | Enforced by **constraints** (`CHECK`, `FK`, `UNIQUE`, `NOT NULL`), triggers, and application invariants under sufficient isolation. | Assuming `READ COMMITTED` enforces cross-row invariants (e.g., sum of debits <= balance) without locking or `SERIALIZABLE`. |
| **Isolation** *(Concurrent safety)* | **MVCC** (snapshots) + **Locks** (row/gap/predicate locks) covered in [`02-transactions-isolation-mvcc-and-locking.md`](02-transactions-isolation-mvcc-and-locking.md). | Default `READ COMMITTED` permits non-repeatable reads and lost updates if read-modify-write isn't atomic. |
| **Durability** *(Survives crash)* | Before returning `COMMIT OK`, the engine flushes the **WAL** record sequentially to disk via `fsync()` (`synchronous_commit = on` in PG; `innodb_flush_log_at_trx_commit = 1` in MySQL). Data pages (random I/O) are flushed lazily by background checkpoint/bgwriter processes. | Disabling `fsync` / `synchronous_commit = off` for benchmark speed, risking lost committed orders on OS crash. |

```text
  COMMIT Transaction
       │
       ├──► 1. Write dirty data pages to Shared Buffers / Buffer Pool (RAM)  [Fast]
       ├──► 2. Append WAL record sequentially + fsync() to disk             [Durability Point]
       └──► 3. Return COMMIT OK to client
                 ...later...
            Checkpointer flushes dirty pages to heap/tablespace (Random I/O, amortized)
```

### 2.2 Normalization (1NF → BCNF) vs. Intentional Denormalization

| Normal Form | Rule in Plain English | Violation Example in Our Domain | Fix |
|-------------|-----------------------|---------------------------------|-----|
| **1NF** | Atomic values per column; no repeating groups/arrays used as relational columns. | `orders.items_csv = "SKU1:2,SKU2:1"` | Extract `order_items` table. *(Note: PostgreSQL `JSONB` is valid when schema-less attributes like `product_catalog.attributes` aren't relationally joined.)* |
| **2NF** | 1NF + every non-key attribute depends on the **whole** composite primary key (no partial dependency). | `order_items(order_id, product_id, product_name, quantity)` — `product_name` depends only on `product_id`. | Keep `product_name` in `product_catalog`; keep point-in-time `unit_price_cents` in `order_items` (historical snapshot, not a 2NF bug!). |
| **3NF** | 2NF + no **transitive dependencies** (`PK -> A -> B`, where non-key `B` depends on non-key `A`). | `orders(order_id, customer_id, customer_tier)` — `customer_tier` depends on `customer_id`, not `order_id`. | Keep `tier` on `customers` and join when needed. |
| **BCNF** | 3NF + for every functional dependency `X -> Y`, `X` must be a **superkey** (fixes multi-overlapping candidate keys). | `(warehouse_id, category) -> manager_id` where each `manager_id` manages only one `category` (`manager_id -> category`, not a superkey). | Split `(manager_id, category)` and `(warehouse_id, manager_id)`. |

**When Senior Engineers Intentionally Denormalize:**
1. **Point-in-time immutable snapshots:** `order_items.unit_price_cents` is intentionally duplicated from `product_catalog.price_cents` because future catalog price edits must **not** alter historical order totals.
2. **Read-heavy aggregates:** Caching `customers.balance_cents` alongside the append-only `ledger_entries` log avoids `SUM(amount_cents)` over millions of ledger rows on every checkout—provided updates are serialized atomically with the ledger insert.
3. **Cross-service decoupling:** Storing `product_sku` or `customer_email` snapshot on an order event/projection avoids distributed joins.

### 2.3 Keys, Constraints & Surrogate Primary Key Choices

- **Natural Key** (e.g., `email`, `sku`): Meaningful to the business, saves one index, but **mutable** (users change emails; cascading FK updates lock tables) and often wide (hurts secondary index size in InnoDB!).
- **Surrogate Key:** Immutable, meaningless identifier (`BIGINT GENERATED ALWAYS AS IDENTITY` vs `UUID`).

| PK Type | Size | B-Tree Locality | Distributed Generation | Secondary Index Impact (MySQL InnoDB vs PG) |
|---------|------|-----------------|------------------------|---------------------------------------------|
| **`BIGINT` Sequence / Identity** | 8 bytes | Monotonic append (zero page splits on insert) | Needs DB sequence or Hi/Lo batching | Minimal size; optimal cache density. Predictable IDs (don't expose raw sequence in public URLs). |
| **UUIDv4 (Random)** | 16 bytes | **Terrible** — random inserts cause B-Tree **page splits**, fragmentation, and cache misses at scale | Safe anywhere (`UUID.randomUUID()`) | In MySQL InnoDB, *every* secondary index stores the 16-byte PK as its pointer—bloats RAM & disk. |
| **UUIDv7 (Time-ordered, RFC 9562)** | 16 bytes | **Monotonic** (48-bit Unix ms timestamp prefix + random bits) — sequential B-Tree inserts | Safe anywhere (app-generated, zero DB round-trip) | Same 16-byte size, but eliminates UUIDv4 random page-split thrashing. **Best default for distributed IDs.** |

> **PostgreSQL vs. MySQL Primary Key Storage:** PostgreSQL stores table rows in an unordered **Heap** and indexes (including the PK) point to physical `ctid` `(page, offset)`. MySQL InnoDB is a **Clustered Index**: table rows live *inside* the PK B-Tree leaf pages, and every secondary index stores the PK value instead of a physical row pointer—making wide/random PKs far more punishing in InnoDB.

### 2.4 Physical Join Algorithms (How the Planner Joins Tables)

When you write `SELECT ... FROM orders o JOIN order_items oi ON o.order_id = oi.order_id`, the planner picks one of three algorithms based on row estimates, indexes, and `work_mem`:

```text
1. NESTED LOOP JOIN               2. HASH JOIN                        3. SORT-MERGE JOIN
   For each outer row r:             Phase 1 (Build):                    Sort A by key (or use B-Tree)
     Probe inner via Index             Hash smaller table into RAM       Sort B by key (or use B-Tree)
   Cost: O(N * log M)                Phase 2 (Probe):                    Two-pointer linear scan
   Best: Small filtered outer          Scan larger table & probe hash    Best: Both inputs huge &
         + indexed inner join key    Best: Large unsorted equijoins            already sorted on key
```

| Algorithm | Ideal Input Profile | Memory (`work_mem`) | Index Dependency | Failure Mode |
|-----------|---------------------|---------------------|------------------|--------------|
| **Nested Loop** | Small outer result (e.g., 1 customer's 10 orders) + **B-Tree index on inner FK** | Minimal ($O(1)$) | **Requires index on inner join key** (else $O(N \times M)$ disaster) | Planner underestimates outer rows (`10` estimated vs `500,000` actual) → executes 500k random index probes! |
| **Hash Join** | Medium/large equijoins (`=`) with **no useful index** or scanning most of both tables | High — hash table must fit in `work_mem` | None | If hash table exceeds `work_mem`, spills temp hash batches to disk (massive I/O spike). Only supports `=` predicates. |
| **Sort-Merge Join** | Very large datasets **already pre-sorted** by index on both sides, or batch joins | Moderate (if sort needed) | Benefits from B-Tree order on both keys | Expensive explicit `Sort` step if inputs aren't pre-sorted and exceed `work_mem`. |

---

## 3. Practical SQL & Java Code Example (Shared Domain)

### 3.1 Production DDL (PostgreSQL 16) Using Shared Domain

```sql
-- 1. Customers: surrogate BIGINT identity PK + natural UNIQUE email + optimistic version
CREATE TABLE customers (
    customer_id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email         VARCHAR(320) NOT NULL UNIQUE,
    full_name     VARCHAR(200) NOT NULL,
    tier          VARCHAR(20)  NOT NULL DEFAULT 'STANDARD'
                      CHECK (tier IN ('STANDARD', 'VIP')),
    balance_cents BIGINT       NOT NULL DEFAULT 0 CHECK (balance_cents >= 0),
    version       BIGINT       NOT NULL DEFAULT 0,
    created_at    TIMESTAMPTZ  NOT NULL DEFAULT now()
);

-- 2. Product Catalog: JSONB for variable attributes (1NF/3NF escape hatch without EAV anti-pattern)
CREATE TABLE product_catalog (
    product_id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku          VARCHAR(64)  NOT NULL UNIQUE,
    name         VARCHAR(255) NOT NULL,
    category     VARCHAR(100) NOT NULL,
    stock_qty    INT          NOT NULL CHECK (stock_qty >= 0),
    price_cents  BIGINT       NOT NULL CHECK (price_cents > 0),
    attributes   JSONB        NOT NULL DEFAULT '{}'::jsonb,
    version      BIGINT       NOT NULL DEFAULT 0
);

-- 3. Orders: UUID PK (application-generated UUIDv7 for distributed safety + sequential B-Tree inserts)
CREATE TABLE orders (
    order_id        UUID        PRIMARY KEY,
    customer_id     BIGINT      NOT NULL REFERENCES customers(customer_id) ON DELETE RESTRICT,
    idempotency_key VARCHAR(64) NOT NULL UNIQUE,
    status          VARCHAR(20) NOT NULL CHECK (status IN ('PENDING', 'PAID', 'CANCELLED')),
    total_cents     BIGINT      NOT NULL CHECK (total_cents >= 0),
    currency        CHAR(3)     NOT NULL DEFAULT 'USD',
    version         BIGINT      NOT NULL DEFAULT 0,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
-- CRITICAL: PostgreSQL does NOT auto-index FK columns! Add index for joins & parent DELETE checks.
CREATE INDEX idx_orders_customer_id ON orders(customer_id);

-- 4. Order Items: unit_price_cents intentionally snapshots price at purchase time
CREATE TABLE order_items (
    order_item_id    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    order_id         UUID   NOT NULL REFERENCES orders(order_id) ON DELETE CASCADE,
    product_id       BIGINT NOT NULL REFERENCES product_catalog(product_id) ON DELETE RESTRICT,
    quantity         INT    NOT NULL CHECK (quantity > 0),
    unit_price_cents BIGINT NOT NULL CHECK (unit_price_cents > 0)
);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);

-- 5. Ledger Entries: immutable append-only financial audit trail
CREATE TABLE ledger_entries (
    entry_id     BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id  BIGINT      NOT NULL REFERENCES customers(customer_id) ON DELETE RESTRICT,
    order_id     UUID        NULL REFERENCES orders(order_id) ON DELETE RESTRICT,
    entry_type   VARCHAR(10) NOT NULL CHECK (entry_type IN ('DEBIT', 'CREDIT')),
    amount_cents BIGINT      NOT NULL CHECK (amount_cents > 0),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_ledger_customer_created ON ledger_entries(customer_id, created_at DESC);
```

### 3.2 Spring Boot 3.4 `JdbcClient` Repository (Explicit SQL + Key Constraints)

```java
// Spring Boot 3.4 JdbcClient: crisp, zero-ORM-magic SQL for performance-critical ledger/order writes
@Repository
public class OrderLedgerRepository {

    private final JdbcClient jdbc;

    public OrderLedgerRepository(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    public List<OrderSummary> findRecentOrdersForCustomer(long customerId, int limit) {
        // Expects Nested Loop Join: small filtered outer (orders via idx_orders_customer_id)
        // + indexed inner probe on order_items(order_id)
        String sql = """
            SELECT o.order_id,
                   o.status,
                   o.total_cents,
                   COUNT(oi.order_item_id) AS item_count,
                   o.created_at
            FROM orders o
            JOIN order_items oi ON oi.order_id = o.order_id
            WHERE o.customer_id = :customerId
            GROUP BY o.order_id, o.status, o.total_cents, o.created_at
            ORDER BY o.created_at DESC
            LIMIT :limit
            """;

        return jdbc.sql(sql)
                .param("customerId", customerId)
                .param("limit", limit)
                .query(OrderSummary.class)
                .list();
    }

    public record OrderSummary(
            UUID orderId, String status, long totalCents, long itemCount, Instant createdAt) {}
}
```

---

## 4. Trade-Offs & Comparisons

### 4.1 Normalized vs. Denormalized Design

| Dimension | Strictly Normalized (3NF/BCNF) | Intentionally Denormalized |
|-----------|-------------------------------|----------------------------|
| **Write Integrity** | Single source of truth; zero anomaly risk | Risk of drift if app/triggers fail to keep copies in sync |
| **Read Latency** | Requires `JOIN`s (fast with covering/FK indexes, slower at multi-hop fan-out) | Zero-join single-row or pre-aggregated reads |
| **Write Amplification** | Minimal (update 1 row in 1 table) | Higher (updating `customers.tier` or `balance_cents` cascades or fans out) |
| **Best Fit** | System-of-record OLTP (`orders`, `ledger_entries`, `customers`) | Historical snapshots (`unit_price_cents`), materialized counters (`balance_cents`), read replicas/views |

### 4.2 PostgreSQL 16 vs. MySQL 8.4 (InnoDB) Core Structural Differences

| Feature | PostgreSQL 16 | MySQL 8.4 (InnoDB) |
|---------|---------------|--------------------|
| **Table Storage** | **Heap** (unordered pages) + secondary indexes store physical `ctid` | **Clustered Index** (rows stored inside PK B-Tree; secondary indexes store PK value) |
| **PK Choice Impact** | Random UUIDv4 bloats the PK index, not other indexes | Random UUIDv4 bloats **both** PK B-Tree (frequent page splits) and **every** secondary index |
| **DDL Transactions** | Transactional DDL (`ALTER TABLE`, `CREATE TABLE` can roll back atomically) | Implicit commit before/after most DDL statements (cannot wrap multi-DDL in rollback) |
| **Join Algorithms** | Nested Loop, Hash Join, Sort-Merge Join | Historically Nested Loop + Block Nested Loop; MySQL 8.0.18+ added **Hash Join** (no Sort-Merge Join) |
| **Rich Data Types** | `JSONB` (binary, GIN-indexable), arrays, range types, partial/expression indexes | `JSON` (no direct GIN; uses generated columns + B-Tree), no partial indexes |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — PostgreSQL Does Not Auto-Index Foreign Keys:**  
> MySQL InnoDB automatically creates an index on every `FOREIGN KEY` column. **PostgreSQL does not.** Without `CREATE INDEX idx_orders_customer_id ON orders(customer_id)`, deleting or updating a parent `customers` row triggers a **full sequential scan** on `orders` while holding row locks—causing catastrophic production stalls.

> **⚠️ Gotcha 2 — Stale Statistics Flip Nested Loop into a Time Bomb:**  
> If `ANALYZE` hasn't run after a bulk load, PostgreSQL may estimate `1` row from `orders` and choose a **Nested Loop Join** over `order_items`. When the actual outer row count is `200,000`, the DB executes 200,000 individual index probes instead of a single **Hash Join**, spiking CPU and latency by 50x.

> **⚠️ Gotcha 3 — UUIDv4 as Primary Key Destroys Write Throughput at Scale:**  
> Random `UUIDv4` inserts touch random B-Tree leaf pages across the entire index, blowing out the buffer pool (working set > RAM) and causing constant dirty-page disk I/O + 50% page splits. Always prefer **UUIDv7** (time-ordered) or **`BIGINT` identity** (with an external public UUID/ULID if needed).

> **⚠️ Gotcha 4 — Storing Money as `FLOAT` / `DOUBLE PRECISION`:**  
> IEEE 754 floating-point cannot represent `0.10` or `0.20` exactly. Always store money as **integer minor units** (`BIGINT balance_cents`, `amount_cents`) or fixed-point `NUMERIC(19, 4)` paired with an explicit `CHAR(3)` ISO currency code.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Why You Denormalize (14 YoE Framing):**  
> *"I always normalize to 3NF first for OLTP systems of record so invariants live in one place. I only denormalize for two reasons: **historical immutability**—like snapshotting `unit_price_cents` on `order_items`—or **measured read bottlenecks**, like maintaining `customers.balance_cents` alongside an append-only `ledger_entries` log. Even then, the ledger remains the source of truth so we can reconcile drift."*

> **🎯 Interview Tip 2 — Answering "How Does ACID Work Under the Hood?":**  
> *"Durability doesn't mean flushing entire data pages on commit—that would be random I/O death. Instead, databases use **Write-Ahead Logging (WAL)**: dirty pages stay in RAM (`shared_buffers`), and only a small sequential WAL record is `fsync`'d to disk on `COMMIT`. Background checkpoints flush dirty data pages asynchronously."*

> **🎯 Interview Tip 3 — Contrasting PK Strategies:**  
> *"In a single-DB service, `BIGINT` identity is unbeatable for index density and cache locality. When we need client-side or distributed ID generation without DB round-trips, I use **UUIDv7** instead of UUIDv4—same 128-bit uniqueness, but the 48-bit timestamp prefix keeps B-Tree inserts monotonic and prevents page-split thrashing, especially in MySQL InnoDB's clustered index."*
