# 06 — Messaging Patterns, Failure Playbooks & Interview Q&A

> **Tracker ID:** `M-01`–`M-05` *(Topic Synthesis & Closing Review)*  
> **Prerequisites:** `01`–`05`  
> **Target Depth:** 14 YoE Architectural Decision-Making, Production Incident Playbooks & Staff-Level Phrasing

---

## 1. Master Architecture & Broker Decision Cheatsheet

```text
  Need async messaging?
    │
    ├──► Need replayable event history, multi-consumer independent offsets,
    │    stream joins/windows, or >50k msg/s partitioned ordering?
    │      └──► APACHE KAFKA 3.8 (or AWS MSK / Confluent Cloud)
    │
    ├──► Need complex topic/header routing, per-message priority/TTL,
    │    or ultra-low-latency task queues where consumed msgs are deleted?
    │      └──► RABBITMQ 4.0 (Quorum Queues)
    │
    └──► On AWS, want zero-ops serverless elasticity, simple Pub/Sub fan-out,
         or variable-duration per-item worker tasks (10s–15m)?
           └──► AWS SNS (Fan-out) + SQS (Standard or High-Throughput FIFO)
```

### Quick-Reference Pattern Matrix (`order-service` Ecosystem)

| Problem to Solve | Recommended Pattern | Key Mechanism |
|------------------|---------------------|---------------|
| DB + Kafka atomicity (`order-service`) | **Transactional Outbox + Debezium CDC** | Single ACID commit to `orders` + `outbox_events`; WAL tailing via `EventRouter` |
| Duplicate deliveries on crash/retry | **Idempotent Consumer** | `processed_events(event_id PK)` in **same DB transaction** as business update |
| Poison pill blocking healthy orders | **Non-Blocking Retries + DLT** | Immediate DLT for deser/validation errors; `@RetryableTopic` exponential backoff for transient errors |
| Breaking schema changes across teams | **Schema Registry (`FULL_TRANSITIVE`)** | Avro/Protobuf + optional fields with defaults; `TopicRecordNameStrategy` for multi-event topics |
| 5 MB invoice PDF in an event | **Claim Check Pattern** | Store PDF in S3; publish `{s3Uri, sha256}` in Kafka |
| Rolling 5-min fraud count per customer | **Kafka Streams (`SlidingWindows` + EOS v2)** | Filter early → `selectKey(customerId)` → RocksDB + changelog → `exactly_once_v2` |

---

## 2. Production Failure Playbooks (14 YoE Incident Diagnosis)

### Scenario A: Consumer Lag Spikes Continuously During Normal Traffic
- **Symptoms:** `kafka_consumergroup_lag` climbs steadily on `payment-service`; partitions fall minutes/hours behind; no consumer crashes visible.
- **Root Causes & Fixes:**
  1. **Downstream Bottleneck (DB / Stripe HTTP):** Single-threaded partition consumer waiting 200ms per Stripe API call caps throughput at **5 msg/sec per partition**! *Fix:* Increase partitions + pods, or if strict per-order ordering isn't required inside the worker, decouple I/O with bounded async concurrency / Virtual Threads while tracking in-flight offsets carefully.
  2. **Hot Partition Skew:** One VIP merchant accounts for 70% of orders and shares one `merchantId` key → 1 pod is at 100% CPU while 11 pods sit idle. *Fix:* Key by `orderId` (higher cardinality), or salt hot keys when global key order isn't required.
  3. **Slow Serialization / GC Pauses / Undersized `fetch.max.bytes`:** Check HikariCP pool exhaustion (`pending` connections) and JVM GC pause logs.

### Scenario B: Kafka Rebalance Storm ("Stop-the-World" Loop + Massive Duplicates)
- **Symptoms:** Logs flood with `Revoking previously assigned partitions`, `CommitFailedException`, duplicate payment attempts, and lag oscillating wildly.
- **Root Causes & Fixes:**
  1. **`max.poll.interval.ms` Exceeded:** Consumer fetched `max.poll.records=500`, and processing took > 5 min (e.g., downstream DB lock wait) before calling `poll()` again. Coordinator assumes consumer is hung and kicks it out! *Fix:* Reduce `max.poll.records` (`25`–`50`), ensure HTTP/DB timeouts are strictly `< max.poll.interval.ms / max.poll.records`, and switch to `CooperativeStickyAssignor`.
  2. **Rolling K8s Deployment Churn:** Restarting 10 pods triggers 10 sequential rebalances. *Fix:* Enable **Static Group Membership** (`group.instance.id = POD_NAME`) with `session.timeout.ms = 45000` so quick restarts reclaim partitions with zero rebalance.

