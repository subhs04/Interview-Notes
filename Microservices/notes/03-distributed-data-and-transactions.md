# 03 — Distributed Data & Transactions (DB-per-Service, Saga, Outbox & CQRS)

> **Tracker ID:** `MS-03`  
> **Prerequisites:** `MS-01` (Bounded Contexts), `MS-02` (Inter-Service Communication)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA / PostgreSQL · Apache Kafka 3.x

---

## 1. Concept / Mental Model

In a monolith, a single database provides **ACID transactions** across `orders`, `inventory`, and `payments`. In microservices, **Database-per-Service** forbids sharing tables across service boundaries so teams can evolve schemas, scale storage, and fail independently.

The consequence: **you lose multi-service ACID transactions**. A checkout flow spanning `order-service`, `inventory-service`, and `payment-service` must coordinate state across independent databases over an unreliable network—without holding global locks.

```text
  MONOLITH (Single ACID Boundary)          MICROSERVICES (Database-per-Service)
 ┌──────────────────────────────┐        ┌─────────────┐   ┌─────────────────┐   ┌─────────────────┐
 │ BEGIN TX                     │        │order-service│   │inventory-service│   │ payment-service │
 │  INSERT orders               │        └──────┬──────┘   └────────┬────────┘   └────────┬────────┘
 │  UPDATE inventory            │               │                  │                      │
 │  INSERT payments             │        ┌──────▼──────┐   ┌────────▼────────┐   ┌────────▼────────┐
 │ COMMIT                       │        │  Orders DB  │   │  Inventory DB   │   │   Payments DB   │
 └──────────────────────────────┘        └─────────────┘   └─────────────────┘   └─────────────────┘
```

> **Core Mental Model:** Replace **distributed locking (2PC)** with **local ACID transactions + asynchronous messaging (Transactional Outbox) + compensating workflows (Saga)**, and replace **cross-service SQL JOINs** with **API Composition or CQRS Materialized Views**.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Database-per-Service & Querying Across Boundaries
Each microservice owns its schema/database privately (either physically separate DB instances, or logically isolated schemas/roles with zero cross-schema foreign keys or queries).
- **Why:** Shared tables create hidden coupling—one team's index migration or schema change breaks another team's deploy, and a hot query in `analytics` starves `order-service`'s connection pool.
- **How to join data across services:**
  1. **API Composition:** An aggregator (`api-gateway` or `order-query-service`) calls `order-service`, `inventory-service`, and `catalog-service` in parallel and joins in memory. Simple, fresh, but latency = `max(child latencies)` and availability = product of all dependencies.
  2. **CQRS Materialized View:** Consume domain events (`OrderPlaced`, `PaymentCaptured`, `ShipmentDispatched`) into a dedicated read-optimized store (PostgreSQL read model, Elasticsearch, or Redis). Fast $O(1)$ reads, decoupled from write services, at the cost of **eventual consistency**.

### 2.2 Why Two-Phase Commit (2PC / XA) Fails in Microservices
2PC coordinates a global commit via a **Transaction Coordinator** across participants (`Prepare` phase → acquire locks and write redo/undo logs → `Commit` phase):
1. **Blocking Protocol:** If the coordinator crashes after participants vote `YES` in Phase 1, participants remain **in-doubt**, holding row/table locks indefinitely until recovery.
2. **Latency & Lock Contention:** Holding DB locks across network round-trips collapses throughput under concurrency.
3. **Technology Mismatch:** REST/gRPC APIs and message brokers like Apache Kafka do not participate in XA distributed transactions (and modern cloud DBs like DynamoDB/Mongo/Aurora largely avoid XA).

### 2.3 The Saga Pattern (Choreography vs. Orchestration)
A **Saga** breaks a business transaction into a sequence of **local ACID transactions** ($T_1, T_2, \dots, T_n$). If $T_k$ fails, the Saga executes **compensating transactions** ($C_{k-1}, \dots, C_1$) in reverse order to semantically undo prior steps.

