# 03 — RabbitMQ & Broker Comparison (Kafka vs. RabbitMQ vs. AWS SQS/SNS)

> **Tracker ID:** `M-03`  
> **Prerequisites:** `01` (`M-01`), `02` (`M-02`)  
> **Pinned Stack:** RabbitMQ 4.0 (AMQP 0-9-1, Quorum Queues) · AWS SQS & SNS · Apache Kafka 3.8 · Java 21 · Spring Boot 3.4.x · Spring AMQP 3.2.x

---

## 1. Concept / Mental Model

Where Apache Kafka is a **dumb broker / smart consumer** (immutable log, consumers track offsets and pull), RabbitMQ and AWS SQS/SNS follow the **smart broker / dumb consumer** paradigm:

- **RabbitMQ (Traditional Message Broker):** Excels at **complex routing** (Exchanges & Bindings), **per-message delivery tracking** (priority, TTL, individual ack/nack), and **low-latency task queues** where messages are **deleted once acknowledged**.
- **AWS SQS + SNS (Cloud-Managed Serverless Messaging):** Zero broker cluster management, pay-per-request elastic scaling, built-in **visibility timeout** lease semantics, and native AWS IAM/Lambda/ECS integration.

```text
  RABBITMQ (AMQP 0-9-1 ROUTING)
  ┌──────────────┐     ┌──────────────────┐   Routing Key    ┌─────────────────────┐
  │ payment-     │────►│ Exchange         │──"order.paid"───►│ q.notify.email      │
  │ service      │     │ (Topic / Direct  │                  ├─────────────────────┤
  └──────────────┘     │  / Fanout)       │──"order.#"──────►│ q.notify.sms        │
                       └──────────────────┘                  └─────────────────────┘

  AWS SNS + SQS FAN-OUT
  ┌──────────────┐     ┌──────────────────┐                  ┌─────────────────────┐
  │ order-       │────►│ SNS Topic        │──(Filter: paid)─►│ SQS: email-queue    │
  │ service      │     │ (Pub/Sub Fan-out)│                  ├─────────────────────┤
  └──────────────┘     │                  │──(All events)───►│ SQS: audit-queue    │
                       └──────────────────┘                  └─────────────────────┘
```

> **Core Mental Model:** Choose **Kafka** when you need an **event log** (high-throughput streaming, multiple independent consumers replaying history, stream processing, strict partitioned ordering). Choose **RabbitMQ or SQS/SNS** when you need **task/work distribution** (complex routing, per-message ack/retry, long per-item processing without partition blocking, or zero-ops serverless fan-out).

---

## 2. How It Works (Internals & Mechanics)

### 2.1 RabbitMQ AMQP 0-9-1 Model: Exchanges, Bindings & Queues
In AMQP 0-9-1, producers **never publish directly to a queue**. They publish to an **Exchange** with a `routingKey` and headers; the Exchange evaluates **Bindings** to route copies into zero or more **Queues**.

| Exchange Type | Routing Logic | E-Commerce Example (`notification-service`) |
|---------------|---------------|-------------------------------------------|
| **Direct** | Exact match: `message.routingKey == binding.key` | `payments.direct` routes `"payment.failed"` → `q.payment.alerts` |
| **Fanout** | Ignores routing key; broadcasts to **all** bound queues | `orders.fanout` broadcasts `OrderPlaced` to email, SMS, and audit queues |
| **Topic** | Wildcard pattern matching (`*` = 1 dot-delimited word, `#` = 0+ words) | `events.topic` binds `order.*.failed` → Ops queue; `order.#` → Audit queue |
| **Headers** | Matches AMQP message header key-value pairs (`x-match: all\|any`) | Route `region=EU` + `priority=high` without encoding metadata into routing keys |

### 2.2 RabbitMQ 4.0 Queue Types: Quorum vs. Classic vs. Streams
A major change in **RabbitMQ 4.0**: legacy **Classic Mirrored Queues** (which had notorious split-brain and synchronization stall bugs) have been **completely removed**.

1. **Quorum Queues (Default for Durable Production Queues):**
   - Backed by **Raft consensus** across an odd number of nodes (3 or 5). Every message write and ack is replicated to a quorum before confirmation.
   - **Built-in Poison Message Protection:** Tracks `x-delivery-count`; you can configure `x-delivery-limit` (e.g., `5`) so RabbitMQ automatically dead-letters or drops poison messages without infinite requeue loops.
   - **Trade-off:** Higher replication overhead than Classic non-mirrored queues; designed for safety and data integrity, not massive unbounded queue backlogs in RAM.
