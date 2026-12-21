# 02 — Apache Kafka Internals & Spring Kafka

> **Tracker ID:** `M-02`  
> **Prerequisites:** `01` (`M-01`)  
> **Pinned Stack:** Apache Kafka 3.8 (KRaft mode) · Java 21 · Spring Boot 3.4.x · Spring Kafka 3.3.x

---

## 1. Concept / Mental Model

Unlike traditional message queues that delete messages once acknowledged, Apache Kafka is a **distributed, partitioned, append-only commit log**:

- **Producers** append immutable records to the tail of a partition.
- **Consumers** maintain their own read pointer (**offset**). Reading does **not** mutate or delete the log—multiple independent services (`payment-service`, `inventory-service`, `analytics-service`) read the same data at different speeds, and can **rewind offsets** to replay history.
- **Partition = Unit of Ordering, Parallelism, and Replication.**

```text
  Topic: orders.events (3 Partitions, Replication Factor = 3)

  Partition 0: [0][1][2][3][4] ──► Leader: Broker 1 | Followers: Broker 2, 3 (ISR)
  Partition 1: [0][1][2]       ──► Leader: Broker 2 | Followers: Broker 1, 3 (ISR)
  Partition 2: [0][1][2][3]    ──► Leader: Broker 3 | Followers: Broker 1, 2 (ISR)

  Consumer Group: payment-service (3 instances → 1 partition each)
  Consumer Group: analytics-service (1 instance → reads all 3 partitions)
```

> **Core Mental Model:** Kafka achieves million-msg/sec throughput not by magic in-memory structures, but by aligning with hardware: **sequential disk I/O**, **OS Page Cache**, **zero-copy `sendfile()`**, and **end-to-end batch compression**.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Storage Layout, Segments & Zero-Copy (`sendfile`)
- **Log Segments:** Each partition is a directory on disk split into fixed-size segment files (default `1 GB`, `log.segment.bytes`):
  - `00000000000000000000.log` (actual records)
  - `00000000000000000000.index` (sparse offset → physical byte position)
  - `00000000000000000000.timeindex` (timestamp → offset, enables time-based rewind/retention)
- **Sequential I/O + OS Page Cache:** Kafka does **not** cache messages in the JVM heap (avoiding GC pauses). It writes sequentially to the OS **Page Cache**; consumers reading near the tail read straight from RAM without hitting physical disk.
- **Zero-Copy (`sendfile` syscall):** Normally, reading a file and sending it over a socket involves 4 context switches and 4 copies (`Disk → OS Page Cache → JVM Heap → Socket Buffer → NIC`). With Linux `sendfile()`, the OS transfers bytes **directly from Page Cache to NIC buffer** via DMA, bypassing the JVM entirely. *(Disabled when TLS/SSL encryption is terminated in broker JVM, though still fast).*
- **Retention vs. Compaction:**
  - `cleanup.policy=delete` (default): Drops whole segments older than `retention.ms` (e.g., 7 days) or exceeding `retention.bytes`—an $O(1)$ file unlink.
  - `cleanup.policy=compact`: Retains at least the **latest value per message key** indefinitely (ideal for changelog/reference topics). Sending `value=null` (**tombstone**) deletes the key after `delete.retention.ms`.

### 2.2 KRaft Mode vs. Legacy ZooKeeper
In Kafka < 3.x, **ZooKeeper** stored cluster metadata, controller election, and ACLs—creating a split-brain risk, dual operational stack, and slow metadata reload (~tens of thousands of partitions limit).

- **KRaft (Kafka Raft, production-ready since 3.3, default in 3.8, ZooKeeper removed in 4.0):**
  - Metadata lives inside Kafka itself in an internal single-partition topic: **`__cluster_metadata`**.
  - A small quorum of nodes (3 or 5) acts as **KRaft Controllers** using a Raft consensus variant; one is the **Active Controller**, others are **hot standbys** with metadata already loaded in memory.
  - **Impact:** Failover drops from seconds/minutes to milliseconds, zero ZooKeeper ops, and clusters scale to **hundreds of thousands / millions of partitions**.

