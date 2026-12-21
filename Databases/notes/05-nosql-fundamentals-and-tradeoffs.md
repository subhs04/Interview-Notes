# 05 — NoSQL Fundamentals & Trade-Offs

> **Tracker ID:** `D-06`  
> **Prerequisites:** [`01-relational-db-fundamentals.md`](01-relational-db-fundamentals.md) *(Normalization, ACID)*, [`04-db-scaling-and-migrations.md`](04-db-scaling-and-migrations.md) *(Sharding, Consistent Hashing)*  
> **Pinned Stack:** PostgreSQL 16 · MongoDB 7.x · AWS DynamoDB · Apache Cassandra *(conceptual)* · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Relational databases optimize for **normalized data, ad-hoc joins, and strong single-node ACID**: you model the *entities* first (`Schema-First`), then write queries against them later.

NoSQL databases flip that contract around for massive horizontal scale and predictable single-digit millisecond latency: you model your **exact queries first (`Access-Pattern-First`)**, intentionally duplicate/denormalize data along aggregate boundaries, and trade away arbitrary joins and strict global ACID in exchange for **partitioned scale-out**.

```text
  Relational (PostgreSQL 16)                    NoSQL (DynamoDB / Cassandra / MongoDB)
  ──────────────────────────                    ──────────────────────────────────────
  1. Model Entities & Relations (3NF)           1. List All Access Patterns Upfront
  2. Normalize to avoid anomalies               2. Pre-join / Denormalize by Aggregate or Partition Key
  3. Ask arbitrary SQL JOIN queries later       3. Fast O(1) / O(log N) key-scoped reads; no ad-hoc JOINs
```

---

## 2. How It Works (Internals)

### 2.1 Storage Engines: B-Tree vs. LSM-Tree

Understanding the underlying disk engine explains why **Cassandra/RocksDB/DynamoDB** crush write-heavy workloads while **PostgreSQL/MySQL/MongoDB WiredTiger** excel at in-place updates and range scans.

```text
B-TREE (PostgreSQL, InnoDB, MongoDB WiredTiger)        LSM-TREE (Cassandra, RocksDB, ScyllaDB)
───────────────────────────────────────────────        ───────────────────────────────────────
Write ──► WAL + Modify 8/16KB Page in RAM              Write ──► Append CommitLog + MemTable (RAM)
           │ (Random dirty page flush later)                      │ (When MemTable full)
           ▼                                                      ▼
     [Fixed Pages on Disk]                               Flush immutable SSTables sequentially to disk
     • Great point & range reads (1 tree walk)           • Zero random write I/O on ingest!
     • Write amplification on random splits/updates      • Background Compaction merges SSTables
                                                         • Reads check MemTable + Bloom Filters + N SSTables
```

| Storage Dimension | B-Tree *(PG, InnoDB, WiredTiger)* | LSM-Tree *(Cassandra, RocksDB)* |
|-------------------|-----------------------------------|---------------------------------|
| **Write Path** | Updates pages in place (random disk I/O at checkpoint, page splits on random keys). | **Append-only sequential I/O** (CommitLog + MemTable flush) → massive sustained write throughput. |
| **Read Path** | Single tree traversal ($O(\log N)$). Predictable read latency. | May inspect MemTable + multiple SSTables (mitigated by **Bloom Filters** & compaction). |
| **Compaction / Maintenance** | Page fragmentation / `AUTOVACUUM` (PG). | **Background Compaction** burns CPU & disk I/O; can cause tail-latency spikes if compaction falls behind. |
| **Deletes** | Marks slot/tuple dead directly in page. | Writes a **Tombstone** marker—space isn't reclaimed until compaction, and reading across thousands of tombstones destroys scan latency! |

### 2.2 NoSQL Data Models & Internals

#### A. Document Store — MongoDB 7.x
- Stores **BSON** (Binary JSON) documents inside collections, powered by the **WiredTiger** storage engine (B-Tree + document-level concurrency control + snappy/zstd compression).
- **Embedding vs. Referencing:**
  - **Embed** tightly owned, bounded sub-objects read together (`orders` embedding `order_items` array of 1–50 items → **1 network hop, atomic single-document write**).
  - **Reference** unbounded or independently updated entities (`customer_id` pointing to `customers`, or `ledger_entries`—never embed an unbounded growing array inside a 16 MB BSON document!).
