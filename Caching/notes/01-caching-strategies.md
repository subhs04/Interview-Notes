# 01 — Caching Strategies & Spring Cache Internals

> **Tracker ID:** `C-01`  
> **Prerequisites:** None *(Foundation for `C-02`–`C-04`)*  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Caffeine 3.1.x · Redis 7.4 (Lettuce 6.x) · PostgreSQL

---

## 1. Concept / Mental Model

Every cache trades **storage cost and bounded staleness** for **orders-of-magnitude lower latency and database protection**:

```text
  L1 In-Process (Caffeine)   ~100 ns – 1 µs     (RAM, zero network, per-pod)
  L2 Distributed (Redis)     ~0.5 – 2 ms        (1 network hop, shared across pods)
  PostgreSQL Index Lookup    ~5 – 30 ms         (Disk/buffer pool + SQL parse + HikariCP)
  External Pricing / RPC     ~50 – 200 ms       (Cross-service + serialization + network)
```

Before picking a strategy for `catalog-service`, anchor on four workload dimensions:
1. **Read-to-Write Ratio:** `ProductDetail` is ~99:1 (cache shines); `InventoryBadge` on a hot SKU can flip 10:1 or 1:1 (caching aggressively hurts freshness).
2. **Staleness Tolerance:** Can a user tolerate a 30s-old product description? Yes. A 30s-old flash-sale `PriceQuote`? Usually no (<= 1–5s).
3. **Working Set vs. Total Dataset:** Caching the top 10% hot SKUs (Zipfian distribution) often captures 80–90% of read traffic without sizing RAM for the entire long-tail catalog.
4. **Failure / Cold-Start Behavior:** What happens to PostgreSQL connection pools if the cache restarts empty during peak load?

> **Core Mental Model:** A cache is not just a latency reducer—it is a **load shield** for your authoritative store. Choosing between Cache-Aside, Read-Through, Write-Through, Write-Behind, and Refresh-Ahead comes down to **who owns the DB interaction** (application vs. cache) and **whether reads or writes pay the synchronization cost**.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Cache-Aside (Lazy Loading)
The **application** orchestrates both the cache and the database. The cache itself is passive storage.

```text
  READ PATH (Cache-Aside)                      WRITE PATH (Cache-Aside)
  ┌─────┐   1. GET key    ┌───────┐            ┌─────┐  1. UPDATE DB   ┌────┐
  │ App │────────────────►│ Redis │            │ App │────────────────►│ DB │
  └──┬──┘   2. MISS       └───▲───┘            └──┬──┘  (commit tx)    └────┘
     │                        │                   │
     │ 3. SELECT    ┌────┐    │ 4. SET key,val    │ 2. DEL key (Invalidate!)
     └─────────────►│ DB │    │    + TTL          ▼
                    └────┘────┘                ┌───────┐
                                               │ Redis │
                                               └───────┘
```

- **Mechanics:** On read miss, app queries PostgreSQL, serializes result into Redis with a TTL, and returns it. On write, app updates PostgreSQL first and **deletes** (invalidates) the cache entry rather than overwriting it (see `02-cache-invalidation-and-pitfalls.md` for why `DEL` beats `SET` under concurrent writes).
- **Pros:** Only requested ("hot") data enters the cache; resilient to cache node failure (falls back to DB if protected by circuit breakers/rate limits); works natively with Spring `@Cacheable` + Redis.
- **Cons:** Cold cache / cache miss incurs 3 hops (cache miss → DB read → cache write); concurrent misses on a newly expired key can trigger a **cache stampede**; dual-write race conditions exist between DB commit and cache delete.

---

### 2.2 Read-Through
The **cache provider itself** owns loading from the database on a miss via a configured `CacheLoader`. Application code only talks to the cache.

```text
  ┌─────┐  1. cache.get(sku)   ┌─────────────────┐  2. On miss: loader.load(sku)  ┌────┐
  │ App │─────────────────────►│ Read-Through    │───────────────────────────────►│ DB │
  │     │◄─────────────────────│ Cache (Caffeine)│◄───────────────────────────────│    │
  └─────┘  4. Return value     └─────────────────┘  3. Store + coalesce waiters   └────┘
```

