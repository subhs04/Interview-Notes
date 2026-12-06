# 06 — Spring Data Repositories & Querying

> **Prerequisites:** [01 — JPA Architecture](01-jpa-hibernate-spring-data-architecture.md), [05 — N+1 & Query Optimization](05-n-plus-one-and-query-optimization.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

Spring Data JPA's repository hierarchy gives you four ways to query data—ranging from zero-boilerplate derived methods to full native SQL and dynamic `Specification`s. Knowing **which tool fits which query complexity** keeps repositories readable and prevents subtle bugs like stale 1st-level caches on `@Modifying` updates.

### Repository Hierarchy (Spring Data 3.x)

```text
Repository<T, ID>                     (Marker interface — expose ONLY specific methods!)
  └── CrudRepository<T, ID>           (Iterable<T> findAll, save, delete)
        └── ListCrudRepository<T, ID> (Spring Data 3.x: returns List<T> instead of Iterable<T>)
              └── JpaRepository<T, ID> (+ PagingAndSorting, flush, saveAllAndFlush, getReferenceById)
```

> **Senior Design Tip:** For domain-driven repositories where you want to restrict callers (e.g., an `OrderAuditLog` that should never be deleted), extend `Repository<OrderAuditLog, Long>` directly and declare only `save()` and `findByOrderId()`.

---

## 2. How It Works (Internals) & Query Mechanisms

### 1. Derived Query Methods (`PartTree`)
Good for simple 1–2 predicate lookups (`findByOrderNumber`, `existsByCustomerIdAndStatus`).
- **Rule of thumb:** If the method name exceeds ~2 conditions (`findByCustomerTierAndStatusAndCreatedAtBetweenOrderByTotalAmountDesc`), **stop** and use `@Query`—derived names become unreadable and brittle on refactoring.

### 2. `@Query` — JPQL vs Native SQL
- **JPQL (Default):** Queries **Entity & field names** (`FROM Order o WHERE o.customer.id = :customerId`). Validated by Hibernate's SQM parser at startup. Portable across dialects.
- **Native SQL (`nativeQuery = true`):** Queries **DB tables & columns**. Required for PostgreSQL-specific features: CTEs (`WITH ...`), window functions (`ROW_NUMBER()`), JSONB operators (`->>`), or `FOR UPDATE SKIP LOCKED`.
  - **Pagination Trap with Native Queries:** When returning `Page<T>` from a `nativeQuery = true`, you **must** supply a `countQuery` (otherwise Spring Data's regex count-query derivation can break on CTEs or complex `GROUP BY`s).

### 3. `@Modifying` Bulk `UPDATE` / `DELETE`
By default, loading 10,000 `Order`s to mark them `EXPIRED` via dirty checking issues 10,000 `UPDATE`s. `@Modifying` runs a single SQL `UPDATE` directly in PostgreSQL:

```java
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("UPDATE Order o SET o.status = :newStatus WHERE o.status = :oldStatus AND o.createdAt < :cutoff")
int bulkExpireOrders(@Param("oldStatus") OrderStatus oldStatus,
                     @Param("newStatus") OrderStatus newStatus,
                     @Param("cutoff") Instant cutoff);
```

**Why `clearAutomatically = true, flushAutomatically = true` are critical:**
- Bulk JPQL `UPDATE`/`DELETE` **bypasses the Persistence Context** and executes directly against the DB.
- Without `flushAutomatically = true`, pending in-memory changes on managed entities aren't flushed before the bulk SQL runs.
- Without `clearAutomatically = true`, any `Order` already loaded in the 1st-level cache retains its **stale** `status` in memory! Setting `clearAutomatically = true` clears the 1st-level cache immediately after the bulk query (be aware: previously loaded entities become **detached**).

### 4. Dynamic Queries: `JpaSpecificationExecutor` vs Querydsl
- **`Specification<T>` (JPA Criteria API):** Built into Spring Data JPA—zero extra build plugins. Great for dynamic REST search filters (e.g., optional `status`, `minAmount`, `dateFrom`).
- **Querydsl:** Type-safe fluent DSL (`QOrder.order.status.eq(...)`), nicer syntax than Criteria API, **but** requires annotation-processing codegen (`apt`) and has slower Jakarta/Hibernate 6 maintenance cadence. For most Spring Boot 3.4 apps, `Specification` (or jOOQ for complex search) is preferred.

---

## 3. Practical Code / Config Example

```java
// OrderRepository.java
public interface OrderRepository extends JpaRepository<Order, Long>, JpaSpecificationExecutor<Order> {

    Optional<Order> findByOrderNumber(String orderNumber);

    // JPQL + Record projection + Pageable
    @Query("""
        SELECT new com.example.orders.dto.OrderSummaryDto(
            o.id, o.orderNumber, c.email, o.totalAmount
        )
        FROM Order o JOIN o.customer c
        WHERE o.status = :status
        """)
    Page<OrderSummaryDto> findSummaries(@Param("status") OrderStatus status, Pageable pageable);

    // Native SQL with explicit countQuery (PostgreSQL window function / JSONB / CTE safe)
    @Query(
        value = "SELECT * FROM orders WHERE status = :status ORDER BY created_at DESC",
        countQuery = "SELECT count(*) FROM orders WHERE status = :status",
        nativeQuery = true
    )
    Page<Order> findRecentNative(@Param("status") String status, Pageable pageable);

    // Bulk update with safe cache & flush flags
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("UPDATE Order o SET o.status = 'CANCELLED' WHERE o.status = 'PENDING' AND o.createdAt < :cutoff")
    int cancelExpiredPendingOrders(@Param("cutoff") Instant cutoff);
}
```

```java
// OrderSpecifications.java — Clean, composable dynamic filters
public final class OrderSpecifications {
    private OrderSpecifications() {}

    public static Specification<Order> hasStatus(OrderStatus status) {
        return (root, query, cb) -> status == null ? null : cb.equal(root.get("status"), status);
    }

    public static Specification<Order> minAmount(BigDecimal min) {
        return (root, query, cb) -> min == null ? null : cb.greaterThanOrEqualTo(root.get("totalAmount"), min);
    }
}

// Usage in service: null predicates are safely ignored by Specification.where(...)
Page<Order> results = orderRepository.findAll(
    Specification.where(OrderSpecifications.hasStatus(filter.status()))
                 .and(OrderSpecifications.minAmount(filter.minAmount())),
    pageable
);
```

---

## 4. Gotchas

> **⚠️ Gotcha: `@Modifying` without `clearAutomatically = true`.**  
> If a service loads `Order#42` (`PENDING`), runs `@Modifying` bulk update to `CANCELLED`, and then reads `order.getStatus()`, it still sees `PENDING` from the 1st-level cache—and worse, on commit, dirty checking may overwrite the bulk update back to `PENDING`!

> **⚠️ Gotcha: `Specification` + `fetch()` (JOIN FETCH) + `Pageable`.**  
> If you call `root.fetch("items", JoinType.LEFT)` inside a `Specification` passed to `findAll(spec, pageable)`:
> 1. Hibernate falls back to in-memory pagination (`HHH90003004`).
> 2. Spring Data's automatic `COUNT(*)` query fails with `QueryException: query specified join fetching, but the owner of the fetched association was not present in the select list` unless you guard with `if (Long.class != query.getResultType()) { root.fetch(...); }`.

> **⚠️ Gotcha: `deleteAll()` vs `deleteAllInBatch()`.**  
> `JpaRepository.deleteAll(entities)` executes $N$ individual `DELETE` statements (and loads entities first to trigger cascades). `deleteAllInBatch()` executes a single `DELETE FROM orders`—much faster, but **bypasses JPA cascades and `@PreRemove` listeners**.

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"I keep derived query methods to 1–2 predicates, use `@Query` with `record` projections for read-heavy views, and reserve native SQL for PostgreSQL-specific features (CTEs, `SKIP LOCKED`, JSONB) with an explicit `countQuery` when paginating. For bulk updates, I always set `@Modifying(clearAutomatically = true, flushAutomatically = true)` so the Persistence Context doesn't serve stale state or overwrite the bulk update."*
