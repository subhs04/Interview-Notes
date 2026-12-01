# 08 — Locking & Concurrency Control

> **Prerequisites:** [03 — Entity Lifecycle](03-entity-lifecycle-and-persistence-context.md), [07 — Transactions & `@Transactional`](07-transactions-and-spring-transactional.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

When two concurrent requests modify the same `Product.stockQty` or `Order.status`, **Read-Modify-Write** causes **Lost Updates** unless you serialize or detect conflicts:

- **Optimistic Locking (`@Version`):** Assumes conflicts are rare. Holds **no DB locks** during reads; checks a `version` column at `UPDATE` time (`WHERE id = ? AND version = ?`). If `0 rows updated`, throws `ObjectOptimisticLockingFailureException`.
- **Pessimistic Locking (`FOR UPDATE`):** Assumes conflicts are frequent or retries are unacceptable. Acquires an **exclusive DB row lock** at `SELECT` time, blocking other writers until the transaction commits/rolls back.

---

## 2. How It Works (Internals)

### Optimistic Locking (`@Version`)
1. Add `@Version private Long version;` to `Order` and `Product`.
2. Hibernate reads `Product#10 (stockQty=5, version=3)`.
3. Two threads both decrement `stockQty` to `4` and flush:
   ```sql
   -- Thread A (wins):
   UPDATE products SET stock_qty = 4, version = 4 WHERE id = 10 AND version = 3; -- 1 row updated
   -- Thread B (loses):
   UPDATE products SET stock_qty = 4, version = 4 WHERE id = 10 AND version = 3; -- 0 rows updated!
   ```
4. Hibernate sees `0 rows affected` for Thread B and throws `OptimisticLockException` (translated by Spring to `ObjectOptimisticLockingFailureException`).
5. **Important:** Optimistic locking **requires a retry strategy** (e.g., Spring Retry `@Retryable` or Resilience4j) or returning `409 Conflict` to the client.

### Pessimistic Locking (`LockModeType`)

| JPA Lock Mode | PostgreSQL SQL Generated | Behavior |
|---|---|---|
| `PESSIMISTIC_READ` | `SELECT ... FOR SHARE` | Multiple readers allowed; blocks writers |
| `PESSIMISTIC_WRITE` | `SELECT ... FOR UPDATE` | Exclusive row lock; blocks other `FOR UPDATE` / `UPDATE` |
| `PESSIMISTIC_FORCE_INCREMENT` | `SELECT ... FOR UPDATE` + increments `@Version` | Exclusive lock + bumps version |

### `FOR UPDATE SKIP LOCKED` (Job Queues & High-Contention Inventory)
If 10 worker instances poll `orders` for `PENDING` jobs using `FOR UPDATE`, 9 workers block waiting on the same row. With **`SKIP LOCKED`**, PostgreSQL immediately skips locked rows and hands each worker a distinct unlocked row:

```sql
SELECT * FROM orders
WHERE status = 'PENDING'
ORDER BY created_at
LIMIT 10
FOR UPDATE SKIP LOCKED;
```

### Deadlocks & Prevention
A deadlock occurs when Tx-1 locks `Product#1` and waits for `Product#2`, while Tx-2 locks `Product#2` and waits for `Product#1`. PostgreSQL detects the cycle (~1s `deadlock_timeout`) and aborts one transaction (`40P01`).
- **Prevention:** Always acquire locks in a **deterministic canonical order** (e.g., sort `productIds` ascending before locking `SELECT ... WHERE id IN (:sortedIds) ORDER BY id FOR UPDATE`) and set a **lock timeout** (`SET LOCAL lock_timeout = '2s'` or JPA `jakarta.persistence.lock.timeout`).

---

## 3. Practical Code / Config Example

```java
// ProductRepository.java — Pessimistic lock with timeout & SKIP LOCKED
public interface ProductRepository extends JpaRepository<Product, Long> {

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @QueryHints(@QueryHint(name = "jakarta.persistence.lock.timeout", value = "2000")) // 2s timeout
    @Query("SELECT p FROM Product p WHERE p.id IN :ids ORDER BY p.id ASC") // Deterministic order!
    List<Product> findAllByIdForUpdate(@Param("ids") List<Long> ids);

    // Native query for Outbox / Job polling without contention
    @Query(value = """
        SELECT * FROM orders
        WHERE status = 'PENDING'
        ORDER BY created_at ASC
        LIMIT :batchSize
        FOR UPDATE SKIP LOCKED
        """, nativeQuery = true)
    List<Order> claimPendingOrders(@Param("batchSize") int batchSize);
}
```

```java
// InventoryService.java — Atomic conditional UPDATE (often better than either lock!)
@Transactional
public void reserveStock(Long productId, int qty) {
    int updated = productRepository.decrementStockIfAvailable(productId, qty);
    if (updated == 0) {
        throw new InsufficientStockException(productId);
    }
}
// In ProductRepository:
// @Modifying
// @Query("UPDATE Product p SET p.stockQty = p.stockQty - :qty WHERE p.id = :id AND p.stockQty >= :qty")
// int decrementStockIfAvailable(@Param("id") Long id, @Param("qty") int qty);
```

---

## 4. Trade-offs & Comparisons

| Strategy | Contention Tolerance | DB Lock Held? | Throughput | Retry Needed? | Best For |
|---|---|---|---|---|---|
| **Optimistic (`@Version`)** | Low–Medium | No | High (when conflicts are rare) | Yes (`409` or `@Retryable`) | Order edits, user profiles, normal CRUD |
| **Pessimistic (`FOR UPDATE`)** | High (single-row hotspots) | Yes | Lower (serializes access) | Only on timeout/deadlock | Wallet balances, strict sequential state transitions |
| **Atomic Conditional `UPDATE`** | Very High | Brief (statement-level) | Highest | No | Stock/quota decrements (`WHERE stock_qty >= :qty`) |
| **`FOR UPDATE SKIP LOCKED`** | High (multi-worker) | Yes (per claimed row) | High | No | Transactional Outbox pollers, background job queues |

---

## 5. Gotchas

> **⚠️ Gotcha: Retrying `@Retryable` *inside* the same `@Transactional`.**  
> If `@Retryable` and `@Transactional` are on the same method or `@Retryable` is inner, retrying happens inside the **already-aborted/stale** Persistence Context! `@Retryable` **must** wrap the *outside* of `@Transactional` (via `@Order` or separate caller) so each retry gets a fresh transaction and fresh entity state.

> **⚠️ Gotcha: Pessimistic lock timeout varies by DB.**  
> PostgreSQL ignores `jakarta.persistence.lock.timeout` in some Hibernate versions unless you explicitly run `SET LOCAL lock_timeout = '2000ms'` or configure `statement_timeout`. Always verify generated SQL/timeout behavior in Testcontainers.

---

## 6. Interview Tips

> **🎯 Interview Tip:**  
> *"I default to Optimistic Locking (`@Version`) for general entities because it holds zero DB locks. For high-contention counters like `Product.stockQty`, an atomic conditional `UPDATE ... WHERE stock_qty >= :qty` beats both optimistic retries and pessimistic `SELECT FOR UPDATE` because it needs only one round-trip. When pessimistic locking is unavoidable across multiple rows, I sort IDs deterministically to prevent deadlocks and set a `lock_timeout`."*
