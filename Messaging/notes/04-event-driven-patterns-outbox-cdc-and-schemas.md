# 04 — Event-Driven Patterns: Outbox, CDC, Schema Registry & Event Sourcing

> **Tracker ID:** `M-04`  
> **Prerequisites:** `02` (`M-02`)  
> **Pinned Stack:** PostgreSQL · Debezium 2.7 · Apache Kafka 3.8 · Confluent Schema Registry 7.x (Avro / Protobuf) · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Every event-driven microservice eventually hits the **Dual-Write Problem**: an HTTP request arrives at `order-service`, and the service must atomically:
1. Persist the `Order` row in **PostgreSQL** (`OrdersDB`), **and**
2. Publish an `OrderPlaced` event to **Kafka**.

Because PostgreSQL and Kafka do not share a distributed ACID transaction (and XA/2PC does not scale across modern cloud brokers), **any crash, timeout, or broker hiccup between those two writes leaves your system permanently inconsistent**:

```text
  THE DUAL-WRITE FAILURE MODES (NEVER DO THIS IN PRODUCTION)

  Case A (DB first, then Kafka):
    DB COMMIT ✅ ──► 💥 Pod OOM / Kafka timeout ──► Order saved, NO event emitted (Ghost Order!)

  Case B (Kafka first, then DB):
    Kafka ACK ✅ ──► 💥 DB constraint / deadlock  ──► Downstream charges card for an order that doesn't exist!

  Case C (Wrap Kafka send inside @Transactional):
    DB holds row locks & HikariCP connection open during network I/O to Kafka;
    DB rollback still leaves a published Kafka message (Kafka cannot roll back an un-transactional send!).
```

> **Core Mental Model:** Collapse two distributed writes into **one local ACID database transaction**. Write both the domain state (`orders`) and the outbound event (`outbox_events`) to the **same database**, then let an asynchronous relay (**Polling Publisher** or **Debezium CDC**) stream the outbox to Kafka with At-Least-Once semantics.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 The Transactional Outbox Pattern: Polling Publisher vs. CDC (Debezium)

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │ order-service (Single Local PostgreSQL @Transactional)              │
  │   1. INSERT INTO orders (...) VALUES (...);                         │
  │   2. INSERT INTO outbox_events (id, aggregate_type, aggregate_id,   │
  │                                 event_type, payload, created_at)    │
  │      VALUES (...);                                                  │
  │   3. COMMIT;  ◄── Both succeed or both roll back atomically         │
  └──────────────────────────┬──────────────────────────────────────────┘
                             │
            ┌────────────────┴────────────────┐
            ▼ (Option A: Polling)             ▼ (Option B: Log Tailing CDC)
  ┌─────────────────────┐           ┌───────────────────────────────────┐
  │ Outbox Relay Worker │           │ PostgreSQL WAL (pgoutput slot)    │
  │ SELECT ... FOR      │           │         │                         │
  │ UPDATE SKIP LOCKED  │           │         ▼                         │
  │         │           │           │ Debezium 2.7 Kafka Connect        │
  └─────────┬───────────┘           │ + Outbox Event Router SMT         │
            │                       └─────────────────┬─────────────────┘
            └────────────────┬────────────────────────┘
                             ▼
                  Kafka Topic: orders.events
