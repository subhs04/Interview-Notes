# 05 — UML Class, Component & Deployment Diagrams

> **Tracker ID:** `AD-05`  
> **Prerequisites:** `01-c4-model-diagrams.md` (`AD-01`), `04-er-diagrams-and-data-modeling.md` (`AD-04`)  
> **Pinned Standards & Stack:** UML 2.5 (Class, Component, Deployment) · Java 21 · Spring Boot 3.4 · AWS Multi-AZ · EKS (Kubernetes) · RDS PostgreSQL · MSK Kafka

---

## 1. Concept / Mental Model

Once you understand system context (`AD-01`), dynamic flows (`AD-02`, `AD-03`), and data schemas (`AD-04`), three structural UML views bridge **object-oriented Java code** all the way to **cloud infrastructure**:

```text
  Zoom Direction      UML Diagram          Core Question Answered
  ─────────────────────────────────────────────────────────────────────────────
  Code-Level OOP      1. Class Diagram     "How are Java classes, interfaces,
                                            records & aggregates wired?"
        │
        ▼ Group classes behind clean contracts (Ports & Adapters)
  Module-Level        2. Component         "What interfaces does Order Module
  Architecture           Diagram            provide vs. require from Payment/DB?"
        │
        ▼ Package JARs/Containers onto physical/cloud runtime nodes
  Infrastructure      3. Deployment        "Which AWS AZs, EKS pods, RDS nodes &
  Topology               Diagram            Kafka brokers run these artifacts?"
```

> **Core Mental Model:** In a 14 YoE interview, **never hand-draw a 30-class UML diagram**—that is a red flag for over-engineering. Draw a **focused 5–7 class Domain/Strategy model** to prove clean OOP boundaries, a **Component Diagram** to explain Hexagonal/Ports-and-Adapters decoupling, and a **Deployment Diagram** when the discussion shifts to Multi-AZ HA, Kubernetes scaling, and blast-radius isolation.

---

## 2. How It Works (Notation & Mechanics)

### 2.1 UML Class Relationships (Mapped Directly to Java 21)

The single most common UML mistake is confusing **Association**, **Aggregation**, and **Composition**, or **Inheritance** vs. **Realization**:

