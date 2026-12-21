# 04 — Redis Internals, Data Structures & High Availability

> **Tracker ID:** `C-04`  
> **Prerequisites:** `02-cache-invalidation-and-pitfalls.md` (`C-02`), `03-caching-tiers-caffeine-redis-http-cdn.md` (`C-03`)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Redis 7.4 (Lettuce 6.x)

---

## 1. Concept / Mental Model

Why can a single Redis process serve **100,000+ ops/sec** with sub-millisecond latency without multithreaded lock contention? Because Redis keeps data in RAM, executes every command sequentially on **one main thread**, and handles thousands of concurrent sockets via OS **I/O multiplexing (`epoll` on Linux / `kqueue` on macOS)**:

```text
  Thousands of Lettuce TCP Sockets
     │     │     │     │
     ▼     ▼     ▼     ▼
  ┌───────────────────────────────────────────────────────────┐
  │ OS Kernel epoll / kqueue  (I/O Multiplexing)              │
  └──────────────────────────┬────────────────────────────────┘
                             ▼
  ┌───────────────────────────────────────────────────────────┐
  │ Redis 7.4 Threaded I/O (Optional: io-threads > 1)         │
  │  • Parallel socket read & RESP protocol parsing           │
  │  • Parallel socket write (response serialization)         │
  └──────────────────────────┬────────────────────────────────┘
                             ▼
  ┌───────────────────────────────────────────────────────────┐
  │ SINGLE Command Execution Thread (Lock-free RAM access!)   │
  │  • Every command & Lua script runs atomically end-to-end  │
  │  • O(1) ops fly; ONE O(N) command (KEYS *) stalls ALL!    │
  └───────────────────────────────────────────────────────────┘
```

> **Core Mental Model:** Redis's single-threaded command execution is both its superpower (**atomic operations with zero mutex overhead**) and its sharpest operational edge (**CPU-bound `O(N)` commands, giant payloads, or `fork()` Copy-on-Write spikes freeze the entire shard**). Understanding Redis's internal encodings, persistence, and Cluster slot routing turns you from a Redis user into someone who can operate it at scale.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Single-Threaded Event Loop & Redis 6/7 I/O Threads
- **Main Thread:** Reads ready sockets from the event loop, executes the command against in-memory data structures, and buffers replies. Because there are no locks, race conditions inside single commands or Lua scripts simply do not exist.
- **I/O Threads (`io-threads 4`, `io-threads-do-reads yes`):** Introduced in Redis 6 and refined in 7.x. Offloads **socket read/write and RESP parsing** to worker threads when network I/O saturates a single core—**command execution itself remains strictly single-threaded**.
- **Async Background Threads (`bio` + `UNLINK`):** Redis uses a few background threads strictly for slow OS syscalls: `close(fd)`, `AOF fsync`, and **`UNLINK` / `FLUSHALL ASYNC`** (reclaiming memory of giant keys asynchronously instead of blocking the event loop like `DEL`).

---

### 2.2 Core Data Structures & Internal Encodings
Redis chooses compact internal encodings transparently based on element count and size (`listpack` replaced legacy `ziplist` in Redis 7.x):

1. **`String` (SDS — Simple Dynamic String):**
   - Stores text, JSON, serialized Protobuf, or integers (`INCR` / `DECR` atomic counters).
   - Encodings: `int` (64-bit integer), `embstr` (`<= 44 bytes`, single malloc contiguous with `redisObject`), `raw` (`> 44 bytes`).
   - *`catalog-service` use:* `ProductDetail` JSON, `PriceQuote`, distributed mutex locks (`SET lock NX PX`).
2. **`Hash` (`listpack` → `hashtable`):**
   - Stores field-value pairs (`HSET`, `HGET`, `HINCRBY`). When small (`hash-max-listpack-entries 512`, value `<= 64B`), stored in a contiguous byte array (`listpack`) saving **5–10x RAM** over separate `String` keys!
   - *`catalog-service` use:* `UserSession` (`HSET session:abc userId 42 tier GOLD cartId c9`). Allows partial field updates without deserializing the whole blob.