```

| Dimension | Polling Publisher (`@Scheduled` / Spring Relay) | Log Tailing CDC (Debezium 2.7 + PostgreSQL WAL) |
|-----------|------------------------------------------------|-------------------------------------------------|
| **How it reads** | Queries `outbox_events WHERE published = false ORDER BY created_at LIMIT 100` (or deletes row after publish). | Streams PostgreSQL Write-Ahead Log (`pgoutput` logical replication slot) incrementally in near real-time. |
| **Latency** | Bounded by polling interval (e.g., 200ms–2s). | Sub-100ms end-to-end. |
| **DB Load** | Continuous `SELECT` + `UPDATE/DELETE` + vacuum churn on high-volume tables. | Zero SQL polling load; reads sequential WAL stream already written by Postgres. |
| **Operational Footprint** | **Low** — runs inside the app or lightweight sidecar; no Kafka Connect cluster needed. | **Medium–High** — requires Kafka Connect cluster, replication slot monitoring, WAL disk alerts. |
| **Ordering Guarantee** | Easy to break if multiple relay pods poll concurrently (must partition or lock by `aggregate_id`). | Preserves exact **commit LSN order** from a single WAL reader per primary DB. |
| **Best Fit** | Moderate throughput (<500 events/s), teams without Kafka Connect ops maturity. | High throughput, strict commit ordering, multi-service standardized event backbone. |

### 2.2 Debezium 2.7 Internals (PostgreSQL Logical Replication)
1. **Initial Snapshot (`snapshot.mode=initial`):** On first startup (when no offset exists in Kafka Connect's `connect-offsets` topic), Debezium acquires a repeatable-read snapshot of tracked tables, records the exact WAL Log Sequence Number (LSN), emits snapshot records, then seamlessly switches to streaming WAL changes from that LSN.
2. **WAL Streaming (`pgoutput`):** PostgreSQL decodes committed transaction records from WAL via a **replication slot** and streams them to Debezium. Uncommitted/rolled-back transactions are filtered out—Debezium never leaks uncommitted data.
3. **Outbox Event Router SMT (`io.debezium.transforms.outbox.EventRouter`):**
   - Raw CDC emits noisy envelope JSON (`before`, `after`, `source`, `op`). Consumers should **never** couple to internal DB table schemas!
   - Instead, Debezium watches **only** `outbox_events`. The `EventRouter` Single Message Transform (SMT) extracts `aggregateid` as the **Kafka partition key** (preserving per-`orderId` order), `payload` as the clean domain event body, `type` as a header, and routes to topic `orders.events`.
   - Because `order-service` only `INSERT`s into `outbox_events` and deletes immediately (or runs periodic retention cleanup with `tombstones.on.delete=false` / `drop.tombstones=true` for outbox tables), Debezium avoids bloated update/delete noise.
4. **Tombstone Events (for Log-Compacted Entity Topics):** When streaming an entity table directly to a `cleanup.policy=compact` topic, a `DELETE` produces a record with `op="d"` followed by a **tombstone** (`key = id, value = null`) so Kafka compaction eventually purges the key.

### 2.3 Schema Registry (Avro / Protobuf) & Compatibility Rules
Without a schema contract, a producer renaming `totalCents` to `amountCents` silently breaks 5 downstream consumers at 2 AM. **Confluent Schema Registry 7.x** acts as a centralized schema store and serialization gatekeeper.

**Wire Format (Why Payloads Stay Tiny):**
```text
  [ 0x00 (1B Magic) ][ Schema ID: 4-byte Int (e.g., 42) ][ Binary Avro / Protobuf Payload ]