- **Transactions:** MongoDB 4.0+ supports multi-document ACID transactions across replica sets/shards, but they incur significant latency/lock overhead—**design aggregates so 95%+ of writes hit a single document**.
- **Scaling:** Replica sets (Raft-like primary election) + Horizontal Sharding via **Shard Key** (Range or Hashed) routed through `mongos`.

#### B. Key-Value & Wide-Column — AWS DynamoDB & Apache Cassandra
Both partition data horizontally by a **Partition Key (`PK`)** and sort items within that partition by an optional **Sort Key (`SK` / Clustering Key)**.

```text
  DynamoDB / Wide-Column Storage Layout
  ┌──────────────────────────────────────────────────────────────────────┐
  │ Partition Key (PK): hash("CUST#42") ──► Assigned to Storage Node(s)  │
  │   ├─ SK: "PROFILE"               │ full_name, tier, balance_cents    │
  │   ├─ SK: "ORDER#2026-12-20#o99"  │ status="PAID", total_cents=4900   │
  │   └─ SK: "ORDER#2026-12-21#o102" │ status="PENDING", total_cents=1200│
  └──────────────────────────────────────────────────────────────────────┘
```

- **DynamoDB Single-Table Design:** Store heterogeneous entity types (`Customer`, `Order`, `OrderItem`) in **one table** using generic `PK` and `SK` attributes. A single `Query(PK = "CUST#42", SK begins_with "ORDER#")` fetches a customer's orders in **one $O(1)$ partition lookup** without joins!
- **Secondary Indexes (LSI vs. GSI in DynamoDB):**
  - **LSI (Local Secondary Index):** Same `PK`, alternate `SK`; shares partition & 10 GB item-collection limit; supports **Strong Consistency**; must be defined at table creation.
  - **GSI (Global Secondary Index):** Completely different `PK`/`SK` (e.g., `GSI1PK = STATUS#PENDING`, `GSI1SK = CREATED_AT`); **eventually consistent** and replicated asynchronously!
- **Tunable Consistency (DynamoDB & Cassandra):**
  - **DynamoDB:** Writes replicate across 3 AZs (committed on quorum 2/3). Reads default to **Eventually Consistent** (half RCU cost, ~ms lag) or **Strongly Consistent** (`ConsistentRead=true`, reads leader).
  - **Cassandra (Leaderless / Dynamo-style):** Any node can coordinate; consistency tuned per query via **$W + R > N$** (e.g., `RF=3`, `LOCAL_QUORUM` write `2` + `LOCAL_QUORUM` read `2` = `4 > 3` → strong overlap without global master).
- **CAP / PACELC Reality *(see `MS-05` for proofs)*:**
  - **Cassandra** is **AP / PA-EL**: prefers availability & ultra-low latency (`ONE`/`LOCAL_QUORUM`), even under network partitions, using hinted handoff + read repair + anti-entropy Merkle trees.
  - **DynamoDB** (strongly consistent read / conditional write) behaves **CP / PC-EC** within a region, or **AP** with eventual reads.

### 2.3 Hot Partitions & Write Sharding
In DynamoDB (1,000 WCU / 3,000 RCU physical partition limits) and Cassandra, a skewed `PK` melts a single partition node even when the cluster has idle capacity:
- **Anti-Pattern:** `PK = "STATUS#PENDING"` or `PK = "2026-12-21"` (all incoming orders hit one partition!).
- **Fix — Write Sharding:** Append a random/hashed suffix `0..N-1` (`PK = "STATUS#PENDING#3"`). Writes scatter across $N$ partitions; readers scatter-gather across all $N$ buckets when polling.

---

## 3. Practical Code / Config Example

### 3.1 Access-Pattern-First Modeling: Single-Table Design (DynamoDB) vs. Document (MongoDB 7)

**Access Patterns for Our E-Commerce Order Domain:**
1. Get customer profile by `customer_id`
2. List customer's orders sorted newest-first
3. Get order by `order_id` (via `GSI1`)
4. Enforce idempotent order creation (`idempotency_key`)

**DynamoDB Table Layout (Single-Table Design):**

| Entity | `PK` | `SK` | `GSI1PK` | `GSI1SK` | Attributes |
|--------|------|------|----------|----------|------------|
| **Customer** | `CUST#42` | `PROFILE` | `EMAIL#a@b.com` | `CUST#42` | `full_name`, `tier`, `balance_cents`, `version` |
| **Order** | `CUST#42` | `ORDER#2026-12-21T10:00Z#o102` | `ORDER#o102` | `CUST#42` | `status`, `total_cents`, `items[]` |
| **Idempotency** | `IDEMP#key-991` | `LOCK` | — | — | `order_id`, `ttl` (epoch seconds) |

