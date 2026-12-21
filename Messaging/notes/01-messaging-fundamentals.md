# 01 — Messaging Fundamentals

> **Tracker ID:** `M-01`  
> **Prerequisites:** None *(Foundation for `M-02`–`M-05`)*  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Kafka 3.3.x · Spring AMQP 3.2.x · PostgreSQL

---

## 1. Concept / Mental Model

Synchronous HTTP/gRPC calls couple services in **time** (both must be up simultaneously), **capacity** (traffic spikes cascade directly to downstream DBs), and **topology** (the caller must know every downstream consumer). Asynchronous messaging breaks those couplings:

- **Temporal Decoupling:** `order-service` succeeds even if `notification-service` is restarting or deploying.
- **Load Leveling (Shock Absorber):** Flash-sale spikes buffer in the broker so `payment-service` and `inventory-service` process at sustainable DB pool capacity.
- **Fan-Out Extensibility:** Adding `analytics-service` or `loyalty-service` to consume `OrderPlaced` requires zero changes to `order-service`.

Two foundational topologies govern how messages move from producers to consumers:

```text
  POINT-TO-POINT (COMPETING CONSUMERS / QUEUE)
  ┌──────────┐     ┌─────────────────────────┐     ┌──────────────────┐
  │ Producer │────►│ [ m4 ][ m3 ][ m2 ][ m1 ] │────►│ Worker 1 (m1,m3) │
  └──────────┘     │   (Each msg delivered   │     ├──────────────────┤
                   │    to ONE consumer)     │────►│ Worker 2 (m2,m4) │
                   └─────────────────────────┘     └──────────────────┘

  PUB / SUB (FAN-OUT / TOPIC)
  ┌──────────┐     ┌─────────────────────────┐     ┌──────────────────┐
  │ order-   │────►│   Topic: orders.events  │────►│ payment-service  │ (gets m1,m2)
  │ service  │     │   [ m1 ][ m2 ]          │     ├──────────────────┤
  └──────────┘     │  (Each subscriber gets  │────►│ inventory-service│ (gets m1,m2)
                   │   its own copy)         │     ├──────────────────┤
                   └─────────────────────────┘────►│ analytics-service│ (gets m1,m2)
                                                   └──────────────────┘
```

> **Core Mental Model:** Messaging is not "fire and forget"—it trades synchronous **request-response simplicity** for **eventual consistency, duplicate handling, and poison-pill isolation**. At 14 YoE, interviewers expect you to design the failure path *first* (duplicates, out-of-order arrival, downstream outages), not the happy path.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Point-to-Point vs. Pub/Sub (and How Kafka Bridges Both)
- **Point-to-Point (Queue):** Designed for **commands / work items** (e.g., `SendOrderConfirmationEmail`). Multiple instances of `notification-service` compete for messages; each message is processed by **one** instance. Scaling consumers horizontally increases throughput.
- **Pub/Sub (Topic):** Designed for **domain facts / events** (e.g., `OrderPlaced`). Every interested bounded context receives a copy independently.
- **Hybrid Model (Kafka Consumer Groups & SNS-to-SQS):**
  - Across *different* consumer groups (`payment-group`, `inventory-group`), Kafka behaves as **Pub/Sub**—every group gets all events.
  - Within the *same* consumer group (`payment-group-1`, `payment-group-2`), Kafka partitions act as **Point-to-Point**—each partition is owned by one consumer instance.
  - In AWS, **SNS (Pub/Sub)** fans out to dedicated **SQS Queues (Point-to-Point)** per microservice.

### 2.2 Push vs. Pull Consumption & Backpressure
| Dimension | Push Model (e.g., RabbitMQ AMQP) | Pull Model (e.g., Kafka, SQS) |
|-----------|----------------------------------|-------------------------------|
| **Mechanic** | Broker pushes frames over persistent TCP socket up to consumer's `prefetch` limit. | Consumer explicitly polls broker (`poll(timeout)` / `ReceiveMessage`) when ready. |
| **Latency** | Very low (~sub-ms to single-digit ms). | Slightly higher if polling/batching (`fetch.min.bytes`, `linger`), though long-polling minimizes it. |
| **Backpressure** | Requires explicit flow control (`basic.qos` prefetch); unbounded prefetch causes consumer OOM. | **Built-in:** Consumer only pulls what its threads/DB pool can absorb (`max.poll.records`). |
| **Batching Efficiency** | Primarily per-message acks/delivery (though multi-ack exists). | Naturally pulls & processes batches, ideal for bulk DB inserts or vectorized analytics. |

