# Caching & Performance — Topic Roadmap

> **Folder:** `Caching/`  
> **Tracker IDs:** `C-01` through `C-04`  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — caching topologies, consistency & invalidation mechanics, multi-tier L1/L2/CDN architectures, Redis internals, and failure-mode mitigation under high concurrency.

---

## 1. Pinned Versions & Reference Stack

All Java examples, Spring configurations, client setups, and HTTP/Redis mechanics in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Records, `CompletableFuture`, virtual threads awareness, thread-safe coalescing |
| **Spring Boot / Spring Cache** | Spring Boot 3.4.x | `@Cacheable`, `@CachePut`, `@CacheEvict`, `CacheManager`, `Spring Data Redis` |
| **L1 In-Process Cache** | Caffeine 3.1.x | W-TinyLFU eviction, `LoadingCache`, `AsyncLoadingCache`, `refreshAfterWrite`, `recordStats` |
| **L2 Distributed Cache** | Redis 7.4 (Lettuce 6.x) | Non-blocking Netty client, pipelining, Lua scripts, Sorted Sets, Streams, RDB/AOF, Sentinel/Cluster |
| **Edge / HTTP Caching** | CloudFront / HTTP RFC 9111 | `Cache-Control`, `ETag`, `If-None-Match`, `Vary`, `stale-while-revalidate`, origin shield |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **C-01 — Caching Strategies:** Cache-Aside (Lazy Loading), Read-Through, Write-Through, Write-Behind (Write-Back), and Refresh-Ahead; read/write latency profiles, consistency & data-loss trade-offs, and Spring Cache abstraction (`@Cacheable`, `@CachePut`, `@CacheEvict`) internals and proxy traps.
- **C-02 — Cache Invalidation & Pitfalls:** TTL + jitter, Eviction policies (`LRU`, `LFU`, `W-TinyLFU`, Redis `maxmemory-policy`), Cache Stampede / Thundering Herd (Single-Flight request coalescing, distributed locking, Probabilistic Early Expiration / XFetch), Cache Penetration (Null-sentinel caching, Bloom filters), Cache Avalanche, Hot Keys (L1 local cache, key salting, `CLIENT TRACKING`), and Dual-Write DB + Cache race conditions (`Update DB -> Delete Cache`, delayed double-delete, versioned keys, CDC / Pub-Sub invalidation).
- **C-03 — Caching Tiers & Tools (Caffeine, Redis, HTTP & CDN):** Multi-tier L1 (Caffeine) + L2 (Redis) architecture, invalidation fan-out (Redis Pub/Sub vs Kafka/CDC), serialization trade-offs (Jackson JSON vs Protobuf/Kryo) & schema evolution across rolling deploys, Spring `RedisCacheManager` / `Lettuce` pooling, and HTTP RFC 9111 / CloudFront edge caching (`Cache-Control`, `ETag`, `Vary`, origin shield, cache poisoning).

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **C-04 — Redis Internals & Data Structures:** Single-threaded I/O multiplexing event loop (and why `KEYS *` / large Lua scripts stall everything), Core data structures (`String`, `Hash`, `List`, `Set`, `Sorted Set / ZSET`, `Stream`, `HyperLogLog`, `Bitmap`) & underlying encodings (`listpack`, `skiplist`, `intset`), Persistence (`RDB` fork + Copy-on-Write vs `AOF` `everysec` + rewrite), Replication, **Sentinel** vs **Redis Cluster** (16384 hash slots, hash tags `{saleId}`, failover & split-brain `min-replicas-to-write`).

### ⛔ Explicitly Out of Scope
- Hibernate First-Level & Second-Level Cache (`L2C` / JCache regions) internals *(covered in `Spring/Spring JPA/` — `D-04`)*
- PostgreSQL shared buffers, OS page cache, and B-Tree index caching *(covered in `Databases/` — `D-03`)*
- AWS CloudFront Terraform/CloudFormation provisioning & VPC security groups *(covered in `Cloud/` — `CL-01`, `CL-06`)*
- Generic distributed locking theory / Redlock critique in depth *(covered in `Microservices/` — `MS-05`; only cache-stampede lock usage is covered here)*

---

## 3. Shared Domain Model

Every Java snippet, Redis keyspace design, HTTP header example, and failure-mode playbook in `Caching/notes/` uses the **High-Traffic E-Commerce Product Catalog & Flash-Sale Pricing (`catalog-service`)** domain:

