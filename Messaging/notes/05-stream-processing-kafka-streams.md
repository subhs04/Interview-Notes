# 05 — Stream Processing Concepts (Kafka Streams)

> **Tracker ID:** `M-05`  
> **Prerequisites:** `02` (`M-02`), `04` (`M-04`)  
> **Pinned Stack:** Apache Kafka 3.8 (KRaft) · Kafka Streams 3.8 · RocksDB · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Standard `@KafkaListener` consumers process **one record at a time** (or a micro-batch) against an external database. When you need continuous **stateful computations across time**—like *"Flag a `FraudAlert` whenever a `customerId` places $\ge 5$ orders within a 5-minute window"* or *"Join `OrderPlaced` with `PaymentAuthorized` within 60 seconds"*—querying PostgreSQL for every event creates crippling round-trip DB contention.

**Kafka Streams** solves this as a **lightweight Java library** (not a separate cluster like Spark or Flink!) embedded directly inside your Spring Boot microservice (`analytics-service`):
- Scales horizontally simply by spinning up more Kubernetes pods in the same `application.id` (which acts as the Kafka Consumer Group ID).
- Keeps local state ultra-fast in **embedded RocksDB** on local disk, backed up continuously to **Kafka compacted changelog topics**.

```text
  analytics-service (Pod 1 & Pod 2 — Same application.id = "fraud-detector")

  Topic: orders.events (P0, P1)          Topic: fraud.alerts
       │                                        ▲
       ▼                                        │
  ┌───────────────────────────────────────────────────────────┐
  │ StreamTask (Partition 0)                                  │
  │   1. Read OrderPlaced (re-key by customerId -> repartition)│
  │   2. Windowed Count ──► Local RocksDB State Store          │
  │                         (writes mirrored to               │
  │                          fraud-detector-counts-changelog) │
  │   3. Count >= 5 ──────► Emit FraudAlert                   │
  └───────────────────────────────────────────────────────────┘
```

> **Core Mental Model:** Kafka Streams brings **compute and local state directly to the stream partition** using embedded RocksDB, turning Kafka itself into both the **message transport** and the **durable state backup** via changelog topics.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Stream Abstractions: `KStream` vs. `KTable` vs. `GlobalKTable`
Understanding the **Stream–Table Duality** is the core of stream processing:

| Abstraction | Mental Model | Partitioning & Storage | Use Case in E-Commerce |
|-------------|--------------|------------------------|------------------------|
| **`KStream`** | **Append-only Event Log** (`INSERT` semantics). Every record is an independent fact; same key twice = two records. | Partitioned across instances (`Tasks`). No state store needed unless aggregated/joined. | `OrderPlaced`, `PaymentAuthorized` streams. |
| **`KTable`** | **Upserted Changelog / Materialized View** (`UPSERT` semantics). Same key overwrites previous value; `value=null` deletes key. | Partitioned across instances; each instance holds only its assigned partitions in RocksDB. | Current `OrderStatus` per `orderId`, rolling `CustomerRiskScore`. |
| **`GlobalKTable`** | **Replicated Reference Table**. Every app instance reads **all** partitions of the topic into its local RocksDB store. | **Full copy on every pod**. No repartitioning needed for joins; read-only lookup. | Small, slow-changing reference data (`Currencies`, `MerchantTiers`, `BlacklistedCountries`). |

### 2.2 Stateless vs. Stateful Operations & Repartition Topics
- **Stateless Operations (`filter`, `mapValues`, `branch`, `flatMapValues`):** Process each event in isolation with zero disk state.
  - **Key-Preserving Rule:** Always prefer `mapValues()` over `map()` / `selectKey()` when you don't need to change the key! Changing a record's key (`selectKey(customerId)`) marks the stream as requiring **repartitioning**, forcing Kafka Streams to automatically create an internal `<appId>-...-repartition` topic, serialize, network-write, and re-read records so all events for the same `customerId` land on the same Task!
