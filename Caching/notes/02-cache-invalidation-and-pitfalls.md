# 02 — Cache Invalidation, Eviction & Production Pitfalls

> **Tracker ID:** `C-02`  
> **Prerequisites:** `01-caching-strategies.md` (`C-01`)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Caffeine 3.1.x · Redis 7.4 (Lettuce 6.x) · PostgreSQL

---

## 1. Concept / Mental Model

At 50,000 RPS during a flash sale, a cache is no longer just a performance optimization—it is the **load-bearing wall** between internet traffic and PostgreSQL (which might saturate at 2,000 QPS). When invalidation, eviction, or key distribution fails, the cache becomes a **traffic amplifier** that sends a synchronized wave of misses straight into your database connection pool.

Every production caching incident falls into one of six failure modes:
1. **Stale / Corrupted State:** Dual-write race conditions (`Update DB` vs `Update/Delete Cache`).
2. **Synchronized Misses:** **Cache Stampede** (single hot key expires) or **Cache Avalanche** (thousands of keys expire / shard dies).
3. **Bypassing the Cache:** **Cache Penetration** (requests for keys that do not exist in DB).
4. **Skewed Load:** **Hot Keys** saturating a single Redis shard or CPU core.
5. **Wrong Eviction:** Evicting `UserSession` keys or hot catalog items due to scan pollution (`LRU`) or shared Redis policy misconfiguration.

> **Core Mental Model:** Healthy caching assumes two invariants: **(1) Bounded staleness** (even if an invalidation event is dropped, TTL eventually heals it) and **(2) Bounded miss concurrency** (no matter how many clients request a missing or expired key, at most *one* or *a throttled few* reach PostgreSQL).

---

## 2. How It Works (Internals & Mechanics)

### 2.1 TTL + Jitter & Expiration Internals
- **How Redis Expires Keys:**
  1. **Passive (Lazy) Expiration:** Checked only when a client accesses the key; if `now > expireAt`, Redis deletes it and returns `nil`.
  2. **Active (Periodic) Expiration:** Roughly 10 times per second, Redis samples 20 random keys with TTLs, deletes expired ones, and repeats if >25% were expired. *(Important: Expired keys can still occupy RAM briefly until sampled or read!)*
- **Why Fixed TTL Causes Synchronized Spikes:** If a batch job warms 100,000 `ProductDetail` keys at `00:00:00` with `TTL = 3600s`, all 100,000 keys expire simultaneously at `01:00:00`.
- **Fix — TTL Jitter:** Always add randomized jitter (`baseTtl + random(0, 10–20% of baseTtl)`), smoothing re-warm traffic across time.

---

### 2.2 Eviction Policies: `LRU` vs. `LFU` vs. `W-TinyLFU`
When cache memory hits `maxmemory` (Redis) or `maximumSize` (Caffeine), an eviction algorithm decides which entry dies:

1. **LRU (Least Recently Used):** HashMap + Doubly-Linked List (`O(1)`).
   - *Flaw — Scan Pollution:* A midnight analytics job reading 50,000 cold catalog SKUs once flushes your hot flash-sale items out of a fixed-size cache.
2. **LFU (Least Frequently Used):** Tracks access frequency.
   - *Flaw — Historical Bias / Aging:* Yesterday's flash-sale product accumulated 10M hits and stays pinned forever, blocking today's new launch unless frequency decays over time (Redis LFU uses a 8-bit **Morris counter** with `lfu-decay-time`!).
3. **W-TinyLFU (Window TinyLFU — Caffeine 3.1.x Default):** Combines recency and frequency with tiny memory overhead:
   ```text
     New Entry ──► [ Window Cache (1% LRU) ]
                         │ (evicted from window)
                         ▼
               ┌───────────────────┐
               │ TinyLFU Admission │◄── 4-bit Count-Min Sketch (approx frequency,
               │  freq(candidate)  │    periodically halved for aging/decay!)
               │   > freq(victim)? │
               └────┬─────────┬────┘
                 Yes│         │No (drop candidate — scan resistance!)
                    ▼         ▼
       [ Main Cache: 20% Probation (SLRU) ──► 80% Protected (SLRU) ]
   ```
   - **Why Caffeine Wins:** Immune to one-hit-wonder scans (admission filter rejects low-frequency entrants before they pollute the 80% Protected space) and avoids pointer-heavy LFU linked lists.