- **Mechanics:** Implemented natively in JVM via Caffeine `LoadingCache<K, V>` (or `AsyncLoadingCache<K, V>`), or via Redis Enterprise / custom proxy. Crucially, Caffeine's `LoadingCache.get(key)` **coalesces concurrent misses on the same key inside a single JVM**, blocking waiting threads while one thread runs `CacheLoader.load(key)`.
- **Pros:** Clean separation of concerns (caller is unaware of DB fallback); built-in single-flight coalescing per node in Caffeine; simplifies retry/metrics instrumentation in one loader.
- **Cons:** Still suffers first-request miss latency; in distributed setups, Redis OSS has no native DB `CacheLoader`—you build Read-Through as an application-layer wrapper or use Caffeine as L1.

---

### 2.3 Write-Through
Writes go synchronously through the cache to the database **before** returning to the caller.

```text
  ┌─────┐  1. PUT key, val  ┌───────┐  2. Sync Write  ┌────┐
  │ App │──────────────────►│ Cache │────────────────►│ DB │
  │     │◄──────────────────│       │◄────────────────│    │
  └─────┘  4. ACK           └───────┘  3. Commit      └────┘
```

- **Mechanics:** Cache updates its entry and synchronously delegates to a `CacheWriter` to persist to PostgreSQL. Often paired with **Read-Through** so the cache always reflects the latest committed state.
- **Pros:** Cache stays warm and consistent with DB for all writes routed through the cache; reads rarely miss on recently written data.
- **Cons:** **2x write latency** (cache + DB sequentially); **cache pollution** if newly written items are rarely read (e.g., archiving old catalog SKUs); does **not** magically provide cross-store atomicity (if DB fails after cache update, or cache update succeeds and DB rolls back, state diverges unless cache write happens *after* DB commit or via CDC).

---

### 2.4 Write-Behind (Write-Back)
Application writes to the cache and receives an immediate ACK. The cache asynchronously flushes dirty entries to PostgreSQL in batches.

```text
  ┌─────┐  1. PUT / ZINCRBY  ┌─────────────┐   2. Async Batch Flush (every 5s / 500 ops)  ┌────┐
  │ App │───────────────────►│ Cache/Buffer│──────────────────────────────────────────────►│ DB │
  │     │◄───────────────────│   (Redis)   │                                               │    │
  └─────┘  Immediate ACK     └─────────────┘                                               └────┘
```

- **Mechanics:** Multiple updates to the same key (`FlashSaleLeaderboard` units sold or product view counts) are **coalesced** in memory—10,000 increments collapse into 1 `UPDATE` batch to PostgreSQL. Usually backed by Redis Streams / Kafka or an append-only queue so dirty writes aren't purely in volatile JVM heap.
- **Pros:** Sub-millisecond write latency; massive DB write-amplification reduction via coalescing and batching; absorbs bursty write traffic.
- **Cons:** **Data loss window** if the cache node crashes before flushing (unacceptable for payments, orders, or hard inventory reservation); complex failure recovery (partial batch failure, out-of-order flushes); other services reading PostgreSQL directly see stale state.

---

### 2.5 Refresh-Ahead
The cache **proactively** reloads hot entries asynchronously *before* their expiration, hiding DB latency from user requests.

```text
  Timeline for a key with expireAfterWrite = 60s, refreshAfterWrite = 45s:

  t=0s (Loaded)         t=45s (Refresh eligible)                t=60s (Hard expiry)
  ├─────────────────────┼───────────────────────────────────────┼──────────────────►
                        │
        Next read at t=46s:
        1. Returns CACHED value IMMEDIATELY (zero tail-latency spike!)
        2. Triggers 1 async background reload on Executor
        3. Swaps in fresh value seamlessly (old value stays valid if reload fails!)
```