- **Stateful Operations (`groupByKey().count()`, `aggregate()`, `reduce()`, `join()`):**
  - Require **co-partitioning** for joins (`KStream–KStream`, `KStream–KTable`, `KTable–KTable`): both topics must have the **exact same partition count**, same key type, and same partitioner. (`GlobalKTable` bypasses co-partitioning because every instance holds all keys).

### 2.3 RocksDB State Stores, Changelog Topics & Standby Replicas
- **Embedded RocksDB:** Each stateful operator owns a local LSM-tree key-value store in RocksDB (written in C++ off-heap, so it bypasses JVM GC pauses!).
- **Fault Tolerance via Changelog Topics:** Every `put()` to RocksDB also appends to an internal **log-compacted Kafka topic** (`<appId>-<storeName>-changelog`).
  - If Pod 1 crashes and its partition moves to Pod 2, Pod 2 replays the changelog topic to rebuild RocksDB locally before resuming stream processing.
  - **Warm Failover (`num.standby.replicas=1`):** Replicating large 50 GB RocksDB stores from scratch during a rolling deploy causes huge downtime. Setting `num.standby.replicas=1` keeps an active shadow copy of the state store warm on another pod, cutting failover recovery from minutes to milliseconds (critical when backed by **Kubernetes StatefulSets + PersistentVolumes** so pods keep their RocksDB directories across restarts!).

### 2.4 Time Semantics: Event Time vs. Processing Time & Watermarks
In distributed systems, network delays and retries mean events arrive **out of order**:

- **Event Time (`occurredAt`):** Timestamp embedded in the event payload when the business action actually happened *(extracted via a custom `TimestampExtractor`)*. **Use this for business correctness** (e.g., fraud windows, billing).
- **Processing Time:** Wall-clock time of the Kafka Streams pod when it reads the record. Fast and never waits for late data, but **non-deterministic during replay** (replaying 7 days of `orders.events` compresses 7 days into 10 minutes of processing time!).
- **Ingestion Time:** Timestamp when the Kafka broker appended the record.