### 3.2 Atomic Conditional Put + Transaction in Java 21 (AWS SDK v2 `DynamoDbClient`)

```java
// Enforces idempotency + creates order + deducts balance atomically in ONE DynamoDB TransactWriteItems call
// (No cross-partition distributed locks held; fails fast with TransactionCanceledException on conflict)
public void createOrderAtomically(
        DynamoDbClient ddb,
        String customerId,
        String orderId,
        String idempotencyKey,
        long orderTotalCents,
        long expectedVersion) {

    String custPk = "CUST#" + customerId;
    String orderSk = "ORDER#" + Instant.now() + "#" + orderId;

    // 1. Guard idempotency key (fails if already exists)
    Put putIdempotency = Put.builder()
            .tableName("ecom_single_table")
            .item(Map.of(
                    "PK", AttributeValue.fromS("IDEMP#" + idempotencyKey),
                    "SK", AttributeValue.fromS("LOCK"),
                    "order_id", AttributeValue.fromS(orderId),
                    "ttl", AttributeValue.fromN(String.valueOf(Instant.now().plusSeconds(86400).getEpochSecond()))))
            .conditionExpression("attribute_not_exists(PK)")
            .build();

    // 2. Optimistic balance deduction on Customer Profile
    Update deductBalance = Update.builder()
            .tableName("ecom_single_table")
            .key(Map.of(
                    "PK", AttributeValue.fromS(custPk),
                    "SK", AttributeValue.fromS("PROFILE")))
            .updateExpression("SET balance_cents = balance_cents - :amt, version = version + :one")
            .conditionExpression("balance_cents >= :amt AND version = :ver")
            .expressionAttributeValues(Map.of(
                    ":amt", AttributeValue.fromN(String.valueOf(orderTotalCents)),
                    ":one", AttributeValue.fromN("1"),
                    ":ver", AttributeValue.fromN(String.valueOf(expectedVersion))))
            .build();

    // 3. Insert Order item (with embedded order_items)
    Put putOrder = Put.builder()
            .tableName("ecom_single_table")
            .item(Map.of(
                    "PK", AttributeValue.fromS(custPk),
                    "SK", AttributeValue.fromS(orderSk),
                    "GSI1PK", AttributeValue.fromS("ORDER#" + orderId),
                    "GSI1SK", AttributeValue.fromS(custPk),
                    "status", AttributeValue.fromS("PAID"),
                    "total_cents", AttributeValue.fromN(String.valueOf(orderTotalCents))))
            .build();

    ddb.transactWriteItems(TransactWriteItemsRequest.builder()
            .transactItems(
                    TransactWriteItem.builder().put(putIdempotency).build(),
                    TransactWriteItem.builder().update(deductBalance).build(),
                    TransactWriteItem.builder().put(putOrder).build())
            .build());
}
```

### 3.3 MongoDB 7.x Aggregate Document (`orders` with embedded `order_items`)

```json
{
  "_id": "ord_01941f2a-7c10-7000-8000-000000000102",
  "customerId": "cust_42",
  "idempotencyKey": "key-991",
  "status": "PAID",
  "currency": "USD",
  "totalCents": 4900,
  "items": [
    { "productId": "prod_10", "sku": "ELEC-SONY-01", "qty": 1, "unitPriceCents": 4900 }
  ],
  "createdAt": { "$date": "2026-12-21T10:00:00Z" }
}
```
> Notice how `order_items` are **embedded** (bounded array, snapshot price, always loaded with the order), while `productId` and `customerId` are **referenced** (unbounded, updated independently).

---

## 4. Trade-Offs & Comparisons

### 4.1 SQL vs. Document vs. Key-Value / Wide-Column Decision Matrix

