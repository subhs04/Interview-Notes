# 01 — JPA, Hibernate & Spring Data Architecture

> **Prerequisites:** None  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16 · HikariCP

---

## 1. Concept / Mental Model

In a Spring Boot application, you rarely interact with a single persistence technology—you interact with a **4-layer stack** where each layer solves a distinct problem:

1. **JDBC (Java Database Connectivity):** Low-level driver API (`Connection`, `PreparedStatement`, `ResultSet`). Speaks the database's wire protocol. Zero object mapping.
2. **JPA (Jakarta Persistence API):** A **specification** (interfaces and annotations in `jakarta.persistence.*`), not an implementation. Defines *what* an `@Entity`, `EntityManager`, and JPQL look like.
3. **Hibernate ORM:** The **JPA provider** (implementation). Implements `EntityManager` (`SessionImpl`), manages the Persistence Context, generates SQL, tracks dirty state, and handles caching/proxies.
4. **Spring Data JPA:** An **abstraction over JPA** (`JpaRepository`, `SimpleJpaRepository`). Eliminates boilerplate DAO code via dynamic proxies, provides derived query methods, pagination, and integrates with Spring's `@Transactional` infrastructure.

```text
┌──────────────────────────────────────────────────────────────────────┐
│                         Your Service Layer                           │
│                  (OrderService, @Transactional)                      │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ calls OrderRepository.findById(1L)
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                      Spring Data JPA (Proxy)                         │
│  JdkDynamicAopProxy ─► SimpleJpaRepository ─► SharedEntityManager    │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ delegates to EntityManager
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                  JPA Specification (jakarta.persistence)             │
│           EntityManager, EntityTransaction, TypedQuery, @Entity      │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ implemented by
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    Hibernate ORM 6.6 (Provider)                      │
│   SessionImpl, PersistenceContext, Dirty Checking, SQM, Dialect      │
└──────────────────────────────────┬───────────────────────────────────┘
                                   │ borrows connection & executes SQL
                                   ▼
┌──────────────────────────────────────────────────────────────────────┐
│                HikariCP Connection Pool  ──►  JDBC Driver            │
│                 (PostgreSQL JDBC Driver ─► PostgreSQL 16)            │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 2. How It Works (Internals)

### What Happens When You Inject `OrderRepository`?

`OrderRepository` is just an interface extending `JpaRepository<Order, Long>`. There is no class you wrote that implements it. At startup:

1. **`@EnableJpaRepositories`** (auto-configured by `JpaRepositoriesAutoConfiguration` in Spring Boot) scans for interfaces extending `Repository`.
2. **`JpaRepositoryFactoryBean`** creates a **JDK Dynamic Proxy** (`JdkDynamicAopProxy`) backed by **`SimpleJpaRepository`**.
3. **Method Dispatch:**
   - Standard methods (`save`, `findById`, `deleteById`) route directly to `SimpleJpaRepository`, which calls `EntityManager`.
   - Derived query methods (`findByOrderNumber`) are parsed at **startup** into an AST (`PartTree`), validated against entity metadata, and bound to a `JpaQuery` (`PartTreeJpaQuery`). *Invalid property names fail fast at boot time, not at runtime.*
   - `@Query` methods are parsed and validated by Hibernate's **SQM (Semantic Query Model)** at startup (for JPQL) or passed through (for native SQL).

### How `EntityManager` Is Thread-Safe in a Singleton Repository

`SimpleJpaRepository` is a **singleton** bean, yet `EntityManager` (Hibernate `Session`) is **not thread-safe** and is bound to a single transaction/unit-of-work.

How does a singleton safely hold a non-thread-safe `EntityManager`?
- Spring injects a **`SharedEntityManagerCreator` proxy** (not a real `EntityManager`).
- On every method call, the proxy checks **`TransactionSynchronizationManager`** (`ThreadLocal`) for an `EntityManager` bound to the current transaction.
- If a transaction is active, it reuses the thread-bound `EntityManager`. If not, it creates a temporary one for that single call and closes it immediately.

```text
Thread A (Tx-1) ──┐                                  ┌──► EntityManager #1 (ThreadLocal)
                  ├──► OrderRepository (Singleton) ──┤
Thread B (Tx-2) ──┘    (SharedEntityManager Proxy)   └──► EntityManager #2 (ThreadLocal)
```

### Jakarta EE Namespace (`jakarta.*` vs `javax.*`)

Spring Boot 3.x / Hibernate 6.x moved from Java EE (`javax.persistence.*`) to Jakarta EE 10 (`jakarta.persistence.*`).
- Any legacy library importing `javax.persistence.Entity` will silently fail to be recognized as a JPA entity in Spring Boot 3.x unless upgraded.

### Hibernate 6.6 Key Architectural Shifts (vs Hibernate 5)

If you haven't touched Hibernate since 5.x:
- **SQM (Semantic Query Model):** Unified AST for both JPQL/HQL and Criteria API. Stricter type checking and cleaner SQL generation.
- **Type System (`@JdbcTypeCode`):** Replaces legacy `@Type(type = "...")` (and Vlad Mihalcea's `hibernate-types` for JSONB/arrays). Native support via `@JdbcTypeCode(SqlTypes.JSON)`.
- **Implicit `SELECT` in JPQL:** `FROM Order o` is valid without `SELECT o`.
- **Sequence increment default:** Hibernate 6 defaults `@SequenceGenerator(allocationSize = 50)` and expects the DB sequence `INCREMENT BY 50` (pooled optimizer).

---

## 3. Practical Code / Config Example

Minimal Spring Boot 3.4 configuration and repository setup using our **Order Management** domain:

```yaml
# application.yml — Production-safe baseline for Spring Boot 3.4 + PostgreSQL 16
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/orders_db
    username: ${DB_USER}
    password: ${DB_PASS}
    hikari:
      maximum-pool-size: 20
      connection-timeout: 3000
  jpa:
    open-in-view: false          # CRITICAL: Never hold DB connections during HTTP rendering
    hibernate:
      ddl-auto: validate         # Flyway/Liquibase owns schema; Hibernate only validates
    properties:
      hibernate:
        jdbc:
          time_zone: UTC         # Always store/read timestamps in UTC
        format_sql: false        # Keep logs single-line in prod; enable only locally