### 2.3 Partitioning & Ordering Guarantees
- **Key-Based Routing:** If a record has a non-null key (e.g., `orderId`), the default partitioner hashes it (`murmur2(key) % numPartitions`). All events for `order-123` land on the **same partition** and are strictly ordered.
- **Null Keys (Sticky Partitioner):** Records with `key=null` fill a full batch for one partition before rotating—maximizing batching efficiency rather than round-robin per message.
- **Ordering Limits:**
  - Kafka guarantees order **only within a single partition**, never across partitions.
  - **Hot Partition Trap:** Keying by `customerId` or `merchantId` when one enterprise merchant generates 60% of traffic overloads a single partition and single consumer thread. Fix by salting keys when strict global merchant order isn't needed, or keying by `orderId` (higher cardinality).
  - **Repartitioning Caveat:** Increasing partition count changes `hash(key) % N`, breaking key affinity between pre-expansion and post-expansion events! Over-provision partitions sensibly upfront (within reason, as partitions consume file handles & memory).

### 2.4 Replication, ISR & Producer Durability (`acks`)
Every partition has **1 Leader** (handles all reads and writes in classic setups; follower fetching exists for cross-AZ read locality) and **$N-1$ Followers**.

- **ISR (In-Sync Replicas):** Subset of replicas that have caught up with the leader within `replica.lag.time.max.ms` (default 30s).
- **High Watermark (HW):** The highest offset replicated across **all** ISR members. Consumers can never read past HW (preventing dirty reads if the leader crashes).

| `acks` Setting | Leader Behavior | Durability vs. Latency | Production Verdict |
|----------------|-----------------|------------------------|--------------------|
| `acks=0` | Fire-and-forget; doesn't wait for broker | Lowest latency, **high data loss** | Metrics/clickstream only |
| `acks=1` | Waits for **leader** Page Cache write only | Medium latency; **loses data** if leader dies before followers replicate | Insufficient for orders/payments |
| `acks=all` (`-1`) | Waits for **all ISR** replicas to append | Higher latency (~1–3ms extra), **zero data loss** *(when paired below)* | **Mandatory for transactional events** |

**The Golden Durability Triad (Standard 14 YoE Answer):**
1. Topic `replication.factor = 3`
2. Topic `min.insync.replicas = 2` (if < 2 ISR alive, leader rejects `acks=all` writes with `NotEnoughReplicasException` rather than risking single-copy loss)
3. Producer `acks = all` + Broker `unclean.leader.election.enable = false` (never elect an out-of-sync replica as leader—prefer brief unavailability over silent data loss).

### 2.5 Producer Batching & Idempotence
- **Batching:** Producer buffers records per partition (`batch.size`, default 16 KB; `linger.ms`, default 0ms → set to `5–20ms` in high-throughput services to fill batches and improve compression ratio with `lz4` or `zstd`).
- **Idempotent Producer (`enable.idempotence=true`, default since Kafka 3.0):**
  - Without idempotence, a network timeout after the broker wrote the record causes a producer retry → **duplicate record in the log**, and pipelined batches can reorder on retry!
  - With idempotence, the broker assigns a **Producer ID (`PID`)** and checks a monotonically increasing per-partition **Sequence Number (`Seq`)**. Duplicate retries are deduplicated by the broker (`DuplicateSequenceException` handled transparently), and ordering holds up to `max.in.flight.requests.per.connection = 5`.
  - *(Note: `PID` is ephemeral across producer restarts—it prevents **broker-write duplicates on retry**, NOT application-level semantic duplicates across service restarts. Consumer idempotency from `M-01` is still required!)*

### 2.6 Consumer Groups, Rebalancing & Offset Commits
Within a consumer group, **each partition is assigned to at most one consumer instance** (`max effective parallelism = partition count`).

```text
  EAGER REBALANCE (Legacy Range/RoundRobin)
  [Rebalance Triggered] ─► ALL consumers STOP & revoke ALL partitions ─► "Stop-the-World" gap ─► Reassign

  COOPERATIVE STICKY REBALANCE (Recommended Default)
  [New Consumer Joins]  ─► Only partitions moving to new consumer are revoked ─► Other partitions KEEP FLOWING
```

