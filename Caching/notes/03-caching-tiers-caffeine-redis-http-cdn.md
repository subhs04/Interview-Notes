# 03 — Caching Tiers: Caffeine L1, Redis L2, HTTP & CDN

> **Tracker ID:** `C-03`  
> **Prerequisites:** `01-caching-strategies.md` (`C-01`), `02-cache-invalidation-and-pitfalls.md` (`C-02`)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Caffeine 3.1.x · Redis 7.4 (Lettuce 6.x) · HTTP RFC 9111 / CloudFront

---

## 1. Concept / Mental Model

No single cache layer solves every problem. A well-architected `catalog-service` places caches in a **latency-and-blast-radius pyramid**, intercepting reads as close to the user as consistency permits:

```text
  [ Browser ]         ~0 ms (local disk/RAM, single user)
       │  Cache-Control: max-age=30, stale-while-revalidate=60
       ▼
  [ CloudFront CDN ]  ~5–20 ms (edge PoP + Origin Shield, shared public reads)
       │  Miss / s-maxage expired / Conditional GET (If-None-Match: ETag)
       ▼
  [ L1 Caffeine ]     ~100 ns – 1 µs (per-pod JVM heap, zero network, hot-key shield)
       │  Miss / local TTL expired
       ▼
  [ L2 Redis ]        ~0.5 – 2 ms (shared across all pods, network hop)
       │  Miss / invalidated
       ▼
  [ PostgreSQL RDS ]  ~5 – 30 ms (authoritative source of truth, limited connections)
```

- **Edge / Browser & CDN:** Eliminates traffic before it even reaches your Kubernetes cluster or AWS ALB. Ideal for public, cacheable `ProductDetail` JSON and images.
- **L1 In-Process (Caffeine):** Eliminates network serialization and protects L2 Redis from **Hot Key** saturation (`PriceQuote` during a flash sale), at the cost of per-pod memory and weaker cross-pod coherence.
- **L2 Distributed (Redis):** Gives all `N` application pods a **shared warm working set** so pod restarts/autoscaling don't slam PostgreSQL, and isolates stateful `UserSession` or `FlashSaleLeaderboard` data.

> **Core Mental Model:** Every outer tier trades **tighter consistency** for **massive throughput and blast-radius reduction**. Your architecture job is matching each entity (`ProductDetail`, `PriceQuote`, `InventoryBadge`, `UserSession`) to the outermost tier whose staleness contract it can safely tolerate—and engineering clean invalidation & serialization boundaries between tiers.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Multi-Tier L1 (Caffeine) + L2 (Redis) Coherence

When `catalog-service` runs across 30 Kubernetes pods, each pod holds its own Caffeine L1 heap cache in front of shared Redis L2:

```text
  Pod A (Updates PriceQuote)
    │ 1. UPDATE PostgreSQL (commit tx)
    │ 2. DEL catalog:v1:price:sku-1 (L2 Redis)
    │ 3. PUBLISH catalog:evict "price:sku-1" (with originPodId="pod-a")
    ▼
  ┌───────────────────────────────────────────────────────────┐
  │ Redis Pub/Sub (or Kafka / Debezium CDC)                   │
  └──────┬──────────────────────┬──────────────────────┬──────┘
         │                      │                      │
         ▼                      ▼                      ▼
     [ Pod A ]              [ Pod B ]              [ Pod C ]
   (ignore self-echo     L1.invalidate(key)     L1.invalidate(key)
    or local evict)
```

**Read Path (`L1 → L2 → DB`):**
1. Check L1 Caffeine (`~100 ns`). On hit, return immediately—zero network I/O, zero JSON deserialization.
2. On L1 miss, check L2 Redis (`~1 ms`). On hit, deserialize and populate L1 (with a **shorter** L1 TTL than L2!), then return.
3. On L2 miss, acquire single-flight / coalesce in-JVM (or distributed lock for expensive queries), query PostgreSQL, populate L2 (with TTL + jitter) and L1, then return.

**Coherence Mechanisms (Keeping 30 Pods Synchronized):**
1. **Short Bounded L1 TTL Only (Simplest):** E.g., L1 TTL = `5s`, L2 TTL = `5m`. Zero invalidation fan-out infrastructure; worst-case cross-pod staleness is `5s`. Great for `ProductDetail` or `PriceQuote` when 2–5s staleness is acceptable.
2. **Redis Pub/Sub Invalidation Fan-Out:** Writer deletes L2 key and `PUBLISH`es `{key, originPodId}` to an invalidation channel; every pod's subscriber calls `caffeineCache.invalidate(key)`.
   - *Limitation:* Fire-and-forget! If a pod disconnects briefly during a network blip, it misses the message. **Always keep a finite L1 TTL** (e.g., `30–60s`) as a self-healing ceiling.