### 2.3 Delivery Guarantees & Why "Exactly-Once Delivery" Is a Myth
Across an unreliable network where either the producer, broker, or consumer can crash between **executing side effects** and **sending/receiving an ACK**, three semantics exist:

1. **At-Most-Once:** Consumer ACKs *before* processing (or producer uses `acks=0`). If consumer crashes mid-work, the message is **lost**. Acceptable only for loss-tolerant telemetry/metrics.
2. **At-Least-Once:** Consumer ACKs *after* processing and persisting state. If consumer crashes *after* updating PostgreSQL but *before* sending the ACK to the broker, the broker redelivers the message. **Zero data loss, but duplicates will happen.**
3. **Effectively-Once (Idempotent Processing):** True end-to-end "exactly-once delivery" over arbitrary external systems (DB + HTTP + Email) is impossible (FLP/Two Generals' Problem). Instead, production systems achieve **effectively-once processing** via:
   $$\text{Effectively-Once} = \text{At-Least-Once Delivery} + \text{Idempotent Consumer}$$
   *(Note: Kafka's "Exactly-Once Semantics" / EOS only guarantees atomicity within Kafka → Kafka `consume-transform-produce` pipelines; once you touch PostgreSQL or Stripe, you still need consumer idempotency.)*

### 2.4 Idempotent Consumers & Deduplication Patterns
When `OrderPlaced` arrives twice at `payment-service`, you must never charge the customer's card twice.

```text
  Message (eventId = e-101)
         │
         ▼
  ┌────────────────────────────────────────────────────────┐
  │ BEGIN LOCAL DB TRANSACTION (PostgreSQL)                │
  │   1. INSERT INTO processed_events(event_id)            │
  │      VALUES ('e-101') ON CONFLICT DO NOTHING;          │
  │   2. IF rows_affected == 0 ──► ROLLBACK & ACK (Dup!)   │
  │   3. ELSE ──► Execute business mutation (INSERT/UPDATE)│
  │ COMMIT TRANSACTION                                     │
  └────────────────────────────────────────────────────────┘
         │
         ▼
     ACK to Broker
```

**Three Production Idempotency Mechanisms:**
1. **Deduplication Table (Same ACID DB Transaction):** Store `event_id` (UUID) in `processed_events` with a `PRIMARY KEY` or `UNIQUE` constraint inside the **exact same database transaction** as the business state change. Atomic, zero dual-write gap. Requires periodic TTL pruning (e.g., partition `processed_events` by day/week and drop old partitions).
2. **Natural / State-Machine Idempotency:** Design updates to be inherently idempotent using monotonic state transitions or version checks:
   `UPDATE orders SET status = 'PAID', version = version + 1 WHERE order_id = ? AND status = 'PENDING_PAYMENT';`
   If 0 rows updated because it's already `PAID`, safely skip and ACK.
3. **Distributed Cache (`Redis SETNX`) — Use with Caution:** Fast, reduces DB write load, *but* introduces a dual-write gap: if Redis succeeds and DB fails (or Redis evicts the key early), you either drop valid work or double-process. Only use Redis dedup for non-financial side effects or as a fast *first-pass filter* backed by DB constraints.

### 2.5 Poison Pills, Retries & Dead Letter Queues (DLQ / DLT)
A **Poison Pill** is a message that fails repeatedly and can never succeed—for example, corrupted JSON, a schema mismatch (`DeserializationException`), or a permanent domain violation (`NullPointerException` / invalid `currency`).

- **Why Blind Infinite Retries Kill Systems:**
  - In a **partitioned log (Kafka)**, blocking on a poison pill halts the entire partition (**head-of-line blocking**), causing unbounded consumer lag for thousands of healthy orders behind it.
  - In a **queue (RabbitMQ/SQS)**, immediate `requeue=true` creates a tight **CPU/log spin loop** that saturates brokers and downstream DBs.
- **Layered Error Handling Strategy:**
  1. **Non-Retryable Errors (Deserialization / Validation):** Route **immediately** to the Dead Letter Queue/Topic (`orders.events.dlt`). Retrying malformed JSON 5 times wastes time.
  2. **Transient Errors (DB deadlock, network blip, 503):** Retry a bounded number of times with **exponential backoff + jitter**.
     - *Short in-memory retries* (e.g., 2 retries at 200ms, 500ms) recover micro-glitches without shuffling messages.
     - *Non-blocking Retry Topics* (`orders.events.retry-0`, `retry-1` with longer delays like 10s, 60s) unblock the main partition for subsequent orders while isolating slow failures.
  3. **Exhausted Retries → DLQ / DLT:** Park the failed message with diagnostic headers (`x-exception-message`, `x-original-topic`, `x-original-offset`, `x-correlation-id`). Alert on DLQ depth > 0, inspect root cause, fix bug/data, and replay selectively.

```text
  orders.events ──► [Consumer] ──► Success ──► ACK
                         │
              ┌──────────┴──────────┐
   Non-Retryable             Transient Error
   (Deser / Bad Data)        (DB Timeout / 503)
              │                     │
              │                     ▼
              │         [Retry Topic 10s → 60s]
              │                     │ (Retries Exhausted)
              ▼                     ▼
         ┌─────────────────────────────┐
         │   orders.events.dlt (DLQ)   │ ──► Alert + Fix + Replay Tool
         └─────────────────────────────┘
```

### 2.6 Backpressure & Consumer Lag
- **Consumer Lag** is the delta between the **latest produced offset** (log end offset) and the **last committed consumer offset** (or queue depth + oldest message age in RabbitMQ/SQS).
- **Time Lag > Offset Lag:** 10,000 messages lag at 10,000 msg/sec is only 1 second behind; 10,000 messages lag at 10 msg/sec is 16+ minutes of SLA breach. Always monitor **oldest unacknowledged message age / time lag**.
- **Backpressure Mechanisms:**
  - Never spawn unbounded virtual/platform threads per message inside `@KafkaListener` and commit the offset before the async task finishes—this breaks backpressure (leading to OOM) and turns At-Least-Once into At-Most-Once!
  - Either process synchronously on the consumer thread (matching concurrency to partition count / listener concurrency) or use a **bounded semaphore / `pause()` & `resume()`** on the consumer container when downstream pools saturate.

---

## 3. Practical Code & Config Example (Shared Domain: `payment-service`)

Below is an idempotent `OrderPlaced` consumer in `payment-service` (Java 21 + Spring Boot 3.4) using a PostgreSQL deduplication table inside the same ACID transaction as the payment record:

```java
// Immutable Java 21 domain event matching shared roadmap model
public record OrderPlacedEvent(
    UUID eventId,
    UUID orderId,
    UUID customerId,
    List<OrderItem> items,
    long totalCents,
    String currency,
    Instant occurredAt
) {
    public record OrderItem(String sku, int quantity, long unitPriceCents) {}
}
```

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class OrderPlacedProcessor {

    private final ProcessedEventRepository processedEventRepo;
    private final PaymentRepository paymentRepo;
    private final PaymentGatewayClient gatewayClient;

    /**
     * Processes OrderPlaced with Effectively-Once DB semantics.
     * Note: External gateway calls must also pass orderId/eventId as an idempotency key!
     */
    @Transactional
    public void handle(OrderPlacedEvent event) {
        // 1. Atomic deduplication gate inside the SAME local DB transaction
        int inserted = processedEventRepo.insertIfAbsent(
            event.eventId(),
            "OrderPlaced",
            Instant.now()
        );

        if (inserted == 0) {
            log.info("Duplicate eventId={} for orderId={}, skipping safely",
                event.eventId(), event.orderId());
            return; // Caller will ACK cleanly
        }

        // 2. Natural state guard: prevent double payment even if eventId changed on producer replay
        if (paymentRepo.existsByOrderId(event.orderId())) {
            log.warn("Payment already exists for orderId={}, skipping", event.orderId());
            return;
        }

        // 3. Persist PENDING payment first (or use idempotency-key with PSP like Stripe)
        var payment = Payment.pending(event.orderId(), event.customerId(), event.totalCents(), event.currency());
        paymentRepo.save(payment);

        // External call uses event.orderId().toString() as Idempotency-Key header
        var authResult = gatewayClient.authorize(event.orderId(), event.totalCents(), event.currency());
        payment.markAuthorized(authResult.providerTxId());
        paymentRepo.save(payment);
    }
}
```

```java
public interface ProcessedEventRepository extends JpaRepository<ProcessedEvent, UUID> {

    @Modifying
    @Query(value = """
        INSERT INTO processed_events (event_id, event_type, processed_at)
        VALUES (:eventId, :eventType, :processedAt)
        ON CONFLICT (event_id) DO NOTHING
        """, nativeQuery = true)
    int insertIfAbsent(UUID eventId, String eventType, Instant processedAt);
}
```

> **Notice the DB Transaction Boundary:** If `gatewayClient.authorize(...)` throws a transient `503 Service Unavailable`, `@Transactional` rolls back **both** the `Payment` row and the `processed_events` row. On broker retry, `insertIfAbsent` returns `1` again and the payment is retried cleanly.

---

## 4. Trade-offs & Comparisons

### Deduplication Strategies
| Strategy | Consistency | Latency / DB Load | Operational Cost | Best Fit |
|----------|-------------|-------------------|------------------|----------|
| **DB Dedup Table (`ON CONFLICT DO NOTHING`)** | **Strong** (same ACID tx as mutation) | +1 index write per event | Needs periodic partition drop / TTL cleanup | Financial, order, inventory state mutations |
| **State-Machine / Version Guard** | **Strong** | Zero extra table | Requires natural unique key (`order_id`) & strict states | Entity lifecycle updates (`PENDING` → `PAID`) |
| **Redis `SETNX` + TTL** | **Weak** (dual-write gap with DB) | Sub-ms, offloads DB | Eviction or crash causes gaps; TTL expiry replays dup | Ephemeral notifications, metrics, cache warming |

### Blocking vs. Non-Blocking Retries
| Approach | Partition Ordering | Lag Impact on Poison Pill | Complexity | Best Fit |
|----------|-------------------|---------------------------|------------|----------|
| **Blocking Retry (In-Memory Backoff)** | **Preserved strictly** | High — stalls partition during backoff | Low | Strict per-key ordering (`OrderPlaced` → `OrderCancelled`) |
| **Non-Blocking Retry Topics** | **Relaxed** (other keys leapfrog) | Zero impact on healthy traffic | Medium (extra topics + consumers) | High-throughput pipelines where independent keys can overtake |

---

## 5. Gotchas

> **⚠️ Gotcha:** **Calling external HTTP APIs inside `@Transactional` without an Idempotency Key.**  
> If `gatewayClient.authorize()` succeeds at Stripe, and then PostgreSQL throws a connection timeout on `COMMIT`, Spring rolls back `processed_events`. When Kafka redelivers `OrderPlaced`, your service will call Stripe a second time—charging the customer twice unless you passed `orderId` as Stripe's `Idempotency-Key` (or split into a pending DB commit + async Saga step).

> **⚠️ Gotcha:** **Swallowing exceptions in `@KafkaListener` or `@RabbitListener` without rethrowing.**  
> Catching `Exception` inside your listener just to `log.error(...)` tells Spring the message succeeded. Spring commits the offset / sends `basic.ack`, silently dropping the event instead of triggering retries and the DLQ.

> **⚠️ Gotcha:** **Non-blocking Retry Topics break per-key causal ordering.**  
> If `OrderPlaced (v1)` fails transiently and moves to `retry-10s`, while `OrderCancelled (v2)` arrives 1 second later on the main topic, `OrderCancelled` will process *before* `OrderPlaced`! If strict causal ordering per `orderId` matters, either use blocking retries or store out-of-order tombstones/version checks.

> **⚠️ Gotcha:** **Unbounded `processed_events` table growth.**  
> A deduplication table without retention grows into hundreds of gigabytes, bloating B-Tree indexes and tanking `INSERT` throughput. Partition `processed_events` by `processed_at` (daily/weekly PostgreSQL range partitions) and `DROP TABLE` partitions older than your broker retention + replay window.

---

## 6. Interview Tips

> **🎯 Interview Tip:** **How to frame "Exactly-Once" in 15 seconds:**  
> *"Brokers can give us At-Least-Once delivery cheaply, and Kafka gives EOS inside Kafka-to-Kafka streams, but true end-to-end exactly-once delivery across a broker and an external database doesn't exist. In production, we combine At-Least-Once delivery with an Idempotent Consumer—persisting an `event_id` deduplication record in the same local ACID transaction as the domain mutation, plus passing idempotency keys to external PSPs."*

> **🎯 Interview Tip:** **When asked about Poison Pills & DLQ design:**  
> Always separate **retryable transient faults** (network/DB timeouts → exponential backoff + jitter) from **non-retryable faults** (corrupt payload, `DeserializationException`, business rule rejection → straight to DLT). Mention head-of-line blocking on Kafka partitions and the trade-off between blocking vs. non-blocking retry topics with respect to causal ordering.