Every Saga step falls into one of three categories:
- **Compensatable Transaction ($T_i$):** Can be semantically undone later (e.g., `reserveStock` ↔ `releaseStock`; `createPendingOrder` ↔ `cancelOrder`).
- **Pivot Transaction ($T_p$):** The **go/no-go point**. If $T_p$ succeeds, the Saga runs to completion (no rollback allowed); if $T_p$ fails, compensate everything before it (e.g., `capturePayment` is often the pivot).
- **Retriable Transaction ($T_r$):** Follows the pivot and **must eventually succeed** via idempotent retries (e.g., `confirmOrder`, `sendReceiptNotification`, `scheduleShipment`).

#### Choreography vs. Orchestration

```text
CHOREOGRAPHY (Event-Driven, No Central Brain)
  order-service ──(OrderPlaced)──► inventory-service ──(StockReserved)──► payment-service
       ▲                                                                        │
       └──────────────(OrderCancelled)◄──── releaseStock ◄──(PaymentFailed)─────┘

ORCHESTRATION (Central Saga State Machine in order-service)
                      ┌───────────────────────────┐
                      │  OrderSagaOrchestrator    │  (Persists Saga state)
                      └───┬─────────┬─────────┬───┘
            1. Reserve    │         │ 2. Pay  │ 3. Compensate (if 2 fails)
           ┌──────────────┘         ▼         └──────────────┐
           ▼               ┌─────────────────┐               ▼
  ┌─────────────────┐      │ payment-service │      ┌─────────────────┐
  │inventory-service│      └─────────────────┘      │inventory-service│
  └─────────────────┘                               └─────────────────┘
```

### 2.4 The Dual-Write Problem & Transactional Outbox
Never write to your DB and publish to Kafka directly in the same service method:
```java
// BROKEN DUAL-WRITE:
orderRepository.save(order);          // Succeeds
kafkaTemplate.send("orders", event);  // Fails (broker down / timeout) -> Lost event!
// Or if you send first and DB commit fails -> Phantom event!
```
You cannot wrap PostgreSQL and Kafka in one ACID transaction. **Solution: Transactional Outbox** (covered deeply in `M-04`):
1. Inside the **same local `@Transactional` DB transaction**, `order-service` inserts the `Order` row **and** inserts an `OutboxEvent` row into an `outbox_events` table.
2. A separate relay publishes unpublished `outbox_events` rows to Kafka with **at-least-once** delivery and marks them published (or deletes them):
   - **Polling Publisher:** Periodically runs `SELECT ... FOR UPDATE SKIP LOCKED` and sends to Kafka.
   - **Log-Based CDC (Debezium):** Tails PostgreSQL WAL logs with low latency and zero polling load on the DB.
3. Consumers implement **Idempotent Consumer (Inbox pattern)** using a `processed_events(event_id PK)` table inside their own local transaction to handle duplicate deliveries safely.

### 2.5 CQRS (Command Query Responsibility Segregation)
Separates the **Write (Command) Model** (normalized, enforces invariants, emits events) from the **Read (Query) Model** (denormalized, pre-joined projection optimized for specific UI/API queries).
- **Simple CQRS:** Same DB, separate read-only DTO projections (`SELECT` bypassing Hibernate entities) vs command aggregates.
- **Distributed CQRS:** Write services emit domain events; an `order-query-service` maintains a materialized view (e.g., `order_summary_view` combining order status, item titles, payment status, tracking URL) in PostgreSQL or Elasticsearch.

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Transactional Outbox + Saga State in `order-service` (Java 21 / Spring Boot 3.4)

```java
// Outbox table entity committed atomically alongside Order
@Entity
@Table(name = "outbox_events")
public class OutboxEvent {
    @Id
    private UUID id;

    @Column(nullable = false)
    private String aggregateType; // e.g., "Order"

    @Column(nullable = false)
    private String aggregateId;   // orderId -> used as Kafka partition key!

    @Column(nullable = false)
    private String eventType;     // e.g., "OrderCreated"

    @Column(nullable = false, columnDefinition = "jsonb")
    private String payload;

    @Enumerated(EnumType.STRING)
    private OutboxStatus status = OutboxStatus.PENDING;

    private Instant createdAt = Instant.now();

    protected OutboxEvent() {}

    public static OutboxEvent of(String aggregateType, UUID aggregateId, String eventType, String payload) {
        var event = new OutboxEvent();
        event.id = UUID.randomUUID();
        event.aggregateType = aggregateType;
        event.aggregateId = aggregateId.toString();
        event.eventType = eventType;
        event.payload = payload;
        return event;
    }
}
```

