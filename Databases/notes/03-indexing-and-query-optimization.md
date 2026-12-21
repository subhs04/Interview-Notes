# 03 — Indexing & Query Optimization

> **Tracker ID:** `D-03`  
> **Prerequisites:** [`01-relational-db-fundamentals.md`](01-relational-db-fundamentals.md) *(Heap vs Clustered storage, Join algorithms)*, [`02-transactions-isolation-mvcc-and-locking.md`](02-transactions-isolation-mvcc-and-locking.md) *(MVCC tuple visibility)*  
> **Pinned Stack:** PostgreSQL 16 · MySQL 8.4 (InnoDB) · Java 21 · Spring Boot 3.4.x (`JdbcClient`)

---

## 1. Concept / Mental Model

An index is a **sorted redundant data structure** maintained on every write so the database can turn an $O(N)$ full-table scan into an $O(\log N)$ tree traversal (or $O(1)$ bitmap/inverted lookup) on reads.

Every index you add is a **read-vs-write trade-off**:
- **Reads win:** Fewer disk pages touched, fewer buffers evicted from `shared_buffers` / InnoDB Buffer Pool, lower CPU, and predictable tail latency.
- **Writes pay:** Every `INSERT`, `UPDATE` (unless PostgreSQL HOT applies), and `DELETE` must update **every** affected index, generate extra WAL bytes, and risk B-Tree page splits.

```text
                       Query Optimization Pipeline
                                    │
  SQL Predicate ──► Sargable? ──► Planner Stats (MCV / Histograms) ──► Index Choice
                       │                                                    │
         ┌─────────────┴─────────────┐                        ┌─────────────┴─────────────┐
         ▼                           ▼                        ▼                           ▼
   [Non-Sargable]               [Sargable]             [B-Tree / Covering]       [Specialized: GIN/BRIN]
   DATE(created_at) = ...       created_at >= ...      Leftmost prefix +         JSONB containment (@>)
   Forces Seq Scan              Enables Index Scan     INCLUDE -> Index-Only     Append-only time ranges
```

---

## 2. How It Works (Internals)

### 2.1 B-Tree Internals: Page Splits, Fillfactor, and Heap Lookups

A database B-Tree is actually a **B+Tree**: internal nodes store only routing keys + child page pointers; leaf nodes store `(indexed_key, row_pointer)` sorted in key order and linked horizontally (`prev` / `next` pointers) for fast range scans. With a fan-out of ~300–500 keys per 8 KB (PG) or 16 KB (InnoDB) page, a **3–4 level B-Tree indexes hundreds of millions of rows**.

```text
                          [ Root Page: customer_id | ... ]
                           /                            \
         [ Branch: <= 5000 ]                            [ Branch: > 5000 ]
            /           \                                  /           \
   [Leaf: 1..2500] ◄──► [Leaf: 2501..5000] ◄──► [Leaf: 5001..7500] ◄──► [Leaf: 7501..10000]
     │                                             │
     ▼ (PG: CTID = page#, offset#)                 ▼ (InnoDB Secondary Index: stores PK!)
  [Table Heap Page]                             [Clustered PK B-Tree] ──► [Row Data]
```

**Why Random Keys (UUIDv4) Hurt B-Tree Write Throughput:**
- **Sequential keys** (`BIGINT IDENTITY`, **UUIDv7 / TSID**) append to the **rightmost leaf page**. Pages stay ~90–100% full, stay hot in RAM, and split cleanly.
- **Random keys** (**UUIDv4**) insert into random leaf pages across the entire tree:
  1. **Page Splits:** When a full 8 KB/16 KB page receives a key in the middle, the engine allocates a new page and moves half the entries (**50% fill**, doubling index size and fragmenting leaf order).
  2. **Buffer Pool Thrashing:** Random leaf pages are evicted constantly → every insert risks a **random disk read** just to find the leaf page before writing.
  3. **Write Amplification:** Splitting a page writes two full pages + full-page WAL images (`full_page_writes = on` in PG).

**Engine Difference — Secondary Index Lookup Cost:**
- **PostgreSQL 16 (Heap + CTID):** Every index (including PK) points to a physical `(page_no, tuple_offset)` (`ctid`) in the heap. Lookups take **1 B-Tree traversal + 1 heap page fetch** (unless Index-Only Scan). Downside: non-HOT updates change `ctid`, updating *all* indexes on that table.
- **MySQL 8.4 InnoDB (Clustered PK):** The table *is* the PK B-Tree. Secondary indexes store the **Primary Key value**, not a physical pointer. Secondary index lookups require **two B-Tree traversals** (secondary → PK), which makes **wide PKs** (e.g., `CHAR(36)` UUID) bloat *every* secondary index!

