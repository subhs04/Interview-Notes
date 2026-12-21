# Databases (SQL, NoSQL & Search) — Topic Roadmap

> **Folder:** `Databases/`  
> **Tracker IDs:** `D-01`, `D-02`, `D-03`, `D-05`, `D-06`, `D-07`  
> **Note on `D-04`:** Tracker ID `D-04` (*Hibernate / JPA Internals*) is already drafted in [`Spring/Spring JPA/roadmap.md`](../Spring/Spring%20JPA/roadmap.md).  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — storage engine internals, MVCC & locking mechanics, query planning, scaling & zero-downtime migrations, and SQL vs NoSQL vs Search architectural trade-offs.

---

## 1. Pinned Versions & Reference Stack

All SQL, DDL, query plans, configurations, and Java/Spring examples in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Primary RDBMS** | PostgreSQL 16 | MVCC tuple visibility, `EXPLAIN (ANALYZE, BUFFERS)`, partial/GIN/BRIN indexes, declarative partitioning |
| **Comparison RDBMS** | MySQL 8.4 (LTS, InnoDB) | Clustered primary index, Undo Log MVCC, Gap / Next-Key locking contrast |
| **NoSQL Stores** | MongoDB 7.x · AWS DynamoDB | Document vs Key-Value / Wide-Column modeling, partitions, consistency & access-pattern design |
| **Search Engine** | OpenSearch 2.x *(Elasticsearch 8.x equivalent)* | Inverted index, analyzers, BM25, shards/replicas, near-real-time refresh & CDC sync |
| **Schema Migrations** | Flyway 10.x · Liquibase 4.x | Versioned migrations, expand-and-contract zero-downtime rollouts |
| **Application Stack** | Java 21 (LTS) · Spring Boot 3.4.x | `JdbcClient` / Spring Data JDBC / JPA integration, HikariCP, `@Transactional` |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **D-01 — Relational DB Fundamentals:** ACID internals (WAL, redo/undo, fsync, constraints), Normalization (1NF–3NF, BCNF) vs intentional Denormalization, Keys & Constraints (PK, FK, `UNIQUE`, `CHECK`, `NOT NULL`, surrogate vs natural vs UUIDv4/UUIDv7/TSID), Physical Join algorithms (Nested Loop, Hash Join, Sort-Merge Join) and when the planner picks each.
- **D-02 — Transactions, Isolation, MVCC & Locking:** ANSI SQL + practical isolation levels (`READ UNCOMMITTED`, `READ COMMITTED`, `REPEATABLE READ`, `SERIALIZABLE`), read/write anomalies (Dirty Read, Non-Repeatable Read, Phantom Read, Lost Update, Write Skew), MVCC internals (PostgreSQL `xmin`/`xmax` + heap tuple versions + VACUUM vs MySQL InnoDB clustered index + undo logs + gap/next-key locks), Optimistic (`version` CAS) vs Pessimistic (`FOR UPDATE`, `NOWAIT`, `SKIP LOCKED`) locking, Deadlock detection & prevention.
- **D-03 — Indexing & Query Optimization:** B-Tree internals (page splits, fill factor, index bloat), Composite index column ordering (leftmost prefix, equality-before-range), Covering indexes (`INCLUDE`) & Index-Only Scans (visibility map), Partial/Expression/GIN/BRIN indexes, Reading `EXPLAIN (ANALYZE, BUFFERS)` (Seq Scan vs Index Scan vs Bitmap Scan, cost/rows/loops), Keyset/Cursor vs Offset pagination, Sargable predicates & statistics (`ANALYZE`, MCV/histograms).
- **D-05 — DB Scaling & Migrations:** Connection pooling & PgBouncer (transaction vs session pooling), Read Replicas & replication lag (read-your-own-writes mitigation), Vertical vs Horizontal scaling, Table Partitioning (range/hash/list in PostgreSQL 16) vs Application/DB Sharding (shard keys, hot shards, cross-shard joins), Flyway 10 / Liquibase 4.x workflows, Zero-Downtime Expand-and-Contract migrations & lock-safe DDL (`CONCURRENTLY`, `lock_timeout`, `NOT VALID`).
- **D-06 — NoSQL Fundamentals & Trade-Offs:** Data models (Document: MongoDB 7; Key-Value/Wide-Column: DynamoDB / Cassandra), Single-table design & partition/sort keys, LSM-Tree vs B-Tree storage engines (write amplification vs read amplification), BASE vs ACID, Tunable consistency (`W + R > N`), Hot partitions & GSI/LSI trade-offs, Polyglot persistence & when *not* to leave PostgreSQL.

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **D-07 — Search Engines (Elasticsearch / OpenSearch):** Inverted index internals, tokenization & analyzers, BM25 relevance scoring vs exact keyword filtering, Shards & Segments (immutable Lucene segments, merge overhead, refresh interval NRT), Deep pagination (`search_after` vs `from/size`), Dual-write vs CDC/Outbox sync from RDBMS to OpenSearch.

### ⛔ Explicitly Out of Scope
- Hibernate / JPA Persistence Context, N+1, L1/L2 cache, and HikariCP Spring configuration *(already covered in `Spring/Spring JPA/` — `D-04`)*
- Distributed Saga, Outbox pattern code, and CAP/PACELC proofs *(covered in `Microservices/` — `MS-03`, `MS-05`; referenced here only at integration boundaries)*
- Redis data structures & caching strategies *(covered in `Caching/` — `C-01`–`C-04`)*
- Cloud-specific Terraform/IAM provisioning for RDS/DynamoDB *(covered in `Cloud/` — `CL-01`)*