3. **`List` (`quicklist` = doubly-linked list of `listpack`s):**
   - `LPUSH` / `RPOP` / `LRANGE`. `O(1)` head/tail, `O(N)` middle access. Good for bounded recent-activity feeds or simple work queues.
4. **`Set` (`intset` → `listpack` → `hashtable`):**
   - Unordered unique strings (`SADD`, `SISMEMBER`, `SINTER`). Pure integer sets use `intset` (sorted compact array, binary search).
   - *`catalog-service` use:* Tracking dirty `saleId`s for write-behind batch flushing, or SKU category tags.
5. **`Sorted Set / ZSET` (`listpack` → `skiplist` + `hashtable`):**
   - Unique members ordered by a `double` score (`ZINCRBY`, `ZREVRANGE`, `ZRANGEBYSCORE`).
   - Internally pairs a **Hash Table** (`O(1)` member→score lookup) with a **Skip List** (`O(log N)` ordered range queries & rank updates—simpler to lock-free scan/debug than Red-Black trees).
   - *`catalog-service` use:* **`FlashSaleLeaderboard`** (`ZINCRBY flashsale:leaderboard:sale-99 3 sku-123`) and sliding-window rate limiters.
6. **`HyperLogLog` (`PFADD`, `PFCOUNT`):**
   - Probabilistic cardinality estimator using **at most 12 KB** of memory regardless of cardinality (up to $2^{64}$ items) with ~0.81% standard error.
   - *`catalog-service` use:* Counting unique daily viewers per product (`PFADD viewers:2026-12-21:sku-123 userId`) without storing millions of user IDs in a `Set`.
7. **`Bitmap` (`SETBIT`, `GETBIT`, `BITCOUNT`):**
   - Bit-level operations on a `String` (up to 512 MB = $2^{32}$ bits). 10M users take ~1.25 MB per day.
   - *`catalog-service` use:* Feature flags or daily active buyer retention masks.
8. **`Stream` (`XADD`, `XREADGROUP`, `XACK`):**
   - Append-only persistent log with **Consumer Groups**, message IDs, pending-entry lists (PEL), and acknowledgements—unlike fire-and-forget `Pub/Sub`.
   - *`catalog-service` use:* Durable L1 invalidation stream or lightweight write-behind buffer when Kafka is overkill.
9. **`Bloom Filter` (RedisBloom module: `BF.RESERVE`, `BF.EXISTS`):**
   - Compact bit array (`~9.6 bits/element` for 1% false-positive rate) gating **Cache Penetration** (`02-cache-invalidation-and-pitfalls.md`).

---

### 2.3 Persistence: `RDB` vs. `AOF` & Copy-on-Write Memory Spikes

| Mode | How It Works | Data Loss Window | Restart Speed | Operational Risk |
|------|--------------|------------------|---------------|------------------|
| **RDB (Snapshot)** | `BGSAVE` calls `fork()`; child writes binary point-in-time dump to disk | Minutes (since last snapshot) | **Fast** (loads compact binary directly) | `fork()` Copy-on-Write RAM spike under heavy writes |
| **AOF (`everysec`)** | Appends every write command to log; `fsync()` every 1s in bio thread | **<= 1 second** | Slow (replays command log) | Log grows large → periodic `BGREWRITEAOF` triggers `fork()` |
| **Hybrid (`aof-use-rdb-preamble yes`)** | Redis 7 default when AOF is enabled: AOF rewrite writes an RDB preamble + trailing AOF commands | **<= 1 second** | **Fast** (RDB base + tiny AOF tail) | Still uses `fork()` during rewrite |
| **None (Pure Cache)** | Both RDB and AOF disabled | Total on restart | Instant (empty) | Zero disk I/O overhead; best if DB can absorb cold start or L2 is warmable |