**Stream Time & Grace Periods (Kafka Streams' Watermark Model):**
- Kafka Streams tracks **`stream-time`** per task as the **maximum event timestamp observed so far** across its input partitions (monotonically increasing—it never goes backward).
- A **Grace Period** (`Duration.ofSeconds(30)`) defines how long a window stays open past its end time to accept **late-arriving events** before closing permanently and dropping anything older (`streamTime - windowEnd > grace`).

```text
  Window [10:00:00 – 10:05:00) with Grace = 30s (Closes at stream-time 10:05:30)

  Event A (occurredAt=10:04:50) arrives at 10:05:05 ──► stream-time=10:04:50 ─► INCLUDED ✅
  Event B (occurredAt=10:05:20) arrives at 10:05:21 ──► stream-time=10:05:20 ─► Window still in grace!
  Event C (occurredAt=10:04:10) arrives at 10:05:22 ──► 10:05:20 - 10:05:00 = 20s <= 30s ─► INCLUDED ✅ (Late!)
  Event D (occurredAt=10:05:45) arrives at 10:05:46 ──► stream-time=10:05:45 ─► Window CLOSED!
  Event E (occurredAt=10:04:55) arrives at 10:05:47 ──► 10:05:45 - 10:05:00 = 45s > 30s  ─► DROPPED ❌ (Metric: late-record-drops)
```

### 2.5 Windowing Types

| Window Type | Behavior | Kafka Streams API | Best For |
|-------------|----------|-------------------|----------|
| **Tumbling** | Fixed size, **non-overlapping**, aligned to epoch (`[00:00–00:05), [00:05–00:10)`). | `TimeWindows.ofSizeAndGrace(5m, 30s)` | Hourly revenue totals, 5-min batch metrics. |
| **Hopping** | Fixed size, **overlapping** by `advanceBy` (`size=5m, advance=1m`). One event belongs to multiple windows. | `TimeWindows.ofSizeAndGrace(5m, 30s).advanceBy(1m)` | Moving averages, rolling 5-min fraud checks updated every minute. |
| **Sliding** | **Data-driven** window `[t - diff, t]` created only when records arrive/expire; no empty fixed hops. | `SlidingWindows.ofTimeDifferenceAndGrace(5m, 30s)` | Exact rolling thresholds (e.g., $\ge 5$ orders in *any* 5-min span) & `KStream–KStream` joins. |
| **Session** | **Dynamic, per-key** window anchored by activity; closes after an **inactivity gap** (merges if late event bridges two sessions!). | `SessionWindows.ofInactivityGapAndGrace(15m, 1m)` | User clickstream/cart sessions, multi-step checkout funnels. |

### 2.6 Exactly-Once Semantics (EOS v2)
When `processing.guarantee = "exactly_once_v2"` (introduced in KIP-447, replaces legacy `exactly_once` / v1):
1. **Single Transactional Producer per `StreamThread`:** (v1 created one producer *per task*, exploding broker connections and `TransactionCoordinator` load; v2 shares one per thread).
2. **Atomic Read-Process-Write:** On commit interval (`commit.interval.ms`, default `100ms` under EOS vs `30s` under at-least-once), Kafka Streams wraps **output topic writes + changelog writes + `__consumer_offsets` commit** into a single Kafka transaction (`sendOffsetsToTransaction`).
3. **Zombie Fencing:** A crashed/stalled pod gets fenced out by the broker bumping the producer epoch on the `transactional.id`.
4. **Downstream Requirement:** Downstream consumers reading `fraud.alerts` must set `isolation.level=read_committed` so they skip aborted/uncommitted transaction markers.

---

## 3. Practical Code & Config Example (`analytics-service` Fraud Window Topology)

```yaml
spring:
  kafka:
    streams:
      application-id: analytics-fraud-detector
      bootstrap-servers: kafka-1:9092,kafka-2:9092,kafka-3:9092
      properties:
        processing.guarantee: exactly_once_v2
        num.stream.threads: 4
        num.standby.replicas: 1
        state.dir: /var/lib/kafka-streams/state # Mount on PersistentVolume in K8s!
        default.timestamp.extractor: com.ecommerce.analytics.OrderEventTimestampExtractor
        rocksdb.config.setter: com.ecommerce.analytics.BoundedRocksDbConfig # Cap off-heap memory!
```

```java
@Configuration
@EnableKafkaStreams
public class FraudDetectionTopology {

    @Bean
    public KStream<String, OrderPlaced> fraudTopology(StreamsBuilder builder,
                                                      Serde<OrderPlaced> orderSerde,
                                                      Serde<FraudAlert> alertSerde) {
        // 1. Source stream is keyed by orderId
        KStream<String, OrderPlaced> orders = builder.stream(
            "orders.events", Consumed.with(Serdes.String(), orderSerde)
        );

        // 2. Re-key by customerId (triggers internal repartition topic so all orders for one customer meet on one Task)
        orders
            .filter((orderId, order) -> order.totalCents() >= 10_000) // Stateless filter BEFORE repartitioning to cut traffic!
            .selectKey((orderId, order) -> order.customerId())
            .groupByKey(Grouped.with(Serdes.String(), orderSerde))
            // 3. Sliding 5-minute window with 30s grace period for late arrivals
            .windowedBy(SlidingWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(5), Duration.ofSeconds(30)))
            .count(Materialized.<String, Long, WindowStore<Bytes, byte[]>>as("customer-order-counts")
                .withKeySerde(Serdes.String())
                .withValueSerde(Serdes.Long()))
            // 4. Suppress intermediate ticks until window closes? Omit suppress() if instant fraud blocking is needed!
            .toStream()
            .filter((windowedKey, count) -> count >= 5)
            .map((windowedKey, count) -> KeyValue.pair(
                windowedKey.key(),
                new FraudAlert(
                    UUID.randomUUID().toString(),
                    windowedKey.key(),
                    count,
                    windowedKey.window().startTime(),
                    windowedKey.window().endTime()
                )
            ))
            .to("fraud.alerts", Produced.with(Serdes.String(), alertSerde));

        return orders;
    }
}
```

---

## 4. Trade-Offs: Kafka Streams vs. Apache Flink

| Dimension | Kafka Streams | Apache Flink |
|-----------|---------------|--------------|
| **Deployment Model** | **Library** embedded in your Spring Boot JVM app; scales via K8s pods / Consumer Groups. | **Dedicated Cluster** (JobManager + TaskManagers) with job submission lifecycle. |
| **Input / Output Sources** | **Kafka-to-Kafka only** (external DB calls break EOS & throughput). | Multi-source/sink (Kafka, Kinesis, Iceberg, S3, JDBC, Pulsar). |
| **Scale & State Size** | Great up to tens of GB per instance and Kafka-centric microservices. | Built for **TB-scale state**, complex CEP, cross-datacenter pipelines, and ML feature platforms. |
| **Watermarking & Event Time** | Partition/task-level `stream-time` (can skew if one partition is idle!). | Sophisticated distributed watermark barriers (Chandy–Lamport) & idle-source watermark alignment. |
| **Operational Overhead** | **Very Low** (same CI/CD & K8s footprint as existing Spring services). | **High** (cluster ops, checkpoint storage in S3/HDFS, savepoints). |
| **Verdict (14 YoE Rule)** | Default choice for **Spring Boot microservices** enriching, joining, or windowing Kafka topics. | Choose Flink when building a **shared company-wide data platform** or multi-TB stateful analytics. |

---

## 5. Production Gotchas

> **⚠️ Gotcha 1 — Unbounded RocksDB Off-Heap Memory OOMKilled by Kubernetes:**
> RocksDB runs in native C++ memory **outside the JVM `-Xmx` heap**. By default, each RocksDB instance (and there is one per state store *per partition task*!) allocates its own 50 MB+ block cache and write buffers. On a pod hosting 30 partition tasks, native memory silently grows past the container `memory.limit` and Kubernetes **OOMKills** the pod (`Exit Code 137`) even though JVM heap looks completely healthy! **Fix:** Implement `RocksDBConfigSetter` to share one bounded `LRUCache` and `WriteBufferManager` across all RocksDB instances in the JVM.

> **⚠️ Gotcha 2 — `Suppress` + Low-Traffic Partitions Stall Output Forever:**
> `Suppressed.untilWindowCloses()` only emits a closed window when `stream-time` advances past `windowEnd + grace`. Because `stream-time` advances **only when a new event arrives** on that task, a quiet partition during off-peak hours (e.g., 3 AM) freezes the final window emission until morning! Use `suppress` only on high-volume continuous streams, or emit real-time updates without `suppress` for alerting (`fraud.alerts`).

> **⚠️ Gotcha 3 — Changing Partition Counts or Topology State Store Names:**
> Renaming a state store or changing input topic partitions breaks the co-partitioning and changelog mapping (`<appId>-<storeName>-changelog`) on upgrade, requiring a full state reset (`kafka-streams-application-reset`) or blue-green deployment with a new `application.id`.

---

## 6. Interview Tips

> **🎯 Interview Tip — When to Introduce Kafka Streams vs. Plain `@KafkaListener`:**
> *"For single-event stateless transformations or writing to PostgreSQL, a standard Spring `@KafkaListener` is simpler and gives me transactional DB idempotency. I introduce Kafka Streams when the requirement needs **stateful time-window aggregations, stream-table enrichment joins, or sessionization** entirely within Kafka—because keeping state in local RocksDB backed by compacted changelog topics avoids turning PostgreSQL into a high-QPS state bottleneck."*

> **🎯 Interview Tip — Explaining Late Data & EOS v2 Concisely:**
> *"In Kafka Streams, business windows use **event time** (`occurredAt`), not wall-clock processing time, so replays stay deterministic. A **grace period** keeps windows open against advancing stream-time to absorb out-of-order arrivals before dropping stragglers. With `exactly_once_v2`, a single transactional producer per `StreamThread` atomically commits output records, changelog updates, and consumer offsets—preventing duplicate `FraudAlert` emissions during pod crashes."*