```text
  Clients / Edge (CloudFront / HTTP RFC 9111)
         │  GET /api/v1/products/{productId}  (Cache-Control, ETag)
         ▼
  ┌─────────────────────────────────────────────────────────────────────┐
  │ catalog-service (Spring Boot 3.4 · N Pods · Caffeine 3.1 L1 Cache)  │
  │                                                                     │
  │  • ProductDetail        (Read-heavy 99:1, L1 + L2, eventual OK)     │
  │  • PriceQuote           (Volatile flash-sale pricing, tight TTL)    │
  │  • InventoryBadge       (High-churn stock status, stampede-prone)   │
  │  • UserSession          (Stateful session, must NOT be evicted)     │
  │  • FlashSaleLeaderboard (Real-time top-N units sold via ZSET)       │
  └──────────┬──────────────────────────────┬───────────────────────────┘
             │ L2 Distributed Cache         │ Source of Truth
             ▼                              ▼
  ┌─────────────────────┐        ┌─────────────────────┐
  │   Redis 7.4 Cluster │        │  PostgreSQL (RDS)   │
  │  (Lettuce Client)   │        │  products, prices,  │
  │  + Pub/Sub / Streams│        │  inventory tables   │
  └─────────────────────┘        └─────────────────────┘
```

**Core Domain Models & Cache Characteristics:**
1. `ProductDetail` (`productId`, `sku`, `title`, `description`, `attributes`, `updatedAt`, `version`) — 99:1 read/write ratio, medium payload (~2–4 KB), tolerates short eventual consistency (30s–5m), ideal for CDN + L1 Caffeine + L2 Redis.
2. `PriceQuote` (`productId`, `basePriceCents`, `flashDiscountCents`, `effectivePriceCents`, `currency`, `quoteExpiresAt`, `version`) — hot during flash sales, strict staleness SLA (<= 5s), classic **Hot Key** and **Stampede** target.
3. `InventoryBadge` (`sku`, `availableQty`, `status`: `IN_STOCK | LOW_STOCK | SOLD_OUT`) — high write churn; stale reads hurt UX (`SOLD_OUT` shown late), authoritatively enforced at checkout DB transaction.
4. `UserSession` (`sessionId`, `userId`, `tier`, `cartId`, `expiresAt`) — stateful Redis `Hash` / `String` with TTL; requires `volatile-*` or isolated Redis instance so catalog pressure never evicts active sessions.
5. `FlashSaleLeaderboard` (`saleId`, `productId`, `unitsSold`) — real-time top-N ranking backed by Redis `Sorted Set` (`ZINCRBY` / `ZREVRANGE`) + write-behind periodic persistence.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `C-01` | `notes/01-caching-strategies.md` | Cache-Aside, Read-Through, Write-Through, Write-Behind, Refresh-Ahead, Spring Cache (`@Cacheable`, `@CachePut`, `@CacheEvict`) internals | None | 🔴 Must-Know | Drafted |
| 02 | `C-02` | `notes/02-cache-invalidation-and-pitfalls.md` | TTL + Jitter, LRU/LFU/W-TinyLFU, Stampede (Single-Flight, XFetch), Penetration (Null/Bloom), Avalanche, Hot Keys, Dual-Write Races & CDC/Pub-Sub | `01` | 🔴 Must-Know | Drafted |
| 03 | `C-03` | `notes/03-caching-tiers-caffeine-redis-http-cdn.md` | L1 Caffeine + L2 Redis Multi-Tier, Invalidation Fan-out, Serialization & Rolling Deploys, Lettuce Pooling, HTTP RFC 9111 & CloudFront CDN | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `C-04` | `notes/04-redis-internals-and-data-structures.md` | Redis 7.4 Single-Threaded Event Loop, Data Structures & Encodings, RDB vs AOF Persistence, Replication, Sentinel vs Cluster Hash Slots | `02`, `03` | 🟡 Good-to-Have | Not Started |
| 05 | `C-01`–`C-04` | `notes/05-patterns-and-interview-qa.md` | End-to-end `catalog-service` caching blueprint, failure-mode playbooks, capacity math & 14 YoE interview Q&A | `01`–`04` | 🔴 Must-Know | Not Started |