**Understanding `fork()` + Copy-on-Write (CoW):**
```text
  Before BGSAVE: Parent Redis (8 GB RAM) ──► Physical Memory Pages [P1, P2, P3, ...]
  On fork():     Child shares SAME physical pages (zero copy!)
  During write:  Parent modifies P2 ──► OS copies P2 to P2' before mutating!
                 If 50% of keys mutate during BGSAVE, RAM jumps 8 GB -> 12 GB (up to 2x!)
```
- Always provision **35–50% spare RAM** on persistent Redis nodes, set `vm.overcommit_memory = 1` on Linux, and **disable Transparent Huge Pages (THP)** (THP turns 4 KB CoW page faults into 2 MB copies, multiplying memory bloat and latency spikes!).

---

### 2.4 Replication, Sentinel vs. Redis Cluster

```text
  REDIS SENTINEL (HA for Single Shard)         REDIS CLUSTER (Horizontal Sharding + HA)
  ┌──────────┐  async   ┌───────────┐          Slot 0..5460      Slot 5461..10922   Slot 10923..16383
  │ Primary  │─────────►│ Replica 1 │          ┌──────────┐      ┌──────────┐       ┌──────────┐
  │ (All W/R)│─────────►│ Replica 2 │          │ Node A   │      │ Node B   │       │ Node C   │
  └────▲─────┘          └───────────┘          │ (Primary)│      │ (Primary)│       │ (Primary)│
       │  Quorum monitors & promotes           └────┬─────┘      └────┬─────┘       └────┬─────┘
  [ Sentinel 1 ] [ Sentinel 2 ] [ Sentinel 3 ]      ▼                 ▼                  ▼
                                               [Replica A1]      [Replica B1]       [Replica C1]
```

- **Async Replication & Split-Brain Guard:** Primary acknowledges client writes *before* replicas receive them. During a network partition, a stale primary isolated from its replicas could keep accepting writes until Sentinel/Cluster promotes a replica—losing those writes when the old primary rejoins. Mitigate with:
  ```text
  min-replicas-to-write 1
  min-replicas-max-lag 10
  ```
  If fewer than 1 replica is healthy within 10s lag, the isolated primary stops accepting writes (`NOREPLICAS` error), preventing silent split-brain divergence.
- **Redis Sentinel:** Provides HA and automatic failover for a **single primary** (all writes hit 1 node; RAM limited to 1 machine). Requires an odd number of Sentinels (3 or 5) with quorum `N/2 + 1`.
- **Redis Cluster (16,384 Hash Slots):**
  - Key placement: `slot = CRC16(key) & 16383` (modulo 16,384).
  - *Why 16,384 instead of 65,536?* Every cluster node broadcasts its owned slots as a bitmap in gossip heartbeats every second: 16,384 bits = **2 KB** per ping vs 8 KB for 65,536, and Redis Cluster is designed up to ~1,000 nodes.
  - **Redirections:** `MOVED <slot> <ip:port>` (permanent slot owner update → Lettuce refreshes topology); `ASK <slot> <ip:port>` (temporary one-off redirect mid-resharding migration).
  - **Multi-Key Operations & Hash Tags `{...}`:** Commands like `MGET k1 k2` or multi-key Lua scripts fail with `CROSSSLOT Keys in request don't hash to the same slot` unless all keys share a slot. Wrap the common identifier in braces: `flashsale:{sale-99}:inventory` and `flashsale:{sale-99}:leaderboard`—Redis hashes **only the substring inside `{...}`**, pinning both keys to the same slot!

---

### 2.5 Pipelining vs. Lua Scripts (`EVALSHA`)
- **Pipelining:** Client sends 100 commands in one TCP write without waiting for individual RTTs, then reads 100 responses. Reduces `100 × 0.5 ms = 50 ms` down to `~0.6 ms`. **NOT atomic**—other clients' commands can interleave between pipelined commands.
- **Lua Scripts (`EVAL` / `EVALSHA` / Redis 7 Functions):** Executed **atomically** on the single command thread as one unit. Always declare all accessed keys in `KEYS[]` (never hardcode keys inside Lua) so Redis Cluster can validate slot routing!

---

## 3. Practical Code Examples

### 3.1 Pipelined `MGET` + `FlashSaleLeaderboard` (`ZSET` & `HyperLogLog`)

