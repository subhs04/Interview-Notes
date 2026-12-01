# 10 — Testing JPA & Schema Migrations (Flyway)

> **Prerequisites:** [06 — Spring Data Repositories](06-spring-data-repositories-and-querying.md), [07 — Transactions](07-transactions-and-spring-transactional.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Testcontainers · Flyway · PostgreSQL 16

---

## 1. Concept / Mental Model

Testing JPA with an in-memory **H2** database gives **false confidence**: H2 does not support PostgreSQL's `FOR UPDATE SKIP LOCKED`, JSONB operators, partial indexes, CTEs, or exact sequence/locking semantics. Modern Spring Boot 3.4 makes **Testcontainers + PostgreSQL** fast and idiomatic via `@ServiceConnection`.

Meanwhile, **Flyway** owns all DDL changes in versioned SQL scripts, and Hibernate runs with `ddl-auto: validate` to verify at startup that entities match the migrated schema.

---

## 2. How It Works (Internals)

### `@DataJpaTest` Slice
- Loads **only** JPA repositories, `EntityManager`, `DataSource`, and Flyway/Liquibase—skipping controllers, security, and services for fast startup.
- **Crucial Behavior:** Every `@DataJpaTest` method is `@Transactional` and **rolls back at the end of the test**!
  - **Trap:** Because the test rolls back without committing, Hibernate may **never flush** pending `INSERT`/`UPDATE`s! Bugs like `NOT NULL` violations, `UNIQUE` constraints, or `LazyInitializationException` can be hidden unless you explicitly call `entityManager.flush(); entityManager.clear();` in your test.

### `@ServiceConnection` (Spring Boot 3.1+ / 3.4)
Eliminates `@DynamicPropertySource` boilerplate—Spring Boot automatically wires `spring.datasource.url/username/password` from the `PostgreSQLContainer`:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(TestcontainersConfig.class)
class OrderRepositoryTest { ... }
```

### Flyway + `ddl-auto: validate`
```text
App Startup:
  1. Flyway runs pending V1__init.sql, V2__add_orders_idx.sql (acquires schema_history lock)
  2. Hibernate boots with ddl-auto: validate -> compares @Entity metadata against live PG tables
  3. Mismatch? App fails fast on startup before serving traffic!
```

### Zero-Downtime Migration Rules (Expand & Contract)
Never run breaking DDL in one release when old and new pods run side-by-side (blue-green / rolling deploy):
1. **Expand:** Add new nullable column (`ADD COLUMN full_name VARCHAR(200)`), deploy code that writes both old & new.
2. **Backfill:** Migrate historical rows in small batches.
3. **Contract:** Switch reads to new column, then drop old column in a *later* release.
- **PostgreSQL Index Lock Trap:** `CREATE INDEX idx_name ON orders(status);` **locks writes** on `orders`! Always use **`CREATE INDEX CONCURRENTLY`** (note: requires `-- flyway:executeInTransaction=false` in Flyway because `CONCURRENTLY` cannot run inside a transaction).

---

## 3. Practical Code / Config Example

```java
// TestcontainersConfig.java — Shared singleton container across test suite
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfig {

    @Bean
    @ServiceConnection // Auto-wires DataSource URL, user, password in Spring Boot 3.4
    PostgreSQLContainer<?> postgresContainer() {
        return new PostgreSQLContainer<>("postgres:16-alpine");
    }
}
```

```java
// OrderRepositoryTest.java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE)
@Import(TestcontainersConfig.class)
class OrderRepositoryTest {

    @Autowired OrderRepository orderRepository;
    @Autowired TestEntityManager em;

    @Test
    void shouldPersistAndFetchOrderWithoutLazyTrap() {
        Customer customer = em.persistAndFlush(new Customer("alice@example.com", "Alice"));
        Order order = new Order("ORD-1001", customer, new BigDecimal("99.50"));
        order.addItem(new OrderItem(/*...*/));

        orderRepository.save(order);
        em.flush(); // Force SQL INSERTs now
        em.clear(); // Evict 1st-level cache so findByOrderNumber actually hits PostgreSQL!

        Order loaded = orderRepository.findByOrderNumber("ORD-1001").orElseThrow();
        assertThat(loaded.getOrderNumber()).isEqualTo("ORD-1001");
    }
}
```

```sql
-- src/main/resources/db/migration/V1__init_orders.sql
CREATE SEQUENCE orders_seq START WITH 1 INCREMENT BY 50;

CREATE TABLE orders (
    id           BIGINT PRIMARY KEY DEFAULT nextval('orders_seq'),
    order_number VARCHAR(36) NOT NULL UNIQUE,
    customer_id  BIGINT NOT NULL REFERENCES customers(id),
    status       VARCHAR(20) NOT NULL,
    total_amount NUMERIC(12, 2) NOT NULL,
    version      BIGINT NOT NULL DEFAULT 0,
    created_at   TIMESTAMPTZ NOT NULL
);
```

---

## 4. Gotchas

> **⚠️ Gotcha: Testing without `em.flush()` + `em.clear()`.**  
> If you `save(order)` and immediately `findById(order.getId())` in `@DataJpaTest` without `em.flush(); em.clear();`, `findById` returns the **in-memory object from the 1st-level cache**—your `SELECT` query, `JOIN FETCH`, and column mappings are never actually tested!

> **⚠️ Gotcha: Testing `@Transactional(propagation = REQUIRES_NEW)` or Optimistic Locking inside `@DataJpaTest`.**  
> Because `@DataJpaTest` wraps the test method in a transaction that never commits, testing concurrency (`ExecutorService` + `CountDownLatch`) or `REQUIRES_NEW` inside `@DataJpaTest` fails or deadlocks on uncommitted test rows. Use `@SpringBootTest` + `TransactionTemplate` (with cleanup) for concurrency/locking tests.

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"I avoid H2 for JPA tests and run real PostgreSQL via Testcontainers with Spring Boot's `@ServiceConnection`. Inside `@DataJpaTest`, I always call `em.flush()` and `em.clear()` before asserting queries so I'm testing actual SQL rather than the 1st-level cache, and I pair Flyway migrations with `ddl-auto: validate` plus `CREATE INDEX CONCURRENTLY` for zero-downtime schema changes."*