```
- The producer sends only a **5-byte header + compact binary payload** (no field names repeated per message like JSON!).
- Producer serializer validates/registers the schema against Schema Registry; consumer deserializer caches Schema ID `42` locally in memory and decodes bytes cleanly.

| Compatibility Mode | Rule | Safe Evolution Allowed | Required Deployment Order |
|--------------------|------|------------------------|---------------------------|
| **`BACKWARD`** *(Default)* | New schema (V2) can read data written by old schema (V1). | Add optional field **with default**; delete field. | **Consumers first**, then Producers. |
| **`FORWARD`** | Old schema (V1) can read data written by new schema (V2). | Add field; delete optional field **with default**. | **Producers first**, then Consumers. |
| **`FULL`** | Both `BACKWARD` and `FORWARD` hold simultaneously. | **Only** add or delete optional fields **with defaults** (never delete required fields, never change types). | **Any order** (zero-downtime rolling deploys!). |
| **`*_TRANSITIVE`** | Checks compatibility against **all** prior versions (`V1..Vn-1`), not just `Vn-1`. | Same as above across entire history (prevents `V1 → V2 → V3` breaking `V1` consumers still lagging or replaying). | Same as base mode; **use `FULL_TRANSITIVE` for core domain events**. |

**Subject Naming Strategies (Critical for Multi-Event Topics):**
- `TopicNameStrategy` *(default)*: Subject = `<topic>-value`. Assumes **one schema type per topic** (e.g., `orders.events` can only hold `OrderPlaced`).
- `TopicRecordNameStrategy`: Subject = `<topic>-<RecordFullName>`. Allows **multiple event types** (`OrderPlaced`, `OrderCancelled`, `ShipmentDispatched`) on the **same** `orders.events` topic so all lifecycle events for `orderId` share one partition and stay strictly ordered!

### 2.4 Event Design Patterns: Notification vs. ECST vs. Event Sourcing & Claim Check

| Pattern | Payload & Intent | Trade-Offs | E-Commerce Example |
|---------|------------------|------------|--------------------|
| **Event Notification** | Thin signal: `{orderId, eventType, occurredAt}`. Consumer calls back via REST/gRPC for details. | Tiny messages, zero stale state; **creates temporal & load coupling** back to `order-service` during traffic spikes. | `OrderStatusChanged` telling UI gateway to refresh. |
| **Event-Carried State Transfer (ECST)** | Full snapshot/delta of changed state: `{orderId, customerId, items[], totalCents, shippingAddress}`. | Consumers build local read projections with **zero runtime HTTP calls** back to producer; increases payload size & risks eventual staleness. | `OrderPlaced` consumed by `payment-service` & `analytics-service`. |
| **Event Sourcing (ES)** | **Events are the system of record** (append-only event store); current state is derived by replaying events (`fold(events)`). | Complete audit trail, time-travel debugging, natural CQRS feed; **steep complexity** (schema upcasting, snapshots, eventual read consistency). | Ledger / Financial Wallet / Order Audit Engine *(overkill for basic CRUD!)*. |
| **Claim Check** | Large blob (>1 MB, e.g., PDF invoice, high-res label) is stored in **S3/Object Storage**; Kafka carries only the pointer `{s3Bucket, s3Key, sha256}`. | Keeps Kafka `max.message.bytes` (default 1 MB) fast and avoids GC/broker memory pressure; requires lifecycle cleanup of S3 objects. | `InvoiceGenerated` pointing to 8 MB signed PDF in S3. |

---

## 3. Practical Code & Config Example

### 3.1 Transactional Outbox Entity & Service (`order-service`, Java 21 / Spring Boot 3.4)
```java
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id
    private UUID id; // Used by consumers as idempotency eventId

    @Column(nullable = false)
    private String aggregateType; // e.g., "Order" -> routes to orders.events

    @Column(nullable = false)
    private String aggregateId;   // Kafka partition key = orderId

    @Column(nullable = false)
    private String eventType;     // e.g., "OrderPlaced"

    @Column(nullable = false, columnDefinition = "jsonb")
    private String payload;       // Serialized event JSON or Base64 Avro

    @Column(nullable = false)
    private Instant createdAt;

    protected OutboxEvent() {}

    public static OutboxEvent of(String aggregateType, String aggregateId, String eventType, String payload) {
        var event = new OutboxEvent();
        event.id = UUID.randomUUID();
        event.aggregateType = aggregateType;
        event.aggregateId = aggregateId;
        event.eventType = eventType;
        event.payload = payload;
        event.createdAt = Instant.now();
        return event;
    }
}
```

```java
@Service
public class OrderPlacementService {
    private final OrderRepository orderRepository;
    private final OutboxEventRepository outboxRepository;
    private final ObjectMapper objectMapper;