4. **Redis `maxmemory-policy` (Approximated Sampling):** Redis does *not* maintain a global exact LRU/LFU list across millions of keys (too much RAM). Instead, it samples `maxmemory-samples` (default `5`) random keys and evicts the worst among them:
   - `allkeys-lru` / `allkeys-lfu`: Evicts any key (best for pure caches).
   - `volatile-lru` / `volatile-lfu` / `volatile-ttl`: Evicts *only* keys with a TTL set (protects non-TTL config keys, though **never** mix `UserSession` with catalog cache on one Redis if `allkeys-*` is enabled!).
   - `noeviction`: Returns `OOM command not allowed` error on writes (used for stateful queues/sessions, dangerous for pure caches).

---

### 2.3 Cache Stampede (Thundering Herd)
A single ultra-hot key (`PriceQuote` for a flagship SKU) expires or gets evicted. Instantly, 5,000 concurrent threads miss Redis and slam PostgreSQL simultaneously.

```text
  WITHOUT STAMPEDE PROTECTION                  WITH SINGLE-FLIGHT + XFETCH
  5,000 reqs ─► Redis MISS ─► 5,000 DB calls   5,000 reqs ─► 1 flight (local/dist lock) ─► 1 DB call
                               (DB melts!)                 └─► 4,999 wait or read stale
```

**Three Production Mitigations:**
1. **Single-Flight (Request Coalescing):**
   - **In-JVM:** Caffeine `LoadingCache.get(key)` or `CompletableFuture` coalescing map ensures only **1 thread per pod** queries Redis/DB for a given key.
   - **Cross-Pod (Distributed Mutex):** `SET lock:price:prod-1 <uuid> NX PX 3000`. Winner queries DB and populates Redis; losers wait/jitter-sleep (`20–50 ms`) and re-read Redis (or fall back to DB if lock times out).
2. **Probabilistic Early Expiration (XFetch Algorithm):** Each reader checks whether to proactively recompute *before* hard TTL expiry using:
   $$\text{now} - \Delta \cdot \beta \cdot \ln(\text{rand}(0, 1)) \ge \text{expiry}$$
   where $\Delta$ is the time the last DB computation took, and $\beta \ge 1$ tunes aggressiveness. As `now` approaches `expiry` (and for expensive queries with larger $\Delta$), one lucky thread probabilistically triggers an early refresh while all others still read the valid cached value!
3. **Never Expire / Background Refresh (Logical TTL):** Store `{ data, softExpireAt }` inside Redis with a long physical TTL (e.g., `24h`). When `now > softExpireAt`, readers still return the stale payload immediately while triggering 1 async refresh.

---

### 2.4 Cache Penetration
Requests target keys that **do not exist in PostgreSQL** (e.g., deleted SKUs, crawler bots hitting `/products/invalid-99999`, or ID enumeration attacks). Every request misses Redis and hits PostgreSQL.

**Mitigations:**
1. **Null-Value (Sentinel) Caching:** Cache a lightweight sentinel (`"__NULL__"`) with a **short TTL (`30–60s`)**.
   - *Rule:* Only cache genuine `NotFound` results—**never** cache transient DB timeouts or `5xx` errors!
2. **Bloom Filter Gatekeeper:** A compact bit-array probabilistic structure (`Guava BloomFilter` in-JVM or RedisBloom `BF.EXISTS`) containing all valid `productId`s:
   - Returns **"definitely NOT in DB"** (100% accurate—zero false negatives) → reject immediately with `404` without touching Redis or PostgreSQL.
   - Returns **"probably in DB"** (tunable false-positive rate, e.g., `1%` needs ~9.6 bits per item → 10M SKUs fit in ~12 MB RAM!).
   - *Limitation:* Standard Bloom filters don't support deletes cleanly (use periodic background rebuilds or Counting/Cuckoo filters if SKUs are deleted frequently).
3. **Edge Input Validation:** Reject malformed IDs (non-UUID/SKU pattern) at the API Gateway / Spring Controller before any cache lookup.

---