- **`CooperativeStickyAssignor`:** Incremental rebalancing eliminates global stop-the-world pauses and preserves existing partition stickiness (critical when consumers warm local caches or RocksDB stores).
- **Static Group Membership (`group.instance.id`):** Assigns a stable identity (e.g., Kubernetes StatefulSet pod name). During a rolling deploy, if a pod restarts within `session.timeout.ms` (e.g., 45s), **zero rebalance occurs**—the restarted pod reclaims its exact partitions.
- **Heartbeat vs. Poll Loop (Critical Tuning):**
  - Background heartbeat thread pings coordinator every `heartbeat.interval.ms` (e.g., 3s); if silent for `session.timeout.ms` (e.g., 45s), consumer is declared dead.
  - Main thread must call `poll()` within **`max.poll.interval.ms`** (default 5 min). If processing 500 records (`max.poll.records`) takes 6 minutes, the consumer is **kicked out of the group** even while the heartbeat thread is alive → triggers a **rebalance storm** and duplicate processing! Fix by lowering `max.poll.records` (e.g., `50`–`100`) or increasing `max.poll.interval.ms`.
- **Offset Commits (`__consumer_offsets`):**
  - Disable `enable.auto.commit` (`false`). With auto-commit, a timer can commit offsets *before* async/slow processing completes (data loss on crash) or fail to commit recent work (large duplicate bursts).
  - Use Spring Kafka `AckMode.MANUAL_IMMEDIATE` (commit synchronously or on listener exit *after* DB commit) or `AckMode.BATCH` (Spring commits offsets after the entire polled batch finishes successfully).

---

## 3. Practical Code & Config Example (Spring Boot 3.4 + Spring Kafka 3.3)

### `application.yml` (`order-service` producer & `payment-service` consumer)
```yaml
spring:
  kafka:
    bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all # Durability triad (pair with RF=3, min.insync.replicas=2)
      retries: 2147483647 # Bounded by delivery.timeout.ms (default 120s)
      compression-type: zstd
      properties:
        enable.idempotence: true
        linger.ms: 10
        batch.size: 65536 # 64 KB
    consumer:
      group-id: payment-service
      auto-offset-reset: earliest
      enable-auto-commit: false
      # Wrap JsonDeserializer in ErrorHandlingDeserializer to prevent infinite deserialization loops!
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.key.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: "com.acme.orders.events"
        partition.assignment.strategy: org.apache.kafka.clients.consumer.CooperativeStickyAssignor
        max.poll.records: 50
        max.poll.interval.ms: 300000
    listener:
      ack-mode: manual_immediate
      concurrency: 3 # Matches 3 partitions on a single pod (or scale across 3 pods with concurrency=1)
```

### Strategy A: Blocking Backoff + Dead Letter Topic (`DefaultErrorHandler`)
*Best when strict per-`orderId` ordering is required.*

```java
@Configuration
public class KafkaConsumerErrorConfig {

    @Bean
    public DefaultErrorHandler errorHandler(KafkaOperations<Object, Object> template) {
        // Routes exhausted or non-retryable records to <original-topic>.dlt
        var recoverer = new DeadLetterPublishingRecoverer(template,
            (record, ex) -> new TopicPartition(record.topic() + ".dlt", record.partition()));

        // Exponential backoff: 1s, 2s, 4s (max 3 retries before DLT)
        var backOff = new ExponentialBackOffWithMaxRetries(3);
        backOff.setInitialInterval(1_000L);
        backOff.setMultiplier(2.0);
        backOff.setMaxInterval(10_000L);

        var handler = new DefaultErrorHandler(recoverer, backOff);
        // Poison pills: skip retries and publish straight to DLT
        handler.addNotRetryableExceptions(
            DeserializationException.class,
            IllegalArgumentException.class
        );
        return handler;
    }
}
```

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderPlacedListener {

    private final OrderPlacedProcessor processor;

    @KafkaListener(topics = "orders.events", groupId = "payment-service")
    public void onOrderPlaced(OrderPlacedEvent event, Acknowledgment ack) {
        processor.handle(event);
        ack.acknowledge(); // Committed ONLY after DB transaction commits
    }
}
```

### Strategy B: Non-Blocking Retries (`@RetryableTopic`)
*Best when independent `orderId`s can leapfrog a temporarily failing order without stalling the partition.*

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class NonBlockingOrderListener {

    private final OrderPlacedProcessor processor;

    @RetryableTopic(
        attempts = "4", // 1 main attempt + 3 retry topics (-retry-0, -retry-1, -retry-2)
        backoff = @Backoff(delay = 2_000, multiplier = 3.0, maxDelay = 30_000),
        dltStrategy = DltStrategy.FAIL_ON_ERROR,
        exclude = { DeserializationException.class, IllegalArgumentException.class }
    )
    @KafkaListener(topics = "orders.events", groupId = "payment-service")
    public void onOrderPlaced(OrderPlacedEvent event) {
        processor.handle(event); // Spring manages ack + forwarding to retry topics
    }

    @DltHandler
    public void handleDlt(OrderPlacedEvent event,
                          @Header(KafkaHeaders.RECEIVED_TOPIC) String topic,
                          @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        log.error("OrderPlaced exhausted retries in topic={}, orderId={}, error={}",
            topic, event.orderId(), error);
        // Persist alert / notify Ops dashboard
    }
}
```