**`FILLFACTOR` Tuning (PostgreSQL):**
- Default for B-Tree is `90`, and for tables is `100`.
- On update-heavy tables (`customers.balance_cents`, `product_catalog.stock_qty`), setting `WITH (fillfactor = 80)` on the **table** leaves 20% free space per heap page so PostgreSQL can perform **HOT (Heap-Only Tuple) updates**—avoiding index writes entirely when non-indexed columns change.

### 2.2 Composite Indexes & Leftmost Prefix Rule

A composite index `ON orders (customer_id, status, created_at DESC)` sorts lexicographically by `customer_id`, then `status`, then `created_at DESC`.

```text
Index Entry Order: (customer_id, status, created_at DESC)
  (101, 'PAID',    2026-12-20)
  (101, 'PAID',    2026-12-18)
  (101, 'PENDING', 2026-12-21)   ◄── Equality on customer_id + status jumps straight here
  (102, 'PAID',    2026-12-19)
```

| Query `WHERE` Clause | Uses `(customer_id, status, created_at)`? | Why |
|----------------------|-------------------------------------------|-----|
| `customer_id = 101 AND status = 'PAID'` | **Yes (Full prefix)** | Exact equality on leading 2 columns. |
| `customer_id = 101 AND created_at > '2026-12-01'` | **Partial (`customer_id` only)** | Skips `status`; cannot use `created_at` in B-Tree order across multiple `status` values (PG may do an extra filter on index entries, not a tight range). |
| `status = 'PAID' AND created_at > '2026-12-01'` | **No** *(usually Seq Scan)* | Violates leftmost prefix (`customer_id` is missing). |
| `customer_id > 100 AND status = 'PAID'` | **Partial (`customer_id` range only)** | **Range stops equality**: once a leading column uses a range (`>`, `<`, `BETWEEN`), subsequent columns are no longer contiguous! |

> **Golden Column-Ordering Rule (Equality → Sort → Range):**
> Put **Equality (`=`)** columns first (highest selectivity / most common filters), then **Sort (`ORDER BY`)** or **Range (`>`, `<`, `BETWEEN`)** columns last. Note: `IN (a, b)` behaves like multiple equality probes in modern planners, whereas `>` / `BETWEEN` stops B-Tree narrowing for columns after it.

### 2.3 Covering Indexes (`INCLUDE`) & Index-Only Scans

Even with an index hit, PostgreSQL must visit the **heap page** to:
1. Fetch columns not in the index (e.g., `total_cents`, `currency`).
2. Check **MVCC visibility** (`xmin`/`xmax` live on the heap tuple, *not* in the index!).

A **Covering Index** adds payload columns to the leaf nodes via `INCLUDE` (available in PostgreSQL 11+):
```sql
CREATE INDEX idx_orders_customer_created_cover
ON orders (customer_id, created_at DESC)
INCLUDE (status, total_cents, currency);
```
- **Why `INCLUDE` instead of adding to the key list:** `INCLUDE` columns are stored *only* in leaf pages (not internal branch pages), keeping the B-Tree shallow and supporting non-B-Tree-sortable types if needed.
- **How PostgreSQL avoids the heap (`Index Only Scan`):** PostgreSQL checks the **Visibility Map (VM)**—a compact bitmap tracking whether all tuples on a heap page are visible to *all* active transactions (`all-visible`). If the VM bit is set (`Heap Fetches: 0` in `EXPLAIN ANALYZE`), PostgreSQL skips the heap completely! If `AUTOVACUUM` lags behind heavy writes, VM bits stay unset and `Index Only Scan` silently degrades into random heap fetches.

### 2.4 Specialized PostgreSQL 16 Indexes (Beyond B-Tree)

