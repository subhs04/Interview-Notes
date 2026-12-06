# Spring Data JPA & Hibernate — Topic Roadmap

> **Folder:** `Spring/Spring JPA/`  
> **Tracker IDs:** `S-04` (Spring Data JPA & `@Transactional`) + `D-04` (Hibernate / JPA Internals)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — hands-on Spring Boot 3.x refresher + production internals & failure modes.

---

## 1. Pinned Versions

All code examples, annotations, and configuration properties in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Uses `record` for DTO projections, modern syntax |
| **Spring Boot** | 3.4.x | Jakarta EE namespace (`jakarta.persistence.*`, not `javax.*`) |
| **Spring Data JPA** | 3.4.x | `ListCrudRepository`, `JpaRepository`, `@EntityGraph`, `Slice`/`Page` |
| **Hibernate ORM** | 6.6.x | Strict JPQL/HQL semantics, SQM parser, modern `@JdbcTypeCode` |
| **Database** | PostgreSQL 16 | Realistic sequences, `FOR UPDATE SKIP LOCKED`, partial indexes |
| **Connection Pool** | HikariCP 5.x / 6.x | Spring Boot default pool |
| **Migrations** | Flyway | Production schema management (`ddl-auto: validate`) |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- Layered architecture: JDBC → JPA Spec → Hibernate ORM → Spring Data JPA (`SimpleJpaRepository` proxy)
- Entity mapping, ID generation strategies (`IDENTITY` vs `SEQUENCE` vs `UUID`) & `equals`/`hashCode` contract
- Persistence Context (1st-level cache), Entity Lifecycle, Dirty Checking, Flush vs Commit, OSIV (`open-in-view: false`)
- Relationships (`@ManyToOne`, `@OneToMany`, `@OneToOne`, `@ManyToMany`), owning side, cascade, `LAZY` vs `EAGER`, Hibernate proxies
- N+1 query problem & fixes (`JOIN FETCH`, `@EntityGraph`, `@BatchSize`, DTO/Record projections, pagination traps)
- Spring Data repositories, derived queries, `@Query` (JPQL & Native), `@Modifying`, dynamic queries (`Specification`)
- `@Transactional` internals (AOP proxy, self-invocation trap, propagation, isolation, rollback rules, `readOnly = true`)
- Concurrency control: Optimistic (`@Version`) vs Pessimistic locking (`PESSIMISTIC_WRITE`, `SKIP LOCKED`)
- JDBC batching, HikariCP tuning, 2nd-level cache trade-offs
- Production testing (`@DataJpaTest` + Testcontainers) & schema migrations (Flyway)

### 🟡 Good-to-Have (Brief Coverage Only)
- Hibernate Envers (auditing) vs Spring Data Auditing
- Querydsl vs JPA Criteria / `Specification`
- Multi-tenancy strategies in Hibernate (brief mention in Q&A)

### ⛔ Explicitly Out of Scope
- Legacy XML (`persistence.xml`, `hbm.xml`) and Hibernate 5 / `javax.persistence` migration trivia
- Deep SQL query planner internals & B-Tree indexing *(covered in `Databases/` — `D-03`)*
- Reactive persistence (R2DBC) *(covered conceptually in `S-08`)*
- Low-level JDBC driver protocol details

---

## 3. Shared Domain Model

Every code snippet, query, and diagram in `Spring/Spring JPA/notes/` reuses this **Order Management** domain for continuity:

