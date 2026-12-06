# 03 — Entity Lifecycle & Persistence Context

> **Prerequisites:** [01 — JPA Architecture](01-jpa-hibernate-spring-data-architecture.md), [02 — Entity Mapping & Identifiers](02-entity-mapping-and-identifiers.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

The **Persistence Context** (Hibernate `Session` / JPA `EntityManager`) is a **first-level (1st-level) in-memory cache and unit-of-work** scoped to a single transaction (unless OSIV is enabled). Every managed entity instance inside it has:

1. **Identity Guarantee:** Within the same Persistence Context, loading `Order#42` twice returns the **exact same Java object reference** (`o1 == o2`).
2. **Automatic Dirty Checking:** Hibernate snapshots the entity's initial state on load and automatically generates `UPDATE` SQL for any mutated fields at **flush** time—no explicit `save()` required.
3. **Write-Behind Action Queue:** SQL statements (`INSERT`, `UPDATE`, `DELETE`) are buffered in memory and flushed in an optimal order, not immediately when Java methods are called.

### Entity State Machine

```text
                    new Order()
                        │
                        ▼
                 ┌─────────────┐
                 │  Transient  │ (No DB row, not in Persistence Context)
                 └──────┬──────┘
                        │ persist() / save(new)
                        ▼
                 ┌─────────────┐  clear() / detach() / tx ends
   find() /      │   Managed   │ ──────────────────────────────► ┌──────────┐
   JPQL query ──►│ (Persistent)│                                 │ Detached │
                 │             │ ◄────────────────────────────── └──────────┘
                 └──────┬──────┘  merge() (returns NEW managed copy!)
                        │ remove() / delete()
                        ▼
                 ┌─────────────┐
                 │   Removed   │ (Scheduled for DELETE on flush)
                 └─────────────┘
```

---

## 2. How It Works (Internals)

### 1st-Level Cache & Dirty Checking

When `orderRepository.findById(42L)` runs inside `@Transactional`:
1. Hibernate checks the **1st-level cache** (`PersistenceContext` map keyed by `(EntityPersister, id)`).
2. On cache miss, it queries PostgreSQL, constructs the `Order` object, stores it in the 1st-level cache, and stores a **loaded-state snapshot** (`Object[]`) in `EntityEntry`.
3. Before transaction commit (or before a JPQL query that touches `orders`), Hibernate **flushes**: it compares current field values against the `EntityEntry` snapshot. Only if fields differ does it queue an `UPDATE`.

> **Memory & CPU Note:** If you load 50,000 `Order` entities in one transaction for a batch job, Hibernate holds **both** 50,000 entities **and** 50,000 `Object[]` snapshots in heap memory, and dirty-checking scans all 50,000 on flush. Fix: process in chunks, call `entityManager.flush(); entityManager.clear();`, use `@Transactional(readOnly = true)` (skips snapshots), or use `StatelessSession` / `JdbcClient`.

### `Flush` vs `Commit`

- **Flush** synchronizes the Persistence Context's buffered SQL (`INSERT`/`UPDATE`/`DELETE`) to the database **inside the active DB transaction**. Changes are *not* yet visible to other transactions (unless `READ UNCOMMITTED`), and can still be rolled back.
- **Commit** ends the database transaction and makes flushed changes durable and visible.
- **Default `FlushModeType.AUTO`:** Hibernate flushes:
  1. Before transaction commit.
  2. Before executing a **JPQL/Criteria** query if pending changes in memory could affect the query's table (e.g., you modified an `Order` and then query `Order`s). *Note: Native SQL queries may NOT trigger auto-flush unless configured.*
  3. On explicit `entityManager.flush()`.

### `persist()` vs `merge()`

| Method | Input Entity | Return Value | SQL Executed | When to Use |
|---|---|---|---|---|
| `entityManager.persist(order)` | Must be **Transient** (throws `EntityExistsException` / `PersistentObjectException` if detached with ID) | `void` (makes the passed-in `order` **Managed**) | Queues `INSERT` | Creating new entities |
| `entityManager.merge(detachedOrder)` | **Detached** (or Transient) | Returns a **new Managed copy**; the passed-in `detachedOrder` remains **Detached**! | `SELECT` (to load current DB state) + `UPDATE` on flush | Re-attaching a detached entity |

### Open Session In View (`OSIV`) — Why It's Dangerous

By default, Spring Boot enables `spring.jpa.open-in-view: true`, registering `OpenEntityManagerInViewInterceptor`:

```text
HTTP Request ──► [Interceptor opens EntityManager] ──► Controller ──► Service (@Transactional) ──► Jackson JSON Serialization ──► [Interceptor closes EM]
                                                                            │                              │
                                                                 DB Tx commits here,              Lazy getters fire EXTRA SQL
                                                                 but DB Connection is             using auto-commit outside Tx!
                                                                 STILL HELD!
```

**Why `open-in-view: false` is mandatory in production:**
1. **Connection Pool Starvation:** The HikariCP connection is held during slow JSON serialization or downstream HTTP calls, exhausting the pool under load.
2. **Hidden N+1 Queries:** Lazy associations accessed during Jackson serialization silently fire `SELECT`s in auto-commit mode outside any transaction.
3. **False Sense of Security:** `LazyInitializationException` is masked in dev/QA and only surfaces in async jobs or message consumers.

---

## 3. Practical Code / Config Example

```java
@Service
public class OrderLifecycleService {

    private final OrderRepository orderRepository;
    private final EntityManager entityManager;

    public OrderLifecycleService(OrderRepository orderRepository, EntityManager entityManager) {
        this.orderRepository = orderRepository;
        this.entityManager = entityManager;
    }

    // 1. Dirty checking: NO save() needed!
    @Transactional
    public void markAsPaid(Long orderId) {
        Order order = orderRepository.findById(orderId)
            .orElseThrow(() -> new EntityNotFoundException("Order not found: " + orderId));

        order.markPaid(); // Mutates status -> Dirty checking generates UPDATE at flush/commit
        // Calling orderRepository.save(order) here is redundant.
    }

    // 2. Bulk processing without OOM: flush + clear per batch
    @Transactional
    public void cancelStaleOrders(List<Long> orderIds) {
        int batchSize = 50;
        for (int i = 0; i < orderIds.size(); i++) {
            Order order = entityManager.getReference(Order.class, orderIds.get(i));
            order.cancel();
            if (i > 0 && i % batchSize == 0) {
                entityManager.flush(); // Push SQL batch to DB
                entityManager.clear(); // Free 1st-level cache & snapshots from heap
            }
        }
    }
}
```

> **`getReference(Order.class, id)` vs `findById(id)`:** `getReference` returns an uninitialized proxy with only the `id` set—**zero `SELECT` query**—useful when setting a foreign key (`order.setCustomer(em.getReference(Customer.class, customerId))`).

---

## 4. Gotchas

> **⚠️ Gotcha: Mutating the passed-in object after `merge()`.**  
> `Order managed = entityManager.merge(detachedOrder);` — `detachedOrder` is **still detached**. Any changes made to `detachedOrder` *after* `merge()` are silently lost; only changes on `managed` are tracked.

> **⚠️ Gotcha: `save()` on an entity with a manually assigned ID.**  
> If `Order` has a non-null `id` (e.g., a client-assigned UUID) and you call `orderRepository.save(order)`, `SimpleJpaRepository` sees `id != null`, assumes it's detached, and calls `merge()`—causing an unnecessary `SELECT` before `INSERT`. Fix: implement `Persistable<UUID>` on the entity with an `@Transient boolean isNew = true` flag (flipped in `@PostPersist`/`@PostLoad`).

> **⚠️ Gotcha: Catching `DataIntegrityViolationException` inside the same `@Transactional` method.**  
> Because `INSERT`/`UPDATE` executes at **flush/commit**, a `try/catch` around `save()` won't catch constraint violations unless you call `flush()`. Even if you do, the Hibernate `Session` is marked rollback-only—you cannot continue using it to insert a fallback record in the same transaction.

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"The Persistence Context is both a 1st-level cache (guaranteeing object identity `a == b` within a transaction) and a dirty-checking unit-of-work. Because it holds snapshots of every loaded entity, I disable OSIV (`open-in-view: false`) so connections aren't held during serialization, use `@Transactional(readOnly = true)` on read paths to skip snapshot overhead, and `flush()`/`clear()` in batches during bulk jobs."*
