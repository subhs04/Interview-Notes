# 06 — Search Engines (Elasticsearch / OpenSearch)

> **Tracker ID:** `D-07`  
> **Prerequisites:** [`03-indexing-and-query-optimization.md`](03-indexing-and-query-optimization.md) *(B-Tree, GIN, Pagination)*, [`05-nosql-fundamentals-and-tradeoffs.md`](05-nosql-fundamentals-and-tradeoffs.md) *(Denormalization, Eventual Consistency)*  
> **Pinned Stack:** OpenSearch 2.x *(Elasticsearch 8.x equivalent)* · Apache Lucene 9.x · PostgreSQL 16 · Debezium / Outbox · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

A relational B-Tree answers *"Does `sku = 'SKU-901'` exist?"* in $O(\log N)$. It **cannot** efficiently answer *"Find products matching `'wireless noise cancelling headphones'` with typo tolerance, ranked by relevance, while simultaneously returning facet counts by `category` and `brand`."*

OpenSearch / Elasticsearch is a **distributed search and analytics engine** built on **Apache Lucene**. Think of it as an **inverted book index** paired with a **columnar analytics store**, sharded horizontally across nodes:
- **Search (`text`):** Inverted index maps every normalized token → list of matching document IDs (`postings list`).
- **Filter / Sort / Aggregations (`keyword`, `integer`, `date`):** `DocValues` stores values in a column-oriented on-disk structure so sorting and facet counting never load full JSON documents into JVM heap.
- **Role in Architecture:** It is a **derived read-only search projection (CQRS read model)** fed asynchronously from PostgreSQL — **never** your system of record.

```text
  PostgreSQL 16 (Source of Truth)             OpenSearch 2.x (Search Projection)
  ───────────────────────────────             ──────────────────────────────────
  product_catalog (ACID, normalized)  ──CDC──► Index: "products_v2"
  • Row-oriented B-Tree + MVCC                 • Inverted Index (full-text BM25)
  • Strong constraints & transactions          • DocValues (facets, sort, aggregations)
  • OLTP writes & stock_qty updates            • Near-Real-Time (~1s refresh)
```

---

## 2. How It Works (Internals)

### 2.1 Inverted Index & Analysis Pipeline

Before a string like `"Sony WH-1000XM5 Wireless Headphones (Black)"` is indexed, an **Analyzer** transforms it into normalized terms:

```text
  Input: "Sony WH-1000XM5 Wireless Headphones (Black)"
    │
    ▼ 1. Character Filters  (e.g., html_strip, mapping '-' → ' ')
    ▼ 2. Tokenizer          (standard tokenizer splits on whitespace/punctuation)
         ["Sony", "WH", "1000XM5", "Wireless", "Headphones", "Black"]
    │
    ▼ 3. Token Filters      (lowercase, stop-word removal, porter/snowball stemmer, synonyms)
         ["sony", "wh", "1000xm5", "wireless", "headphon", "black"]
```

Those normalized tokens enter the **Inverted Index** (stored in an **FST — Finite State Transducer** prefix trie in off-heap/JVM memory pointing to sorted compressed **Postings Lists** on disk):

```text
  Term Dictionary (FST)       Postings List (Doc IDs + Term Freq + Positions)
  ─────────────────────       ─────────────────────────────────────────────
  "black"       ────────────► [doc_12 (tf=1, pos=[5]), doc_88 (tf=1, pos=[3])]
  "headphon"    ────────────► [doc_12 (tf=1, pos=[4]), doc_45 (tf=2, pos=[1,6])]
  "sony"        ────────────► [doc_12 (tf=1, pos=[0])]
  "wireless"    ────────────► [doc_12 (tf=1, pos=[3]), doc_45 (tf=1, pos=[2])]
```

- **`text` vs. `keyword` mapping:**
  - `text` is **analyzed** (tokenized, lowercased, stemmed) → used for full-text relevance queries (`match`, `multi_match`), **cannot** be sorted or aggregated by default.
  - `keyword` is **not tokenized** (exact verbatim string) → used for exact filters (`category = "ELECTRONICS"`), sorting, and `terms` aggregations (`sku`, `status`).
  - Best practice: map string fields as `text` with a `.keyword` **multi-field** when you need both full-text search and exact faceting.

> **⚠️ Gotcha:** Search-time and index-time analyzers must be compatible! If you index with a `snowball` stemmer (`"headphones"` → `"headphon"`) but query with a `keyword` analyzer (`"headphones"`), you get zero matches. Put heavy expansion (like synonyms) at **search time** or reindex cleanly when changing index-time analyzers.

