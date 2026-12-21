# 08 — Architectural Styles: Layered, Hexagonal, Clean & Event-Driven

> **Tracker ID:** `AC-02`  
> **Prerequisites:** `01-c4-model-diagrams.md` (`AD-01`), `07-solid-and-backend-design-patterns.md` (`AC-01`)  
> **Pinned Standards & Stack:** Java 21 · Spring Boot 3.4 · Spring Modulith · ArchUnit · Checkout & Payment Fulfillment Platform

---

## 1. Concept / Mental Model

Architectural styles answer one fundamental question: **In which direction do source-code dependencies point, and how hard is it to change your business rules independently of your web framework, database, or message broker?**

```text
  1. Layered (N-Tier)            2. Hexagonal (Ports & Adapters)      3. Event-Driven (EDA)
  ────────────────────           ───────────────────────────────      ─────────────────────
  [ Web Controller ]             [ REST ] ──► (In Port)               [OrderSvc] ──► (Kafka)
          │                                       │                                    │
          ▼                                       ▼                         ┌──────────┴──────────┐
  [ Service Layer ]                   [  CORE DOMAIN & USE CASES  ]         ▼                     ▼
          │                                       │                   [InventorySvc]      [NotificationSvc]
          ▼                                       ▼
  [ JPA Repository ]             (Out Port) ◄── [ JPA / Stripe Adapter ]
          │
          ▼
     [ Database ]                * Dependency Rule: ALL arrows point INWARD toward Core!
```

> **Core Mental Model:** **Layered** optimizes for *speed of initial CRUD wiring*; **Hexagonal / Clean** optimizes for *isolating rich domain invariants from I/O frameworks*; **Event-Driven (EDA)** optimizes for *temporal and deployment decoupling across bounded contexts*. Senior architects mix them intentionally per service rather than imposing one dogma globally.

---

## 2. How Each Style Works (Internals & Dependency Rules)

### 2.1 Traditional Layered (N-Tier) Architecture

- **Structure:** `Controller (Web)` → `Service (Business)` → `Repository (Persistence)` → `Database`.
- **Dependency Flow:** Top-down transitive coupling. `Service` imports Spring Data `JpaRepository` and Hibernate `@Entity` classes directly; often `Controller` leaks or maps directly from `@Entity`.
- **Why It Degrades:** Over 2–3 years, it becomes **database-driven architecture**—business logic gets trapped in JPA lazy-loading quirks, `@Transactional` boundaries sprawl, and unit testing `OrderService` requires mocking half of Hibernate or spinning up H2/Postgres.

### 2.2 Hexagonal Architecture (Ports & Adapters — Alistair Cockburn)

- **Core Idea:** The application core sits inside a hexagon with **zero dependencies** on HTTP, SQL, Kafka, or Stripe SDKs. It communicates with the outside world exclusively through **Ports** (Java interfaces owned by the core):
  - **Driving (Inbound / Primary) Ports:** Use-case interfaces (`PlaceOrderUseCase`) invoked by **Driving Adapters** (`OrderRestController`, `PaymentWebhookConsumer`).
  - **Driven (Outbound / Secondary) Ports:** SPI interfaces (`OrderRepositoryPort`, `PaymentGatewayPort`, `DomainEventPublisherPort`) implemented by **Driven Adapters** (`OrderJpaAdapter`, `StripePaymentAdapter`, `KafkaOutboxAdapter`).
- **The Dependency Inversion Magic:** Even though at *runtime* `PlaceOrderService` calls `OrderJpaAdapter`, at *compile time* `OrderJpaAdapter` depends inward on `OrderRepositoryPort` (`AC-01` DIP).

### 2.3 Clean / Onion Architecture (Uncle Bob / Jeffrey Palermo)

Clean and Onion Architectures formalize the **inside** of the Hexagon into concentric rings governed by **The Dependency Rule** (*source-code dependencies may only point inward*):

```text
  Outer Ring: Frameworks & Drivers (Spring WebMVC, JPA, Kafka, Stripe SDK)
       │
       ▼  adapts external formats to internal models
  Ring 3: Interface Adapters (Controllers, Presenters, Persistence Mappers)
       │
       ▼  calls Use Case input ports; implements output ports
  Ring 2: Application / Use Cases (PlaceOrderUseCase — orchestrates workflow, txn boundary)
       │
       ▼  invokes pure domain methods
  Core Ring 1: Enterprise Domain (Order Aggregate, Money VO, State Rules — pure Java 21!)
```

*Practical takeaway:* Hexagonal and Clean/Onion share the **exact same dependency rule**; Clean simply insists that **Domain Entities** (enterprise invariants) sit deeper than **Application Use Cases** (app-specific orchestration).

### 2.4 Event-Driven Architecture (EDA)

Instead of Service A synchronously calling Service B and blocking on its availability, producers emit **immutable domain facts** (`OrderPlacedEvent`, `PaymentCapturedEvent`) to an event backbone (Kafka):
- **Event Notification:** Thin event (`{orderId, occurredAt}`); consumer calls back if it needs details.
- **Event-Carried State Transfer (ECST):** Self-contained event carrying needed snapshot (`items`, `total`, `shippingAddress`) so downstream `NotificationService` never calls `OrderService` back.
- **Event Sourcing (ES):** The log of events *is* the source of truth; current state is projected by replaying events (high complexity—reserve for ledgers/audit-critical cores).