### 2.5 Cache Avalanche
Thousands of keys expire at the same time, **or** a Redis cluster shard crashes—causing a massive flood of cache misses that cascades into PostgreSQL OOM/connection-pool exhaustion.

**Mitigations (Defense-in-Depth):**
1. **TTL Jitter** on every key so expirations are spread uniformly.
2. **L1 Caffeine + L2 Redis Multi-Tier:** If Redis stalls, L1 Caffeine continues serving hot items for seconds/minutes.
3. **Circuit Breaker + Bulkhead + Rate Limiter (Resilience4j) on DB Fallback:** Cap concurrent DB miss queries (e.g., max 50 concurrent catalog fallback threads); shed excess traffic with `503 Retry-After` rather than letting PostgreSQL collapse for the entire platform.
4. **Redis HA (Sentinel / Multi-AZ Cluster) + Warm-up:** Pre-warm top 1% hot SKUs before flash-sale start.

---

### 2.6 Hot Keys (Celebrity / Flash-Sale SKU)
Even if Redis handles 100k ops/sec per shard, **one** key hashes to **one** Redis Cluster slot on **one** primary node (single-threaded command execution). A viral flash-sale SKU receiving 300k RPS saturates that shard's CPU or NIC, stalling unrelated keys on the same shard.

**Mitigations:**
1. **L1 In-Process Caffeine Cache (Highest Leverage):** Caching `PriceQuote` locally in each of 50 Spring Boot pods with even a **2-second TTL** cuts Redis traffic by 99%+ (from 300k RPS down to `50 pods / 2s = 25 RPS`!).
2. **Key Salting / Read Replicas:** Split `price:sku-1` into `price:sku-1#0` ... `price:sku-1#9` across 10 shards; readers pick a random suffix. *(Trade-off: writes/invalidations must fan out to all 10 keys.)*
3. **Redis 7 `CLIENT TRACKING` (Server-Assisted Client Caching):** Lettuce/Redis notifies connected clients only when a tracked key changes, allowing safe local caching without polling.

---

### 2.7 Dual-Write Race Conditions & Reliable Invalidation
Why naive cache synchronization breaks under concurrent traffic:

```text
  BAD 1: Update DB ──► Update Cache          BAD 2: Delete Cache ──► Update DB
  T1: UPDATE DB (price=$80)                  T1 (Writer): DEL cache
  T2: UPDATE DB (price=$70)                  T2 (Reader): MISS ─► SELECT DB ($100)
  T2: SET cache ($70)                        T1 (Writer): UPDATE DB ($80), COMMIT
  T1: SET cache ($80)  ◄── STALE OVERWRITE!  T2 (Reader): SET cache ($100) ◄── STALE!
```

**Why `Update DB -> Delete Cache` (Cache-Aside Invalidation) Is the Baseline—and Its Edge Case:**
- Deleting instead of setting avoids Thread T1 overwriting Thread T2's newer value.
- *Remaining tiny race:* Reader misses cache while DB still has `$100` → Writer updates DB to `$80` and deletes cache → slow Reader finally runs `SET cache ($100)`.
- **Production Fixes:**
  1. **Delayed Double-Delete:** `Update DB` → `DEL cache` → async wait (`200–500 ms`) → `DEL cache` again (catches slow in-flight readers, though heuristic).
  2. **Versioned / Monotonic Writes (Lua CAS):** Include `version` (or `updatedAt`) in the DB row and Redis payload; a Lua script only writes to Redis if `incoming.version > existing.version` (or key missing).
  3. **CDC (Debezium PostgreSQL WAL) → Kafka / Redis Pub/Sub:** Zero application dual-write! PostgreSQL commits, Debezium streams the committed change in order, and a consumer deletes L2 Redis + broadcasts invalidation to L1 Caffeine pods.

---

## 3. Practical Code / Config Example (`catalog-service`)

### 3.1 Stampede-Safe, Penetration-Guarded `ProductDetail` Lookup (Java 21 + Lettuce + Caffeine)