### 2.2 Shards, Immutable Lucene Segments & Near-Real-Time (NRT) Refresh

An OpenSearch **Index** is a logical namespace partitioned into $P$ **Primary Shards**, each with $R$ **Replica Shards**. **Every single shard is a complete, standalone Apache Lucene instance.**

Inside each shard, Lucene writes data to **immutable segments** (conceptually similar to LSM-Tree SSTables):

```text
  Write Request (Document)
    │
    ├──► 1. Append to Translog (fsync'd WAL on disk for crash durability)
    └──► 2. Write to In-Memory Indexing Buffer (NOT searchable yet!)
                │
                │  Every 1s (refresh_interval = "1s")
                ▼
         [refresh] ──► Writes new Immutable Lucene Segment to OS Page Cache
                       (Now searchable! Zero disk fsync needed for searchability)
                │
                │  Every 30m or 512MB translog
                ▼
         [flush]   ──► fsync segments to physical disk + truncate Translog
                │
                │  Background TieredMergePolicy
                ▼
         [merge]   ──► Combines small segments into larger ones + drops deleted docs
```

**Why this explains 3 critical behaviors:**
1. **Near-Real-Time (NRT) Search:** A document written right now is durable in the translog, **but invisible to search for up to `1s`** until the next `refresh` creates a searchable segment.
2. **Expensive Updates & Deletes:** Lucene segments are **immutable**. Updating `price_cents` or `stock_qty` on a document does **not** update in place: it marks the old document ID in a `.liv` **delete bitmap** and indexes a brand-new full document! Space and search efficiency only recover during **background segment merges**.
3. **Replication Path:** Writes go to the **Primary Shard** first, which executes the analysis and forwards the request in parallel to all **In-Sync Replica Shards** before acknowledging (`wait_for_active_shards`). Reads can hit **either** primary or any replica (doubling read throughput).

### 2.3 BM25 Relevance Scoring vs. `filter` Context

OpenSearch scores full-text `must` / `should` clauses using **Okapi BM25** (an evolution of TF-IDF):

$$\text{score}(D, Q) = \sum_{t \in Q} \text{IDF}(t) \cdot \frac{f(t, D) \cdot (k_1 + 1)}{f(t, D) + k_1 \cdot \left(1 - b + b \cdot \frac{|D|}{\text{avgdl}}\right)}$$

- **TF Saturation ($k_1 \approx 1.2$):** Repeating `"wireless"` 20 times in a product description yields diminishing score gains (unlike raw TF-IDF, preventing keyword stuffing).
- **IDF (Inverse Document Frequency):** Rare terms (`"wh-1000xm5"`) contribute far more to the score than common terms (`"black"`).
- **Field Length Normalization ($b \approx 0.75$):** A match in a short 5-word `name` scores higher than the same match buried in a 500-word `description`.

**Query Context vs. Filter Context (`bool` query):**
- **`must` / `should` (Query context):** Computes BM25 score per matching doc. Cannot cache arbitrary scored combinations effectively.
- **`filter` / `must_not` (Filter context):** Boolean yes/no (`status = "ACTIVE"`, `price_cents <= 50000`). **Skips BM25 scoring completely** and caches compressed **Roaring Bitmaps** per segment—often $10\times$ faster!

### 2.4 Distributed Search Execution & Deep Pagination

A search query executes in two phases (**Query-Then-Fetch**):
1. **Query Phase:** Coordinating node sends query to 1 copy of every shard (say 5 shards). Each shard runs the query locally and returns only `(doc_id, sort_score)` for the top $N$ hits. Coordinating node merges the $5 \times N$ list and picks the global top $N$.
2. **Fetch Phase:** Coordinating node fetches full `_source` JSON documents *only* for those winning $N$ IDs from their respective shards.