```java
@Service
public class OrderPlacementService {

    private final OrderRepository orderRepo;
    private final OutboxEventRepository outboxRepo;
    private final ObjectMapper objectMapper;

    public OrderPlacementService(OrderRepository orderRepo, OutboxEventRepository outboxRepo, ObjectMapper mapper) {
        this.orderRepo = orderRepo;
        this.outboxRepo = outboxRepo;
        this.objectMapper = mapper;
    }

    @Transactional // Single local ACID transaction: Order + OutboxEvent commit or roll back together
    public OrderResponse placeOrder(CreateOrderCommand cmd) {
        // Start in PENDING_RESERVATION (semantic lock prevents premature shipping/cancellation races)
        var order = Order.createPending(cmd.customerId(), cmd.items(), cmd.totalAmount());
        orderRepo.save(order);

        var eventPayload = objectMapper.writeValueAsString(
                new OrderCreatedEvent(order.getId(), cmd.customerId(), cmd.items(), cmd.totalAmount())
        );
        outboxRepo.save(OutboxEvent.of("Order", order.getId(), "OrderCreated", eventPayload));

        return OrderResponse.from(order);
    }
}
```

### 3.2 Outbox Relay with `SKIP LOCKED` (Multi-Instance Safe Polling)

```java
public interface OutboxEventRepository extends JpaRepository<OutboxEvent, UUID> {

    // FOR UPDATE SKIP LOCKED allows multiple order-service pods to poll concurrently without blocking each other
    @Query(value = """
            SELECT * FROM outbox_events
            WHERE status = 'PENDING'
            ORDER BY created_at ASC
            LIMIT :batchSize
            FOR UPDATE SKIP LOCKED
            """, nativeQuery = true)
    List<OutboxEvent> claimPendingBatch(int batchSize);
}

@Component
public class OutboxRelay {

    private final OutboxEventRepository outboxRepo;
    private final KafkaTemplate<String, String> kafkaTemplate;

    public OutboxRelay(OutboxEventRepository outboxRepo, KafkaTemplate<String, String> kafkaTemplate) {
        this.outboxRepo = outboxRepo;
        this.kafkaTemplate = kafkaTemplate;
    }

    @Scheduled(fixedDelay = 200)
    @Transactional
    public void publishPendingEvents() {
        List<OutboxEvent> batch = outboxRepo.claimPendingBatch(100);
        for (OutboxEvent event : batch) {
            // Key = aggregateId guarantees per-order ordering within a Kafka partition
            kafkaTemplate.send("order.events", event.getAggregateId(), event.getPayload()).join();
            event.markPublished();
        }
    }
}
```

### 3.3 Idempotent Consumer (Inbox Deduplication in `payment-service`)

```java
@Service
public class PaymentCommandHandler {

    private final ProcessedEventRepository processedRepo;
    private final PaymentRepository paymentRepo;

    @Transactional
    public void handleOrderReserved(UUID eventId, UUID orderId, BigDecimal amount) {
        // Atomic deduplication via primary key constraint (INSERT ... ON CONFLICT DO NOTHING)
        if (processedRepo.markIfNew(eventId, Instant.now()) == 0) {
            return; // Duplicate Kafka delivery — safely ignore
        }
        paymentRepo.authorizeAndCapture(orderId, amount);
    }
}
```

---

## 4. Trade-offs & Comparisons

### Saga Choreography vs. Saga Orchestration