```java
package com.example.catalog.cache;

import com.example.catalog.domain.ProductDetail;
import com.example.catalog.repository.ProductRepository;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import com.google.common.hash.BloomFilter;
import com.google.common.hash.Funnels;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Component;

import java.nio.charset.StandardCharsets;
import java.time.Duration;
import java.util.Optional;
import java.util.UUID;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.ThreadLocalRandom;

@Component
public class ResilientProductCache {

    private static final String NULL_SENTINEL = "__NULL__";
    private static final Duration L1_TTL = Duration.ofSeconds(15);
    private static final Duration L2_BASE_TTL = Duration.ofMinutes(10);
    private static final Duration NULL_TTL = Duration.ofSeconds(45);

    private final Cache<String, Optional<ProductDetail>> l1Cache;
    private final ConcurrentHashMap<String, CompletableFuture<Optional<ProductDetail>>> inFlight = new ConcurrentHashMap<>();
    private final StringRedisTemplate redis;
    private final ProductRepository repository;
    private final ObjectMapper mapper;
    private final BloomFilter<String> validProductBloom;

    public ResilientProductCache(StringRedisTemplate redis, ProductRepository repository, ObjectMapper mapper) {
        this.redis = redis;
        this.repository = repository;
        this.mapper = mapper;
        this.l1Cache = Caffeine.newBuilder()
                .maximumSize(50_000)
                .expireAfterWrite(L1_TTL) // Short L1 TTL bounds skew if Pub/Sub msg is dropped
                .recordStats()
                .build();
        // Sized for 1M SKUs at 1% false-positive rate (~1.2 MB heap); refreshed on catalog sync
        this.validProductBloom = BloomFilter.create(Funnels.stringFunnel(StandardCharsets.UTF_8), 1_000_000, 0.01);
    }

    public Optional<ProductDetail> getProduct(String productId) {
        // 1. Penetration Guard: reject definitively absent IDs in ~100ns without hitting Redis or DB
        if (!validProductBloom.mightContain(productId)) {
            return Optional.empty();
        }

        // 2. L1 Caffeine Lookup (defends against Hot Keys & Redis latency)
        Optional<ProductDetail> l1Hit = l1Cache.getIfPresent(productId);
        if (l1Hit != null) {
            return l1Hit;
        }

        // 3. Per-JVM Single-Flight Coalescing (defends against Stampede within pod)
        CompletableFuture<Optional<ProductDetail>> future = inFlight.computeIfAbsent(productId, id ->
                CompletableFuture.supplyAsync(() -> loadFromL2OrDb(id))
                        .whenComplete((res, ex) -> inFlight.remove(id))
        );
        return future.join();
    }

    private Optional<ProductDetail> loadFromL2OrDb(String productId) {
        String key = "catalog:v1:product:" + productId;
        String raw = redis.opsForValue().get(key);

        if (NULL_SENTINEL.equals(raw)) {
            l1Cache.put(productId, Optional.empty());
            return Optional.empty();
        }
        if (raw != null) {
            ProductDetail detail = deserialize(raw);
            l1Cache.put(productId, Optional.of(detail));
            return Optional.of(detail);
        }

        // 4. Cross-Pod Distributed Mutex (defends PostgreSQL on L2 miss)
        String lockKey = "lock:product:" + productId;
        String lockToken = UUID.randomUUID().toString();
        Boolean acquired = redis.opsForValue().setIfAbsent(lockKey, lockToken, Duration.ofSeconds(3));

        if (Boolean.TRUE.equals(acquired)) {
            try {
                // Double-check L2 in case another pod just populated it
                String recheck = redis.opsForValue().get(key);
                if (recheck != null && !NULL_SENTINEL.equals(recheck)) {
                    ProductDetail detail = deserialize(recheck);
                    l1Cache.put(productId, Optional.of(detail));
                    return Optional.of(detail);
                }

                Optional<ProductDetail> fromDb = repository.findDetailById(productId);
                if (fromDb.isPresent()) {
                    // Add TTL jitter (0..120s) to prevent Cache Avalanche
                    Duration ttl = L2_BASE_TTL.plusSeconds(ThreadLocalRandom.current().nextLong(0, 120));
                    redis.opsForValue().set(key, serialize(fromDb.get()), ttl);
                } else {
                    // Cache genuine NotFound briefly; NEVER cache DB exceptions!
                    redis.opsForValue().set(key, NULL_SENTINEL, NULL_TTL);
                }
                l1Cache.put(productId, fromDb);
                return fromDb;
            } finally {
                releaseLockSafely(lockKey, lockToken);
            }
        }

        // Loser thread: brief backoff + re-read L2 (never pile directly onto DB!)
        sleepQuietly(35);
        String retried = redis.opsForValue().get(key);
        if (retried != null && !NULL_SENTINEL.equals(retried)) {
            ProductDetail detail = deserialize(retried);
            l1Cache.put(productId, Optional.of(detail));
            return Optional.of(detail);
        }
        return repository.findDetailById(productId); // Bounded fallback (wrap with Resilience4j Bulkhead)
    }

    // Invalidation hook invoked by Redis Pub/Sub or Kafka CDC consumer
    public void evictLocal(String productId) {
        l1Cache.invalidate(productId);
    }

    private void releaseLockSafely(String lockKey, String lockToken) {
        // Atomic Lua compare-and-delete so an expired lock never deletes another pod's lock
        String lua = """
                if redis.call('get', KEYS[1]) == ARGV[1] then
                    return redis.call('del', KEYS[1])
                else
                    return 0
                end
                """;
        redis.execute(
                new org.springframework.data.redis.core.script.DefaultRedisScript<>(lua, Long.class),
                java.util.List.of(lockKey),
                lockToken
        );
    }

    private String serialize(ProductDetail detail) { /* ObjectMapper writeValueAsString */ return ""; }
    private ProductDetail deserialize(String json) { /* ObjectMapper readValue */ return null; }
    private void sleepQuietly(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

### 3.2 Race-Safe Monotonic Cache Write (Lua Script)

```lua
-- KEYS[1] = "catalog:v1:product:prod-123"
-- ARGV[1] = new JSON payload
-- ARGV[2] = new version (e.g., 42)
-- ARGV[3] = TTL in seconds
local current = redis.call('GET', KEYS[1])
if current then
    local decoded = cjson.decode(current)
    if tonumber(decoded.version) >= tonumber(ARGV[2]) then
        return 0 -- Ignore stale write!
    end