2. **Classic Queues (Non-Mirrored):** Single-node only. Fast for ephemeral/transient RPC replies or non-critical caches, **no HA failover**.
3. **RabbitMQ Streams (Introduced 3.9+, Enhanced in 4.0):** Append-only, non-destructive log queues supporting offset tracking, replayability, and ~1M+ msg/sec throughput—RabbitMQ's answer when a single workload needs Kafka-like log semantics inside an existing RabbitMQ cluster.

### 2.3 Prefetch QoS, Acks/Nacks & Dead Letter Exchanges (DLX)
- **Prefetch (`basic.qos` / `prefetchCount`):**
  - RabbitMQ **pushes** messages over a persistent TCP channel. Without `prefetchCount` (default unlimited in raw AMQP; Spring AMQP defaults to `250`), RabbitMQ floods a single consumer's JVM buffer—causing **OOM** and **unfair work distribution** (a slow worker hoards messages while idle workers starve).
  - **Tuning Rule:** Set `prefetch=1`–`10` for slow, variable-time tasks (PDF generation, external SMTP/SMS calls); set `prefetch=50`–`250` for fast microsecond DB updates.
- **Consumer Acknowledgements:**
  - `basic.ack`: Message processed, safe to delete from queue.
  - `basic.nack(requeue=false)` / `basic.reject`: Reject permanently → routed to the queue's configured **Dead Letter Exchange (`x-dead-letter-exchange`)** if defined, or dropped!
  - `basic.nack(requeue=true)`: Put back at head of queue. **Dangerous** for deterministic failures (causes infinite tight loop unless capped by Quorum Queue `delivery-limit`).
- **TTL + DLX Delayed Retry Pattern:** Publish failed message to a staging queue with `x-message-ttl=30000` and `x-dead-letter-exchange` pointing back to the main exchange.
  - *Caveat:* RabbitMQ only expires TTL messages at the **head of the queue**. Mixing 5s TTL and 60s TTL messages in the same retry queue blocks the 5s message behind the 60s one! Use **separate per-delay retry queues** (`retry.10s`, `retry.60s`) or the delayed-message exchange plugin.

### 2.4 AWS SQS & SNS Internals (Cloud-Managed Contrast)
- **SNS (Simple Notification Service):** Pure **Pub/Sub** push broadcaster. Zero storage/replay—delivers immediately to SQS queues, HTTP webhooks, or Lambda. Supports **Subscription Filter Policies** (JSON attribute matching) so `notification-service` only receives `eventType = "OrderPlaced"`.
- **SQS (Simple Queue Service):** Pull-based **Point-to-Point** queue with **Visibility Timeout**:
  1. Consumer polls (`WaitTimeSeconds=20` for **Long Polling**—eliminates empty polling cost and reduces latency).
  2. SQS hides the message for `VisibilityTimeout` (e.g., 30s). It is **not** deleted yet!
  3. If consumer finishes, it calls `DeleteMessage`. If consumer crashes or takes > 30s, the message reappears for another worker (**At-Least-Once**). Slow tasks must call `ChangeMessageVisibility` as a lease heartbeat.
  4. When `ApproximateReceiveCount > maxReceiveCount`, SQS **Redrive Policy** moves it automatically to an SQS DLQ.
- **Standard SQS vs. FIFO SQS:**
  - **Standard:** Nearly unlimited TPS, at-least-once, best-effort ordering, occasional duplicates.
  - **FIFO:** Strict ordering **per `MessageGroupId`** (e.g., `orderId`) + exact-once deduplication within a **5-minute window** via `MessageDeduplicationId` (or content-based dedup). Throughput capped at 300 TPS (3,000 batched) standard, or up to ~70,000+ TPS with **High Throughput FIFO** mode (`perMessageGroupId` partitioning).

---

## 3. Practical Code & Config Example (RabbitMQ 4.0 + Spring AMQP 3.2)

Implementing `notification-service` consuming `PaymentAuthorized` and `OrderPlaced` via a Topic Exchange, Quorum Queue, `prefetch`, and Dead Letter Exchange:

