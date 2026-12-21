# 02 — Transactions, Isolation Levels, MVCC & Locking

> **Tracker ID:** `D-02`  
> **Prerequisites:** [`01-relational-db-fundamentals.md`](01-relational-db-fundamentals.md) *(ACID, WAL, Heap vs Clustered storage)*  
> **Pinned Stack:** PostgreSQL 16 · MySQL 8.4 (InnoDB) · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

In a single-user database, ACID is trivial. In production, hundreds of concurrent threads read and mutate overlapping rows (`product_catalog.stock_qty`, `customers.balance_cents`, `orders.status`) simultaneously.

Databases balance **correctness** vs. **throughput** using two complementary mechanisms:
1. **MVCC (Multi-Version Concurrency Control):** *"Readers never block writers, and writers never block readers."* Instead of overwriting rows in place and blocking readers, the database keeps multiple timestamped versions of a row so each transaction reads a **consistent point-in-time snapshot**.
2. **Locking (Pessimistic vs. Optimistic):** MVCC alone cannot prevent **concurrent writers** from stepping on each other (Lost Updates, Write Skew). Databases and applications resolve write-write conflicts either **pessimistically** (acquire row/gap locks up front) or **optimistically** (detect version conflict at commit/update time and retry).

```text
                        Concurrency Control Mechanisms
                                      │
          ┌───────────────────────────┴───────────────────────────┐
          ▼                                                       ▼
  [Reads vs Writes: MVCC]                              [Writes vs Writes: Locking / SSI]
  • Snapshot Isolation via row versions                • Pessimistic: Row/Gap Locks (FOR UPDATE)
  • Readers don't block Writers                        • Optimistic: CAS (@Version / WHERE version = ?)
  • PostgreSQL: xmin/xmax in Heap                      • Serializable: SSI (PG) vs 2PL + Next-Key (InnoDB)
  • MySQL InnoDB: Undo Log chains
```

---

## 2. How It Works (Internals)

### 2.1 Read & Write Anomalies (Why Default Isolation Isn't Enough)

| Anomaly | What Happens Concurrently | Business Bug in Our Domain |
|---------|---------------------------|----------------------------|
| **Dirty Read** | Tx B reads uncommitted row written by Tx A, which later rolls back. | Customer sees `orders.status = 'PAID'` even though payment failed and rolled back. |
| **Non-Repeatable Read** | Tx A reads `stock_qty = 5`. Tx B updates `stock_qty = 3` and commits. Tx A re-reads `stock_qty = 3` in the *same* tx. | Checkout logic reads `price_cents` twice in one tx and computes mismatched order vs. ledger totals. |
| **Phantom Read** | Tx A runs `SELECT COUNT(*) FROM ledger_entries WHERE customer_id = 42` (`2` rows). Tx B inserts a 3rd entry and commits. Tx A re-runs the query and gets `3` rows. | Reconciliation report sees rows appear mid-transaction. |
| **Lost Update** | Tx A & Tx B both read `balance_cents = 1000`. Tx A writes `1000 - 200 = 800`; Tx B writes `1000 - 300 = 700` (overwriting Tx A!). | **\$200 vanishes** from `customers.balance_cents`! *(Common with read-modify-write in app code.)* |
| **Write Skew** *(SSI trap)* | Two concurrent transactions **read an overlapping set**, check an invariant, and **update disjoint rows**. | Customer has `balance_cents = 100` (with overdraft rule across pending orders). Tx A reads `balance >= 100`, inserts `Order #1` (`80`); Tx B reads `balance >= 100`, inserts `Order #2` (`80`). Both commit without touching the same row → **total orders = 160 > 100!** |

### 2.2 Isolation Levels (ANSI SQL vs. Real Engines)