**Why `from + size` explodes at deep pages:** Asking for page 1,000 (`from: 9990, size: 10`) forces **every single shard** to sort and return **10,000** `(doc_id, score)` entries to the coordinator (for 10 shards = 100,000 records sorted in coordinator heap). OpenSearch hard-caps `index.max_result_window = 10000` to prevent OOM crashes.
- **Fix:** Use **`search_after`** (keyset cursor pagination using the last hit's `[score, product_id]` tie-breaker) paired with a **Point-In-Time (`PIT`)** snapshot so segment merges don't shift pages mid-scroll.

### 2.5 Syncing PostgreSQL to OpenSearch: Dual-Write vs. CDC / Outbox

```text
  ❌ ANTI-PATTERN: App Dual-Write
  @Transactional updateCatalog() {
      repo.save(product);         // Commits PG
      openSearchClient.index(...); // Network timeout or app crash = PERMANENT DRIFT!
  }

  ✅ PRODUCTION PATTERN: Transactional Outbox + Debezium CDC
  ┌──────────────────┐   1. Single ACID Tx   ┌───────────────────────┐
  │ catalog-service  │──────────────────────►│ PostgreSQL 16         │
  └──────────────────┘                       │ • product_catalog     │
                                             │ • outbox_events       │
                                             └──────────┬────────────┘
                                                        │ 2. Logical Replication (WAL)
                                                        ▼
  ┌──────────────────┐   4. Bulk + Ext Ver   ┌───────────────────────┐
  │ OpenSearch 2.x   │◄──────────────────────│ Kafka + Search Sync   │
  │ (products_v2)    │   (_bulk + ?version)  │ Consumer (Batched)    │
  └──────────────────┘                       └───────────────────────┘
```

- **External Versioning (`version_type=external`):** Always pass the DB row's monotonically increasing `version` (or `tx_lsn`) to OpenSearch! If Kafka delivers two out-of-order updates for `product_id = 42` (`v5` arrives after `v6`), OpenSearch rejects `v5` with `409 Conflict` instead of overwriting newer state.

---

## 3. Practical Code / Config Example

### 3.1 OpenSearch 2.x Index Mapping (`product_catalog` Domain Model)

```json
PUT /products_v2
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1,
    "refresh_interval": "1s",
    "analysis": {
      "analyzer": {
        "catalog_english": {
          "type": "standard",
          "stopwords": "_english_"
        }
      }
    }
  },
  "mappings": {
    "dynamic": "strict",
    "properties": {
      "product_id":  { "type": "keyword" },
      "sku":         { "type": "keyword" },
      "name": {
        "type": "text",
        "analyzer": "catalog_english",
        "fields": {
          "keyword": { "type": "keyword", "ignore_above": 256 }
        }
      },
      "category":    { "type": "keyword" },
      "price_cents": { "type": "long" },
      "in_stock":    { "type": "boolean" },
      "attributes":  { "type": "flattened" }
    }
  }
}
```

> **Why `"dynamic": "strict"` and `"type": "flattened"` on `attributes`?**  
> Unbounded dynamic JSON keys in `product_catalog.attributes` (e.g., `attributes.voltage_12v`, `attributes.shoe_size_42`) cause **Mapping Explosion**—thousands of fields in cluster state metadata, crashing master nodes. Using `flattened` maps the entire JSONB blob as a single searchable object without exploding cluster mappings.

### 3.2 Query with `bool` (`must` + `filter`) + `search_after` in Java 21 (OpenSearch Java Client)

```java
// Searches product_catalog using BM25 on "name" + cached bitset filter + keyset cursor pagination
public SearchResponse<ProductDocument> searchProducts(
        OpenSearchClient client,
        String queryText,
        String category,
        long maxPriceCents,
        List<FieldValue> searchAfterCursor) throws IOException {

    return client.search(s -> {
        var builder = s.index("products_v2")
            .size(20)
            .query(q -> q.bool(b -> b
                // Query context: BM25 relevance scoring on analyzed text
                .must(m -> m.match(mt -> mt.field("name").query(FieldValue.of(queryText)).fuzziness("AUTO")))
                // Filter context: no scoring cost, Roaring Bitmap cached per segment
                .filter(f -> f.term(t -> t.field("category").value(FieldValue.of(category))))
                .filter(f -> f.term(t -> t.field("in_stock").value(FieldValue.of(true))))
                .filter(f -> f.range(r -> r.field("price_cents").lte(JsonData.of(maxPriceCents))))
            ))
            // Deterministic sort with unique tie-breaker required for search_after
            .sort(so -> so.score(sc -> sc.order(SortOrder.Desc)))
            .sort(so -> so.field(f -> f.field("product_id").order(SortOrder.Asc)));

        if (searchAfterCursor != null && !searchAfterCursor.isEmpty()) {
            builder.searchAfter(searchAfterCursor);
        }
        return builder;
    }, ProductDocument.class);
}
```

### 3.3 Why NOT to Use OpenSearch / Elasticsearch as a Primary Database

| Requirement | PostgreSQL 16 (Primary DB) | OpenSearch 2.x (Search Engine) | Why ES/OS Fails as Primary DB |
|-------------|----------------------------|--------------------------------|-------------------------------|
| **ACID Multi-Row Transactions** | Full snapshot/serializable ACID across tables | **None** (single-document atomic only) | Cannot atomically insert `orders` + deduct `product_catalog.stock_qty` + append `ledger_entries`. |
| **Read-After-Write Consistency** | Immediate on commit | **Near-Real-Time (`1s` refresh lag)** | A user creating an order immediately sees `404` on search unless forcing expensive `?refresh=wait_for`. |
| **High-Frequency Row Updates** | In-place / HOT tuple updates | **Delete tombstone + full reindex** | Updating `stock_qty` 500 times/sec creates massive Lucene segment churn and merge I/O stalls. |
| **Constraints & Integrity** | `UNIQUE`, `FK`, `CHECK`, `NOT NULL` | Only `_id` uniqueness | Cannot enforce `email UNIQUE` or referential integrity across entities. |
| **Data Durability & Split-Brain** | Mature WAL + synchronous quorum options | Historically vulnerable under GC pauses / misconfigured quorum | Long JVM GC pauses can drop nodes; cluster state recovery is heavier than RDBMS failover. |

---

## 4. Trade-offs & Comparisons: PostgreSQL Full-Text Search vs. OpenSearch

| Dimension | PostgreSQL `tsvector` + `GIN` | Dedicated OpenSearch 2.x |
|-----------|-------------------------------|--------------------------|
| **Operational Footprint** | **Zero extra infra** — transactional consistency with `orders` / `product_catalog` | Separate cluster, JVM heap tuning, CDC/Outbox sync pipeline |
| **Relevance & Typo Tolerance** | Basic `ts_rank` (no true BM25 out of the box, weak fuzzy/synonym ergonomics) | **Industry-grade BM25**, fuzziness, synonyms, autocomplete, vector/hybrid search |
| **Faceted Aggregations** | Slow `GROUP BY` across millions of matched rows | **Sub-50ms multi-facet aggregations** via `DocValues` + bitset caches |
| **Scale Threshold** | Great up to ~1M–10M rows with moderate query complexity | Built for 100M+ documents, high-QPS search, and heavy log/analytics workloads |

> **Rule of Thumb:** Start with PostgreSQL `tsvector` + `GIN` (or `pg_trgm`) if you just need simple admin search over <5M rows. Introduce OpenSearch when you need **BM25 ranking, typo tolerance, multi-attribute faceting, or search traffic isolation** from your OLTP database.

---

## 5. ⚠️ Gotchas

1. **Oversharding (Too Many Small Shards):** Every shard carries heap metadata, Lucene file handles, and thread-pool overhead. Creating 50 shards for a 2 GB index destroys memory and query latency. Target **10 GB – 50 GB per shard**; use **Rollover / Index Aliases** for time-series data (`orders-logs-2026-12`).
2. **Updating High-Churn Fields (`stock_qty` / `last_seen`) in Search Docs:** Syncing `stock_qty` on every single checkout causes constant delete-and-reindex segment merges. Store only a coarse `in_stock: boolean` in OpenSearch (updated only when crossing `0 ↔ >0`), and read exact `stock_qty` from PostgreSQL at checkout!
3. **Changing Mappings In-Place:** You **cannot** change an existing field's data type (e.g., `text` → `keyword`) in an existing index. Always write behind an **Index Alias** (`products_read` → `products_v1`), create `products_v2`, run `_reindex` (or replay from DB/Kafka), and atomically swap the alias with zero downtime.
4. **Unbounded JVM Heap (>32 GB):** Keep JVM heap $\le 50\%$ of host RAM and **never above ~31 GB** (compressed OOPs threshold). Leave the remaining 50%+ of RAM to the **OS Page Cache**, because Lucene relies heavily on OS file-system cache for inverted index and `DocValues` speed.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (14 YoE Framing):**  
> *"We never treat OpenSearch as a source of truth—we treat it as a **CQRS search projection** backed by PostgreSQL. Writes commit atomically to PostgreSQL + an Outbox table, Debezium/Kafka streams updates to OpenSearch using `version_type=external` for idempotency, and we exclude high-churn transactional counters like exact `stock_qty` to avoid Lucene segment merge storms. For pagination, we ban deep `from/size` past 10k and use `search_after` with a unique tie-breaker."*

- **When asked *"Why not just use Postgres LIKE or FTS?"*:** Point to **BM25 ranking**, **inverted index + `DocValues` bitset caching for multi-facet aggregations**, and **workload isolation** so complex wildcard/search queries don't exhaust OLTP buffer pool / CPU.
- **When asked *"How do you reindex with zero downtime?"*:** Explain **Index Aliases** (`products_live` → `products_v1`), dual-writing or replaying Kafka/DB snapshot into `products_v2`, verifying doc counts, and performing an atomic `/_aliases` swap.