3. **Redis 7 `CLIENT TRACKING` (Server-Assisted Client Caching):** Lettuce opens a tracking connection (default opt-in mode or `BCAST` prefix mode). Redis records which keys a pod read and pushes an invalidation message automatically if *any* client modifies that key—even via CLI or another service.
4. **Debezium CDC + Kafka Broadcast:** Database commit streams to Kafka; a consumer group where **each pod has a unique `group.id`** (`catalog-l1-${POD_NAME}`) receives every invalidation reliably. Highest reliability, highest infra complexity.

---

### 2.2 Serialization & Schema Evolution Across Rolling Deploys

Redis stores bytes, not Java objects. Choosing the wrong serializer causes hidden CPU spikes or **rolling-deployment crashes**:

1. **Never use `JdkSerializationRedisSerializer` (Spring's default in raw `RedisTemplate`):**
   - Bloated binary payload (class descriptors + metadata).
   - Tightly coupled to `serialVersionUID` and package names—renaming a field or moving a package causes `InvalidClassException` / `ClassCastException` during rolling deploys when Pod v1 and Pod v2 share Redis.
   - Zero human inspectability in `redis-cli`.
2. **Jackson JSON (`GenericJackson2JsonRedisSerializer` vs Typed `Jackson2JsonRedisSerializer`):**
   - `GenericJackson2JsonRedisSerializer` embeds `@class: "com.acme.catalog.ProductDetail"` inside JSON—refactoring package names breaks deserialization!
   - Prefer **typed `ObjectMapper` per entity** (or explicit `StringRedisSerializer` + typed `ObjectMapper` with `FAIL_ON_UNKNOWN_PROPERTIES = false`).
3. **Protobuf / Kryo / Snappy Compression:**
   - Protobuf gives compact payloads (3–5x smaller than JSON), fast parsing, and forward/backward compatibility via field tags—ideal when Redis memory or network bandwidth is the bottleneck.
4. **Rolling Deploy Rule — Versioned Key Prefixes:**
   - If you make a breaking schema change (e.g., changing `price` from `Double` to `BigDecimal` or `long cents`), bump the key namespace: `catalog:v1:product:{id}` → `catalog:v2:product:{id}`. Old pods read/write `v1`, new pods read/write `v2` cleanly with zero poison-pill deserialization errors; `v1` keys expire naturally via TTL.

---

### 2.3 Spring Data Redis & Lettuce 6.x Connection Internals

A classic Java misconception carried over from **Jedis** (blocking, thread-unsafe, requires a connection pool) to **Lettuce** (Netty non-blocking multiplexed I/O):

```text
  JEDIS (Legacy Blocking I/O)              LETTUCE 6.x (Netty Multiplexed)
  Thread 1 ──► [ Pool Conn 1 ]             Thread 1 ─┐
  Thread 2 ──► [ Pool Conn 2 ]             Thread 2 ─┼──► [ 1 Shared Netty TCP Conn ] ──► Redis
  Thread N ──► [ Pool Conn N ]             Thread N ─┘    (EventLoop pipelines commands)
```

- **Default Behavior (`shareNativeConnection = true`):** All application threads share **a single persistent TCP connection** multiplexed over Netty. Because Redis executes commands single-threadedly on one core anyway, adding 50 connections per pod for standard `GET`/`SET` commands adds TCP/TLS overhead without increasing Redis throughput!
- **When You *DO* Need Lettuce Pooling (`spring.data.redis.lettuce.pool.enabled=true`):**
  - Blocking commands (`BLPOP`, `BRPOP`, `XREAD BLOCK`) — they monopolize the shared connection and stall every other thread!
  - `MULTI` / `EXEC` transactions or `SELECT <db>` state changes.
  - Dedicated Pub/Sub connections (Lettuce automatically separates Pub/Sub connections, though explicit pool sizing helps under heavy dynamic subscriptions).
- **Cluster Topology Refresh & Read Scaling:**
  - Always enable **adaptive topology refresh** in Lettuce for Redis Cluster/ElastiCache so failover or resharding updates slot maps immediately (`MOVED` triggers refresh).
  - Configure `ReadFrom.REPLICA_PREFERRED` when eventual consistency (`~milliseconds` replication lag) is acceptable on read-heavy `ProductDetail` workloads, offloading primary CPU.

---

### 2.4 HTTP Caching (RFC 9111) & CDN Edge Architecture

HTTP caching turns browsers and CDN Points of Presence (PoPs) into an outer caching layer driven purely by response headers:

```text
  Browser ──► CloudFront Edge PoP (500+ global) ──► Origin Shield (1 regional) ──► ALB ──► catalog-service
```

**1. `Cache-Control` Directives (Precedence: `s-maxage` overrides `max-age` for shared CDN caches):**
- `public` vs `private`: `public` allows CDN/shared proxies to store the response (`ProductDetail`); `private` restricts caching strictly to the user's browser (`UserSession` / personalized cart).
- `no-store`: **Do not persist anywhere** (neither disk nor memory). Mandatory for sensitive PII, auth tokens, payment responses.
- `no-cache`: **Misleading name!** The cache *may* store the response, **but MUST revalidate** with the origin (`If-None-Match` / `If-Modified-Since`) before serving it. Great when you want freshness guaranteed with `304 Not Modified` bandwidth savings.
- `max-age=30, s-maxage=300`: Browser caches for 30s; CloudFront CDN caches for 300s.
- `stale-while-revalidate=60`: If the cached response expired within the last 60s, CDN/browser serves the **stale response immediately** (0ms origin wait) while revalidating asynchronously in the background—HTTP's version of Refresh-Ahead!
- `stale-if-error=300`: Serves stale cached data for up to 5 minutes if `catalog-service` returns `500/502/503/504`.

**2. Conditional Requests (`ETag` & `304 Not Modified`):**
- Origin returns `ETag: "prod-123-v42"` (or weak `W/"prod-123-v42"` when byte-for-byte identity isn't required, e.g., gzip differences).
- Client/CDN sends `If-None-Match: "prod-123-v42"` upon expiry.
- If `ProductDetail.version == 42`, Spring returns `304 Not Modified` with **empty body**—saving serialization and egress bandwidth.

**3. `Vary` Header & Cache Key Design:**
- Tells the CDN which **request headers** must become part of the cache key alongside URI + query string.
- `Vary: Accept-Encoding, Accept-Language` creates separate cache buckets for `gzip`/`br` and `en-US`/`fr-FR`.
- **Origin Shield:** Without an Origin Shield, 200 global CloudFront Edge PoPs experiencing a simultaneous miss on a new `ProductDetail` send **200 requests** to your ALB. An Origin Shield adds one regional consolidation layer between Edge PoPs and your origin, collapsing 200 edge misses into **1 origin request** (CDN-level single-flight!).

---

## 3. Practical Code & Config Examples

### 3.1 Multi-Tier L1 (Caffeine) + L2 (Redis) + Pub/Sub Invalidation (`catalog-service`)

```java
package com.acme.catalog.cache;

import com.acme.catalog.model.ProductDetail;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.github.benmanes.caffeine.cache.Cache;
import com.github.benmanes.caffeine.cache.Caffeine;
import io.micrometer.core.instrument.MeterRegistry;
import io.micrometer.core.instrument.binder.cache.CaffeineCacheMetrics;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.data.redis.connection.Message;
import org.springframework.data.redis.connection.MessageListener;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.stereotype.Service;

import java.time.Duration;
import java.util.Optional;
import java.util.concurrent.ThreadLocalRandom;

@Service
public class TwoLevelProductCache implements MessageListener {

    private static final String KEY_PREFIX = "catalog:v2:product:";
    public static final String EVICT_CHANNEL = "catalog:l1-evict";

    private final Cache<String, ProductDetail> l1Cache;
    private final StringRedisTemplate redis;
    private final ObjectMapper objectMapper;
    private final ProductRepository db;
    private final String podId;

    public TwoLevelProductCache(
            StringRedisTemplate redis,
            ObjectMapper objectMapper,
            ProductRepository db,
            MeterRegistry meterRegistry,
            @Value("${HOSTNAME:local-pod}") String podId) {
        this.redis = redis;
        this.objectMapper = objectMapper;
        this.db = db;
        this.podId = podId;

        // L1 TTL (30s) is intentionally MUCH shorter than L2 TTL (10m)
        // so missed Pub/Sub messages self-heal quickly.
        this.l1Cache = Caffeine.newBuilder()
                .maximumSize(10_000)
                .expireAfterWrite(Duration.ofSeconds(30))
                .recordStats()
                .build();

        // Expose hit/miss/eviction metrics to Prometheus/Grafana
        CaffeineCacheMetrics.monitor(meterRegistry, l1Cache, "catalog.l1.product");
    }

    public Optional<ProductDetail> getProduct(String productId) {
        // 1. L1 Caffeine Lookup (~100 ns)
        ProductDetail local = l1Cache.getIfPresent(productId);
        if (local != null) {
            return Optional.of(local);
        }

        // 2. L2 Redis Lookup (~1 ms)
        String redisKey = KEY_PREFIX + productId;
        String json = redis.opsForValue().get(redisKey);
        if (json != null) {
            ProductDetail detail = readJson(json);
            l1Cache.put(productId, detail);
            return Optional.of(detail);
        }

        // 3. DB Fallback (in prod: wrap with single-flight + Resilience4j bulkhead!)
        Optional<ProductDetail> fromDb = db.findDetailById(productId);
        fromDb.ifPresent(detail -> {
            long jitterSec = ThreadLocalRandom.current().nextLong(0, 60);
            redis.opsForValue().set(redisKey, writeJson(detail), Duration.ofSeconds(600 + jitterSec));
            l1Cache.put(productId, detail);
        });
        return fromDb;
    }

    public void updateProduct(ProductDetail updated) {
        // Update DB first, then invalidate L2 and fan out L1 eviction
        db.save(updated);
        String productId = updated.productId();
        redis.delete(KEY_PREFIX + productId);
        l1Cache.invalidate(productId);

        // Include podId so the originating pod skips redundant double-eviction
        redis.convertAndSend(EVICT_CHANNEL, podId + "|" + productId);
    }

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String payload = new String(message.getBody());
        int sep = payload.indexOf('|');
        if (sep <= 0) return;

        String originPod = payload.substring(0, sep);
        String productId = payload.substring(sep + 1);
        if (!podId.equals(originPod)) {
            l1Cache.invalidate(productId);
        }
    }

    private String writeJson(ProductDetail detail) { /* objectMapper.writeValueAsString */ return ""; }
    private ProductDetail readJson(String json) { /* objectMapper.readValue */ return null; }
}
```

### 3.2 Spring Boot 3.4 Lettuce Cluster Topology + Read Replica & Jackson Config

```java
package com.acme.catalog.config;

import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.datatype.jsr310.JavaTimeModule;
import io.lettuce.core.ReadFrom;
import io.lettuce.core.cluster.ClusterClientOptions;
import io.lettuce.core.cluster.ClusterTopologyRefreshOptions;
import org.springframework.boot.autoconfigure.data.redis.LettuceClientConfigurationBuilderCustomizer;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.listener.ChannelTopic;
import org.springframework.data.redis.listener.RedisMessageListenerContainer;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.RedisSerializationContext.SerializationPair;

import java.time.Duration;

@Configuration
public class RedisCacheConfig {

    @Bean
    public LettuceClientConfigurationBuilderCustomizer lettuceCustomizer() {
        ClusterTopologyRefreshOptions topologyRefresh = ClusterTopologyRefreshOptions.builder()
                .enablePeriodicRefresh(Duration.ofMinutes(5))
                .enableAllAdaptiveRefreshTriggers() // Refresh immediately on MOVED / ASK / disconnect
                .build();

        return builder -> builder
                .commandTimeout(Duration.ofMillis(150)) // Fail fast; never hang request threads
                .readFrom(ReadFrom.REPLICA_PREFERRED)   // Scale reads across replicas; fallback to primary
                .clientOptions(ClusterClientOptions.builder()
                        .topologyRefreshOptions(topologyRefresh)
                        .build());
    }

    @Bean
    public RedisCacheConfiguration defaultRedisCacheConfig() {
        ObjectMapper mapper = new ObjectMapper()
                .registerModule(new JavaTimeModule())
                // Critical for rolling deploys when new fields are added before old pods drain
                .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);

        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .serializeValuesWith(SerializationPair.fromSerializer(
                        new GenericJackson2JsonRedisSerializer(mapper)));
    }

    @Bean
    public RedisMessageListenerContainer evictListenerContainer(
            RedisConnectionFactory factory,
            com.acme.catalog.cache.TwoLevelProductCache listener) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(factory);
        container.addMessageListener(
                listener,
                ChannelTopic.of(com.acme.catalog.cache.TwoLevelProductCache.EVICT_CHANNEL));
        return container;
    }
}
```

### 3.3 Spring MVC HTTP Caching (`Cache-Control`, `ETag`, `Vary`)

```java
package com.acme.catalog.api;

import com.acme.catalog.cache.TwoLevelProductCache;
import com.acme.catalog.model.ProductDetail;
import org.springframework.http.CacheControl;
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.context.request.WebRequest;

import java.time.Duration;
import java.util.concurrent.TimeUnit;

@RestController
@RequestMapping("/api/v1/products")
public class ProductController {

    private final TwoLevelProductCache productCache;

    public ProductController(TwoLevelProductCache productCache) {
        this.productCache = productCache;
    }

    @GetMapping("/{productId}")
    public ResponseEntity<ProductDetail> getProduct(
            @PathVariable String productId,
            WebRequest request) {

        ProductDetail detail = productCache.getProduct(productId)
                .orElseThrow(() -> new ProductNotFoundException(productId));

        String eTag = "\"" + productId + "-v" + detail.version() + "\"";

        // Evaluates If-None-Match automatically; returns 304 Not Modified with empty body if matched
        if (request.checkNotModified(eTag)) {
            return ResponseEntity.status(304)
                    .cacheControl(buildCatalogCacheControl())
                    .eTag(eTag)
                    .build();
        }

        return ResponseEntity.ok()
                .cacheControl(buildCatalogCacheControl())
                .eTag(eTag)
                .varyBy("Accept-Encoding", "Accept-Language")
                .body(detail);
    }

    private CacheControl buildCatalogCacheControl() {
        // Browser: 30s | CDN (s-maxage): 5m | Serve stale 60s while refreshing async; 5m if origin is down
        return CacheControl.maxAge(30, TimeUnit.SECONDS)
                .cachePublic()
                .sMaxAge(Duration.ofMinutes(5))
                .staleWhileRevalidate(Duration.ofSeconds(60))
                .staleIfError(Duration.ofMinutes(5));
    }
}
```

*(Note: For global static ETag hashing on response bodies when you don't have a domain `version` field, Spring Boot offers `ShallowEtagHeaderFilter`—it saves **network bandwidth**, though the controller still executes to compute the MD5 hash, unlike explicit `detail.version()` check above.)*

---

## 4. Trade-offs & Comparisons

### 4.1 Multi-Tier Caching Layer Comparison

| Tier | Latency | Scope | Capacity | Consistency | Best Used For (`catalog-service`) |
|------|---------|-------|----------|-------------|-----------------------------------|
| **Browser** | `~0 ms` | Single user | MBs | Hard to purge remotely | Static assets, short `max-age=30s` product views |
| **CDN (CloudFront)** | `~5–20 ms` | Global PoPs + Origin Shield | TBs | Explicit purge API (seconds) or TTL | Public `ProductDetail`, catalog images |
| **L1 Caffeine** | `~100 ns` | Single JVM pod | 100s MBs (JVM heap) | Per-pod (needs Pub/Sub or short TTL) | Hot `PriceQuote` shield, ultra-hot `ProductDetail` |
| **L2 Redis** | `~0.5–2 ms` | Shared across all pods | GBs–TBs | Central delete/update | Shared `ProductDetail`, `UserSession`, `ZSET` leaderboard |

### 4.2 L1 Invalidation Fan-Out Options

| Mechanism | Reliability | Infra Overhead | Cross-Pod Staleness | Best Fit |
|-----------|-------------|----------------|---------------------|----------|
| **Short Bounded L1 TTL (2–10s)** | High (self-healing) | **Zero** | `<= L1 TTL` | `PriceQuote` hot-key shield |
| **Redis Pub/Sub + Bounded L1 TTL** | Medium (misses if pod drops) | Low (uses existing Redis) | Sub-100 ms normal; `<= L1 TTL` worst case | `ProductDetail` L1+L2 |
| **Redis 7 `CLIENT TRACKING`** | High (server pushes all key edits) | Low-Med (tracking memory on Redis) | Sub-100 ms | Multi-writer apps without manual `PUBLISH` |
| **Debezium CDC + Kafka** | **Highest** (durable replayable log) | High (Kafka + Connect) | Sub-second even across restarts | Financial/compliance-sensitive catalog sync |

### 4.3 HTTP `Cache-Control` Directives Cheat Sheet

| Directive | Stored by Browser? | Stored by CDN? | Revalidates Before Serving? | Use Case |
|-----------|-------------------|------------------|-----------------------------|----------|
| `public, max-age=30, s-maxage=300` | Yes (30s) | Yes (300s) | No (until TTL expires) | Public `ProductDetail` |
| `private, max-age=60` | Yes (60s) | **No** | No | User-specific preferences |
| `no-cache` | Yes | Yes (if `public`) | **Yes (`If-None-Match`)** | Fast consistency via `304` |
| `no-store` | **No** | **No** | N/A (never stored) | `UserSession`, checkout, PII |
| `stale-while-revalidate=60` | Yes | Yes | Async in background | Zero-latency refresh on edge |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — `Cache-Control: no-cache` Does NOT Mean "Don't Cache":**  
> A frequent security audit bug: developers put `Cache-Control: no-cache` on sensitive endpoints thinking browsers/proxies won't store the payload. Wrong—`no-cache` allows storing the response on disk and only requires revalidation! Always use **`Cache-Control: no-store`** for PII, auth responses, and checkout data.

> **⚠️ Gotcha 2 — `Vary: *` or `Vary: User-Agent` Destroys CDN Hit Ratios:**  
> Adding `Vary: User-Agent` or `Vary: Cookie` fragments your CloudFront cache into thousands of distinct keys per URL (every Chrome/Safari minor version or unique session cookie creates a cache miss). On public `ProductDetail` APIs, strip cookies/auth headers at the CDN cache policy and keep `Vary` strictly to `Accept-Encoding` (and `Accept-Language` if localized).

> **⚠️ Gotcha 3 — Web Cache Poisoning via Unkeyed Headers:**  
> If `catalog-service` generates hypermedia/pagination links using `X-Forwarded-Host` or `X-Original-URL`, and CloudFront does **not** include that header in its cache key, an attacker can send `GET /api/v1/products/sku-1` with `X-Forwarded-Host: evil.com`, causing CloudFront to cache and serve poisoned links to every user! Whitelist allowed `Host` headers and never trust unkeyed forwarding headers in cached responses.

> **⚠️ Gotcha 4 — Lettuce `shareNativeConnection=true` + Blocking Commands:**  
> Lettuce's shared Netty connection flies for `GET`/`SET`/`HGETALL`. But if a background worker on the same `RedisConnectionFactory` calls a blocking command (`BLPOP`) or `MULTI` without enabling `commons-pool2` (or creating a dedicated connection), it locks/corrupts the shared pipeline for unrelated HTTP threads.

> **⚠️ Gotcha 5 — Unbounded L1 Caffeine Heap Sizing Causes GC Pauses / OOM:**  
> Unlike Redis (off-JVM), Caffeine lives inside your JVM heap. Caching 500,000 `ProductDetail` objects (~4 KB each = ~2 GB) in a 4 GB container starves Old Gen, triggers G1 Full GCs, and kills pods via OOMKiller. Always cap `.maximumSize(...)` or `.maximumWeight(...)` based on measured object size + heap budget, and monitor `cache.eviction` & `JVM Old Gen` together.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Multi-Tier Coherence Crisp & Realistic:**  
> *"We use Caffeine L1 in front of Redis L2 mainly to shield Redis from hot-key skew and eliminate network serialization overhead. Rather than trying to make L1+L2 strongly consistent—which is fragile across 30 pods—we combine Redis Pub/Sub eviction fan-out (with an `originPodId` check to skip self-eviction) with a strict short L1 TTL (5–30s) as a self-healing backstop if a pod drops a Pub/Sub frame."*

> **🎯 Interview Tip 2 — Describing HTTP Caching & CDN Like an Architect:**  
> *"For public `ProductDetail`, we push caching out to CloudFront with `Cache-Control: public, max-age=30, s-maxage=300, stale-while-revalidate=60` and version-backed `ETag`s so revalidations return cheap `304 Not Modified` responses. We enable Origin Shield so simultaneous regional edge misses collapse into one origin request, and strip tracking query parameters (`utm_*`) and cookies from the CDN cache key to keep hit rates above 95%."*

> **🎯 Interview Tip 3 — Handling Rolling Deploys Without Cache Outages:**  
> *"One thing people overlook until production breaks: rolling deployments. If Pod v2 writes a refactored `ProductDetail` JSON shape into Redis while Pod v1 is still draining traffic, Pod v1 throws a Jackson deserialization error. We prevent this by disabling `FAIL_ON_UNKNOWN_PROPERTIES`, avoiding `JdkSerializationRedisSerializer`, and bumping a key-prefix version (`catalog:v2:`) for breaking schema changes."*