```java
package com.acme.catalog.leaderboard;

import com.acme.catalog.model.PriceQuote;
import org.springframework.data.redis.core.RedisCallback;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.ZSetOperations.TypedTuple;
import org.springframework.stereotype.Service;

import java.nio.charset.StandardCharsets;
import java.time.LocalDate;
import java.util.*;

@Service
public class FlashSaleAnalyticsService {

    private final StringRedisTemplate redis;

    public FlashSaleAnalyticsService(StringRedisTemplate redis) {
        this.redis = redis;
    }

    // ZSET: O(log N) atomic increment + O(log N + K) top-N query
    public void recordSale(String saleId, String productId, int qty, String userId) {
        String leaderboardKey = "flashsale:{" + saleId + "}:leaderboard";
        String viewersKey = "catalog:hll:viewers:" + LocalDate.now() + ":" + productId;

        // Pipeline both writes into 1 network round-trip (non-atomic, ideal for independent stats)
        redis.executePipelined((RedisCallback<Object>) conn -> {
            byte[] lbBytes = leaderboardKey.getBytes(StandardCharsets.UTF_8);
            byte[] prodBytes = productId.getBytes(StandardCharsets.UTF_8);
            conn.zSetCommands().zIncrBy(lbBytes, qty, prodBytes);

            byte[] hllBytes = viewersKey.getBytes(StandardCharsets.UTF_8);
            conn.hyperLogLogCommands().pfAdd(hllBytes, userId.getBytes(StandardCharsets.UTF_8));
            return null;
        });
    }

    public List<LeaderboardEntry> topSellingProducts(String saleId, int limit) {
        String key = "flashsale:{" + saleId + "}:leaderboard";
        Set<TypedTuple<String>> top = redis.opsForZSet().reverseRangeWithScores(key, 0, limit - 1);
        if (top == null) return List.of();

        return top.stream()
                .map(t -> new LeaderboardEntry(t.getValue(), t.getScore() == null ? 0L : t.getScore().longValue()))
                .toList();
    }

    public long approxUniqueViewers(String productId, LocalDate day) {
        Long count = redis.opsForHyperLogLog().size("catalog:hll:viewers:" + day + ":" + productId);
        return count == null ? 0L : count;
    }

    public record LeaderboardEntry(String productId, long unitsSold) {}
}
```

### 3.2 Atomic Flash-Sale Quota Reservation via Lua (`DefaultRedisScript`)

