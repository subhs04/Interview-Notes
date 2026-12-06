# 11 — Senior Patterns & Interview Q&A

> **Prerequisites:** Notes [01](01-jpa-hibernate-spring-data-architecture.md)–[10](10-testing-jpa-and-migrations.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Architectural Decision: JPA vs `JdbcClient` vs jOOQ

At 14 YoE, interviewers expect you to know **when NOT to use JPA**, and how to mix tools cleanly (e.g., **CQRS-lite** inside one service: JPA for commands, `JdbcClient`/jOOQ/DTO projections for queries):

| Workload | Best Choice | Why |
|---|---|---|
| **OLTP Write Path** (Order creation, state transitions, invariants) | **Spring Data JPA / Hibernate** | Unit-of-work dirty checking, `@Version` optimistic locking, aggregate cascades |
| **Read-Heavy APIs / Dashboards** | **JPA `record` DTO Projections** or **`JdbcClient` / jOOQ** | Zero entity/snapshot overhead, exact column selection, native SQL power |
| **High-Volume Batch / ETL** (100k+ rows) | **`JdbcTemplate.batchUpdate`** / **`StatelessSession`** / **`COPY`** | No 1st-level cache bloat, 10–50x faster than managed JPA entities |
| **Complex Analytics / Reporting** (CTEs, window functions) | **jOOQ** or **Native SQL** | Type-safe SQL without fighting JPQL limitations |

---

## 2. Production Checklist (Spring Boot 3.4 + PostgreSQL 16)

- [ ] `spring.jpa.open-in-view: false`
- [ ] `spring.jpa.hibernate.ddl-auto: validate` + **Flyway** owning all DDL
- [ ] `GenerationType.SEQUENCE` (`allocationSize = 50` matching `INCREMENT BY 50`), never `IDENTITY`
- [ ] `FetchType.LAZY` on **all** `@ManyToOne` and `@OneToOne` (use `@MapsId` for 1:1)
- [ ] Proxy-safe `equals()`/`hashCode()` (no Lombok `@Data` on `@Entity`)
- [ ] `@Transactional(readOnly = true)` on read services; **no** external HTTP calls inside `@Transactional`
- [ ] `reWriteBatchedInserts=true` + `order_inserts`/`order_updates: true` + `batch_size: 50`
- [ ] HikariCP sized to `(cores * 2) + 1` divided by max pod replicas + `connection-timeout: 3000`

---

## 3. Top Senior Interview Q&A (Crisp Verbal Answers)

### Q1: Why did you disable OSIV (`open-in-view: false`), and what broke when you did?
> *"OSIV holds the Hibernate `Session` and HikariCP connection open through JSON serialization, starving the pool under load and hiding N+1 queries in auto-commit mode. Disabling it exposes `LazyInitializationException` wherever controllers or Jackson serializers touched lazy associations—which we fix properly by fetching only what the endpoint needs via `record` DTO projections, `JOIN FETCH`, or `@EntityGraph`."*

### Q2: How do you paginate a `OneToMany` query without `HHH90003004` in-memory pagination?
> *"Combining `JOIN FETCH` on a collection with `Pageable` forces Hibernate to drop `LIMIT/OFFSET` and load the table into JVM memory (`HHH90003004`). I use a two-step query: first fetch the paginated `Page<Long>` of parent IDs (which applies `LIMIT/OFFSET` in PostgreSQL), then fetch the full graph with `JOIN FETCH WHERE o.id IN :ids`—or use `@BatchSize` / a flat DTO projection."*

### Q3: Explain a subtle `@Transactional` production bug you've seen or prevented.
> *"Three classic ones: (1) Self-invocation (`this.method()`) or `private` methods silently bypassing the AOP proxy; (2) Wrapping an external Stripe/HTTP call inside `@Transactional`, which holds a HikariCP connection and row locks for seconds and exhausts the pool during downstream latency spikes; and (3) Using `REQUIRES_NEW` inside an outer transaction with a small HikariCP pool, causing a connection-pool deadlock when concurrent threads each hold 1 connection and wait for a 2nd."*

### Q4: How do you handle high-contention updates like `Product.stockQty`?
> *"For general entities I use `@Version` optimistic locking with an outer `@Retryable`. For hot inventory counters, `@Version` causes high retry churn and `SELECT FOR UPDATE` serializes threads—so I prefer an atomic conditional `UPDATE Product p SET p.stockQty = p.stockQty - :qty WHERE p.id = :id AND p.stockQty >= :qty` and check `rowsUpdated == 1`. For background job/outbox polling, I use `FOR UPDATE SKIP LOCKED`."*

### Q5: Why does `GenerationType.IDENTITY` kill Hibernate insert batching?
> *"Hibernate's Persistence Context needs an entity's primary key at `persist()` time. With `IDENTITY`, PostgreSQL generates the ID only when `INSERT` executes, forcing Hibernate to fire `INSERT` immediately instead of queuing it. Using `SEQUENCE` with `allocationSize = 50` lets Hibernate pre-allocate 50 IDs per `nextval` call and batch all `INSERT`s."*

### Q6: How do you prevent stale 1st-level cache bugs with `@Modifying` bulk queries?
> *"Bulk JPQL `UPDATE`/`DELETE` bypasses the Persistence Context. Always set `@Modifying(clearAutomatically = true, flushAutomatically = true)` so pending changes are flushed before the bulk SQL runs, and stale managed entities are evicted afterward."*

### Q7: How would you model Multi-Tenancy in Hibernate/JPA?
> *"Three standard strategies: (1) **Discriminator column** (`tenant_id` + Hibernate `@TenantId` in Hibernate 6, enforced with PostgreSQL Row-Level Security as defense-in-depth); (2) **Schema-per-tenant** (`MultiTenantConnectionProvider`); (3) **Database-per-tenant** (separate `DataSource`/pool per tenant). Discriminator + PostgreSQL RLS scales best operationally for SaaS with thousands of tenants, while DB-per-tenant fits strict regulatory isolation."*