### 2.5 Modular Monolith (Packaging Discipline First)

Before jumping to distributed microservices + EDA, a **Modular Monolith** (enforced with **Spring Modulith** + **ArchUnit**) partitions a single deployable Spring Boot JAR into isolated business modules (`order`, `payment`, `inventory`), each communicating via **public module APIs or Spring Application Events** and owning separate DB schemas/tables—preserving Hexagonal boundaries *without* network serialization overhead.

---

## 3. Practical Spring Boot 3.4 Structure & Code (Checkout Platform)

### 3.1 Package-by-Feature + Hexagonal Layout (`order-service`)

Avoid package-by-layer (`com.platform.controllers`, `com.platform.services`). Organize by **module/feature**, with explicit Hexagonal sub-packages inside complex domains:

```text
com.platform.checkout.order
├── domain                          # PURE JAVA 21 (zero Spring / JPA imports!)
│   ├── model
│   │   ├── Order.java              # Aggregate Root + state transitions
│   │   ├── OrderLineItem.java
│   │   ├── OrderStatus.java
│   │   └── Money.java              # Value Object (record)
│   └── exception
│       └── IllegalOrderStateException.java
├── application                     # Use-case orchestration & Ports
│   ├── port
│   │   ├── in
│   │   │   ├── PlaceOrderUseCase.java
│   │   │   └── PlaceOrderCommand.java
│   │   └── out
│   │       ├── OrderRepositoryPort.java
│   │       ├── PaymentGatewayPort.java
│   │       └── OrderOutboxPort.java
│   └── service
│       └── PlaceOrderService.java  # Implements PlaceOrderUseCase
└── adapter                         # Frameworks & External I/O
    ├── in
    │   ├── web
    │   │   ├── OrderController.java
    │   │   └── PlaceOrderHttpRequest.java
    │   └── messaging
    │       └── PaymentWebhookListener.java
    └── out
        ├── persistence
        │   ├── OrderJpaEntity.java
        │   ├── OrderSpringDataRepo.java
        │   ├── OrderPersistenceMapper.java
        │   └── OrderPersistenceAdapter.java
        └── payment
            └── StripePaymentAdapter.java
```

### 3.2 Pure Domain + Application Service + Persistence Adapter

Notice how `Order` has **zero `@Entity` or `@Table` annotations**, keeping domain invariants testable in `< 5 ms` with plain JUnit 5:

```java
// 1. Pure Domain Aggregate (com.platform.checkout.order.domain.model.Order)
public class Order {
    private final UUID id;
    private final UUID customerId;
    private final List<OrderLineItem> items;
    private final Money totalAmount;
    private OrderStatus status;
    private final long version;

    public void confirmPayment(String pspCaptureRef) {
        if (!status.canTransitionTo(OrderStatus.PAYMENT_CAPTURED)) {
            throw new IllegalOrderStateException("Cannot capture payment from " + status);
        }
        this.status = OrderStatus.PAYMENT_CAPTURED;
    }
    // getters & factory methods...
}
```

```java
// 2. Inbound Port & Application Service (com.platform.checkout.order.application)
public interface PlaceOrderUseCase {
    UUID placeOrder(PlaceOrderCommand command);
}

@Service // Or wired via @Bean in adapter/config to keep application layer Spring-free!
public class PlaceOrderService implements PlaceOrderUseCase {
    private final OrderRepositoryPort orderRepo;
    private final PaymentGatewayPort paymentGateway;
    private final OrderOutboxPort outboxPort;

    public PlaceOrderService(OrderRepositoryPort orderRepo,
                             PaymentGatewayPort paymentGateway,
                             OrderOutboxPort outboxPort) {
        this.orderRepo = orderRepo;
        this.paymentGateway = paymentGateway;
        this.outboxPort = outboxPort;
    }

    @Transactional
    @Override
    public UUID placeOrder(PlaceOrderCommand cmd) {
        Order order = Order.createPending(cmd.customerId(), cmd.items());
        orderRepo.save(order);
        outboxPort.publishOrderCreated(order);
        return order.id();
    }
}
```

```java
// 3. Driven Persistence Adapter (com.platform.checkout.order.adapter.out.persistence)
@Repository
public class OrderPersistenceAdapter implements OrderRepositoryPort {
    private final OrderSpringDataRepo jpaRepo;
    private final OrderPersistenceMapper mapper;

    public OrderPersistenceAdapter(OrderSpringDataRepo jpaRepo, OrderPersistenceMapper mapper) {
        this.jpaRepo = jpaRepo;
        this.mapper = mapper;
    }

    @Override
    public Order save(Order order) {
        OrderJpaEntity saved = jpaRepo.save(mapper.toJpaEntity(order));
        return mapper.toDomain(saved);
    }

    @Override
    public Optional<Order> findById(UUID orderId) {
        return jpaRepo.findById(orderId).map(mapper::toDomain);
    }
}
```