```java
package com.acme.catalog.flashsale;

import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class FlashSaleQuotaService {

    // Hash tag {sku} guarantees both keys land on the SAME Redis Cluster slot!
    // KEYS[1] = flashsale:{sku-123}:stock
    // KEYS[2] = flashsale:{sku-123}:buyers (Set or Hash for idempotency)
    // ARGV[1] = userId, ARGV[2] = requestedQty
    private static final DefaultRedisScript<Long> RESERVE_SCRIPT = new DefaultRedisScript<>("""
            if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then
                return 2 -- Already reserved by this user (idempotent retry!)
            end
            local stock = tonumber(redis.call('GET', KEYS[1]) or '-1')
            local qty = tonumber(ARGV[2])
            if stock < qty then
                return 0 -- Insufficient flash-sale quota
            end
            redis.call('DECRBY', KEYS[1], qty)
            redis.call('SADD', KEYS[2], ARGV[1])
            return 1 -- Reserved successfully
            """, Long.class);

    private final StringRedisTemplate redis;

    public FlashSaleQuotaService(StringRedisTemplate redis) {
        this.redis = redis;
    }

    public ReserveResult tryReserve(String sku, String userId, int qty) {
        // Spring executes EVALSHA automatically (caches SHA1) and falls back to EVAL on NOSCRIPT
        Long code = redis.execute(
                RESERVE_SCRIPT,
                List.of("flashsale:{" + sku + "}:stock", "flashsale:{" + sku + "}:buyers"),
                userId,
                String.valueOf(qty));

        if (code == null) return ReserveResult.REJECTED;
        return switch (code.intValue()) {
            case 1 -> ReserveResult.RESERVED;
            case 2 -> ReserveResult.ALREADY_RESERVED;
            default -> ReserveResult.SOLD_OUT;
        };
    }

    public enum ReserveResult { RESERVED, ALREADY_RESERVED, SOLD_OUT, REJECTED }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Redis Data Structures Cheat Sheet (`catalog-service`)

| Data Structure | Internal Encoding (Redis 7.4) | Key Operation Complexity | Best `catalog-service` Fit |
|----------------|-------------------------------|--------------------------|----------------------------|
| **`String`** | `int` / `embstr` / `raw` | `GET`/`SET`/`INCR`: `O(1)` | `ProductDetail`, `PriceQuote`, distributed locks |
| **`Hash`** | `listpack` → `hashtable` | `HGET`/`HSET`: `O(1)`; `HGETALL`: `O(N)` | `UserSession` (field-level updates, memory compact) |
| **`Set`** | `intset` / `listpack` → `hashtable` | `SADD`/`SISMEMBER`: `O(1)` | `flashsale:{sku}:buyers`, dirty-key tracking |
| **`Sorted Set`** | `listpack` → `skiplist` + `hashtable` | `ZINCRBY`/`ZREVRANGE`: `O(log N)` | `FlashSaleLeaderboard`, sliding-window rate limiter |
| **`HyperLogLog`** | Sparse → Dense (12 KB fixed) | `PFADD`/`PFCOUNT`: `O(1)` | Unique daily product viewers (~0.81% error) |
| **`Bitmap`** | `String` bit array | `SETBIT`/`GETBIT`: `O(1)`; `BITCOUNT`: `O(N)` | Daily active buyers / compact feature flags |
| **`Stream`** | Radix tree + `listpack` | `XADD`/`XREADGROUP`: `O(1)` | Durable L1 invalidation log, async write-behind buffer |

### 4.2 Redis Sentinel vs. Redis Cluster

| Dimension | Redis Sentinel | Redis Cluster |
|-----------|----------------|---------------|
| **Write Scalability** | **1 Primary** (vertical scale ceiling) | **N Primaries** (horizontal across 16,384 slots) |
| **Memory Capacity** | Fits on 1 machine | Sharded across N nodes (TBs) |
| **Multi-Key Ops (`MGET`, Lua)** | Works across all keys freely | Requires same slot (`{hashTag}`) or client scatter-gather |
| **Client Complexity** | Sentinel-aware lookup on failover | Slot routing, `MOVED`/`ASK` handling, topology refresh |
| **Minimum Nodes (HA)** | 1 Primary + 1 Replica + 3 Sentinels | 3 Primaries + 3 Replicas (6 nodes) |
| **When to Choose** | Working set < 32–64 GB, heavy multi-key Lua | High write QPS, > 64 GB dataset, multi-AZ throughput |

### 4.3 Redis `Pub/Sub` vs. Redis `Streams` vs. `Kafka`

| Feature | Redis `Pub/Sub` | Redis `Streams` | Apache Kafka |
|---------|-----------------|-----------------|--------------|
| **Persistence / Replay** | **None** (fire-and-forget) | Yes (in RAM, trimmed via `MAXLEN`) | Yes (disk log, days/weeks) |
| **Consumer Groups** | No (broadcast to all online subs) | Yes (`XREADGROUP` + `XACK` + PEL) | Yes (partitioned consumer groups) |
| **Delivery Guarantee** | At-most-once | At-least-once | At-least-once / EOS |
| **Best Fit** | Best-effort L1 Caffeine invalidation | Lightweight durable task queue without Kafka | Cross-service CDC, audit events, high-volume replay |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — `fork()` Copy-on-Write OOM & Transparent Huge Pages (THP):**  
> Enabling RDB or AOF rewrites on a Redis node running at **80% RAM utilization** under heavy writes is a ticking OOM bomb. During `BGSAVE`, OS Copy-on-Write duplicates modified pages—RAM can surge toward `1.6x–2x` and trigger Linux OOMKiller! Keep max memory `<= 50–65%` of host RAM if persistence is enabled, and always disable Transparent Huge Pages (`echo never > /sys/kernel/mm/transparent_hugepage/enabled`).

> **⚠️ Gotcha 2 — `KEYS *`, `FLUSHALL`, or Unbounded `HGETALL`/`SMEMBERS` in Production:**  
> Running `KEYS catalog:*` across 5M keys takes seconds—blocking **every** client on that single-threaded shard and causing Kubernetes health checks / Sentinel failovers to cascade! Always use cursor-based **`SCAN`**, `UNLINK` instead of `DEL` for large collections, and `SSCAN`/`HSCAN` for huge sets/hashes. (Even better: rename/disable `KEYS` and `FLUSHALL` via Redis ACLs in prod.)

> **⚠️ Gotcha 3 — `CROSSSLOT` Errors in Redis Cluster After Moving from Standalone:**  
> Code that works against local Docker Redis (`MGET key1 key2` or multi-key Lua) crashes in production AWS ElastiCache Cluster mode with `RedisSystemException: CROSSSLOT Keys in request don't hash to the same slot`. Always group multi-key ops with `{hashTags}` or scatter-gather per slot in Lettuce. Also watch out for **Over-Tagging**: putting `{global}` on 1M keys collapses your entire cluster onto **one single shard**!