- **Mechanics:**
  - **In Caffeine (`refreshAfterWrite`):** Does *not* run a background timer on idle keys! Instead, on the first read *after* `refreshAfterWrite` elapses, Caffeine returns the current value immediately and triggers an asynchronous reload via `Executor` (coalesced so only 1 refresh runs per key). If the key goes cold, zero background DB queries are wasted.
  - **In Redis / Distributed Cache:** Implemented via a background scheduler scanning hot keys near expiry or **Probabilistic Early Expiration (XFetch)** (covered in `02-cache-invalidation-and-pitfalls.md`).
- **Pros:** Eliminates `p99` latency spikes on hot keys (`PriceQuote` during a flash sale); tolerates transient DB hiccups because stale value remains servable until `expireAfterWrite`.
- **Cons:** Slightly increases DB read QPS for keys accessed right inside the refresh window; risks serving slightly older data until async refresh completes.

---

### 2.6 Spring Cache Abstraction Internals (`@Cacheable`, `@CachePut`, `@CacheEvict`)
Spring Boot's `spring-boot-starter-cache` wraps beans with **AOP proxies** (`CacheInterceptor` / `CacheAspectSupport`) around `CacheManager` (e.g., `CaffeineCacheManager` or `RedisCacheManager`).

- **`@Cacheable(cacheNames = "product-details", key = "#productId", sync = true)`:**
  - Checks `Cache.get(key)`. On hit, skips method execution entirely.
  - `sync = true` uses `Cache.get(key, Callable<T>)`: in **Caffeine**, guarantees single-flight coalescing per JVM; in **Spring Data Redis**, acquires a local JVM `synchronized` lock per cache/key (only coalesces within *one* pod, **not** across pods!).
  - `condition` is evaluated *before* method invocation (decides whether to consult cache at all). `unless` is evaluated *after* method execution using `#result` (decides whether to skip writing the result, e.g., `unless = "#result == null"`).
- **`@CachePut(cacheNames = "product-details", key = "#result.productId()")`:**
  - **Always** executes the method and writes the return value to cache. Used on updates—though **prefer `@CacheEvict`** over `@CachePut` for DB writes under concurrency (see Gotchas).
- **`@CacheEvict(cacheNames = "product-details", key = "#productId")`:**
  - By default (`beforeInvocation = false`), evicts **only after** the method returns normally without throwing an exception.
  - Setting `allEntries = true` clears the entire cache region (translates to `Redis` `KEYS`/pattern scan + `DEL` in Spring Data Redis—dangerous on huge Redis keyspaces!).

---

## 3. Practical Code / Config Example (`catalog-service`)

### 3.1 Domain Models (Java 21 Records)

```java
package com.example.catalog.domain;

import java.time.Instant;
import java.util.Map;

public record ProductDetail(
        String productId,
        String sku,
        String title,
        String description,
        Map<String, String> attributes,
        Instant updatedAt,
        long version
) {}

public record PriceQuote(
        String productId,
        long basePriceCents,
        long flashDiscountCents,
        long effectivePriceCents,
        String currency,
        Instant quoteExpiresAt,
        long version
) {}

public record InventoryBadge(
        String sku,
        int availableQty,
        StockStatus status
) {
    public enum StockStatus { IN_STOCK, LOW_STOCK, SOLD_OUT }
}
```

### 3.2 Caffeine Read-Through + Refresh-Ahead (`PriceQuote` L1 Cache)