### 3.3 Enforcing the Architecture in CI with ArchUnit

At 14 YoE, **architectural boundaries that aren't automated in CI erode within 6 months**. Add an **ArchUnit** test in `src/test/java` to enforce the Dependency Rule automatically:

```java
@AnalyzeClasses(packages = "com.platform.checkout.order")
class OrderArchitectureTest {

    @ArchTest
    static final ArchRule domain_must_not_depend_on_spring_jpa_or_adapters =
            noClasses().that().resideInAPackage("..domain..")
                    .should().dependOnClassesThat()
                    .resideInAnyPackage("..adapter..", "..application..", "org.springframework..", "jakarta.persistence..");

    @ArchTest
    static final ArchRule application_must_not_depend_on_adapters =
            noClasses().that().resideInAPackage("..application..")
                    .should().dependOnClassesThat()
                    .resideInAPackage("..adapter..");
}
```

---

## 4. Trade-offs & Comparisons

| Dimension | Layered (N-Tier) | Hexagonal / Clean | Modular Monolith | Event-Driven (EDA) |
|-----------|------------------|-------------------|------------------|--------------------|
| **Initial Velocity** | Fastest (minimal boilerplate) | Moderate (ports + mappers) | Fast (single deployable) | Slowest (schemas, DLQ, Outbox, tracing) |
| **Domain Protection** | Low (anemic entities, DB-coupled) | **Highest** (pure Java domain) | High (when paired with Hexagonal) | High across services; depends inside each service |
| **Unit Test Speed** | Slow (often pulls Spring/DB mocks) | **Instant (<5 ms JUnit)** | Fast per module | Hardest end-to-end (async race tests) |
| **Mapping Overhead** | Low (1 model) | High (HTTP DTO ↔ Cmd ↔ Domain ↔ JPA Entity) | Moderate | High (Avro/Protobuf/JSON event contracts) |
| **Failure & Tracing** | Simple linear stack trace | Simple linear stack trace | Simple in-process tracing | **Complex** (eventual consistency, OTel trace propagation, DLQs) |
| **Best Fit in Checkout** | Simple Admin / Reference CRUD | **`Order` & `Payment` Core** | **Default starting topology** | **`Notification`, `Analytics`, `Saga` async steps** |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Hexagonal Overkill on Simple CRUD:** Applying full Hexagonal Ports + 4-layer DTO mapping (`HttpReq -> Command -> Domain -> JpaEntity`) to a read-only catalog lookup or admin config screen creates huge boilerplate for zero business payoff. Use **CQRS-lite / Vertical Slices** for simple reads (`Controller -> QueryRepo -> ReadDTO`) and reserve Hexagonal for **write-side domain invariants**.

> **⚠️ Gotcha 2 — JPA Lazy Loading Breaking Across Adapter Boundaries:** When `OrderPersistenceAdapter` maps `OrderJpaEntity` to a pure `Order` domain object *inside* the repository adapter, you cannot rely on Hibernate lazy loading later in the `ApplicationService`. Always fetch the complete Aggregate boundary intentionally (`JOIN FETCH` or dedicated query) inside the persistence adapter.

> **⚠️ Gotcha 3 — Leaking `@Transactional` Semantics Into Pure Domain:** Putting `@Transactional` on `PlaceOrderService` is pragmatic in Spring Boot, *provided* you keep `domain/` free of Spring. Watch out for one subtlety: if `PlaceOrderService` calls an external `PaymentGatewayPort` (Stripe HTTP) inside the same `@Transactional` method, it holds a DB connection open across network I/O. Split the transaction cleanly using `TransactionTemplate` or explicit pre-auth/capture steps.

> **⚠️ Gotcha 4 — "Event-Driven" Turning Into a Distributed Spaghetti Monolith:** Emitting Kafka events for *every* query or tight synchronous dependency causes hidden cyclic workflows, out-of-order updates, and painful debugging. Keep **queries and strict-consistency commands** synchronous (REST/gRPC), and use EDA for **cross-bounded-context notifications and decoupled side effects**.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (14 YoE Pragmatic Architect Stance):** *"I don't apply Hexagonal Architecture dogmatically across every microservice. For our **Checkout & Payment** core—where we have state machines, strict financial invariants, and external PSP adapters like Stripe—Hexagonal Ports & Adapters pays for itself via sub-second unit tests and clean Anti-Corruption Layers. For simple read/reporting endpoints, I bypass the domain ring with direct read-model queries, and I always enforce the package boundaries in CI with **ArchUnit** or **Spring Modulith**."*

> **🎯 Interview Tip (Modular Monolith vs. Microservices + EDA):** *"If starting a greenfield system with a small team, I build a **Modular Monolith** with strict module boundaries (Hexagonal + Spring application events / Outbox). Once a module like `Payment` or `Inventory` develops distinct scaling, compliance (PCI-DSS), or team-autonomy needs, the port interfaces make extracting it into an independent microservice and Kafka-backed EDA straightforward."*
