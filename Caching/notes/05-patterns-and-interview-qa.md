# 05 — Caching Patterns Blueprint, Outage Playbooks & Interview Q&A

> **Tracker ID:** `C-01`–`C-04` *(Capstone & Revision)*  
> **Prerequisites:** `01`–`04` (`C-01` through `C-04`)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Caffeine 3.1.x · Redis 7.4 (Lettuce 6.x) · CloudFront / RFC 9111 · PostgreSQL

---

## 1. End-to-End `catalog-service` Caching Blueprint

Bringing `C-01` through `C-04` together into a single production topology:

```text
  [ Browser ] ──(Cache-Control, ETag)──► [ CloudFront CDN + Origin Shield ]
                                                       │ (Public ProductDetail GET)
                                                       ▼
                                         [ ALB / API Gateway ]
                                                       │
  ┌────────────────────────────────────────────────────┼────────────────────────────────────┐
  │ catalog-service (N Pods · Java 21 · Spring Boot 3.4)                                    │
  │                                                    ▼                                    │
  │  [ L1 Caffeine 3.1 ] ◄──(Redis Pub/Sub or short TTL)──┐                                 │
  │   • ProductDetail (10k, 30s TTL)                      │                                 │
  │   • PriceQuote    (5k, refreshAfterWrite 2s / 5s TTL) │                                 │
  │   • Guava/Redis BloomFilter (penetration guard)       │                                 │
  │         │ L1 miss + Single-Flight coalescing          │                                 │
  │         ▼                                             │                                 │
  │  [ Lettuce 6.x (REPLICA_PREFERRED, 150ms timeout) ]   │                                 │
  └──┬───────────────────────────┬────────────────────────┼─────────────────────────────────┘
     │                           │                        │
     ▼                           ▼                        │
  ┌──────────────────────────┐  ┌──────────────────────┐  │
  │ Redis Cluster A (Cache)  │  │ Redis Cluster B      │  │
  │ • allkeys-lfu, no RDB    │  │ • volatile-ttl /     │  │
  │ • ProductDetail, Price   │  │   noeviction         │  │
  │ • InventoryBadge         │  │ • UserSession (Hash) │  │
  └──────────────────────────┘  │ • ZSET Leaderboard   │  │
                                └──────────┬───────────┘  │
                                           │ Write-Behind │
                                           ▼ (5s batch)   │
  ┌───────────────────────────────────────────────────────┴─────────────────────────────────┐
  │ PostgreSQL RDS (HikariCP + Resilience4j Bulkhead & Circuit Breaker on cache-miss path)  │
  │  └──► Debezium CDC / Outbox ──► Kafka ──► L2 Redis DEL + L1 Pub/Sub Evict               │
  └─────────────────────────────────────────────────────────────────────────────────────────┘
```

### Entity-by-Entity Decision Table

| Domain Entity | Tiers Used | Strategy (`C-01`) | TTL + Jitter (`C-02`) | Eviction / Isolation | Invalidation & Stampede Guard |
|---------------|------------|-------------------|-----------------------|----------------------|-------------------------------|
| **`ProductDetail`** | CDN + L1 + L2 | Cache-Aside | CDN `5m` (`SWR 60s`), L1 `30s`, L2 `10m + 0–60s` | L1: W-TinyLFU; L2: `allkeys-lfu` | `Update DB -> DEL L2 -> Pub/Sub L1` (or CDC); Single-Flight + Null sentinel `45s` + Bloom |
| **`PriceQuote`** | L1 + L2 *(no CDN)* | Refresh-Ahead (L1) + Cache-Aside (L2) | L1 `refreshAfterWrite 2s` / `expire 5s`, L2 `15s + 0–3s` | Dedicated hot-key L1 shield | Single-Flight + XFetch / `refreshAfterWrite`; `version` monotonic Lua write |
| **`InventoryBadge`** | L2 *(or L1 1s max)* | Cache-Aside + authoritative DB checkout check | L2 `5s + 0–1s` | `allkeys-lfu` | CDC / event-driven `DEL` on stock change; DB `SELECT ... FOR UPDATE` or atomic decrement at checkout |
| **`UserSession`** | L2 Dedicated Cluster | Direct Read/Write (`Hash`) | Sliding `30m` | **Isolated Cluster** (`noeviction` + AOF `everysec`) | Explicit logout `DEL` + TTL expiry; never share with `allkeys-*` catalog cache |
| **`FlashSaleLeaderboard`** | L2 Dedicated Cluster | Write-Behind (`ZSET` + 5s batch flush) | `24h` after sale ends | Isolated Cluster + Hybrid AOF | Coalesced `ZINCRBY` + `{saleId}` hash tag |