end
redis.call('SET', KEYS[1], ARGV[1], 'EX', tonumber(ARGV[3]))
return 1
```

---

## 4. Trade-offs & Comparisons

### 4.1 Failure Modes & Mitigation Playbook

| Pitfall | Trigger / Root Cause | Blast Radius | Primary Mitigation | Trade-Off / Cost |
|---------|----------------------|--------------|--------------------|------------------|
| **Cache Stampede** | Single hot key expires under high concurrency | DB CPU spike / thread exhaustion | Single-flight coalescing + XFetch / `refreshAfterWrite` | Slightly more complex read path / brief lock contention |
| **Cache Penetration** | Repeated queries for non-existent keys | 100% miss rate hits DB directly | Null sentinel (short TTL) + Bloom Filter + input validation | Bloom filter rebuild needed on deletes; ~1% false positives |
| **Cache Avalanche** | Synchronized TTL expiry or Redis shard failure | Full DB collapse / cascading 503s | TTL jitter + L1/L2 tiers + Resilience4j bulkhead/circuit breaker | Excess traffic shed with 503 instead of crashing DB |
| **Hot Key** | Extreme Zipfian skew (flash sale on 1 SKU) | Single Redis shard CPU/NIC saturation | L1 Caffeine (2–15s TTL) or Key Salting (`#0..#N`) | L1 adds short staleness; Salting multiplies write fan-out |
| **Dual-Write Race** | Concurrent DB writes + cache `SET`/`DEL` interleaving | Silent permanent stale data until TTL | `Update DB -> DEL Cache` + Versioned CAS / Debezium CDC | CDC adds Kafka/Debezium infra complexity |

### 4.2 Eviction Policy Comparison