| Criterion | Relational (`PostgreSQL 16`) | Document (`MongoDB 7.x`) | Key-Value / Wide-Column (`DynamoDB / Cassandra`) |
|-----------|------------------------------|--------------------------|---------------------------------------------------|
| **Schema Philosophy** | Schema-first, enforced DDL constraints | Flexible / JSON-schema validation | Access-pattern-first (`PK` + `SK` only) |
| **Joins & Ad-Hoc Queries** | **Excellent** (Hash/Merge/Nested joins, rich SQL) | Limited (`$lookup` is expensive; avoid across shards) | **None** — pre-join into single-table / wide rows |
| **Transactions / ACID** | **Strong** (multi-row, `SERIALIZABLE` SSI) | Strong within **1 doc**; costly multi-doc tx | Single-item CAS; limited `TransactWriteItems` (100 items, 2x cost) |
| **Horizontal Write Scaling** | Hard (requires sharding; 1 Primary per shard) | Native sharding via `mongos` | **Effortless** (built-in partitioning / multi-master) |
| **Predictable Latency at 100k+ RPS** | Needs careful pooling, partitioning, caching | Good if working set fits in WiredTiger RAM | **Single-digit ms** guaranteed by key-direct routing |
| **Best Fit in Our Domain** | `ledger_entries`, `customers`, `orders` *(default choice!)* | `product_catalog` with highly variable per-category attributes, CMS | High-volume clickstreams, shopping carts, idempotency/session stores, IoT telemetry |

### 4.2 MongoDB 7 vs. PostgreSQL 16 `JSONB` (When Do You Actually Need MongoDB?)

- **Stay on PostgreSQL `JSONB` when:** You have relational core tables (`customers`, `orders`, `ledger_entries`) plus *one* semi-structured payload column (`product_catalog.attributes` indexed with `GIN`), and single-Primary write throughput suffices.
- **Move to MongoDB / DynamoDB when:** Every entity is naturally document/key-scoped, write volume exceeds single-Primary capacity (e.g., 50k+ sustained writes/sec), or you need built-in multi-region active-active / managed partition scaling.

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — DynamoDB GSI Throttling Backpressures the Base Table!**  
> A DynamoDB Global Secondary Index (GSI) replicates asynchronously and has its **own** provisioned/capacity limit. If your GSI has a hot `GSI1PK` (e.g., `status = "PAID"`) and throttles, **DynamoDB throttles writes on the main base table too** once the replication buffer fills! Always check cardinality on every GSI partition key.

> **⚠️ Gotcha 2 — Cassandra / DynamoDB `ALLOW FILTERING` / `Scan` in Production:**  
> Running a DynamoDB `Scan` or Cassandra `SELECT ... ALLOW FILTERING` reads **every partition across the entire cluster**, burning RCUs/CPU and causing timeouts at scale. Never put `Scan` or `ALLOW FILTERING` in an OLTP request path—add an explicit `GSI` or denormalized lookup table for every query pattern.

> **⚠️ Gotcha 3 — Unbounded Arrays in Document Stores & Tombstones in Wide-Column:**  
> Pushing every `ledger_entry` into an array inside a `customers` MongoDB document hits the **16 MB BSON limit** and forces full-document rewrites on every append. Similarly, treating a Cassandra partition as an append/delete queue creates thousands of **tombstones**, causing `ReadTimeout` even when querying 10 live rows! Use bounded buckets (e.g., `CUST#42#2026-12`) or separate tables.

> **⚠️ Gotcha 4 — "NoSQL Means No Schema" Fallacy:**  
> NoSQL is **schema-on-read**, not schema-less. Without strict DTO versioning (`schemaVersion: 2`), backward-compatible deserializers, or MongoDB `$jsonSchema` validators, stale document shapes written 18 months ago silently break Java deserialization in production.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Always Default to PostgreSQL Unless Proven Otherwise:**  
> *"For an e-commerce/fintech backend, I start with PostgreSQL—relational integrity, MVCC, `JSONB` with GIN, and range partitioning carry most systems far beyond what teams expect. I only introduce DynamoDB or Cassandra when we have genuinely massive write throughput, key-scoped access patterns without arbitrary joins, or strict single-digit ms latency at multi-terabyte scale."*

> **🎯 Interview Tip 2 — Explaining LSM-Tree vs. B-Tree Trade-Offs:**  
> *"B-Trees update fixed pages in place, giving predictable $O(\log N)$ point and range reads at the cost of random disk I/O and page splits under heavy random writes. LSM-Trees convert random writes into sequential CommitLog + MemTable appends—making ingest blazing fast—but push the cost onto reads (checking MemTable + Bloom Filters + multiple SSTables) and background compaction."*

> **🎯 Interview Tip 3 — Framing Single-Table Design Trade-Offs Honestly:**  
> *"DynamoDB Single-Table Design is unbeatable when your access patterns are locked and you want 1-hop `Query` latency for `Customer + Orders`. Its cost is cognitive overhead, rigid evolution when new ad-hoc queries appear, and painful analytics—which is why teams pair DynamoDB Streams → OpenSearch / S3 / Snowflake for search and BI."*