| Dimension | Choreography (Events) | Orchestration (Central Coordinator) |
|---|---|---|
| **Control Flow** | Implicit — scattered across event handlers | Explicit — visible state machine in one orchestrator |
| **Coupling** | Very loose; easy to add new listeners (`notification-service`) | Orchestrator knows downstream commands/steps |
| **Complexity Sweet Spot** | 2–3 steps (simple workflows) | 4+ steps, branching, timeouts, and multi-step compensations |
| **Debugging / Ops** | Hard to answer *"Where is order #123 stuck?"* without distributed tracing | Easy — query orchestrator's Saga state table (`AWAITING_PAYMENT`) |
| **Risk** | Cyclic dependencies; event soup as workflow grows | Risk of "God Orchestrator" putting domain logic inside the coordinator |

### Two-Phase Commit (2PC) vs. Saga

| Dimension | 2PC / XA | Saga |
|---|---|---|
| **Consistency** | Immediate ACID (Strong) | Eventual ACD (no Isolation!) |
| **Availability & Latency** | Low — blocks on locks & coordinator recovery | High — local commits only, non-blocking |
| **Rollback Mechanism** | Automatic DB undo log | Manual semantic compensating actions |
| **Scale Fit** | Monolith / tightly coupled cluster DB | Distributed microservices & heterogeneous stores |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — Sagas Lack Isolation (Dirty Reads & Lost Updates):**  
> Because each step commits locally before the whole Saga finishes, concurrent requests see intermediate states (e.g., user cancels an order while payment is mid-flight, or sees reserved stock before payment fails). **Countermeasures:** Use **semantic locks** (`OrderStatus.PENDING_PAYMENT` rejects edits until resolved), **commutative updates** (credit/debit deltas instead of overwriting balances), and **pessimistic view** (reserve inventory *before* charging).

> **⚠️ Gotcha — Compensations Must Be Idempotent and Cannot "Fail Permanently":**  
> `releaseStock(orderId)` may be delivered twice or arrive *before* `reserveStock(orderId)` under network reordering! Design compensations as **idempotent** (`WHERE reservation_status != 'RELEASED'`) and handle out-of-order cancellation by recording a tombstone so a late `reserveStock` immediately aborts.

> **⚠️ Gotcha — Outbox Table Bloat & Partition Key Mistakes:**  
> Keeping millions of `PUBLISHED` rows in `outbox_events` degrades index scans and autovacuum. Periodically delete or partition-drop published rows (or use Debezium CDC where rows can be deleted immediately after insert in WAL-only patterns). Always use `aggregateId` (`orderId`) as the Kafka message key—using `null` or `eventId` scrambles event ordering across partitions.

> **⚠️ Gotcha — CQRS Read-After-Write Confusion in the UI:**  
> A user places an order (`201 Created` from `order-service`), immediately refreshes the orders page (`order-query-service`), and doesn't see the order because the Kafka projection lags by 150ms. Fix: return the created state in the `POST` response for optimistic UI updates, pass a version/timestamp token, or wait briefly on the projection watermark for critical screens.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Explain the "ACD without I" Anomaly:**  
> Most candidates just recite *"Saga = compensating transactions."* Differentiate yourself at 14 YoE by stating: *"Sagas give us Atomicity, Consistency, and Durability eventually, **but they sacrifice Isolation**. Without semantic locking—like keeping an order in `PENDING` state while inventory and payment execute—concurrent workflows can observe dirty intermediate state or collide on compensations."*

> **🎯 Interview Tip — Choosing Choreography vs. Orchestration:**  
> *"For our Order Fulfillment flow, I use **Orchestration** inside `order-service` for the critical checkout path (`Reserve Inventory` → `Capture Payment` → `Confirm Order`) because it gives us an explicit state machine, timeout handling, and clear failure auditability; and I emit a `OrderConfirmed` event via **Choreography** for independent fan-out consumers like `notification-service` and analytics."*

> **🎯 Interview Tip — Always Close the Dual-Write Loop:**  
> Whenever you draw a service writing to a DB and publishing to Kafka, proactively state: *"To avoid the dual-write anomaly, we write to a local Transactional Outbox in the same DB transaction, publish via Debezium CDC or `SKIP LOCKED` polling, and enforce an Idempotent Consumer (Inbox) downstream."*