> **⚠️ Gotcha 4 — Unbounded Lua Scripts Freezing Redis:**  
> Lua scripts execute atomically—nothing else runs until the script returns. A buggy `while` loop or `KEYS` scan inside Lua freezes the cluster past `lua-time-limit` (default `5s`), after which Redis logs `BUSY` and accepts only `SCRIPT KILL` (if no writes occurred) or `SHUTDOWN NOSAVE`. Keep Lua scripts short, `O(1)`/`O(log N)`, and free of unbounded loops.

> **⚠️ Gotcha 5 — Memory Fragmentation (`mem_fragmentation_ratio`):**  
> If `INFO memory` shows `used_memory = 4 GB` but `used_memory_rss = 8 GB` (`mem_fragmentation_ratio = 2.0`), heavy churn of differently sized keys left jemalloc pages fragmented—risking OS OOM even though `used_memory` is below `maxmemory`. Enable `activedefrag yes` in Redis 7 or standardize key/value sizes. Conversely, ratio `< 1.0` means Redis is **swapping to disk**, destroying latency (`p99` jumps from 1ms to 100ms+!).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Redis's Single-Threaded Architecture Accurately:**  
> *"Redis executes commands on a single thread using OS `epoll`/`kqueue` multiplexing, which eliminates lock contention and makes every command and Lua script atomic. In Redis 6/7, you can enable `io-threads` to parallelize socket reads/writes and RESP parsing, while command execution stays single-threaded. That's why one `KEYS *` or 500 KB `HGETALL` blocks the entire shard, and why scaling beyond one CPU core requires Redis Cluster sharding."*

> **🎯 Interview Tip 2 — Explaining Redis Cluster Hash Slots & Hash Tags:**  
> *"Redis Cluster partitions the keyspace into 16,384 hash slots via `CRC16(key) mod 16384`—16,384 keeps gossip heartbeat bitmaps down to 2 KB per node. To run atomic multi-key Lua scripts or `MGET` in Cluster mode without `CROSSSLOT` errors, we use hash tags like `flashsale:{saleId}:stock` and `flashsale:{saleId}:leaderboard` so both keys co-locate on the same slot—while avoiding coarse tags that create hot shards."*

> **🎯 Interview Tip 3 — Defending Memory & Persistence Choices:**  
> *"For a pure look-aside catalog cache where PostgreSQL is the source of truth, we often disable RDB/AOF to avoid disk I/O and `fork()` Copy-on-Write 2x memory spikes—provided we have multi-replica HA and cold-start circuit breakers. For `UserSession` or `FlashSaleLeaderboard` where losing state hurts, we enable Redis 7 Hybrid AOF (`everysec` + RDB preamble), cap `maxmemory` at ~60% of host RAM for CoW headroom, and set `min-replicas-to-write 1` to guard against split-brain."*