| Index Type | Best Use Case | Example in Our Domain | Internals & Caveat |
|------------|---------------|-----------------------|--------------------|
| **Partial Index** | Querying a small, hot subset of rows | `CREATE INDEX idx_orders_pending ON orders (created_at) WHERE status = 'PENDING';` | Tiny index (excludes 99% `PAID`/`SHIPPED` rows). Queries **must** include `WHERE status = 'PENDING'` verbatim to match. |
| **Expression Index** | Case-insensitive or computed lookups | `CREATE UNIQUE INDEX idx_customers_email_lower ON customers (LOWER(email));` | Planner uses it only when query writes `WHERE LOWER(email) = ...`. |
| **GIN (Generalized Inverted)** | `JSONB`, arrays (`TEXT[]`), full-text `tsvector` | `CREATE INDEX idx_catalog_attrs_gin ON product_catalog USING GIN (attributes jsonb_path_ops);` | Maps each key/value inside JSONB to a posting list of `ctid`s. Fast `@>` containment reads; **slow writes** (mitigated by `fastupdate` pending list, which can cause sudden latency spikes when flushed!). |
| **BRIN (Block Range Index)** | Huge, physically append-only tables (`ledger_entries`, time-series) | `CREATE INDEX idx_ledger_created_brin ON ledger_entries USING BRIN (created_at) WITH (pages_per_range = 64);` | Stores only `(min, max)` per 64-page block (~1000x smaller than B-Tree!). Useless if rows are randomly updated/reordered or queried by non-correlated columns. |

### 2.5 Reading `EXPLAIN (ANALYZE, BUFFERS)`

Always run **`EXPLAIN (ANALYZE, BUFFERS)`** (never bare `EXPLAIN`, which only shows planner *estimates*, and remember `ANALYZE` actually *executes* the query—wrap mutations in `BEGIN; EXPLAIN ANALYZE ...; ROLLBACK;`).

**Scan Types Chosen by the Planner:**
1. **Index Only Scan:** Reads only index + Visibility Map. Fastest.
2. **Index Scan:** Reads index in order, fetches matching heap pages one by one. Great when selectivity is high (e.g., `< 1–5%` of table).
3. **Bitmap Index Scan → Bitmap Heap Scan:** Scans index to build an in-memory bitmap of matching heap pages, sorts pages by physical disk order, then reads each heap page **at most once** sequentially. Beats `Index Scan` when matching 5–20% of rows or combining multiple indexes (`BitmapAnd` / `BitmapOr`).
4. **Sequential Scan:** Reads the entire table sequentially. Often *faster* than an index when fetching `> 15–25%` of a table or when the table is tiny (a few pages).

**What to Inspect Line by Line:**
```text
Limit  (cost=0.43..14.82 rows=20 width=48) (actual time=0.041..0.095 rows=20 loops=1)
  Buffers: shared hit=24 read=2
  ->  Index Only Scan Backward using idx_orders_customer_created_cover on orders
        (cost=0.43..1420.50 rows=1980 width=48) (actual time=0.039..0.089 rows=20 loops=1)
        Index Cond: ((customer_id = 42) AND (created_at < '2026-12-20 10:00:00+00'))
        Heap Fetches: 0
        Buffers: shared hit=24 read=2
Planning Time: 0.18 ms
Execution Time: 0.13 ms
```
- **`cost=startup..total`:** Arbitrary planner cost units (`seq_page_cost=1.0`, `random_page_cost=4.0`—often tuned to `1.1` on NVMe SSDs!).
- **`rows` (estimated) vs `actual rows`:** A 10x–1000x mismatch means stale stats (`ANALYZE`) or correlated columns → planner picks Nested Loop instead of Hash Join!
- **`loops=N`:** In a Nested Loop inner child, `actual time` and `rows` are **averages per loop**—multiply by `loops` for true total work!
- **`Buffers: shared hit=24 read=2`:** `hit` = served from RAM (`shared_buffers`); `read` = fetched from OS page cache / disk. Also watch for **`temp read/written`** (Hash Join / Sort spilled to disk because `work_mem` was too small).
- **`Heap Fetches: 0`:** Confirms Visibility Map allowed a pure Index-Only Scan.

### 2.6 Planner Statistics & Sargable Predicates

- **How the Planner Estimates Selectivity:** `ANALYZE` samples rows into `pg_statistic` (`pg_stats` view): `null_frac`, `n_distinct`, **MCV (Most Common Values)** for skewed values (`status = 'PAID'` = 95%, `'FAILED'` = 1%), and **equi-depth histograms** for range predicates.
- **Correlated Columns Trap:** If `category = 'ELECTRONICS'` and `attributes->>'warranty' = 'true'` occur together 90% of the time, PostgreSQL assumes independence ($P(A) \times P(B)$) and wildly underestimates rows. Fix: `CREATE STATISTICS st_catalog_cat (dependencies, mcv) ON category, ... FROM product_catalog;` + `ANALYZE`.
- **Sargable (Search ARGument ABLE) Predicates:** An index can only prune a B-Tree if the indexed column sits **unwrapped** on one side of a comparison operator:
  - ❌ `WHERE EXTRACT(YEAR FROM created_at) = 2026` → wraps column → **Seq Scan**.
  - ✅ `WHERE created_at >= '2026-01-01' AND created_at < '2027-01-01'` → range on raw column → **Index Scan**.
  - ❌ `WHERE sku LIKE '%42%'` → leading `%` breaks B-Tree prefix order (needs pg_trgm GIN or OpenSearch).
  - ✅ `WHERE sku LIKE 'ELEC-%'` → trailing `%` is a B-Tree range (`>= 'ELEC-' AND < 'ELEC.'`, provided `C` locale or `varchar_pattern_ops`).