### Scenario C: PostgreSQL Primary Disk Hits 100% (`pg_wal` Full)
- **Symptoms:** `order-service` writes fail with `No space left on device`; `pg_wal` directory is 200 GB+.
- **Root Cause & Fix:** Debezium connector stopped or lost connectivity to Kafka Connect, leaving `debezium_orders_outbox_slot` active with a frozen `confirmed_flush_lsn`—preventing Postgres from recycling WAL segments. *Immediate Triage:* Drop or advance the stalled replication slot (`pg_drop_replication_slot`) to restore DB writes (then trigger a Debezium snapshot/reconcile). *Permanent Fix:* Set `max_slot_wal_keep_size` in Postgres, configure Debezium heartbeats, and page on slot lag MB.

### Scenario D: RabbitMQ Consumer Pods Crash with `OutOfMemoryError`
- **Symptoms:** `notification-service` crashes whenever a backlog builds up in `q.notification.dispatch`, then crashes the next pod in a cascading domino effect.
- **Root Cause & Fix:** Unbounded or excessive `prefetchCount` (`basic.qos`) caused RabbitMQ to push tens of thousands of queued messages into one consumer's JVM heap over TCP. *Fix:* Cap `spring.rabbitmq.listener.simple.prefetch` to `10`–`50` (for I/O-bound email/SMS tasks) and use Quorum Queues with `x-delivery-limit` to prevent infinite poison-pill requeue loops.

---

## 3. High-Signal Interview Q&A (14 YoE Calibration)

### Q1: "Why can't Kafka give us true end-to-end exactly-once delivery into PostgreSQL?"
> **Model Answer:** True end-to-end exactly-once delivery across two independent networked systems (Kafka + PostgreSQL) would require distributed two-phase commit (2PC) across the broker and database, which kills throughput and availability. Kafka's EOS (`exactly_once_v2`) only provides atomicity for **Kafka-to-Kafka** `consume-transform-produce` pipelines. For `payment-service` writing to PostgreSQL, we combine **At-Least-Once delivery** (manual offset commit *after* DB commit) with an **Idempotent Consumer** (`INSERT INTO processed_events(event_id) ON CONFLICT DO NOTHING` inside the same ACID DB transaction). That gives us **effectively-once processing**.

### Q2: "When would you choose RabbitMQ (or SQS) over Kafka?"
> **Model Answer:** Whenever I'm distributing **work/tasks** rather than streaming **immutable domain history**. For example, generating PDFs or dispatching emails/SMS where: (1) tasks take variable time (100ms to 30s) and per-partition head-of-line blocking in Kafka would stall healthy messages behind a slow task, (2) consumers scale independently beyond a fixed partition count (`competing consumers`), or (3) I need AMQP topic/header routing or per-message TTL/priority without maintaining long-term log retention. Conversely, if multiple independent services need to replay events, maintain strict per-`orderId` ordering, or run windowed aggregations, I choose Kafka.

### Q3: "How do you guarantee strict ordering per `orderId` without creating a single-threaded bottleneck?"
> **Model Answer:** In Kafka, we partition by `orderId`. Because `hash(orderId) % numPartitions` maps all lifecycle events (`OrderPlaced`, `PaymentAuthorized`, `ShipmentDispatched`) for a given order to the **same partition**, and one partition is owned by one consumer thread in a group, per-order ordering is guaranteed while scaling horizontally across `N` partitions (e.g., 32 partitions across 8 pods × 4 concurrency). If multiple event schemas share that ordered timeline, we put them on one topic (`orders.events`) using Schema Registry's `TopicRecordNameStrategy`. What we *never* do is introduce a single global 1-partition topic, or blindly use async thread pools inside `@KafkaListener` that commit offsets out of order.

### Q4: "What happens if we enable `acks=1` instead of `acks=all` for `OrderPlaced`?"
> **Model Answer:** With `acks=1`, the partition leader ACKs as soon as the record hits its own OS Page Cache—before followers replicate it. If that leader broker crashes 2ms later (or experiences a disk failure before replication), an ISR follower becomes leader **without** that `OrderPlaced` event, yet the producer already told the client it succeeded—causing silent data loss. For transactional events, we enforce the durability triad: `acks=all`, `replication.factor=3`, `min.insync.replicas=2`, and `unclean.leader.election.enable=false`.