| Relationship | UML Line & Arrow | Mermaid | Lifecycle / Meaning | Java 21 Idiom |
|--------------|------------------|---------|---------------------|---------------|
| **Dependency** | Dashed + open arrow `..>` | `A ..> B` | Temporary "uses-a" (method parameter, local var, static factory call) | `CheckoutService` takes `PlaceOrderCmd` in method param |
| **Association** | Solid + open arrow `-->` | `A --> B` | Structural "knows-a" field reference; **independent lifecycles** | `Order` holds `CustomerId` or `PaymentPort` field |
| **Aggregation** | Hollow diamond `o--` | `A o-- B` | Weak "has-a" container; **child outlives parent** (shared ownership) | `Cart` holds `SkuItem`s (deleting Cart doesn't delete SKUs) |
| **Composition** | Filled diamond `*--` | `A *-- B` | Strong "owns-a"; **child dies with parent** (DDD Aggregate boundary!) | `Order *-- OrderLineItem` (deleting Order destroys items) |
| **Inheritance (Generalization)** | Solid + hollow triangle `--\|>` | `Child --\|> Parent` | "Is-a" class/interface extension (`extends`) | `StripeGatewayException --\|> PaymentException` |
| **Realization (Implementation)** | Dashed + hollow triangle `..\|>` | `Impl ..\|> Interface` | Contract implementation (`implements`) | `StripePaymentAdapter ..\|> PaymentGatewayPort` |

> **Visibility Prefixes in UML Class Boxes:** `+` `public` · `-` `private` · `#` `protected` · `~` package-private · `{abstract}` / *italics* for abstract classes · `<<interface>>`, `<<record>>`, `<<sealed>>` stereotypes.

---

### 2.2 UML Component Diagram Notation (Ports & Provided/Required Interfaces)

A **Component Diagram** treats a module or microservice subsystem as a black box exposing explicit contracts:
- **Component (`<<component>>`):** Modular replaceable unit (e.g., `Order Core`, `Stripe Adapter`, `Kafka Outbox Publisher`).
- **Provided Interface (Lollipop `──O`):** API/Port the component **exposes and implements** (e.g., `PlaceOrderUseCase`).
- **Required Interface (Socket `──(`):** Contract the component **depends on** and expects someone else to implement (e.g., `PaymentGatewayPort`, `OrderRepositoryPort`).
- **Port (`□` on boundary):** Named interaction point on a component's border—essential when explaining **Hexagonal Architecture (`AC-02`)** where the core domain defines *both* inbound and outbound ports and adapters plug in from outside.

---

### 2.3 UML Deployment Diagram Notation

A **Deployment Diagram** maps compiled **Artifacts** (`order-service.jar`, Docker image) onto runtime **Execution Environments** (JVM 21 / EKS Pod) inside physical/cloud **Nodes** (AWS VPC, Availability Zones, EC2 Worker Nodes, RDS Multi-AZ, MSK Brokers):

| Element | Stereotype / Symbol | Example |
|---------|---------------------|---------|
| **Device / Infrastructure Node** | 3D Box `<<device>>` / `<<cloud>>` | `AWS Region us-east-1`, `Availability Zone A / B` |
| **Execution Environment** | Nested 3D Box `<<executionEnvironment>>` | `Amazon EKS Cluster`, `JVM 21 / Spring Boot 3.4`, `PostgreSQL 16 Engine` |
| **Artifact** | File box `<<artifact>>` | `order-service:3.4.2 (OCI Image)`, `orders_db_primary` |
| **Communication Path** | Solid line labeled with protocol/port | `<<HTTPS / TLS 1.3 :443>>`, `<<JDBC / TLS :5432>>`, `<<Kafka SASL_SSL :9094>>` |

---

## 3. Practical Mermaid & ASCII Diagrams (Checkout Platform)

### 3.1 UML Class Diagram — Order Aggregate, Value Objects & Payment Port

This Mermaid `classDiagram` models the core **Order + Payment** OOP design in Java 21—showing **Composition** (`*--`), **Association** (`-->`), **Realization** (`..|>`), **Dependency** (`..>`), and modern **`<<record>>` / `<<sealed>>`** stereotypes.

```mermaid
classDiagram
    class Order {
        <<AggregateRoot>>
        -UUID id
        -UUID customerId
        -OrderStatus status
        -Money totalAmount
        -long version
        +confirm(paymentId: UUID) void
        +cancel(reason: String) void
        +calculateTotal() Money
    }

    class OrderLineItem {
        <<Entity>>
        -String sku
        -int quantity
        -Money unitPriceSnapshot
        +subtotal() Money
    }

    class Money {
        <<record>>
        +long minorUnits
        +Currency currency
        +add(other: Money) Money
    }

    class OrderStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        PAYMENT_PENDING_VERIFICATION
        CANCELLED
    }

    class PaymentGatewayPort {
        <<interface>>
        +authorize(cmd: AuthorizeCmd) PaymentResult
    }

    class PaymentResult {
        <<sealed>>
    }
    class Approved { <<record>> +String pspRef }
    class Declined { <<record>> +String reason }
    class Ambiguous { <<record>> +String error }

    class StripePaymentAdapter {
        <<Spring @Component>>
        -RestClient stripeClient
        +authorize(cmd: AuthorizeCmd) PaymentResult
    }

    class CheckoutUseCase {
        -OrderRepository orderRepo
        -PaymentGatewayPort paymentPort
        +placeOrder(cmd: PlaceOrderCmd) CheckoutResult
    }

    Order *-- "1..*" OrderLineItem : owns lifecycle (Composition)
    Order --> "1" Money : totalAmount (Association)
    Order --> "1" OrderStatus : status
    OrderLineItem --> "1" Money : unitPriceSnapshot

    Approved --|> PaymentResult : permits
    Declined --|> PaymentResult : permits
    Ambiguous --|> PaymentResult : permits

    StripePaymentAdapter ..|> PaymentGatewayPort : implements (Realization)
    CheckoutUseCase --> PaymentGatewayPort : depends on interface
    CheckoutUseCase ..> Order : orchestrates (Dependency)
    PaymentGatewayPort ..> PaymentResult : returns
```

#### Java 21 Implementation of the Class Relationships Above

```java
// Value Object (Record) — Immutable, value-based equality
public record Money(long minorUnits, Currency currency) {
    public Money {
        if (minorUnits < 0) throw new IllegalArgumentException("Negative money not allowed");
        Objects.requireNonNull(currency);
    }
    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) throw new IllegalArgumentException("Currency mismatch");
        return new Money(this.minorUnits + other.minorUnits, this.currency);
    }
}

// Sealed Result Hierarchy — Exhaustive pattern matching at call sites
public sealed interface PaymentResult permits PaymentResult.Approved, PaymentResult.Declined, PaymentResult.Ambiguous {
    record Approved(String pspRef) implements PaymentResult {}
    record Declined(String reason) implements PaymentResult {}
    record Ambiguous(String error) implements PaymentResult {}
}

// Aggregate Root owning Composition of OrderLineItems
public class Order {
    private final UUID id;
    private final List<OrderLineItem> items; // Composite children — never exposed as mutable list!
    private OrderStatus status;

    public List<OrderLineItem> items() {
        return List.copyOf(items); // Protects aggregate boundary
    }
}
```

---

### 3.2 UML Component Diagram — Ports, Provided/Required Interfaces (Order & Payment)

Component diagrams shine when explaining **why changing Stripe to Adyen or swapping JPA for jOOQ touches zero domain logic**:

```text
  ┌──────────────────────────┐        ┌───────────────────────────────────────────┐
  │ <<component>>            │        │ <<component>>  Order Application Core     │
  │ REST Controller Adapter  │──(──O──│                                           │
  │ (Spring WebMVC)          │  Place │   UseCase Orchestrator & Order Aggregate  │
  └──────────────────────────┘  Order └─────────┬───────────────────────┬─────────┘
                                Port            │ (Required)            │ (Required)
                                                ▼ (Socket)              ▼ (Socket)
                                          ┌─────┴─────┐           ┌─────┴─────┐
                                          │  Payment  │           │   Order   │
                                          │  Gateway  │           │Repository │
                                          │   Port    │           │   Port    │
                                          └─────▲─────┘           └─────▲─────┘
                                                │ (Lollipop)            │ (Lollipop)
                                      ┌─────────┴─────────┐   ┌─────────┴─────────┐
                                      │ <<component>>     │   │ <<component>>     │
                                      │ Stripe ACL Adapter│   │ JPA/PG Repository │
                                      └─────────┬─────────┘   └─────────┬─────────┘
                                                │ <<HTTPS>>             │ <<JDBC>>
                                                ▼                       ▼
                                          [ Stripe PSP ]          [ Orders DB ]
```

*(Legend: `──O` = Provided Interface implemented by component; `──(` = Required Interface consumed by component.)*

---

### 3.3 UML Deployment Diagram — AWS Multi-AZ, EKS, RDS, MSK Kafka & Redis

This Deployment view answers production NFR questions (**Multi-AZ High Availability**, **blast-radius isolation**, **HPA autoscaling**, and **zero public DB exposure**):

```mermaid
flowchart TB
    subgraph AWS["<<cloud>> AWS Region: us-east-1 (Production VPC)"]
        Edge["<<edge>> Route53 + CloudFront + AWS WAF + ALB (Multi-AZ)"]

        subgraph AZ1["<<availabilityZone>> us-east-1a"]
            subgraph EKS1["<<executionEnvironment>> EKS Worker Node Group A"]
                OrdPod1["<<pod / JVM 21>><br/>order-service:3.4.2"]
                PayPod1["<<pod / JVM 21>><br/>payment-service:3.4.2"]
                InvPod1["<<pod / JVM 21>><br/>inventory-service:3.4.2"]
            end
            RDSPrim[("<<RDS PostgreSQL 16>><br/>orders_db / pay_db (Primary)")]
            RedisPrim[("<<ElastiCache Redis 7.4>><br/>Shard Primary")]
            MSK1[["<<Amazon MSK>><br/>Kafka Broker 1"]]
        end

        subgraph AZ2["<<availabilityZone>> us-east-1b"]
            subgraph EKS2["<<executionEnvironment>> EKS Worker Node Group B"]
                OrdPod2["<<pod / JVM 21>><br/>order-service:3.4.2"]
                PayPod2["<<pod / JVM 21>><br/>payment-service:3.4.2"]
                NotifPod2["<<pod / JVM 21>><br/>notification-service:3.4.2"]
            end
            RDSStdby[("<<RDS PostgreSQL 16>><br/>Sync Standby + Read Replica")]
            RedisRep[("<<ElastiCache Redis 7.4>><br/>Replica")]
            MSK2[["<<Amazon MSK>><br/>Kafka Broker 2"]]
        end
    end

    StripeExt["<<external SaaS>> Stripe API (via NAT Gateway / Egress Proxy)"]

    Edge -->|"HTTPS / TLS 1.3"| OrdPod1
    Edge -->|"HTTPS / TLS 1.3"| OrdPod2

    OrdPod1 -->|"JDBC TLS :5432"| RDSPrim
    OrdPod2 -->|"JDBC TLS :5432"| RDSPrim
    RDSPrim -.->|"Sync WAL Replication"| RDSStdby

    OrdPod1 -->|"RESP TLS :6379"| RedisPrim
    RedisPrim -.->|"Async Replication"| RedisRep

    OrdPod1 -->|"SASL_SSL :9094"| MSK1
    MSK1 <-->|"ISR Replication (RF=3)"| MSK2
    MSK2 -->|"Consumer Group"| NotifPod2

    PayPod1 -->|"Egress HTTPS + mTLS/API Key"| StripeExt
```

*(Note: Production Amazon MSK runs across **3 AZs** (`RF=3`, `min.insync.replicas=2`) to avoid split-brain quorum issues; shown here as 2 AZs for diagram clarity—always mention the 3rd AZ for Kafka/ZooKeeper/KRaft quorum in interviews!)*

---

## 4. Trade-offs & Comparisons

### 4.1 Composition vs. Aggregation vs. Association (The Classic Interview Question)

| Dimension | Association (`-->`) | Aggregation (`o--`) | Composition (`*--`) |
|-----------|---------------------|---------------------|---------------------|
| **Ownership** | None — peer collaboration | Weak container ownership | Exclusive ownership (**Aggregate Root** in DDD) |
| **Child Lifetime** | Independent | Outlives parent | **Destroyed when parent is destroyed** |
| **JPA Cascade** | No `CascadeType.REMOVE` | `PERSIST` / `MERGE` only | `CascadeType.ALL` + `orphanRemoval = true` |
| **Microservice Rule** | Cross-aggregate references should use **ID (`UUID`)**, not direct object reference! | Rare in domain models | **All entities inside 1 DDD Aggregate use Composition** |

### 4.2 Component Diagram vs. C3 Component Diagram

| Dimension | C4 Level 3 (Component) (`AD-01`) | UML 2.5 Component (`AD-05`) |
|-----------|----------------------------------|-----------------------------|
| **Focus** | Logical groupings inside **one running container** + arrows to external DBs/services | **Strict contract boundaries** (Provided lollipops `O` vs. Required sockets `(`) |
| **Strength** | Fast to sketch on a whiteboard during an interview | Exposes **Dependency Inversion (DIP)** and plugin/adapter swappability cleanly |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Confusing Composition With Direct JPA `@ManyToOne` Across Aggregates:**  
> Putting an `@ManyToOne private Customer customer;` field directly inside `Order` (Composition/Association across Aggregate roots) pulls entire object graphs into Hibernate's persistence context and creates giant lock scopes. Reference other Aggregates (`Customer`, `SKU`) by **ID (`UUID customerId`, `String sku`)**; reserve Composition (`*--`) strictly for entities *inside* the same Aggregate (`Order *-- OrderLineItem`).

> **⚠️ Gotcha 2 — Drawing a 2-AZ Kafka Cluster in a Deployment Diagram:**  
> While Active/Standby RDS PostgreSQL works cleanly across **2 AZs**, **Kafka (KRaft) / ZooKeeper consensus requires an odd quorum (minimum 3 AZs)** to tolerate 1 AZ failure without losing quorum. If your Deployment diagram shows 2 AZs for EKS + RDS, explicitly add a 3rd AZ (`us-east-1c`) for MSK Brokers and Quorum controllers.

> **⚠️ Gotcha 3 — Leaking Infrastructure Types into Domain Class Diagrams:**  
> If your `Order` domain class diagram shows `Order --|> JpaRepository` or `@RestController` annotations inside the `Order` aggregate, your Dependency Inversion (`DIP`) is broken. Keep infrastructure adapters (`StripePaymentAdapter`, `JpaOrderRepository`) on the outer edges implementing domain-owned `<<interface>>` ports (`..|>`).

> **⚠️ Gotcha 4 — Hand-Drawing Exhaustive Class Diagrams for CRUD Services:**  
> Nobody wants to watch a Staff candidate spend 10 minutes drawing getters, setters, DTOs, and `OrderController` methods. Use UML Class diagrams **only** when there is genuine structural complexity—e.g., **Aggregate invariants**, **Strategy/State polymorphism**, or **Hexagonal Ports**.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Connect UML Composition Directly to DDD Aggregates & Transaction Boundaries:**  
> Say: *"In my Class Diagram, `Order` has a **Composition (`*--`)** relationship with `OrderLineItem` because they share a lifecycle and transactional invariant—both commit in one ACID transaction. By contrast, `Order` only holds a `UUID customerId` value reference to `Customer`, keeping aggregate boundaries small."*

> **🎯 Interview Tip 2 — Explain Deployment Diagrams via Blast Radius & Failure Domains:**  
> Don't just recite AWS icons. Walk through failure scenarios on your Deployment Diagram: *"We deploy `order-service` across 3 AZs with EKS HPA and Topology Spread Constraints. RDS runs Multi-AZ synchronous replication for zero-RPO durability, while MSK runs 3 brokers across 3 AZs (`RF=3`, `min.insync.replicas=2`). If `us-east-1a` goes dark, ALB drains traffic to `1b/1c` and RDS promotes the standby in ~30–60 seconds."*

> **🎯 Interview Tip 3 — Pair Component Diagrams With Java 21 Sealed Types & Records:**  
> Show modern fluency by pairing your `PaymentGatewayPort` Component/Class diagram with Java 21's **`sealed interface PaymentResult`** and **`record`** types: *"Because the port returns a `sealed` result (`Approved | Declined | Ambiguous`), the Java 21 compiler guarantees our orchestrator exhaustively handles the ambiguous timeout case."*