| Isolation Level | Dirty Read | Non-Repeatable Read | Phantom Read | Lost Update | Write Skew | Default In |
|-----------------|------------|---------------------|--------------|-------------|------------|------------|
| **`READ UNCOMMITTED`** | Possible *(InnoDB)* / No *(PG treats as RC)* | Possible | Possible | Possible | Possible | — |
| **`READ COMMITTED`** | Prevented | **Possible** | **Possible** | **Possible** *(app RMW)* | **Possible** | **PostgreSQL 16** |
| **`REPEATABLE READ`** | Prevented | Prevented | **Prevented in PG** *(Snapshot)* / **Prevented in InnoDB** *(Next-Key)* | **Prevented in PG** *(aborts 2nd writer: `40001`)* / **Possible in InnoDB snapshots** | **Possible in PG** *(Snapshot Isolation)* | **MySQL 8.4 (InnoDB)** |
| **`SERIALIZABLE`** | Prevented | Prevented | Prevented | Prevented | **Prevented** | — |

> **Crucial Engine Nuance:**
> - **PostgreSQL `REPEATABLE READ`** actually implements **Snapshot Isolation (SI)**: a single snapshot is taken at the *first query* of the transaction. It prevents Phantom Reads automatically, and if two `REPEATABLE READ` transactions update the **same** row, PostgreSQL aborts the second with `ERROR: could not serialize access due to concurrent update (SQLSTATE 40001)`! However, **Write Skew** (updating *disjoint* rows) is still possible unless you upgrade to `SERIALIZABLE`.
> - **PostgreSQL `SERIALIZABLE`** uses **SSI (Serializable Snapshot Isolation)**: it tracks *SIREAD predicate locks* without blocking readers and aborts one transaction (`40001`) only if a dangerous read-write dependency cycle forms.
> - **MySQL InnoDB `REPEATABLE READ`** uses MVCC snapshots for plain `SELECT`s, but **locking reads** (`SELECT ... FOR UPDATE`, `UPDATE`, `DELETE`) use **Current Read + Gap/Next-Key Locks** to block phantoms.

### 2.3 MVCC Internals: PostgreSQL 16 vs. MySQL 8.4 (InnoDB)

Understanding how the two engines implement MVCC explains **why their operational failure modes are completely different**:

```text
POSTGRESQL 16 (Append-Only Heap + Vacuum)               MYSQL 8.4 INNODB (In-Place Update + Undo Log)
──────────────────────────────────────────               ──────────────────────────────────────────────
Table Heap Page:                                         Clustered Index Leaf Page:
 ┌───────────────────────────────────────┐                ┌──────────────────────────────────────────┐
 │ Tuple v1: xmin=100, xmax=105, qty=10  │ (dead later)   │ PK=1, stock_qty=9, trx_id=105, roll_ptr──┼─┐
 ├───────────────────────────────────────┤                └──────────────────────────────────────────┘ │
 │ Tuple v2: xmin=105, xmax=0,   qty=9   │ (live)                                                      │
 └───────────────────────────────────────┘                Undo Log Segment:                            ▼
   ▲ Indexes point to BOTH v1 and v2 (or HOT chain)         ┌────────────────────────────────────────┐
   │ Background AUTOVACUUM reclaims dead v1 tuples          │ Older version: trx_id=100, stock_qty=10│
                                                            └────────────────────────────────────────┘
```

| Aspect | PostgreSQL 16 MVCC | MySQL 8.4 (InnoDB) MVCC |
|--------|-------------------|-------------------------|
| **Where old versions live** | Directly inside the main **table heap** as new tuple versions (`xmin` = creator txid, `xmax` = deleter/updater txid). | In a separate **Undo Log** (`rollback segment`); the clustered index always holds the **latest** version in place. |
| **Update cost** | Every `UPDATE` writes a **new row version** (plus index entries unless **HOT update** applies when no indexed column changed and page has free space). | Updates the row in place and writes only the delta to the Undo Log. |
| **Cleanup / Garbage Collection** | **`AUTOVACUUM`** marks dead tuples reusable. If a long-running tx holds an old snapshot, dead tuples cannot be vacuumed → **table/index bloat** & **Transaction ID (XID) Wraparound** risk! | **Purge thread** discards old undo log entries once no active snapshot needs them. Long-running tx causes **Undo tablespace bloat** (`history list length` spikes). |
| **Rollback cost** | **Instant ($O(1)$)**: just mark the tx aborted in `pg_xact`; dead tuples stay until VACUUM. | **Expensive ($O(N)$)**: must replay Undo Log backward to restore overwritten data! |