---

## 3. Shared Domain Model

Every SQL snippet, `EXPLAIN` plan, locking scenario, migration, and NoSQL/Search example in `Databases/notes/` reuses this **E-Commerce Order & Financial Ledger** domain:

```text
┌────────────────────┐      1 : N      ┌──────────────────────────┐      1 : N      ┌─────────────────────┐
│     customers      │◄────────────────│          orders          │◄────────────────│     order_items     │
│────────────────────│                 │──────────────────────────│                 │─────────────────────│
│ customer_id (PK)   │                 │ order_id (PK, UUIDv7/BIG)│                 │ order_item_id (PK)  │
│ email (UNIQUE)     │                 │ customer_id (FK)         │                 │ order_id (FK)       │
│ full_name          │                 │ idempotency_key (UNIQUE) │                 │ product_id (FK)     │
│ tier (STANDARD/VIP)│                 │ status (PENDING/PAID/..) │                 │ quantity            │
│ balance_cents      │                 │ total_cents              │                 │ unit_price_cents    │
│ version            │                 │ currency (CHAR(3))       │                 └──────────┬──────────┘
│ created_at         │                 │ version                  │                            │
└─────────┬──────────┘                 │ created_at               │                            │ N : 1
          │                            └────────────┬─────────────┘                            ▼
          │ 1 : N                                   │ 1 : N                         ┌─────────────────────┐
          │                            ┌────────────▼─────────────┐                 │   product_catalog   │
          └───────────────────────────►│      ledger_entries      │                 │─────────────────────│
                                       │──────────────────────────│                 │ product_id (PK)     │
                                       │ entry_id (PK)            │                 │ sku (UNIQUE)        │
                                       │ customer_id (FK)         │                 │ name                │
                                       │ order_id (FK, NULLABLE)  │                 │ category            │
                                       │ entry_type (DEBIT/CREDIT)│                 │ stock_qty           │
                                       │ amount_cents (> 0)       │                 │ price_cents         │
                                       │ created_at               │                 │ attributes (JSONB)  │
                                       └──────────────────────────┘                 │ version             │
                                                                                    └─────────────────────┘
```

**Why this domain works well:**
- **`customers` & `ledger_entries`:** Append-only double-entry financial ledger + cached `balance_cents` triggers real discussions on **normalization vs denormalization**, **ACID**, **Write Skew**, and **PostgreSQL vs InnoDB MVCC**.
- **`orders` & `order_items`:** Composite keys, foreign key index locking, **Nested Loop vs Hash vs Merge Joins**, **keyset pagination**, and **range partitioning by `created_at`**.
- **`product_catalog`:** `stock_qty` decrement under high contention (`FOR UPDATE`, `SKIP LOCKED`, Optimistic CAS), **`JSONB` + GIN indexing**, and syncing catalog documents to **OpenSearch 2.x** / **MongoDB 7** / **DynamoDB**.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `D-01` | [`notes/01-relational-db-fundamentals.md`](notes/01-relational-db-fundamentals.md) | ACID internals (WAL/fsync), Normalization (1NF–BCNF) vs Denormalization, Keys/Constraints (UUIDv7 vs BIGINT), Join Algorithms (Nested Loop, Hash, Sort-Merge) | None | 🔴 Must-Know | Drafted |
| 02 | `D-02` | [`notes/02-transactions-isolation-mvcc-and-locking.md`](notes/02-transactions-isolation-mvcc-and-locking.md) | Isolation levels, Read/Write Anomalies (Phantom, Write Skew), MVCC (PostgreSQL `xmin`/`xmax`/VACUUM vs MySQL InnoDB Undo/Gap locks), Optimistic vs Pessimistic, Deadlocks | `01` | 🔴 Must-Know | Drafted |
| 03 | `D-03` | [`notes/03-indexing-and-query-optimization.md`](notes/03-indexing-and-query-optimization.md) | B-Tree internals, Composite/Covering/Partial/GIN/BRIN indexes, `EXPLAIN (ANALYZE, BUFFERS)`, Keyset vs Offset pagination, Planner stats & Sargability | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `D-05` | [`notes/04-db-scaling-and-migrations.md`](notes/04-db-scaling-and-migrations.md) | Connection pooling (PgBouncer), Read Replicas & Lag, Partitioning vs Sharding, Flyway/Liquibase, Zero-Downtime Expand-and-Contract DDL | `02`, `03` | 🔴 Must-Know | Drafted |
| 05 | `D-06` | [`notes/05-nosql-fundamentals-and-tradeoffs.md`](notes/05-nosql-fundamentals-and-tradeoffs.md) | Document (MongoDB 7) & Key-Value/Wide-Column (DynamoDB), LSM-Tree vs B-Tree, Single-table design, Tunable consistency, SQL vs NoSQL decision matrix | `01`, `04` | 🔴 Must-Know | Drafted |
| 06 | `D-07` | [`notes/06-search-engines-elasticsearch-opensearch.md`](notes/06-search-engines-elasticsearch-opensearch.md) | OpenSearch 2.x inverted index, Analyzers, BM25, Shards/Segments, `search_after`, RDBMS-to-Search sync (CDC/Outbox) | `03`, `05` | 🟡 Good-to-Have | Drafted |
| 07 | `D-01`–`D-07` | [`notes/07-patterns-and-interview-qa.md`](notes/07-patterns-and-interview-qa.md) | End-to-end data architecture decision matrix, production outage scenarios, Senior/Staff interview Q&A | `01`–`06` | 🔴 Must-Know | Drafted |