    public OrderPlacementService(OrderRepository orderRepository,
                                 OutboxEventRepository outboxRepository,
                                 ObjectMapper objectMapper) {
        this.orderRepository = orderRepository;
        this.outboxRepository = outboxRepository;
        this.objectMapper = objectMapper;
    }

    @Transactional // Single ACID commit across orders + outbox_events: zero dual-write gap
    public Order placeOrder(PlaceOrderCommand cmd) {
        Order order = orderRepository.save(Order.create(cmd.customerId(), cmd.items(), cmd.totalCents()));

        var eventPayload = new OrderPlacedEvent(
            order.getId().toString(), cmd.customerId(), cmd.totalCents(), cmd.currency(), Instant.now()
        );
        outboxRepository.save(OutboxEvent.of(
            "Order", order.getId().toString(), "OrderPlaced", serialize(eventPayload)
        ));

        // Optional if using Debezium CDC: immediately delete outbox row in same tx?
        // Only if PostgreSQL logical decoding captures INSERT before DELETE in WAL—
        // safer pattern: keep INSERT only and run a nightly partition drop / cleanup job!
        return order;
    }
}
```

### 3.2 Debezium 2.7 PostgreSQL Connector + Outbox Router SMT Config
```json
{
  "name": "orders-outbox-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "orders-pg-primary",
    "database.port": "5432",
    "database.user": "debezium_repl",
    "database.dbname": "orders_db",
    "topic.prefix": "orders-db",
    "plugin.name": "pgoutput",
    "slot.name": "debezium_orders_outbox_slot",
    "publication.autocreate.mode": "filtered",
    "table.include.list": "public.outbox_events",
    "tombstones.on.delete": "false",
    "heartbeat.interval.ms": "10000",
    "heartbeat.action.query": "INSERT INTO debezium_heartbeat (id, ts) VALUES (1, NOW()) ON CONFLICT (id) DO UPDATE SET ts = NOW()",
    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.id": "id",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.type": "event_type",
    "transforms.outbox.table.field.event.payload": "payload",
    "transforms.outbox.route.by.field": "aggregate_type",
    "transforms.outbox.route.topic.replacement": "orders.events",
    "transforms.outbox.table.fields.additional.placement": "event_type:header:eventType,id:header:eventId"
  }
}
```

### 3.3 Avro Schema Evolution (`OrderPlaced.avsc` with `FULL_TRANSITIVE` Compatibility)
```json
{
  "type": "record",
  "name": "OrderPlaced",
  "namespace": "com.ecommerce.orders.events",
  "fields": [
    { "name": "orderId", "type": "string" },
    { "name": "customerId", "type": "string" },
    { "name": "totalCents", "type": "long" },
    { "name": "currency", "type": "string" },
    { "name": "occurredAt", "type": { "type": "long", "logicalType": "timestamp-millis" } },
    { "name": "promoCode", "type": ["null", "string"], "default": null }
  ]
}
```
*Note: Adding `promoCode` as a union `["null", "string"]` with `"default": null` satisfies `BACKWARD`, `FORWARD`, and `FULL_TRANSITIVE` compatibility—old and new versions of `order-service` and `payment-service` can roll out in any order.*

---

## 4. Trade-Offs: Avro vs. Protobuf vs. JSON Schema

| Dimension | Apache Avro | Protocol Buffers (Protobuf) | JSON Schema |
|-----------|-------------|----------------------------|-------------|
| **Payload Size & Speed** | Compact binary (no field tags on wire; schema comes from Registry ID). | Very compact binary (uses numeric field tags `= 1`, `= 2`). | Verbose text; slowest parse & highest network/storage cost. |
| **Schema Evolution Model** | Name/alias-based; requires writer + reader schemas (tight fit with Schema Registry). | Tag-number-based; natively forward/backward compatible even without Registry if tags aren't reused. | Flexible but easy to accidentally ship non-nullable breaking changes without strict Registry rules. |
| **Java / Spring Tooling** | Code-gen (`SpecificRecord`) or generic (`GenericRecord`). | First-class code-gen, also doubles for gRPC contracts (`MS-02`). | Native Jackson `record` mapping, zero code-gen friction. |
| **Human Debuggability** | Requires `kafka-avro-console-consumer` / Schema Registry UI. | Requires `protoc` / Registry UI. | Readable directly in CLI (`kcat`) and logs. |
| **Verdict** | Gold standard for **Kafka + Debezium data pipelines & analytics**. | Best when **polyglot / gRPC** already standardized on `.proto`. | Acceptable for **low-volume internal events** when enforced with Schema Registry. |

---

## 5. Production Gotchas

> **⚠️ Gotcha 1 — PostgreSQL Replication Slot Disk Exhaustion (`pg_wal` Bloat):**
> If your Debezium connector crashes or gets paused for 12 hours, PostgreSQL **refuses to purge WAL files** needed by `debezium_orders_outbox_slot`. Your primary DB disk hits 100% and crashes! **Always** configure `max_slot_wal_keep_size` in PostgreSQL (e.g., `10GB`), alert on `pg_replication_slots` lag, and set Debezium `heartbeat.interval.ms` + `heartbeat.action.query`—otherwise a low-traffic DB won't advance the slot's `confirmed_flush_lsn` when updates happen only on unmonitored tables!

> **⚠️ Gotcha 2 — Outbox Table Bloat & Autovacuum Thrash:**
> Treating `outbox_events` as a queue (`INSERT` then `DELETE` immediately or via cleanup cron) generates heavy dead tuples in PostgreSQL. If it grows to millions of rows/day, use **daily range partitioning** (`PARTITION BY RANGE (created_at)`) and `DROP TABLE` old partitions instantly instead of row-by-row `DELETE`.

> **⚠️ Gotcha 3 — Debezium Outbox + Binary Avro Serialization Gap:**
> Debezium's `EventRouter` reads `payload` from a database column. If `order-service` writes JSON into PostgreSQL `jsonb`, Debezium publishes JSON—**not Schema Registry Avro**—unless you configure a custom Converter/Avro serializer or publish Avro bytes into `BYTEA` (`payload` column) with `BinaryHandlingMode`. Align your outbox serialization strategy with your Schema Registry strategy upfront.

> **⚠️ Gotcha 4 — "Event Sourcing" as Resume-Driven Development:**
> Teams often confuse **Event-Driven Architecture** (publishing `OrderPlaced` events between services via Outbox) with **Event Sourcing** (storing *only* events as the DB of record instead of `orders` tables). Event Sourcing makes ad-hoc SQL queries, GDPR right-to-be-forgotten deletes, and schema migrations dramatically harder. Use Event Sourcing only where the **history of transitions itself is the primary domain requirement** (accounting ledgers, trading, regulatory audit).

---

## 6. Interview Tips

> **🎯 Interview Tip — Answering "How do you guarantee DB updates and Kafka events stay consistent?":**
> State the **Dual-Write Problem** immediately, reject 2PC/XA for cross-system messaging, and propose the **Transactional Outbox Pattern**. Differentiate **Polling Publisher** (simpler ops, `SKIP LOCKED`, slight latency/DB polling overhead) vs. **CDC via Debezium** (sub-100ms, zero polling load, preserves WAL commit order, requires Kafka Connect + replication slot disk safeguards like `max_slot_wal_keep_size` and heartbeats). Finish with: *"Because Outbox + CDC delivers At-Least-Once, consumers still deduplicate via `eventId` in their own local transaction."*

> **🎯 Interview Tip — Schema Evolution Phrasing:**
> *"For shared domain events in Kafka, we enforce `FULL_TRANSITIVE` compatibility in Schema Registry with Avro or Protobuf—meaning every new field must be optional with a default, and required fields are never deleted. That decouples producer and consumer deployment order completely. If multiple event types share a single ordered partition key on `orders.events`, we switch from `TopicNameStrategy` to `TopicRecordNameStrategy`."*