### 2.4 Locking Strategies: Optimistic vs. Pessimistic & InnoDB Gap Locks

#### A. Pessimistic Locking (`SELECT ... FOR UPDATE`)
Acquires an exclusive row lock before reading/modifying. Blocks concurrent writers until `COMMIT` or `ROLLBACK`.
- **`FOR UPDATE`:** Exclusive lock on selected rows (blocks other `FOR UPDATE`, `UPDATE`, `DELETE`; plain `SELECT` still reads MVCC snapshot!).
- **`FOR NO KEY UPDATE` (PostgreSQL):** Weaker exclusive lock that allows concurrent `INSERT`s into child tables referencing this row's PK (used by PostgreSQL for `UPDATE`s that don't modify PK/unique keys).
- **`NOWAIT`:** Fail immediately with lock error instead of waiting behind another transaction.
- **`SKIP LOCKED`:** Skip rows currently locked by another worker—the gold standard for **DB-backed work queues / outbox pollers**.

#### B. MySQL InnoDB Gap & Next-Key Locks (Surprise Deadlock Generator)
In `REPEATABLE READ`, InnoDB locking reads (`FOR UPDATE`, `UPDATE`, `DELETE`) don't just lock existing rows—they lock **the gaps between index keys** to prevent phantom inserts:
- **Record Lock:** Locks an existing index record (`order_id = 100`).
- **Gap Lock:** Locks the open interval between keys (`(90, 100)`), preventing `INSERT` of `95`.
- **Next-Key Lock:** Record Lock + Gap Lock before it (`(90, 100]`).
- *Trap:* Two transactions acquire compatible **Gap Locks** on the same empty gap, then both try to `INSERT` into that gap → **instant deadlock** even though the rows don't exist yet!

#### C. Optimistic Locking (Compare-And-Swap / `@Version`)
Zero DB locks held across user think-time or external API calls. Each row has a `version BIGINT` column:
```sql
UPDATE product_catalog
SET stock_qty = stock_qty - :qty,
    version   = version + 1
WHERE product_id = :productId
  AND version    = :expectedVersion
  AND stock_qty >= :qty;
```
If `rowsAffected == 0`, either stock is insufficient or another writer won the race → retry (with backoff) or return `409 Conflict`.

### 2.5 Deadlocks & Prevention
A deadlock occurs when Tx A holds Lock 1 and waits for Lock 2, while Tx B holds Lock 2 and waits for Lock 1.
- **Detection:** Both PostgreSQL (`deadlock_timeout = 1s`) and InnoDB (wait-for graph, instant detection) detect cycles and **kill one victim transaction** (`SQLSTATE 40P01` in PG, `1213` in MySQL).
- **4 Prevention Rules:**
  1. **Canonical Lock Ordering:** Always lock rows in deterministic ascending ID order (e.g., sort `productIds` before `SELECT ... WHERE product_id IN (...) FOR UPDATE`).
  2. **Keep Transactions Short:** Never make HTTP/REST/Kafka calls inside an open DB transaction.
  3. **Bound Lock Waits:** Set `SET LOCAL lock_timeout = '2s'` and `statement_timeout = '5s'` so stuck waiters fail fast instead of exhausting HikariCP.
  4. **Use `SKIP LOCKED` for Workers:** Outbox/job pollers should never contend on the same rows.

---

## 3. Practical SQL & Java Code Example (Shared Domain)

### 3.1 Atomic Checkout: Pessimistic Lock Ordering vs. Optimistic CAS

```sql
-- Pattern A: Pessimistic Lock with Canonical Ordering + Lock Timeout (PostgreSQL 16)
BEGIN;
SET LOCAL lock_timeout = '2s';

-- Sort product IDs deterministically in app before binding to avoid AB-BA deadlocks!
SELECT product_id, stock_qty, price_cents
FROM product_catalog
WHERE product_id = ANY(:sortedProductIds)
ORDER BY product_id
FOR UPDATE;

-- Deduct stock & append order/ledger atomically...
UPDATE product_catalog
SET stock_qty = stock_qty - :qty
WHERE product_id = :productId AND stock_qty >= :qty;

COMMIT;
```