```java
package com.example.catalog.cache;

import com.example.catalog.domain.PriceQuote;
import com.example.catalog.pricing.PricingClient;
import com.github.benmanes.caffeine.cache.Caffeine;
import com.github.benmanes.caffeine.cache.LoadingCache;
import org.springframework.stereotype.Component;

import java.time.Duration;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

@Component
public class PriceQuoteLocalCache {

    private final LoadingCache<String, PriceQuote> quoteCache;

    // Dedicated virtual-thread executor so refreshAfterWrite never starves ForkJoinPool.commonPool()
    private static final ExecutorService REFRESH_EXECUTOR =
            Executors.newVirtualThreadPerTaskExecutor();

    public PriceQuoteLocalCache(PricingClient pricingClient) {
        this.quoteCache = Caffeine.newBuilder()
                .maximumSize(20_000)
                // Proactively refresh asynchronously on first read after 3s (zero tail-latency spike)
                .refreshAfterWrite(Duration.ofSeconds(3))
                // Hard safety ceiling: never serve a quote older than 10s if upstream fails
                .expireAfterWrite(Duration.ofSeconds(10))
                .executor(REFRESH_EXECUTOR)
                .recordStats() // Expose hitRate/evictionCount to Micrometer/Prometheus
                .build(pricingClient::fetchLatestQuote);
    }

    public PriceQuote getQuote(String productId) {
        // Coalesces concurrent misses per JVM automatically
        return quoteCache.get(productId);
    }

    public void invalidate(String productId) {
        quoteCache.invalidate(productId);
    }
}
```

### 3.3 Spring Cache Configuration & Cache-Aside Service (`ProductDetail`)

```java
package com.example.catalog.config;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.cache.annotation.EnableCaching;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.cache.RedisCacheManager;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext.SerializationPair;

import java.time.Duration;
import java.util.Map;
import java.util.concurrent.ThreadLocalRandom;

@Configuration
@EnableCaching
public class CacheConfig {

    @Bean
    public RedisCacheManager redisCacheManager(
            RedisConnectionFactory connectionFactory,
            ObjectMapper objectMapper
    ) {
        var jsonSerializer = new GenericJackson2JsonRedisSerializer(objectMapper);

        RedisCacheConfiguration defaults = RedisCacheConfiguration.defaultCacheConfig()
                // Add per-region TTL; avoid caching null silently unless explicitly intended
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .prefixCacheNameWith("catalog:v1:")
                .serializeValuesWith(SerializationPair.fromSerializer(jsonSerializer));

        // Per-cache-name TTL overrides matching staleness SLAs
        Map<String, RedisCacheConfiguration> perRegionConfig = Map.of(
                "product-details", defaults.entryTtl(jittered(Duration.ofMinutes(15))),
                "inventory-badges", defaults.entryTtl(Duration.ofSeconds(10))
        );

        return RedisCacheManager.builder(connectionFactory)
                .cacheDefaults(defaults)
                .withInitialCacheConfigurations(perRegionConfig)
                // Critical: defer cache puts/evicts until surrounding Spring @Transactional commits!
                .transactionAware()
                .build();
    }

    private Duration jittered(Duration base) {
        long extraSeconds = ThreadLocalRandom.current().nextLong(0, 60);
        return base.plusSeconds(extraSeconds);
    }
}
```

```java
package com.example.catalog.service;

import com.example.catalog.domain.ProductDetail;
import com.example.catalog.repository.ProductRepository;
import org.springframework.cache.annotation.CacheEvict;
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class ProductCatalogService {

    private final ProductRepository productRepository;

    public ProductCatalogService(ProductRepository productRepository) {
        this.productRepository = productRepository;
    }

    // Read path: Cache-Aside with per-pod single-flight (sync = true)
    // Note: sync = true cannot be combined with 'unless' in Spring Cache
    @Cacheable(cacheNames = "product-details", key = "#productId", sync = true)
    @Transactional(readOnly = true)
    public ProductDetail getProductDetail(String productId) {
        return productRepository.findDetailById(productId)
                .orElseThrow(() -> new ProductNotFoundException(productId));
    }

    // Write path: Update PostgreSQL inside @Transactional, then evict cache AFTER commit
    // (requires .transactionAware() on RedisCacheManager so rollback never evicts/corrupts)
    @Transactional
    @CacheEvict(cacheNames = "product-details", key = "#updated.productId()")
    public ProductDetail updateProductDetail(ProductDetail updated) {
        return productRepository.saveDetail(updated);
    }
}
```

### 3.4 Write-Behind Sketch (`FlashSaleLeaderboard` Units Sold)

