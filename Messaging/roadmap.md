# Messaging & Event-Driven Systems — Topic Roadmap

> **Folder:** `Messaging/`  
> **Tracker IDs:** `M-01` through `M-05`  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — broker internals, delivery semantics, partition/ordering guarantees, Spring Kafka & AMQP implementation, Outbox/CDC & schema evolution, and stream processing trade-offs.

---

## 1. Pinned Versions & Reference Stack

All configs, Java/Spring examples, CLI references, and architecture diagrams in this topic target:

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Records, sealed event hierarchies, virtual threads considerations |
| **Spring Boot / Spring Kafka / AMQP** | Spring Boot 3.4.x · Spring Kafka 3.3.x · Spring AMQP 3.2.x | `@KafkaListener`, `DefaultErrorHandler`, `DeadLetterPublishingRecoverer`, `@RetryableTopic` |
| **Event Streaming Broker** | Apache Kafka 3.8 (KRaft mode) | ZooKeeper-free consensus, ISR, `acks=all`, idempotent & transactional producers, cooperative sticky rebalancing |
| **Message Queue Broker** | RabbitMQ 4.0 (Quorum Queues) | AMQP 0-9-1 exchanges/bindings, Raft-based Quorum Queues, prefetch QoS, Streams |
| **Cloud Managed Messaging** | AWS SQS & SNS | Standard vs FIFO (`MessageGroupId`), visibility timeout, SNS-to-SQS fan-out |
| **CDC & Schema Registry** | Debezium 2.7 · Confluent Schema Registry 7.x | PostgreSQL WAL logical replication, Avro / Protobuf backward/forward compatibility |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **M-01 — Messaging Fundamentals:** Point-to-Point (Queue) vs Pub/Sub (Topic), push vs pull consumption, delivery guarantees (At-Most-Once, At-Least-Once, "Effectively-Once" via Idempotent Producer + Consumer), Idempotent Consumers (dedup table / Redis / version checks), Poison Pills & Dead Letter Queues (DLQ / DLT), non-blocking retries (`@RetryableTopic`), backpressure & consumer lag.
- **M-02 — Apache Kafka Internals & Spring Kafka:** Commit log architecture (topics, partitions, segments, zero-copy `sendfile`), Partitioning & Ordering guarantees (partition key routing, why global ordering doesn't scale), Replication & Durability (`acks=0/1/all`, ISR, `min.insync.replicas`, unclean leader election), Producer batching/compression/idempotency (`enable.idempotence=true`), Consumer Groups & Rebalancing (`CooperativeStickyAssignor`, static membership, `max.poll.interval.ms` vs `session.timeout.ms`), Offset commit strategies (auto vs manual ack), Spring Kafka error handling & DLT.
- **M-03 — RabbitMQ 4.0 & Broker Comparison:** AMQP 0-9-1 model (Exchanges: Direct, Fanout, Topic, Headers; Bindings; Queues), Quorum Queues (Raft) vs Classic Mirrored (removed in 4.0) vs RabbitMQ Streams, Prefetch (`basic.qos`), consumer acks/nacks, AWS SQS (Standard vs FIFO, visibility timeout) + SNS fan-out, and a decisive **Kafka vs RabbitMQ vs SQS/SNS** architectural comparison.
- **M-04 — Event-Driven Patterns (Outbox, CDC, Schemas & Event Sourcing):** The Dual-Write Problem, Transactional Outbox Pattern (Polling Publisher vs Log Tailing), **Debezium 2.7 CDC** (PostgreSQL WAL logical decoding, snapshotting, tombstone events, Outbox Event Router SMT), **Schema Registry** (Avro vs Protobuf vs JSON Schema, `BACKWARD`/`FORWARD`/`FULL` compatibility rules), Event-Carried State Transfer vs Notification Events, Event Sourcing & CQRS fundamentals (when it's overkill vs justified).

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **M-05 — Stream Processing Concepts (Kafka Streams):** Stateless (`filter`, `map`, `branch`) vs Stateful (`aggregate`, `join`, RocksDB State Stores + changelog topics) topologies, Event Time vs Processing Time, Windowing (Tumbling, Hopping, Session, Sliding), Watermarks / Grace Periods for late-arriving events, Exactly-Once Semantics (`processing.guarantee=exactly_once_v2`), and Kafka Streams vs Apache Flink trade-offs.

### ⛔ Explicitly Out of Scope
- Saga choreography vs orchestration state machines & DB-per-service decomposition *(covered in `Microservices/` — `MS-03`)*
- PostgreSQL MVCC, WAL, and indexing internals *(covered in `Databases/` — `D-01`–`D-03`)*
- AWS IAM, VPC endpoints, and Terraform provisioning for MSK/SQS *(covered in `Cloud/` — `CL-01`, `CL-06`)*
- Deep Apache Flink cluster administration or Spark Structured Streaming internals *(conceptual comparison only in `M-05`)*

---

## 3. Shared Domain Model

Every Kafka topic, RabbitMQ exchange, Outbox schema, Avro contract, and Stream topology in `Messaging/notes/` extends the **E-Commerce Order Fulfillment Platform**:

```text
  ┌──────────────────┐   1. DB Tx + Outbox   ┌───────────────────────┐
  │  order-service   │──────────────────────►│ PostgreSQL (OrdersDB) │
  │  (Orders + Saga) │                       │ • orders              │
  └──────────────────┘                       │ • outbox_events       │
                                             └──────────┬────────────┘
                                                        │ 2. Debezium 2.7 CDC
                                                        ▼
  ┌─────────────────────────────────────────────────────────────────────────┐
  │              Apache Kafka 3.8 (KRaft) + Schema Registry 7.x             │
  │  Topics: orders.events | payments.events | inventory.events |           │
  │          shipments.events | fraud.alerts | *.dlt                        │
  └─────┬───────────────────────┬───────────────────────┬───────────────────┘
        │                       │                       │
        ▼                       ▼                       ▼
┌────────────────┐     ┌─────────────────┐     ┌─────────────────────┐
│payment-service │     │inventory-service│     │  analytics-service  │
│(Charge & Emit) │     │(Reserve Stock)  │     │(Kafka Streams: Fraud│
└───────┬────────┘     └─────────────────┘     │ Window Aggregations)│
        │                                      └─────────────────────┘
        │ RabbitMQ 4.0 / AWS SQS-SNS (Task Queues & Fan-out)
        ▼
┌─────────────────────┐
│notification-service │  (Email / SMS / Push with Prefetch & DLQ)
└─────────────────────┘
```

**Core Domain Events (Partition Key = `orderId` unless noted):**
1. `OrderPlaced` *(Producer: `order-service`)* — `orderId`, `customerId`, `items[]`, `totalCents`, `currency`, `occurredAt`
2. `PaymentAuthorized` *(Producer: `payment-service`)* — `paymentId`, `orderId`, `customerId`, `amountCents`, `status`, `occurredAt`
3. `InventoryReserved` *(Producer: `inventory-service`)* — `reservationId`, `orderId`, `sku`, `quantity`, `occurredAt`
4. `ShipmentDispatched` *(Producer: `order-service` / warehouse)* — `shipmentId`, `orderId`, `carrier`, `trackingNumber`, `occurredAt`
5. `FraudAlert` *(Producer: `analytics-service` Kafka Streams)* — `alertId`, `customerId`, `orderId`, `windowOrderCount`, `riskScore`, `detectedAt` *(keyed by `customerId`)*

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `M-01` | `notes/01-messaging-fundamentals.md` | Queue vs Pub/Sub, Delivery Guarantees, Idempotent Consumers, Poison Pills, DLQ & Non-Blocking Retries, Backpressure | None | 🔴 Must-Know | Not Started |
| 02 | `M-02` | `notes/02-apache-kafka-internals-and-spring-kafka.md` | KRaft, Partitions & Ordering, Replication (`acks=all`/ISR), Idempotent Producer, Consumer Groups & Cooperative Rebalancing, Spring Kafka 3.3 | `01` | 🔴 Must-Know | Not Started |
| 03 | `M-03` | `notes/03-rabbitmq-and-broker-comparison.md` | RabbitMQ 4.0 Exchanges/Bindings, Quorum Queues, Prefetch QoS, AWS SQS/SNS, Kafka vs RabbitMQ vs SQS/SNS decision matrix | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `M-04` | `notes/04-event-driven-patterns-outbox-cdc-and-schemas.md` | Dual-Write, Transactional Outbox, Debezium 2.7 CDC, Schema Registry (Avro/Protobuf compatibility), Event Sourcing & CQRS | `02` | 🔴 Must-Know | Not Started |
| 05 | `M-05` | `notes/05-stream-processing-kafka-streams.md` | Kafka Streams Topology, RocksDB State Stores, Event vs Processing Time, Windowing & Grace Periods, EOS v2, Streams vs Flink | `02`, `04` | 🟡 Good-to-Have | Not Started |
| 06 | `M-01`–`M-05` | `notes/06-patterns-and-interview-qa.md` | Broker & pattern decision cheatsheet, production incident playbooks, 14 YoE interview Q&A | `01`–`05` | 🔴 Must-Know | Not Started |