```yaml
spring:
  rabbitmq:
    host: rabbitmq.internal
    port: 5672
    listener:
      simple:
        acknowledge-mode: manual # Explicit ack/nack only
        prefetch: 20             # Prevent consumer OOM & uneven distribution
        concurrency: 3
        max-concurrency: 10
        default-requeue-rejected: false # Route rejected exceptions to DLX instead of infinite requeue
```

```java
@Configuration
public class NotificationAmqpConfig {

    public static final String EVENTS_EXCHANGE = "ecommerce.events.topic";
    public static final String NOTIFY_QUEUE = "q.notification.dispatch";
    public static final String DLX_EXCHANGE = "ecommerce.dlx";
    public static final String NOTIFY_DLQ = "q.notification.dispatch.dlq";

    @Bean
    public TopicExchange eventsExchange() {
        return ExchangeBuilder.topicExchange(EVENTS_EXCHANGE).durable(true).build();
    }

    @Bean
    public DirectExchange deadLetterExchange() {
        return ExchangeBuilder.directExchange(DLX_EXCHANGE).durable(true).build();
    }

    @Bean
    public Queue notificationQueue() {
        return QueueBuilder.durable(NOTIFY_QUEUE)
            .quorum() // RabbitMQ 4.0 Raft-based HA queue (replaces Classic Mirrored)
            .deadLetterExchange(DLX_EXCHANGE)
            .deadLetterRoutingKey("notification.dead")
            .deliveryLimit(5) // Quorum-native poison pill protection
            .build();
    }

    @Bean
    public Queue notificationDlq() {
        return QueueBuilder.durable(NOTIFY_DLQ).quorum().build();
    }

    @Bean
    public Binding orderPlacedBinding() {
        // Matches order.placed, payment.authorized, shipment.dispatched
        return BindingBuilder.bind(notificationQueue())
            .to(eventsExchange())
            .with("order.placed");
    }

    @Bean
    public Binding paymentAuthorizedBinding() {
        return BindingBuilder.bind(notificationQueue())
            .to(eventsExchange())
            .with("payment.authorized");
    }

    @Bean
    public Binding dlqBinding() {
        return BindingBuilder.bind(notificationDlq())
            .to(deadLetterExchange())
            .with("notification.dead");
    }

    @Bean
    public MessageConverter jacksonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class NotificationListener {

    private final NotificationDispatcher dispatcher;

    @RabbitListener(queues = NotificationAmqpConfig.NOTIFY_QUEUE)
    public void onMessage(NotificationPayload payload,
                          Channel channel,
                          @Header(AmqpHeaders.DELIVERY_TAG) long deliveryTag) throws IOException {
        try {
            dispatcher.sendEmailOrSms(payload);
            channel.basicAck(deliveryTag, false); // Ack single message
        } catch (TransientProviderException ex) {
            log.warn("SMTP/SMS transient error for orderId={}, requeueing", payload.orderId(), ex);
            // Safe with Quorum Queue deliveryLimit(5) — after 5 attempts it auto-moves to DLX
            channel.basicNack(deliveryTag, false, true);
        } catch (Exception ex) {
            log.error("Permanent failure for orderId={}, dead-lettering", payload.orderId(), ex);
            // requeue=false routes straight to ecommerce.dlx -> q.notification.dispatch.dlq
            channel.basicNack(deliveryTag, false, false);
        }
    }
}
```

---

## 4. Trade-offs & Comparisons

### Deep Architectural Comparison: Kafka vs. RabbitMQ vs. AWS SQS + SNS