```sql
-- Pattern B: Outbox / Fulfillment Worker Queue using SKIP LOCKED (Zero Worker Contention)
WITH next_orders AS (
    SELECT order_id
    FROM orders
    WHERE status = 'PENDING'
    ORDER BY created_at ASC
    LIMIT 10
    FOR UPDATE SKIP LOCKED
)
UPDATE orders o
SET status = 'PROCESSING'
FROM next_orders n
WHERE o.order_id = n.order_id
RETURNING o.order_id, o.customer_id, o.total_cents;
```

### 3.2 Spring Boot 3.4: Handling `40001` Serialization / Optimistic Retries

```java
@Service
public class BalanceDebitService {

    private final JdbcClient jdbc;

    public BalanceDebitService(JdbcClient jdbc) {
        this.jdbc = jdbc;
    }

    /**
     * Atomic single-statement conditional update avoids Lost Update even under READ COMMITTED,
     * and pairs with append-only ledger insert in the same transaction.
     */
    @Transactional
    public void debitCustomer(long customerId, UUID orderId, long amountCents, long expectedVersion) {
        int updated = jdbc.sql("""
                UPDATE customers
                SET balance_cents = balance_cents - :amount,
                    version       = version + 1
                WHERE customer_id   = :customerId
                  AND version       = :expectedVersion
                  AND balance_cents >= :amount
                """)
                .param("amount", amountCents)
                .param("customerId", customerId)
                .param("expectedVersion", expectedVersion)
                .update();

        if (updated == 0) {
            // Either concurrent modification (retryable) or insufficient balance (business failure)
            throw new OptimisticLockingFailureException("Concurrent customer update or insufficient funds");
        }

        jdbc.sql("""
                INSERT INTO ledger_entries (customer_id, order_id, entry_type, amount_cents)
                VALUES (:customerId, :orderId, 'DEBIT', :amount)
                """)
                .param("customerId", customerId)
                .param("orderId", orderId)
                .param("amount", amountCents)
                .update();
    }
}
```

---

## 4. Trade-Offs & Comparisons

### 4.1 Optimistic vs. Pessimistic Locking vs. Serializable (SSI)

| Dimension | Optimistic (`version` CAS) | Pessimistic (`FOR UPDATE`) | `SERIALIZABLE` (PG SSI) |
|-----------|----------------------------|----------------------------|-------------------------|
| **Contention Profile** | Best for **low-to-medium** contention (e.g., `customers.balance_cents`) | Best for **high contention** on hot rows (e.g., flash-sale `stock_qty`) | Best for complex **multi-row invariants** (preventing Write Skew) |
| **Behavior Under Conflict** | Fails fast at `UPDATE` (`0` rows) → app must retry | Blocks concurrent writers in DB until lock release | Aborts one writer at `COMMIT` (`SQLSTATE 40001`) → app must retry |
| **Hold Time Across User Input / HTTP** | **Safe** (no DB lock held during think time) | **Never** hold across HTTP/think time (exhausts DB pool) | Must still keep DB tx short |
| **Deadlock Risk** | None (single-row CAS) | High if multi-row lock order isn't canonical | No deadlocks (uses predicate tracking & abort instead of blocking) |

### 4.2 `READ COMMITTED` vs. `REPEATABLE READ` (PG vs. MySQL)