---

## 3. Practical Code / Config Example

### 3.1 Production DDL: Covering, Partial, GIN, and BRIN Indexes (PostgreSQL 16)

```sql
-- 1. Covering index for Customer Order History (Keyset Pagination + Index-Only Scan)
CREATE INDEX CONCURRENTLY idx_orders_cust_keyset_cover
ON orders (customer_id, created_at DESC, order_id DESC)
INCLUDE (status, total_cents, currency);

-- 2. Partial index for background payment-timeout sweeper (ignores 99% completed orders)
CREATE INDEX CONCURRENTLY idx_orders_pending_created
ON orders (created_at)
WHERE status = 'PENDING';

-- 3. Case-insensitive unique email constraint via expression index
CREATE UNIQUE INDEX CONCURRENTLY uq_customers_email_lower
ON customers (LOWER(email));

-- 4. JSONB attribute search (e.g., {"brand": "Sony", "voltage": "220V"})
-- jsonb_path_ops is smaller and faster than default jsonb_ops for @> containment queries
CREATE INDEX CONCURRENTLY idx_product_catalog_attrs_gin
ON product_catalog USING GIN (attributes jsonb_path_ops);

-- 5. Append-only ledger range scans with tiny BRIN footprint
CREATE INDEX CONCURRENTLY idx_ledger_created_brin
ON ledger_entries USING BRIN (created_at)
WITH (pages_per_range = 64);
```

### 3.2 Keyset (Cursor) Pagination in Java 21 + Spring Boot 3.4 `JdbcClient`

Offset pagination (`OFFSET 50000 LIMIT 20`) forces the database to fetch and discard 50,020 rows on every page—and drifts (duplicates/skips rows) when new orders arrive. **Keyset pagination** uses a deterministic composite tie-breaker `(created_at, order_id)` via **tuple comparison** (`row value constructor`):

```java
@Repository
public class OrderQueryRepository {

    private final JdbcClient jdbc;

    public OrderQueryRepository(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    public record OrderSummary(
            UUID orderId,
            String status,
            long totalCents,
            String currency,
            Instant createdAt) {}

    /**
     * Fetches a page of customer orders in O(log N) using keyset pagination.
     * Matches idx_orders_cust_keyset_cover (customer_id, created_at DESC, order_id DESC).
     */
    public List<OrderSummary> findCustomerOrdersPage(
            UUID customerId,
            Instant cursorCreatedAt,
            UUID cursorOrderId,
            int pageSize) {

        int safeLimit = Math.min(Math.max(pageSize, 1), 100);

        if (cursorCreatedAt == null || cursorOrderId == null) {
            return jdbc.sql("""
                    SELECT order_id, status, total_cents, currency, created_at
                    FROM orders
                    WHERE customer_id = :customerId
                    ORDER BY created_at DESC, order_id DESC
                    LIMIT :limit
                    """)
                    .param("customerId", customerId)
                    .param("limit", safeLimit)
                    .query(OrderSummary.class)
                    .list();
        }

        // PostgreSQL & MySQL 8+ support row-value tuple comparison natively and use the B-Tree!
        return jdbc.sql("""
                SELECT order_id, status, total_cents, currency, created_at
                FROM orders
                WHERE customer_id = :customerId
                  AND (created_at, order_id) < (:cursorCreatedAt, :cursorOrderId)
                ORDER BY created_at DESC, order_id DESC
                LIMIT :limit
                """)
                .param("customerId", customerId)
                .param("cursorCreatedAt", Timestamp.from(cursorCreatedAt))
                .param("cursorOrderId", cursorOrderId)
                .param("limit", safeLimit)
                .query(OrderSummary.class)
                .list();
    }
}
```

---

## 4. Trade-Offs & Comparisons

### 4.1 Offset vs. Keyset (Cursor) Pagination