| Dimension | Apache Kafka 3.8 (KRaft) | RabbitMQ 4.0 (AMQP / Quorum) | AWS SQS + SNS |
|-----------|--------------------------|------------------------------|---------------|
| **Core Abstraction** | Distributed append-only commit log | Smart message broker (Exchanges → Queues) | Managed Pub/Sub (SNS) + Pull Queue (SQS) |
| **Consumption Model** | **Pull** (Consumer polls batches) | **Push** (Broker pushes up to `prefetch`) | **Pull** (Long-polling up to 10 msgs/req) |
| **Message Lifecycle** | Retained by time/size (`7d`, compacted); **replayable** | Deleted immediately on `basic.ack` *(unless RabbitMQ Streams)* | Deleted on `DeleteMessage`; no replay |
| **Ordering Guarantee** | Strict **per partition** (`orderId` key) | Per single queue with 1 consumer *(breaks with competing consumers or requeue)* | **Standard:** Best-effort · **FIFO:** Strict per `MessageGroupId` |
| **Throughput Ceiling** | **Very High** (100k–1M+ msg/sec per cluster; sequential I/O + zero-copy) | **Moderate–High** (10k–100k msg/sec; Raft + per-msg routing overhead) | **Elastic** (Standard: near-unlimited; FIFO: 300–70k+ TPS) |
| **Latency (p99)** | ~5–20 ms (batching/`linger.ms` + ISR) | **~1–5 ms** (low-latency push) | ~20–100 ms (HTTP API call overhead) |
| **Routing Capability** | Simple (Topic + Partition Key) | **Rich** (Topic wildcards, Headers, Fanout, Direct) | **Good** (SNS JSON filter policies → SQS) |
| **Slow / Variable Consumers** | Poor fit for partition queues (head-of-line blocking; capped at partition count) | **Great fit** (competing workers scale freely without repartitioning) | **Great fit** (scales to 1,000s of workers + visibility timeout) |
| **Operational Overhead** | **High** (KRaft brokers, partition sizing, rebalance tuning) | **Medium** (Erlang/Raft cluster, disk/RAM alarms) | **Zero** (Serverless, fully managed by AWS) |
| **E-Commerce Fit** | `orders.events`, `payments.events`, CDC/Debezium, Analytics/Fraud Streams | `notification-service` routing, background PDF/invoice jobs, request-reply | Cloud-native AWS workloads, Lambda triggers, simple service-to-service fan-out |

---

## 5. Gotchas

> **⚠️ Gotcha:** **RabbitMQ memory/disk alarms block ALL publishers cluster-wide.**  
> Unlike Kafka (which spills cleanly to multi-terabyte disk segments), traditional RabbitMQ queues expect messages to drain quickly. If consumers go down and millions of messages accumulate, RabbitMQ hits `vm_memory_high_watermark` (40% RAM) or `disk_free_limit` and **actively blocks TCP publisher sockets**—cascading into timeouts in `order-service`. Always configure `x-max-length`, TTLs, DLQs, and alerts on queue depth!

> **⚠️ Gotcha:** **Assuming RabbitMQ preserves order with multiple consumers.**  
> Even with a single FIFO queue, if Worker A fails and `nack(requeue=true)`s message `m1` while Worker B already grabbed `m2`, `m2` finishes before `m1`. And `requeue=true` puts `m1` back while `m3` is already in flight. Never rely on RabbitMQ competing consumers for strict per-entity ordering (use Kafka partitions or SQS FIFO `MessageGroupId`, or RabbitMQ Single Active Consumer).

> **⚠️ Gotcha:** **SQS Visibility Timeout shorter than processing time.**  
> If `VisibilityTimeout` is 30 seconds and an invoice generation job takes 45 seconds, SQS makes the message visible again at 30s and a **second worker starts processing the exact same order concurrently**—and when the first worker finishes at 45s, it deletes the message! Tune `VisibilityTimeout` conservatively, extend it via `ChangeMessageVisibility` heartbeats, and keep consumers idempotent.

> **⚠️ Gotcha:** **Publishing inside RabbitMQ transactions or unconfirmed channels.**  
> Standard `basic.publish` is asynchronous fire-and-forget over TCP! To guarantee broker durability on the producer side, enable **Publisher Confirms** (`spring.rabbitmq.publisher-confirm-type=correlated` + `publisher-returns=true` for unroutable messages).

---

## 6. Interview Tips

> **🎯 Interview Tip:** **The cleanest 30-second broker selection rule for System Design:**  
> *"I default to **Kafka** when events are a **shared source of truth**—high throughput, multiple independent consumer teams, replayability, stream aggregations, or strict per-key ordering. I choose **RabbitMQ** (or **SQS + SNS** on AWS) for **work queues and smart routing**—long-running background tasks like emails/PDFs where we want independent worker scaling without partition limits, per-message ack/nack, or zero-ops managed scaling."*

> **🎯 Interview Tip:** **Drop the RabbitMQ 4.0 + Raft signal:**  
> Mentioning that **RabbitMQ 4.0 removed Classic Mirrored Queues in favor of Raft-based Quorum Queues** (and offers **RabbitMQ Streams** for log-like replay) immediately signals current, hands-on architecture awareness rather than 2016-era textbook answers.