```java
package com.example.catalog.flashsale;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.scheduling.annotation.Scheduled;
import org.springframework.stereotype.Service;

import java.util.Set;

@Service
public class FlashSaleCounterService {

    private final StringRedisTemplate redis;
    private final FlashSaleAnalyticsRepository analyticsRepo;

    public FlashSaleCounterService(StringRedisTemplate redis, FlashSaleAnalyticsRepository analyticsRepo) {
        this.redis = redis;
        this.analyticsRepo = analyticsRepo;
    }

    // Hot write path: O(log N) atomic increment in Redis Sorted Set, zero DB lock contention
    public void recordSaleUnits(String saleId, String productId, int qty) {
        redis.opsForZSet().incrementScore("flashsale:leaderboard:" + saleId, productId, qty);
        redis.opsForSet().add("flashsale:dirty-sales", saleId);
    }

    // Write-Behind async batch flush: coalesces thousands of increments into 1 batch upsert
    @Scheduled(fixedDelay = 5_000)
    public void flushLeaderboardSnapshots() {
        Set<String> dirtySales = redis.opsForSet().members("flashsale:dirty-sales");
        if (dirtySales == null || dirtySales.isEmpty()) return;

        for (String saleId : dirtySales) {
            var topItems = redis.opsForZSet().reverseRangeWithScores("flashsale:leaderboard:" + saleId, 0, -1);
            if (topItems != null && !topItems.isEmpty()) {
                analyticsRepo.batchUpsertCounts(saleId, topItems);
            }
            redis.opsForSet().remove("flashsale:dirty-sales", saleId);
        }
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Caching Strategies Decision Matrix

| Strategy | Read Latency (Hit / Miss) | Write Latency | Consistency | Data Loss Risk | Cache Pollution | Best `catalog-service` Fit |
|----------|---------------------------|---------------|-------------|----------------|-----------------|----------------------------|
| **Cache-Aside** | Fast / 3 hops (miss + DB + set) | Normal (DB + `DEL`) | Eventual (race window unless versioned/CDC) | None (DB is source of truth) | **Low** (only read keys cached) | `ProductDetail` |
| **Read-Through** | Fast / 2 hops (delegated) + coalesced | N/A (pair w/ Write-Through or evict) | Eventual | None | **Low** | `ProductDetail` / `PriceQuote` (Caffeine) |
| **Write-Through** | Fast / Rare misses on recent writes | **Slow** (Cache + DB sync) | Strong (for single-writer path) | Low (if DB commits) | **High** (cold writes cached) | Read-heavy config/catalog written via single service |
| **Write-Behind** | Fast | **Fastest** (cache only, coalesced) | Weak / Eventual | **Yes** (unflushed window on crash) | Medium | `FlashSaleLeaderboard`, view counters |
| **Refresh-Ahead** | **Fastest `p99`** (async background reload) | N/A (read-side optimization) | Bounded staleness | None | **Low** (refreshes active keys only) | Hot `PriceQuote` during flash sales |

### 4.2 Spring `@Cacheable` vs. Manual `RedisTemplate`

| Criterion | Spring Cache (`@Cacheable` / `RedisCacheManager`) | Manual `StringRedisTemplate` / `Lettuce` |
|-----------|---------------------------------------------------|------------------------------------------|
| **Boilerplate** | Minimal; declarative annotations | Explicit serialization, TTL, key logic |
| **Fine-Grained Control** | Weak (no pipelining, `MGET`, Lua, `ZSET`, probabilistic TTL, or null sentinel + TTL differentiation) | Full control (Lua scripts, `MGET` batching, dynamic TTL per entity) |
| **Failure Fallback** | Throws `RedisConnectionFailureException` unless custom `CacheErrorHandler` is registered | Explicit try/catch + Resilience4j circuit breaker fallback to DB |
| **Recommendation** | Simple CRUD / `ProductDetail` L1 or L2 regions | Hot-path `PriceQuote`, `InventoryBadge`, `UserSession`, `ZSET` leaderboards |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Spring `@Cacheable` Self-Invocation & Proxy Ordering Trap:**  
> Calling `this.getProductDetail(id)` from another method in the same bean bypasses the Spring AOP proxy completely—the cache is silently ignored. Worse, if `@Cacheable` and `@Transactional` share a method, proxy order matters: by default both share `Ordered.LOWEST_PRECEDENCE`, meaning an evict can execute *before* the DB transaction commits (allowing another thread to read old uncommitted DB state and repopulate stale data!). Always enable `.transactionAware()` on `RedisCacheManager` (or evict via `TransactionSynchronizationManager.registerSynchronization` / CDC after commit).

> **⚠️ Gotcha 2 — `@CacheEvict(allEntries = true)` on Redis:**  
> In Caffeine, `allEntries = true` is an O(1)/in-memory clear. In Spring Data Redis, `allEntries = true` runs `KEYS <prefix>*` (or `SCAN`) followed by bulk `DEL`. On a Redis cluster with millions of keys, `KEYS *` **freezes the single-threaded Redis event loop** and triggers health-check failovers. Never use `allEntries = true` in Redis production; use versioned key prefixes (`catalog:v2:...`) or individual key evictions.

> **⚠️ Gotcha 3 — `CacheErrorHandler` Missing on Redis Outage:**  
> By default, if Redis times out or disconnects, `@Cacheable` propagates `RedisConnectionFailureException` and **fails the entire HTTP 200 request**—turning a cache outage into a full API outage! Register a custom `SimpleCacheErrorHandler` (logging + metrics + circuit breaker) so cache read/write errors gracefully degrade, while protecting PostgreSQL with a bulkhead/rate limiter.

> **⚠️ Gotcha 4 — `Caffeine.refreshAfterWrite` Using `ForkJoinPool.commonPool()`:**  
> By default, Caffeine runs async refreshes on `ForkJoinPool.commonPool()`. If `PricingClient` does blocking I/O and stalls, it starves every parallel stream and `CompletableFuture` in the JVM. Always pass a dedicated bounded/virtual-thread `.executor(...)`. Also remember: `refreshAfterWrite` only triggers **on a subsequent read**; if `expireAfterWrite` is not also set, stale values could linger indefinitely on cold keys if upstream fails.

> **⚠️ Gotcha 5 — `@Cacheable(sync = true)` Disables `unless` and Only Locks Locally:**  
> In Spring Cache, `sync = true` cannot be combined with `unless` (Spring rejects it at startup), and exceptions thrown inside the method are **not cached**. Moreover, with `RedisCacheManager`, `sync = true` only synchronizes threads inside **one JVM pod**—50 Kubernetes pods will still issue 50 concurrent DB queries on a cold miss.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Framing Strategy Selection (14 YoE Phrasing):**  
> *"We don't pick one caching strategy globally—we match it per domain entity. For `ProductDetail` (99:1 read/write, eventual consistency OK), we use Cache-Aside with DB-update + cache-delete. For hot `PriceQuote` objects where cache-miss tail latency would breach SLOs during a flash sale, we add L1 Caffeine `LoadingCache` with `refreshAfterWrite` (Refresh-Ahead). We reserve Write-Behind strictly for non-authoritative high-churn counters like `FlashSaleLeaderboard`, never for financial state or hard inventory."*

> **🎯 Interview Tip 2 — Addressing `Write-Through` Consistency Myths:**  
> *"A common trap is assuming Write-Through makes Cache + DB atomic. Without 2PC (which defeats caching performance), a crash between writing Redis and committing PostgreSQL leaves them inconsistent. In production microservices, if strong consistency between DB commit and cache state matters, commit to PostgreSQL first and drive cache invalidation via Transactional Outbox / Debezium CDC rather than relying on dual-writes."*

> **🎯 Interview Tip 3 — Defending Spring Cache vs. Explicit Redis:**  
> *"Spring `@Cacheable` is great for clean CRUD reads, provided you configure `.transactionAware()`, a non-blocking `CacheErrorHandler`, and watch out for self-invocation. Once you need `MGET` batching, Lua atomic checks, probabilistic early expiration, or Redis data structures like `ZSET`, drop down to `StringRedisTemplate` / Lettuce directly."*