| Question | PostgreSQL 16 | MySQL 8.4 (InnoDB) |
|----------|---------------|--------------------|
| **Default isolation level** | `READ COMMITTED` | `REPEATABLE READ` |
| **Read-Modify-Write Lost Update risk** | High at `READ COMMITTED` unless using `FOR UPDATE`, `version` CAS, or atomic `SET x = x - 1` | Plain `SELECT` + `UPDATE` **still loses updates**! (Snapshot read doesn't lock; `UPDATE` reads current row!) |
| **In-flight `UPDATE` target row already modified** | `READ COMMITTED`: re-evaluates `WHERE` on newly committed row (`EvalPlanQual`). `REPEATABLE READ`: **aborts (`40001`)**! | `REPEATABLE READ`: plain `SELECT` sees snapshot, but `UPDATE` operates on **latest committed row** (semi-consistent / current read trap!). |
| **Long transaction impact** | Blocks `AUTOVACUUM` → table bloat & XID wraparound danger | Grows Undo Log (`History List Length`) → slow MVCC reads |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — MySQL `REPEATABLE READ` Does NOT Prevent Lost Updates on Plain `SELECT` + `UPDATE`:**  
> Many engineers assume *"MySQL defaults to `REPEATABLE READ`, so my read-then-write is safe."* Wrong! Plain `SELECT balance_cents` reads an **old MVCC snapshot**, while `UPDATE customers SET balance_cents = ...` reads the **latest committed row** without throwing a serialization error—silently causing a Lost Update. Always use `SELECT ... FOR UPDATE`, atomic `SET balance_cents = balance_cents - :amt WHERE balance_cents >= :amt`, or `version` CAS.

> **⚠️ Gotcha 2 — PostgreSQL `READ COMMITTED` Re-Evaluates `WHERE` After Lock Wait:**  
> If Tx A holds a lock on `orders` (`status = 'PENDING'`) and Tx B runs `UPDATE orders SET status = 'CANCELLED' WHERE status = 'PENDING'`, Tx B waits. When Tx A commits `status = 'PAID'`, PostgreSQL re-checks Tx B's `WHERE status = 'PENDING'` against the new committed row—it no longer matches, so Tx B updates `0` rows. Good for preventing overwrites, surprising if you don't check `rowsAffected`.

> **⚠️ Gotcha 3 — `idle_in_transaction` Connections Silently Kill PostgreSQL Performance:**  
> A Java thread with `@Transactional` that pauses on a slow HTTP call or sleeps while holding an open transaction keeps a snapshot alive (`BackendXmin`). PostgreSQL `AUTOVACUUM` **cannot reclaim dead tuples** created after that snapshot across the *entire database*, causing table bloat and latency spikes. Always configure `idle_in_transaction_session_timeout = '30s'` and keep external calls outside `@Transactional`.

> **⚠️ Gotcha 4 — Retrying Without Idempotency / Fresh Reads:**  
> When catching `40001` (serialization failure) or `OptimisticLockingFailureException`, **never** retry inside the *same* `@Transactional` method—the transaction is already doomed/aborted, and the Persistence Context/snapshot is stale. Retry at the **outer caller** so a brand-new DB transaction and fresh snapshot start.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Write Skew Clearly:**  
> *"Write Skew is the subtle anomaly that breaks Snapshot Isolation (`REPEATABLE READ` in PostgreSQL). Two transactions read the same precondition—say, checking `balance_cents >= 100`—and then insert or update **two different rows**. Because they don't touch the same row, Snapshot Isolation lets both commit, violating the invariant. You fix it either by locking a common parent row (`SELECT ... FROM customers WHERE customer_id = ? FOR UPDATE`) or using `SERIALIZABLE` with `40001` retries."*

> **🎯 Interview Tip 2 — Comparing PG vs. InnoDB MVCC in 30 Seconds:**  
> *"PostgreSQL stores multiple tuple versions directly in the table heap with `xmin`/`xmax` headers, which makes rollbacks instant ($O(1)$) but makes `AUTOVACUUM` critical to prevent table bloat. MySQL InnoDB updates the clustered index in place and pushes old versions into an Undo Log—meaning zero table bloat on updates, at the cost of expensive rollbacks and Undo Log growth during long transactions."*

> **🎯 Interview Tip 3 — High-Contention Inventory / Ledger Design:**  
> *"For low-contention rows like a customer profile, I use optimistic locking (`version` CAS) so we never hold DB locks. For ultra-hot rows like flash-sale inventory or a merchant settlement account, optimistic locking creates a retry storm—so I switch to either a **single atomic conditional `UPDATE`** (`WHERE stock_qty >= qty`), **pessimistic locking** with canonical ID ordering and `lock_timeout`, or **shard the hot counter** across sub-buckets."*
