# 05 — N+1 Query Problem & Query Optimization

> **Prerequisites:** [03 — Entity Lifecycle](03-entity-lifecycle-and-persistence-context.md), [04 — Relationships & Fetching](04-relationships-and-fetching-strategies.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

The **N+1 Query Problem** happens when fetching a list of $N$ parent entities triggers **1 query** for the parents, followed by **$N$ additional queries** (one per parent) to load a lazy (or even eager!) association:

```text
1. SELECT * FROM orders WHERE status = 'PAID'            -- 1 query (returns 100 orders)
2. SELECT * FROM order_items WHERE order_id = 1          -- +1
3. SELECT * FROM order_items WHERE order_id = 2          -- +2
...
101. SELECT * FROM order_items WHERE order_id = 100      -- +100  (Total: 101 DB round-trips!)
```

Even with `FetchType.EAGER` on `@ManyToOne`, JPQL queries like `SELECT o FROM Order o` **still cause N+1** because JPQL ignores `EAGER` join hints and loads `Customer` via separate `SELECT`s unless you explicitly `JOIN FETCH`.

---

## 2. How It Works (Internals) & The 4 Fixes

### Fix 1: `JOIN FETCH` (JPQL)
Loads `Order` and `items` in a **single SQL `LEFT JOIN`**.
- Note: In **Hibernate 6**, `SELECT o FROM Order o JOIN FETCH o.items` **automatically deduplicates** parent `Order` references in Java (in Hibernate 5, you had to write `SELECT DISTINCT o`).

### Fix 2: `@EntityGraph` (Spring Data JPA)
Declarative `JOIN FETCH` without writing JPQL:
```java
@EntityGraph(attributePaths = {"customer", "items", "items.product"})
List<Order> findByStatus(OrderStatus status);
```

### Fix 3: `@BatchSize(size = 50)` (or global `hibernate.default_batch_fetch_size: 50`)
Turns **N+1** into **1 + N/50** queries using `WHERE order_id IN (?, ?, ..., ?)`:
```text
1. SELECT * FROM orders WHERE status = 'PAID'                    -- 1 query
2. SELECT * FROM order_items WHERE order_id IN (1, 2, ..., 50)   -- 1 query for 50 orders!
3. SELECT * FROM order_items WHERE order_id IN (51, ..., 100)    -- 1 query for next 50!
```
**Why `@BatchSize` is indispensable:** Unlike `JOIN FETCH`, it works seamlessly with **pagination** and **multiple `@OneToMany` collections** without Cartesian products.

### Fix 4: DTO / Java `record` Projections (Best for Read-Only APIs)
When you only need a summary view, **do not load entities at all**. Bypass the Persistence Context (zero dirty-checking snapshots, zero proxies, only required columns fetched):
```java
public record OrderSummaryDto(Long id, String orderNumber, String customerEmail, BigDecimal totalAmount) {}

@Query("""
    SELECT new com.example.orders.dto.OrderSummaryDto(
        o.id, o.orderNumber, c.email, o.totalAmount
    )
    FROM Order o
    JOIN o.customer c
    WHERE o.status = :status
    """)
Page<OrderSummaryDto> findSummariesByStatus(@Param("status") OrderStatus status, Pageable pageable);
```

---

## 3. The Two Classic Traps: Pagination & Multiple Bags

### Trap A: `JOIN FETCH` + `Pageable` (`HHH90003004`)
If you combine `JOIN FETCH o.items` with `Pageable`:
```text
WARN: HHH90003004: firstResult/maxResults specified with collection fetch; applying in memory!
```
**What happens:** SQL `LIMIT 20` would cut off `OrderItem` rows in the middle of an `Order`. To avoid corrupting the object graph, Hibernate **drops `LIMIT/OFFSET` from the SQL**, loads the **entire table into JVM heap**, and slices 20 items in memory → **OOM risk in production!**

**The Two-Step Pagination Fix:**
1. Query 1: Fetch paginated **IDs** only (`SELECT o.id FROM Order o WHERE o.status = :status` with `Pageable` → SQL `LIMIT/OFFSET` runs in DB).
2. Query 2: Fetch full graph for those IDs (`SELECT o FROM Order o JOIN FETCH o.items WHERE o.id IN :ids`).

### Trap B: `MultipleBagFetchException`
Fetching two `List` (`Bag`) collections in one query (`JOIN FETCH o.items JOIN FETCH o.discounts`) throws `MultipleBagFetchException` because SQL creates a Cartesian product ($N \times M$ rows) and Hibernate cannot disambiguate duplicates in a `List`.
- **Fix:** Fetch one collection via `JOIN FETCH` and the second via `@BatchSize` (or two separate queries in the same `@Transactional`—the 1st-level cache merges them onto the same `Order` instances!).

### `Page<T>` vs `Slice<T>`

| Return Type | Queries Executed | Use Case |
|---|---|---|
| `Page<T>` | **2 queries:** `SELECT ... LIMIT ?` + `SELECT COUNT(*)` | Admin UI needing "Page 3 of 42" |
| `Slice<T>` | **1 query:** `SELECT ... LIMIT (size + 1)` | Infinite scroll / "Load More" / batch jobs (avoids expensive `COUNT(*)`) |

---

## 4. Trade-offs & Comparison Matrix

| Technique | SQL Queries | Pagination Safe? | Multiple Collections? | Memory / Snapshot Overhead | Best For |
|---|---|---|---|---|---|
| **`JOIN FETCH` / `@EntityGraph`** | 1 | **No** (in-memory!) | 1 collection only | High (full entities) | Single-entity or small unpaginated graphs |
| **`@BatchSize(size = 50)`** | $1 + \lceil N/50 \rceil$ | **Yes** | **Yes** | Medium-High | Paginated entity graphs, global safety net |
| **2-Step ID Query + `JOIN FETCH`** | 2 (+ count if `Page`) | **Yes** | 1 per step | Medium | Paginated complex domain aggregates |
| **DTO / `record` Projection** | 1 | **Yes** | N/A (flat/grouped) | **Lowest** (no snapshots) | Read-only REST APIs, dashboards, lists |

---

## 5. Gotchas

> **⚠️ Gotcha: Enabling `hibernate.default_batch_fetch_size: 50` masks N+1 in tests.**  
> Global batch fetching is a great safety net in production, but still aim for explicit `JOIN FETCH` or DTO projections on hot endpoints so you pay 1 round-trip instead of $1 + N/50$.

> **⚠️ Gotcha: Interface-based Spring Data Projections (`Closed` vs `Open`).**  
> A closed interface projection (`String getOrderNumber()`) selects only that column. An **open** projection using `@Value("#{target.customer.email}")` loads the **entire `Order` entity** and triggers lazy loading—silently defeating the optimization. Prefer Java `record` constructor expressions or closed interfaces.

---

## 6. Interview Tips

> **🎯 Interview Tip (How to answer "How do you fix N+1?"):**  
> *"First, I detect N+1 using SQL logging / `datasource-proxy` assertions in tests. For read-only endpoints, I prefer Java `record` DTO projections so we fetch only needed columns with zero Persistence Context overhead. When I need managed entities, I use `JOIN FETCH` or `@EntityGraph` for single/unpaginated graphs. If pagination is involved, `JOIN FETCH` on a collection triggers `HHH90003004` in-memory pagination—so I either use a 2-step ID-fetch-then-`JOIN FETCH` pattern or `@BatchSize`."*