---

## 2. Capacity Planning & Sizing Math (Worked Example)

Interviewers frequently ask: *"How do you size Redis and Caffeine for `catalog-service`?"* Show structured back-of-the-envelope math:

**Assumptions:**
- Total catalog: **10M SKUs**; active Zipfian hot set (top 10%): **1M SKUs**.
- Average `ProductDetail` JSON payload: **2.5 KB** (+ ~150 B Redis key/object overhead ≈ **2.7 KB**).
- Peak read traffic: **50,000 RPS** across **25 `catalog-service` pods**.

**1. L2 Redis Working Set Sizing:**
- `1,000,000 hot SKUs × 2.7 KB ≈ 2.7 GB` raw data.
- Add 20% for `PriceQuote` / `InventoryBadge` / Bloom Filter / metadata → **~3.3 GB**.
- **Persistence / CoW Headroom Rule:** If AOF/RDB is enabled, keep memory <= 60% of node RAM (`3.3 GB / 0.6 ≈ 5.5 GB`). With 3x replication (or 3-shard Cluster with 1 replica each = 6 nodes), **3 shards × 4 GB usable (8 GB physical)** handles both RAM and failover comfortably.

**2. L1 Caffeine Heap Sizing (Per Pod):**
- Cache top 1% ultra-hot SKUs (`10,000 ProductDetail` + `5,000 PriceQuote`):
  - `10,000 × ~3 KB (Java object graph) + 5,000 × ~500 B ≈ 32.5 MB` per pod.
- Easily fits in a 2–4 GB JVM container heap without stressing G1GC!
- **Impact on Redis QPS:** Assuming 80% L1 hit rate on hot items, `50,000 RPS` drops to `10,000 RPS` hitting Redis (`~3,300 RPS` per Cluster shard—well under a 100k RPS/shard ceiling).

**3. PostgreSQL Fallback Bulkhead Sizing:**
- Suppose PostgreSQL RDS handles **2,500 QPS** safely with `HikariCP maximumPoolSize = 20` per pod (`25 pods × 20 = 500` total DB connections—actually cap at `10` per pod = `250` via PgBouncer/RDS Proxy).
- Wrap DB fallback in a **Resilience4j Bulkhead (`maxConcurrentCalls = 8` per pod)** + Circuit Breaker. If Redis drops and L1 misses spike, excess uncached requests fail fast with `503 Retry-After` rather than saturating PostgreSQL.

---

## 3. Production Outage Playbooks (Failure Diagnosis & Recovery)

### Scenario 1: Flash-Sale Launch Saturates One Redis Cluster Shard to 100% CPU
- **Symptoms:** `p99` latency spikes across *unrelated* keys that happen to share one Redis shard; Lettuce `RedisCommandTimeoutException`; Redis `CPU 100%` on `Node B` while `Node A` and `Node C` sit at `12%`.
- **Root Cause:** Hot Key (`PriceQuote` or `InventoryBadge` for 1 viral SKU) hashes to one slot on `Node B`.
- **Immediate Mitigation:**
  1. Enable / tighten short-TTL **L1 Caffeine** (`2–5s`) on `catalog-service` (drops Redis QPS by 95%+ immediately).
  2. Verify `ReadFrom.REPLICA_PREFERRED` is active so replicas absorb read load.
  3. For long-term extreme hot keys, implement **Key Salting** (`price:sku-1#0..#9`) across slots.

