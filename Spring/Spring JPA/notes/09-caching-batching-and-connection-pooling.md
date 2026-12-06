# 09 — Caching, JDBC Batching & Connection Pooling

> **Prerequisites:** [02 — Entity Mapping](02-entity-mapping-and-identifiers.md), [03 — Entity Lifecycle](03-entity-lifecycle-and-persistence-context.md), [07 — Transactions](07-transactions-and-spring-transactional.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Hibernate ORM 6.6.x · HikariCP · PostgreSQL 16

---

## 1. Concept / Mental Model

Once N+1 queries and transaction boundaries are clean, JPA throughput is governed by three infrastructure levers:
1. **JDBC Batching:** Grouping $N$ `INSERT`/`UPDATE` statements into a single network round-trip.
2. **HikariCP Connection Pooling:** Keeping the connection pool **small** (counter-intuitively, smaller pools are often faster!) and properly sized to DB CPU/IOPS.
3. **Hibernate 2nd-Level Cache (L2C):** A `SessionFactory`-scoped cache shared across transactions—valuable for **read-mostly reference data** (`Product` catalog), but often harmful for mutable transactional data (`Order`).

---

## 2. How It Works (Internals)

### JDBC Batching (`hibernate.jdbc.batch_size`)
By default, Hibernate sends 1 SQL `INSERT` per entity. Enabling batching queues statements in the JDBC `PreparedStatement` batch:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        jdbc:
          batch_size: 50
          batch_versioned_data: true # Required for batching @Version entities in Hibernate
        order_inserts: true          # Groups INSERTs by table (Order, then OrderItem)
        order_updates: true          # Groups UPDATEs by table + prevents DB deadlocks
```

**Why `order_inserts: true` is mandatory for parent-child graphs:**
Without `order_inserts: true`, inserting 2 `Order`s each with 3 `OrderItem`s produces interleaved SQL: `Order1 -> Item1 -> Item2 -> Item3 -> Order2 -> Item4...`. Every table switch **flushes and breaks the JDBC batch**! With `order_inserts: true`, Hibernate groups `Order1, Order2` into one batch, then `Item1..Item6` into one batch.
*(Remember Note 02: `GenerationType.IDENTITY` disables insert batching completely!)*

### PostgreSQL `reWriteBatchedInserts=true`
Even with `hibernate.jdbc.batch_size=50`, the PostgreSQL JDBC driver still sends 50 individual `INSERT` protocol messages over the wire unless you add `?reWriteBatchedInserts=true` to the JDBC URL, which rewrites them into multi-row `INSERT INTO orders (...) VALUES (...), (...), ...` (~3–5x faster bulk inserts).

### HikariCP Pool Sizing & Diagnostics

```text
HikariCP Formula (PostgreSQL wiki):
  connections = (core_count * 2) + effective_spindle_count (1 for SSD)
  Example: 8-vCPU PostgreSQL RDS -> ~16 to 20 connections per DB (NOT 200!)
```

**Why oversized pools hurt:** Each PostgreSQL connection is an OS process (~5–10MB RAM + context-switching + lock contention). A 200-connection pool causes CPU thrashing and *increases* p99 latency.
- **Key HikariCP properties:**
  - `maximum-pool-size`: Total connections per app instance (divide DB budget by max pod count!).
  - `connection-timeout: 3000`: Fail fast in 3s instead of hanging HTTP threads for 30s (default).
  - `leak-detection-threshold: 10000`: Logs stack trace if a connection is held >10s (great in staging/prod).
  - `auto-commit: false` + `hibernate.connection.provider_disables_autocommit: true`: Saves 1 DB round-trip per transaction because HikariCP doesn't need to toggle `autocommit` on every borrow.

### Hibernate 2nd-Level Cache (L2C) vs Spring Cache (`@Cacheable`)

| Dimension | Hibernate 2nd-Level Cache (Ehcache / Caffeine / Redisson) | Spring Cache (`@Cacheable` with Redis / Caffeine) |
|---|---|---|
| **What it caches** | Dehydrated entity state (`Object[]`) by ID | Any DTO/record, query result, or API response |
| **Invalidation** | Automatic on Hibernate entity updates/deletes; **stale if external SQL/another service writes to DB** | Explicit `@CacheEvict` / TTL |
| **Query Cache** | Fragile—invalidates the *entire* region on any table write! | Explicit per-key control |
| **Verdict** | Use only for **read-mostly, single-service-owned reference tables** (e.g., `Country`, `TaxRate`, `Product` catalog) | **Preferred** for microservices (caches DTOs in Redis/Caffeine without coupling to Hibernate) |

---

## 3. Practical Code / Config Example

```yaml
# application-prod.yml — Tuned HikariCP + Hibernate Batching
spring:
  datasource:
    url: jdbc:postgresql://db-host:5432/orders_db?reWriteBatchedInserts=true
    hikari:
      maximum-pool-size: 15
      minimum-idle: 15                 # Fixed-size pool recommended by HikariCP
      connection-timeout: 3000         # 3s fail-fast
      max-lifetime: 1800000            # 30m (must be < DB/firewall idle timeout)
      leak-detection-threshold: 10000  # Warn if connection held > 10s
      auto-commit: false
  jpa:
    open-in-view: false
    properties:
      hibernate:
        connection.provider_disables_autocommit: true
        jdbc:
          batch_size: 50
          batch_versioned_data: true
        order_inserts: true
        order_updates: true
        default_batch_fetch_size: 50
```

---

## 4. Gotchas

> **⚠️ Gotcha: Turning on Hibernate Query Cache (`hibernate.cache.use_query_cache: true`) for write-heavy tables.**  
> Hibernate's Query Cache stores `(SQL + params) -> [IDs]`, plus a `UpdateTimestampsCache`. Every `INSERT`/`UPDATE`/`DELETE` on `orders` invalidates **all** cached queries touching `orders`, often making performance *worse* than no cache at all.

> **⚠️ Gotcha: `maximum-pool-size: 50` across 20 Kubernetes pods.**  
> `50 * 20 = 1,000` connections hammering one PostgreSQL instance! Always budget `total_db_connections / max_replica_count` (or put **PgBouncer** in transaction-pooling mode in front of PostgreSQL).

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"For JDBC batching in Hibernate 6 on PostgreSQL, three things must align: `SEQUENCE` IDs (never `IDENTITY`), `order_inserts`/`order_updates: true` with `batch_size: 50`, and `reWriteBatchedInserts=true` on the JDBC URL. For HikariCP, I keep pools small (`(cores * 2) + 1` divided across pods), set `connection-timeout` to 3s to fail fast, and prefer Spring's `@Cacheable` with DTOs in Redis/Caffeine over Hibernate's 2nd-level cache in microservice architectures."*