| Algorithm | Scan Resistance | Aging / Freshness | Memory Overhead | Used By |
|-----------|-----------------|-------------------|-----------------|---------|
| **LRU** | Poor (batch scans evict hot items) | Good (recency-driven) | Doubly-linked list pointers (~16B/entry) | Redis (`allkeys-lru` approx) |
| **LFU** | Good | Poor without decay | Frequency counters + decay timer | Redis (`allkeys-lfu` Morris counter) |
| **W-TinyLFU** | **Excellent** (admission filter blocks scans) | **Excellent** (periodic halving) | **Lowest** (~8B Count-Min Sketch) | **Caffeine 3.1.x (default)** |
| **FIFO** | Poor | N/A | Minimal | Simple ring buffers |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Mixing `UserSession` and Catalog Cache in One Redis with `allkeys-lru`:**  
> If `UserSession` (stateful auth) shares a Redis instance configured with `maxmemory-policy allkeys-lru` alongside `ProductDetail`, a catalog traffic spike can **evict active user sessions**, randomly logging out paying customers mid-checkout! Isolate stateful sessions onto a dedicated Redis cluster with `noeviction` (or `volatile-ttl` only for expendable keys), separate from pure `allkeys-lfu` look-aside caches.

> **⚠️ Gotcha 2 — Caching Transient DB Errors as Null Sentinels:**  
> If `repository.findDetailById(id)` throws a `QueryTimeoutException` and a careless catch block returns `Optional.empty()` into the null-sentinel cache, you have just **cached an outage** for 45 seconds across every pod even after PostgreSQL recovers. Only cache explicit `Empty` / `NotFound`; always rethrow infrastructure errors.

> **⚠️ Gotcha 3 — Redis `Pub/Sub` Invalidation Is Fire-and-Forget:**  
> Redis `PUBLISH` / `SUBSCRIBE` has **no persistence and no replay**. If a `catalog-service` pod temporarily reconnects during a rolling deploy or network blip, it misses the invalidation message and serves stale L1 Caffeine data until `expireAfterWrite` fires. Always pair L1 Caffeine + Pub/Sub with a **short bounded L1 TTL (e.g., 5–30s)**, or consume invalidations from a durable **Kafka / Redis Stream** offset.

> **⚠️ Gotcha 4 — Unsafe Distributed Lock Release (`DEL` Without Ownership Check):**  
> Never call `redis.delete(lockKey)` in a `finally` block without verifying `lockToken` via a Lua script. If Pod A stalls in a GC pause longer than the 3s lock TTL, Redis auto-expires the lock and Pod B acquires it; when Pod A wakes up and calls blind `DEL`, it deletes **Pod B's active lock**, allowing Pod C to enter concurrently!

> **⚠️ Gotcha 5 — `inFlight.computeIfAbsent` Map Leaks & Deadlocks:**  
> In Java single-flight coalescing, always remove the key in `.whenComplete((res, ex) -> inFlight.remove(id))` (not `thenRun`, which skips on exceptions!). Also avoid calling `inFlight.computeIfAbsent` *recursively* for another key inside the mapping function on the same thread—`ConcurrentHashMap` locks buckets and throws `IllegalStateException: Recursive update` or deadlocks.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Distinguishing the "Big Three" Failure Modes Crisp & Fast:**  
> *"Interviewer shorthand: **Penetration** = missing keys bypassing cache (fix: Bloom Filter + short null sentinel). **Stampede** = one hot key expiring and causing a concurrent DB pile-up (fix: single-flight + XFetch / `refreshAfterWrite`). **Avalanche** = mass expiration or Redis node outage collapsing the DB (fix: TTL jitter + L1/L2 tiers + DB bulkhead/circuit breaker)."*

> **🎯 Interview Tip 2 — Answering "How Do You Keep DB and Cache Consistent?":**  
> *"Start with `Update DB -> Delete Cache` rather than `Update Cache` to eliminate out-of-order overwrites, and always attach a finite TTL as an eventual-consistency safety net. If stale-reader races or multi-pod L1 caches are critical—such as flash-sale `PriceQuote`—move invalidation out of the request thread: let PostgreSQL commit normally and have Debezium CDC stream the committed change to invalidate Redis L2 and broadcast L1 evictions."*

> **🎯 Interview Tip 3 — Defending W-TinyLFU & L1 Caching for Hot Keys:**  
> *"For hot keys in a Redis Cluster, adding horizontal Redis shards doesn't help because one key hashes to one slot on one primary. The cleanest lever is a short-TTL Caffeine L1 cache (using W-TinyLFU for scan resistance)—even a 2-second L1 TTL drops L2 Redis QPS by 99%+ during a flash sale."*