### Q5: "Walk me through how you handle a Poison Pill in Kafka without halting the rest of the orders on that partition."
> **Model Answer:** Blocking indefinitely on a bad record causes head-of-line blocking across thousands of valid orders on that partition. We separate errors into two classes via Spring Kafka's `DefaultErrorHandler` or `@RetryableTopic`:
> 1. **Non-retryable errors** (`DeserializationException`, `MessageConversionException`, schema/validation bugs) skip retries immediately and publish straight to `orders.events.dlt` with diagnostic headers (`exception`, `original-offset`, `traceId`), while advancing the main partition offset.
> 2. **Transient errors** (DB connection blip, HTTP 503) do 1–2 short in-memory retries with jitter, then route to **non-blocking retry topics** (`retry-10s`, `retry-60s`) before landing in `.dlt` if exhausted. That unblocks the main partition immediately. Then we alert on DLT depth > 0 and replay once the bug/data is fixed.

### Q6: "Why did we pick Debezium CDC over a `@Scheduled` Outbox Poller—or vice versa?"
> **Model Answer:** Both solve the Dual-Write Problem using the same `outbox_events` table. I pick a **Polling Publisher** (`SELECT ... FOR UPDATE SKIP LOCKED`) when the team doesn't operate Kafka Connect yet, throughput is modest (<500 events/s), and 500ms–1s latency is fine. I move to **Debezium CDC** when we need sub-100ms latency, zero SQL polling/vacuum churn on primary DBs, and strict WAL commit ordering across high-volume services—provided we put operational guardrails around PostgreSQL replication slots (`max_slot_wal_keep_size`, slot lag alerts, and Debezium heartbeats).

### Q7: "How do you safely evolve an event schema when producer and consumer teams deploy independently?"
> **Model Answer:** Use Confluent Schema Registry with Avro or Protobuf and enforce **`FULL_TRANSITIVE`** compatibility. Under `FULL_TRANSITIVE`, producers can only add optional fields *with default values* or remove optional fields *with defaults*—never change field types or drop required fields. That guarantees V1 consumers can read V2 events and V2 consumers can read V1 events (including historical replay), so teams deploy in any order without coordinated release trains. For breaking semantic changes (e.g., splitting `amount` into multi-currency objects), publish a new versioned event/topic (`orders.events.v2`) and run dual-publishing during migration.

### Q8: "In Kafka Streams, why did our pod get `OOMKilled` by Kubernetes when JVM heap was only 40% used?"
> **Model Answer:** Because Kafka Streams' stateful operators (`count`, `aggregate`, windowed joins) store state in **embedded RocksDB**, which allocates native C++ memory **off-heap** (block cache, memtables/write buffers, index/filter blocks) outside `-Xmx`. By default, every partition task creates its own RocksDB instance with separate caches. On a pod assigned many partitions, native memory silently blows past the Kubernetes container memory limit (`Exit Code 137`). The fix is configuring a shared `RocksDBConfigSetter` with a bounded `LRUCache` and `WriteBufferManager` across all tasks, plus sizing container memory as `JVM Heap + RocksDB Off-Heap Cap + OS Page Cache headroom`.

---

## 4. Pre-Interview 60-Second Rapid Checklist

- [ ] **Durability Triad:** `acks=all` + `RF=3` + `min.insync.replicas=2` + `unclean.leader.election.enable=false`.
- [ ] **Producer Safety:** `enable.idempotence=true` (prevents broker-retry duplicates, *not* app-restart duplicates).
- [ ] **Consumer Safety:** `enable.auto.commit=false` + `CooperativeStickyAssignor` + `group.instance.id` + DB `processed_events` dedup.
- [ ] **Rebalance Tuning:** `max.poll.records` small enough that worst-case batch latency is well below `max.poll.interval.ms`.
- [ ] **Poison Pills:** Classify non-retryable vs transient; never `requeue=true` blindly; alert & replay from DLT/DLQ.
- [ ] **Atomicity:** Never dual-write DB + Kafka; use **Transactional Outbox** (+ Debezium CDC with WAL slot guardrails).
- [ ] **Schemas:** `FULL_TRANSITIVE` in Schema Registry; `TopicRecordNameStrategy` if multiplexing event types on one ordered topic.
- [ ] **Streams:** `filter()` before `selectKey()`, `num.standby.replicas=1` + PVs, bounded RocksDB off-heap cache, `grace()` on event-time windows, `exactly_once_v2`.