---

## 4. Trade-offs & Comparisons

### Partition Count Sizing Trade-offs
| Dimension | Too Few Partitions (e.g., 1–3) | Optimal Partitions (e.g., 12–30) | Too Many Partitions (e.g., 1,000+ per topic) |
|-----------|--------------------------------|----------------------------------|----------------------------------------------|
| **Max Consumer Concurrency** | Capped at partition count; vertical bottleneck | Scales cleanly across pods & threads | High idle overhead if pods << partitions |
| **Memory & File Handles** | Minimal | Balanced | Broker open FDs, Page Cache fragmentation, longer leader elections |
| **End-to-End Latency** | Lower batch overhead | Balanced | Higher replication & metadata fan-out |

### `DefaultErrorHandler` vs. `@RetryableTopic`
| Dimension | `DefaultErrorHandler` (Blocking) | `@RetryableTopic` (Non-Blocking) |
|-----------|----------------------------------|----------------------------------|
| **Per-Key Ordering** | **Preserved** (partition blocks until retry/DLT) | **Broken** across keys/same key during retry delay |
| **Head-of-Line Blocking** | Yes (slow downstream stalls healthy records) | **None** on main topic |
| **Topic Footprint** | Main topic + 1 `.dlt` topic | Main topic + N `-retry-*` topics + `-dlt` |

---

## 5. Gotchas

> **⚠️ Gotcha:** **Using plain `JsonDeserializer` without `ErrorHandlingDeserializer`.**  
> If a producer sends malformed JSON, `JsonDeserializer` throws an exception *inside `poll()` before `@KafkaListener` or `DefaultErrorHandler` even sees the record*. Your consumer crashes in an infinite loop on that offset. Always wrap both key and value deserializers in `ErrorHandlingDeserializer`.

> **⚠️ Gotcha:** **Scaling pods beyond the partition count.**  
> If `orders.events` has 6 partitions and Kubernetes HPA scales `payment-service` from 6 to 12 pods, **6 pods sit 100% idle**. Parallelism in a consumer group never exceeds `partitionCount`. To scale further without repartitioning, decouple CPU/IO work carefully or pre-size partitions based on target peak consumer concurrency.

> **⚠️ Gotcha:** **`acks=all` without `min.insync.replicas >= 2`.**  
> If 2 of 3 brokers go down and `min.insync.replicas` is left at its default of `1`, `acks=all` silently degrades to `acks=1`—writing to a single surviving leader! If that leader subsequently loses its disk, committed orders are permanently gone. Always enforce `min.insync.replicas=2` with `replication.factor=3`.

> **⚠️ Gotcha:** **Triggering `max.poll.interval.ms` rebalances with heavy DB/HTTP work.**  
> Calling an external API with a 10s timeout across 500 `max.poll.records` can exceed the 5-minute `max.poll.interval.ms`. Kafka assumes the consumer is dead, evicts it, and reassigns its partitions—causing **every in-flight message to be reprocessed** by another consumer in an endless rebalance storm.

---

## 6. Interview Tips

> **🎯 Interview Tip:** **Explain why Kafka is fast in one crisp sequence:**  
> *"Kafka pairs an append-only segmented log (sequential disk writes, which rival RAM speeds on modern SSD/HDD arrays) with the OS Page Cache instead of JVM heap, uses `sendfile()` zero-copy to bypass user-space memory copies when serving consumers, and batches + compresses records end-to-end."*

> **🎯 Interview Tip:** **If asked "How do you guarantee zero data loss and ordering in Kafka?":**  
> *"For durability: `replication.factor=3`, `min.insync.replicas=2`, `acks=all`, `unclean.leader.election.enable=false`, and manual offset commits only after our local DB transaction commits. For ordering: partition strictly by `orderId` so related lifecycle events land on the same partition, enable `enable.idempotence=true` so producer retries can't reorder or duplicate, and use blocking `DefaultErrorHandler` retries rather than non-blocking retry topics."*