### Scenario 2: Redis Primary Crash + Cascading DB Meltdown During `BGSAVE`
- **Symptoms:** Redis primary killed by Linux OOMKiller mid-flash-sale; Sentinel/Cluster promotes replica (empty or lagging); miss wave hits PostgreSQL → HikariCP `Connection is not available` timeouts across the whole app.
- **Root Cause:** Node ran at 80% RAM; `BGSAVE` `fork()` + Copy-on-Write doubled memory usage; missing `CacheErrorHandler` or DB Bulkhead caused cascading failure.
- **Fix:**
  1. Disable RDB/AOF on pure look-aside cache clusters (or cap `maxmemory` at `55%` RAM + disable THP).
  2. Add Resilience4j Bulkhead + Circuit Breaker on DB fallback + `staleIfError` on L1/CDN.
  3. Pre-warm top 1% SKUs before scheduled flash sales.

### Scenario 3: Rolling Deploy Breaks Deserialization Across Pods
- **Symptoms:** 50% of requests return `500 SerializationException` immediately after deploying `catalog-service v2.1` alongside `v2.0`.
- **Root Cause:** Shared Redis held `JdkSerializationRedisSerializer` or `@class` typed JSON after a package/field rename.
- **Fix:**
  1. Roll back or bump key-prefix version (`catalog:v3:product:`) so v2.0 and v2.1 occupy isolated keyspaces.
  2. Standardize on Jackson JSON with `FAIL_ON_UNKNOWN_PROPERTIES = false` (or Protobuf) and **never** use Java serialization in Redis.

### Scenario 4: Midnight Analytics Job Flushes Hot Catalog Out of Cache
- **Symptoms:** At `00:15`, cache hit rate plunges from `96%` to `45%`; DB CPU spikes for 20 minutes.
- **Root Cause:** Batch job scanned 500k cold archival SKUs through the same `allkeys-lru` cache endpoint, evicting hot daytime items (LRU scan pollution).
- **Fix:**
  1. Ensure batch/reporting jobs read PostgreSQL read-replicas directly (bypass cache), or pass `cacheBypass = true`.
  2. Switch Redis `maxmemory-policy` to **`allkeys-lfu`** (and Caffeine already protects L1 via **W-TinyLFU**).

---

## 4. High-Signal Interview Q&A (14 YoE Calibration)

### Q1: When would you *NOT* add a cache?
> **🎯 Model Answer:** *"Skip caching when: (1) writes are nearly as frequent as reads (1:1 churn wastes invalidation overhead and stays cold), (2) strict linearizability is required—like payment authorization or final checkout stock reservation—where stale reads cause financial loss, or (3) the dataset is small enough that PostgreSQL's own `shared_buffers` already serves index lookups in <2 ms without distributed-cache operational complexity."*

### Q2: Why `Update DB → Delete Cache` instead of `Update DB → Update Cache`?
> **🎯 Model Answer:** *"Two reasons: first, lazy deletion avoids wasting serialization/network on keys nobody reads (cold writes). Second, under concurrent writers, `Update Cache` suffers out-of-order overwrites: Thread A commits `v1` to DB, Thread B commits `v2` to DB and writes `v2` to Redis, then Thread A wakes up and overwrites Redis with stale `v1`. Deleting the cache key makes invalidation idempotent—though a stale-reader race can still happen, which we bound with finite TTLs, monotonic version checks in Lua, or Debezium CDC."*

### Q3: How do you prevent a Cache Stampede without hurting `p99` latency?
> **🎯 Model Answer:** *"Inside a single JVM, Caffeine's `LoadingCache` or a `CompletableFuture` `inFlight` map performs single-flight coalescing so only 1 thread per pod hits Redis/DB. Across pods, we add either a short-TTL distributed lock (`SET NX PX`) with jittered waiter retries, or **Refresh-Ahead / XFetch**: Caffeine's `refreshAfterWrite` returns the valid cached value in sub-microsecond time while 1 async background thread reloads it, completely eliminating `p99` latency spikes on hot keys."*