```

```java
// OrderRepository.java
package com.example.orders.repository;

import com.example.orders.domain.Order;
import org.springframework.data.jpa.repository.JpaRepository;
import java.util.Optional;

// No @Repository needed — SimpleJpaRepository already carries @Repository
// (which enables Spring's PersistenceExceptionTranslationPostProcessor)
public interface OrderRepository extends JpaRepository<Order, Long> {

    // Parsed & validated at startup via PartTree; fails fast if 'orderNumber' doesn't exist
    Optional<Order> findByOrderNumber(String orderNumber);
}
```

> **Note on `PersistenceExceptionTranslationPostProcessor`:** `SimpleJpaRepository` is annotated with `@Repository`, so Spring automatically translates vendor-specific `PersistenceException` / `HibernateException` into Spring's unified `DataAccessException` hierarchy (e.g., `DataIntegrityViolationException`, `OptimisticLockingFailureException`).

---

## 4. Trade-offs & Comparisons

| Layer / Tool | Abstraction Level | Strengths | Weaknesses | Best Used For |
|---|---|---|---|---|
| **Raw JDBC / `JdbcClient`** | Lowest (SQL + `ResultSet`) | Zero magic, full SQL control, lowest memory/CPU overhead | Verbose mapping, manual batching/dirty tracking | High-throughput ETL, simple microservices, complex reporting |
| **jOOQ** | Type-safe SQL DSL | Compile-time SQL checking, full PostgreSQL feature support | Code-gen build step, commercial license for some DBs | Read-heavy analytics, complex joins, SQL-first teams |
| **JPA / Hibernate** | Full ORM | Dirty checking, unit-of-work, caching, portable CRUD | Steep internals curve, N+1 traps, memory overhead on bulk ops | Domain-rich OLTP services (e.g., Order Management) |
| **Spring Data JPA** | Repository over JPA | Eliminates DAO boilerplate, derived queries, `Pageable`, `@EntityGraph` | Hides `EntityManager` lifecycle; easy to misuse `save()` or pagination | Standard Spring Boot enterprise services |

---

## 5. Gotchas

> **⚠️ Gotcha: Calling `save()` on an already-managed entity.**  
> `SimpleJpaRepository.save()` checks `entityInformation.isNew(entity)`. If it's not new, it calls `entityManager.merge()`. For an entity already loaded in the current `@Transactional` Persistence Context, `save()` is redundant noise—Hibernate's **dirty checking** already persists changes on flush/commit. Worse, developers assume `save()` immediately runs an `INSERT`/`UPDATE` and catch exceptions around `save()`, when the SQL actually executes later at **flush/commit** time.

> **⚠️ Gotcha: `spring.jpa.open-in-view` defaults to `true`!**  
> Spring Boot still defaults `open-in-view: true` (logging a `WARN` on startup). It keeps the Hibernate `Session` and **database connection** open through the entire HTTP request (including view/JSON serialization), exhausting HikariCP under load and masking `LazyInitializationException` bugs in dev. Always set `open-in-view: false`.

> **⚠️ Gotcha: `ddl-auto: update` in production.**  
> Hibernate's schema generator is not a migration tool—it cannot safely rename columns, backfill data, or drop constraints without data loss. Always use `ddl-auto: validate` with **Flyway** or **Liquibase**.

---

## 6. Interview Tips

> **🎯 Interview Tip (How to frame the architecture cleanly):**  
> *"JPA is just the `jakarta.persistence` specification; Hibernate is the ORM engine implementing it via `Session` and the Persistence Context; and Spring Data JPA sits on top as a dynamic proxy backed by `SimpleJpaRepository`. A key detail is that `SimpleJpaRepository` is a singleton, but Spring injects a `SharedEntityManager` proxy that looks up the thread-bound `EntityManager` from `TransactionSynchronizationManager` so concurrent requests stay isolated."*

> **🎯 Interview Tip (When asked "Why not just use JDBC or jOOQ?"):**  
> *"JPA shines in OLTP write paths with rich domain state where unit-of-work dirty checking, optimistic locking (`@Version`), and cascading aggregates eliminate boilerplate. Where JPA hurts is bulk writes, complex reporting aggregations, and high-fanout read queries—for those, I bypass entities with DTO/record projections, native SQL, or `JdbcClient`/jOOQ."*