| Dimension | `OFFSET / LIMIT` | Keyset / Cursor `(created_at, order_id) < ...` |
|-----------|------------------|------------------------------------------------|
| **Time Complexity at Page $P$** | $O(P \times \text{size} + \log N)$ — walks & discards all prior rows | $O(\log N)$ — constant time even at page 10,000 |
| **Consistency Under Concurrent Inserts** | **Broken** — new inserts shift rows, causing duplicates across pages | **Stable** — anchored to the last seen `(created_at, order_id)` |
| **Random Page Jump (`Go to Page 47`)** | Supported natively | Not supported (Next / Prev only) |
| **SQL Index Requirement** | Same sort index, but scans far deeper | Composite index matching exact `ORDER BY` direction + unique tie-breaker |

### 4.2 PostgreSQL Index Types Quick Matrix

| Index | Size | Write Overhead | Best Operators |
|-------|------|----------------|----------------|
| **B-Tree** | Medium | Medium | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `IN`, prefix `LIKE 'abc%'`, `IS NULL` |
| **Partial B-Tree** | Very Small | Low *(only matching rows)* | Same as B-Tree when query matches `WHERE` predicate |
| **GIN** | Medium–Large | High *(batched via `fastupdate`)* | `@>`, `?`, `?&` on `JSONB`; `@@` on `tsvector`; `@>` on arrays |
| **BRIN** | Tiny *(KB vs GB)* | Negligible | Range scans on naturally ordered append-only columns |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Implicit Type Conversion Kills Index Usage:**  
> If `product_catalog.sku` is `VARCHAR`, passing a numeric bind parameter (`WHERE sku = 12345`) or an uncast Java `String` against a `UUID`/`BIGINT` column in MySQL/PostgreSQL can force a column-side cast (`CAST(sku AS BIGINT) = 12345`), making the predicate **non-sargable** and triggering a full table scan. Always match parameter types strictly to column types.

> **⚠️ Gotcha 2 — Mixed `ASC` / `DESC` in Tuple Comparison `(a, b) < (:a, :b)`:**  
> Tuple comparison `(created_at, order_id) < (:ts, :id)` requires **both** columns in the index to be ordered in the **same direction** (both `DESC` or both `ASC`). If your index is `(created_at DESC, order_id ASC)` and you write `(created_at, order_id) < ...`, PostgreSQL cannot do a single B-Tree range scan! Use `(created_at < :ts) OR (created_at = :ts AND order_id > :id)` if directions differ, or align both to `DESC`.

> **⚠️ Gotcha 3 — `CREATE INDEX` Without `CONCURRENTLY` Takes a Production Outage Lock:**  
> Standard `CREATE INDEX` in PostgreSQL acquires a `SHARE` lock on the table, **blocking all `INSERT`, `UPDATE`, and `DELETE` statements** for the entire build duration (minutes/hours on large tables). Always use `CREATE INDEX CONCURRENTLY` in production (note: cannot run inside a transaction block—Flyway needs `executeInTransaction=false` or `single-transaction` disabled for that script).

> **⚠️ Gotcha 4 — Unused & Duplicate Indexes Silently Drain Write Capacity:**  
> If you have both `(customer_id)` and `(customer_id, created_at)`, the single-column `(customer_id)` index is **redundant**—the composite index already serves leftmost-prefix `customer_id = ?` queries! Audit `pg_stat_user_indexes` (`idx_scan = 0`) and drop unused indexes before scaling hardware.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — How to Diagnose a Slow Query Live:**  
> *"First I run `EXPLAIN (ANALYZE, BUFFERS)`—not plain `EXPLAIN`—and look for three signals: (1) a huge gap between estimated `rows` and `actual rows`, which points to stale `ANALYZE` stats or correlated columns; (2) high `Buffers: shared read` or `temp written`, indicating missing indexes, cold cache, or `work_mem` spill; and (3) `Heap Fetches` on an Index-Only Scan, meaning `AUTOVACUUM` isn't keeping the Visibility Map up to date."*

> **🎯 Interview Tip 2 — Why Covering Indexes Matter at Scale:**  
> *"A B-Tree index lookup is only half the work—random heap fetches for columns not in the index often dominate I/O. By adding `INCLUDE (status, total_cents)` on `orders(customer_id, created_at DESC)`, we keep internal B-Tree pages narrow while enabling true Index-Only Scans via PostgreSQL's Visibility Map."*

> **🎯 Interview Tip 3 — Explaining Keyset vs. Offset Pagination:**  
> *"Offset pagination doesn't just get slower at $O(\text{offset})$—it corrupts UX under live writes by returning duplicate or skipped orders. Switching to keyset pagination on an indexed unique tie-breaker `(created_at, order_id)` guarantees $O(\log N)$ latency at any depth and stable pages under concurrent inserts."*