### Q4: How do you stop attackers from bypassing your cache with random non-existent IDs?
> **🎯 Model Answer:** *"That's Cache Penetration. First, validate ID shape/syntax at the edge/controller. Second, cache explicit `NotFound` results as lightweight null sentinels with a short TTL (30–60s)—making sure never to cache transient DB timeouts as nulls! Third, for massive keyspaces under bot enumeration, place a Bloom Filter (`~12 MB` for 10M SKUs at 1% false positives) in front of Redis so guaranteed non-existent IDs fail fast with `404` without touching Redis or Postgres."*

### Q5: You have 30 pods using Caffeine L1 + Redis L2. How do you invalidate L1 cleanly?
> **🎯 Model Answer:** *"First, ask if short bounded L1 TTL (2–10s) alone satisfies the SLA—if yes, zero fan-out infra is needed. When tighter coherence is required, we publish invalidation events over Redis Pub/Sub (including `originPodId` to skip self-eviction) while keeping a 30–60s L1 TTL as a self-healing safety net since Pub/Sub drops messages on reconnects. For strict audit/financial needs, we use Debezium CDC + Kafka where each pod holds a unique consumer group, or Redis 7 `CLIENT TRACKING`."*

### Q6: What happens if you store `UserSession` and `ProductDetail` in the same Redis instance?
> **🎯 Model Answer:** *"It's a classic outage trigger. `ProductDetail` wants `allkeys-lfu` so Redis smoothly evicts cold items when `maxmemory` fills. If `UserSession` lives in the same instance, catalog traffic spikes will evict active user sessions and log customers out mid-checkout. Always isolate stateful sessions onto a separate cluster with `noeviction` + AOF persistence, distinct from expendable look-aside caches."*

### Q7: Explain how Redis stays fast on a single thread and what still breaks it.
> **🎯 Model Answer:** *"Redis keeps all structures in RAM and uses OS `epoll`/`kqueue` I/O multiplexing on a lock-free command loop (with optional Redis 6/7 `io-threads` offloading only socket read/write parsing). Because command execution is strictly sequential, any `O(N)` operation (`KEYS *`, `SMEMBERS` on a million-item set, huge Lua loops) or giant payload (`>1 MB` JSON) stalls every other request on that shard—triggering Lettuce timeouts and false Sentinel failovers."*

### Q8: Why does Redis Cluster use 16,384 hash slots, and how do you handle multi-key ops?
> **🎯 Model Answer:** *"Key routing is `CRC16(key) mod 16384`. Using 16,384 slots instead of 65,536 keeps per-node slot-allocation bitmaps in gossip heartbeats at just 2 KB instead of 8 KB. Multi-key commands (`MGET`, Lua scripts) fail with `CROSSSLOT` if keys land on different nodes, so we co-locate related keys using hash tags—like `flashsale:{saleId}:stock` and `flashsale:{saleId}:leaderboard`—carefully avoiding coarse tags that concentrate too much traffic onto one shard."*

### Q9: How do `Cache-Control: no-cache`, `no-store`, `stale-while-revalidate`, and `ETag` work together?
> **🎯 Model Answer:** *"`no-store` forbids any disk/RAM caching (for PII/auth). `no-cache` allows storing the response, but forces origin revalidation via `If-None-Match: <ETag>` before serving—returning a cheap `304 Not Modified` empty body when unchanged. For public `ProductDetail`, we pair `public, max-age=30, s-maxage=300, stale-while-revalidate=60` with versioned `ETag`s and CloudFront Origin Shield so edge PoPs serve instantaneously while revalidating asynchronously."*

### Q10: Which metrics do you alert on in production to catch cache degradation early?
> **🎯 Model Answer:** *"On the app side (Micrometer/Caffeine/Lettuce): L1/L2 **hit ratio drop** (sudden drop signals avalanche or penetration), **load-failure count** (DB fallback errors), and Lettuce **command latency `p99`** & timeout rate. On the Redis side: `used_memory / maxmemory`, **`mem_fragmentation_ratio`** (`>1.5` warns of jemalloc fragmentation; `<1.0` means OS swapping!), **`evicted_keys`** spike, replication lag, and **instantaneous ops/CPU per shard** to spot hot-key skew early."*