```text
┌──────────────┐       1 : N       ┌──────────────┐       1 : N       ┌──────────────┐
│   Customer   │◄──────────────────│    Order     │◄──────────────────│  OrderItem   │
│──────────────│                   │──────────────│                   │──────────────│
│ id (PK)      │                   │ id (PK)      │                   │ id (PK)      │
│ email (UK)   │                   │ orderNumber  │                   │ order_id(FK) │
│ fullName     │                   │ status       │                   │ product_id   │
│ tier         │                   │ totalAmount  │                   │ quantity     │
│ createdAt    │                   │ version (@V) │                   │ unitPrice    │
└──────────────┘                   │ customer_id  │                   └──────┬───────┘
                                   └──────┬───────┘                          │
                                          │ 1 : 1                            │ N : 1
                                          ▼                                  ▼
                                   ┌──────────────┐                   ┌──────────────┐
                                   │   Payment    │                   │   Product    │
                                   │──────────────│                   │──────────────│
                                   │ id (PK)      │                   │ id (PK)      │
                                   │ order_id(FK) │                   │ sku (UK)     │
                                   │ amount       │                   │ name         │
                                   │ status       │                   │ stockQty     │
                                   │ paidAt       │                   │ version (@V) │
                                   └──────────────┘                   └──────────────┘
```

**Why this domain works well:**
- `Customer` → `Order` → `OrderItem` naturally demonstrates **N+1**, **`JOIN FETCH` pagination traps**, and **orphan removal**.
- `Order` ↔ `Payment` demonstrates **`@OneToOne` lazy-loading pitfalls** and **`@MapsId`**.
- `Product.stockQty` & `Order.version` naturally demonstrate **Optimistic vs Pessimistic locking** and **`@Transactional` propagation** (e.g., `REQUIRES_NEW` for payment audit logs).

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------|----------------|---------------|----------|--------|
| 01 | `notes/01-jpa-hibernate-spring-data-architecture.md` | JDBC vs JPA vs Hibernate vs Spring Data; Jakarta EE; Repository proxy internals | None | 🔴 Must-Know | Drafted |
| 02 | `notes/02-entity-mapping-and-identifiers.md` | `@Entity`, ID strategies (`IDENTITY`/`SEQUENCE`/`UUID`), `@Embeddable`, `equals`/`hashCode`, Auditing | `01` | 🔴 Must-Know | Drafted |
| 03 | `notes/03-entity-lifecycle-and-persistence-context.md` | Entity states, 1st-level cache, Dirty Checking, Flush vs Commit, `persist` vs `merge`, OSIV | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `notes/04-relationships-and-fetching-strategies.md` | `@ManyToOne`/`@OneToMany`/`@OneToOne`/`@ManyToMany`, owning side, cascades, `LAZY` proxies | `02`, `03` | 🔴 Must-Know | Drafted |
| 05 | `notes/05-n-plus-one-and-query-optimization.md` | N+1 detection & fixes (`JOIN FETCH`, `@EntityGraph`, `@BatchSize`), DTO/Record projections, `Page` vs `Slice` | `03`, `04` | 🔴 Must-Know | Drafted |
| 06 | `notes/06-spring-data-repositories-and-querying.md` | Repository hierarchy, derived queries, `@Query` (JPQL/Native), `@Modifying`, `Specification` | `01`, `05` | 🔴 Must-Know | Drafted |
| 07 | `notes/07-transactions-and-spring-transactional.md` | `@Transactional` proxy, self-invocation trap, propagation, isolation, rollback rules, `readOnly` | `03`, `06` | 🔴 Must-Know | Drafted |
| 08 | `notes/08-locking-and-concurrency-control.md` | Optimistic (`@Version`), Pessimistic (`FOR UPDATE`, `SKIP LOCKED`), deadlocks & retries | `03`, `07` | 🔴 Must-Know | Drafted |
| 09 | `notes/09-caching-batching-and-connection-pooling.md` | 2nd-level cache trade-offs, JDBC batching, HikariCP pool sizing & diagnostics | `02`, `03`, `07` | 🔴 Must-Know | Drafted |
| 10 | `notes/10-testing-jpa-and-migrations.md` | `@DataJpaTest`, Testcontainers vs H2, SQL assertion, Flyway & `ddl-auto: validate` | `06`, `07` | 🔴 Must-Know | Drafted |
| 11 | `notes/11-patterns-and-interview-qa.md` | Senior-level scenarios, JPA vs jOOQ/JDBC trade-offs, top interview Q&A | `01`–`10` | 🔴 Must-Know | Drafted |
