# 11 — Architecture Patterns, Diagram Matrix & Senior Interview Q&A

> **Tracker ID:** `AD-01`–`AD-06` & `AC-01`–`AC-04` *(Closing Synthesis Note)*  
> **Prerequisites:** [`01`–`10`](../roadmap.md)  
> **Pinned Standards & Stack:** C4 Model · UML 2.5 · Java 21 · Spring Boot 3.4 · Checkout & Payment Fulfillment Platform

---

## 1. End-to-End Checkout Platform Synthesis

Every note in `Architecture/` models a different lens of the **same** production system—the **Global E-Commerce Checkout & Payment Fulfillment Platform**:

```text
  [01 C4 Model]          ──► C1 Context (Shopper, Stripe) -> C2 Containers (Order, Payment, Inventory, Kafka)
  [02 Sequence]          ──► Checkout Saga happy path, OAuth2 PKCE, timeout/compensation flows
  [03 HLA & Activity]    ──► AWS Multi-AZ topology + Order validation/payment/stock swimlane flow
  [04 ER Diagrams]       ──► DB-per-service ERDs (orders_db, pay_db, inv_db) + Outbox table
  [05 Class/Comp/Deploy] ──► Java 21 classes, Ports/Interfaces, EKS/RDS/MSK deployment nodes
  [06 State Machine]     ──► OrderStatus & PaymentIntent lifecycle guards (preventing illegal jumps)
  [07 SOLID & Patterns]  ──► Strategy (PSP/Pricing), Proxy (Spring AOP), Decorator, Adapter, Observer
  [08 Arch Styles]       ──► Hexagonal core inside Order/Payment + Modular Monolith + EDA via Kafka
  [09 DDD Essentials]    ──► Bounded Contexts, ACL around Stripe, small Aggregates (1 Txn = 1 Root)
  [10 NFRs & ADRs]       ──► 99.99% intake, p99 < 400ms, Little's Law pools, MADR ADR-004
```

---

## 2. Master Diagram Selection Matrix

In a 45-minute interview or design review, drawing the **wrong diagram** wastes precious time. Match the question to the exact diagram:

| Interview / Design Question | Diagram to Draw | Ideal Abstraction | Key Elements to Include | Common Mistake to Avoid |
|-----------------------------|-----------------|-------------------|-------------------------|-------------------------|
| *"Give me a 2-minute overview of the system."* | **C4 Level 1 (Context)** | System + Users + External Systems | Shopper, Admin, Checkout Platform box, Stripe PSP, Shipping Carrier | Drawing Postgres, Redis, and Kafka inside C1 |
| *"How are services, DBs, and queues split?"* | **C4 Level 2 (Container)** or **HLA** | Deployable units & protocols | API Gateway, Order/Payment/Inventory containers, separate DBs, Kafka | Showing every Java class or drawing shared DB arrows across services |
| *"Walk me through `POST /orders` step by step."* | **Sequence Diagram** | Runtime calls over time | Sync solid arrows, async dashed arrows, `alt` (auth fail / timeout), `par` | Forgetting failure/compensation paths (`alt`/`break`) |
| *"Explain the business rules & branching workflow."* | **UML Activity / Flow** | Control flow + swimlanes | Swimlanes (Client, Order, Payment), decision diamonds, fork/join | Mixing infra boxes (NAT, ALB) into business flow |
| *"How do you model the data & avoid double-booking?"* | **ER Diagram (Logical/Physical)** | Entities, PK/FK, cardinality | Crow's Foot (`1..*`), unique `idempotency_key`, `version`, `outbox_events` | Drawing cross-DB foreign keys between `orders_db` and `pay_db` |
| *"How is `OrderService` structured internally?"* | **C4 Level 3 (Component)** + **Class** | Packages, ports, aggregates | Driving/Driven Ports, `Order` aggregate, `Money` VO, Adapters | Letting JPA `@Entity` arrows point inward into pure domain |
| *"How do you guarantee no illegal order transitions?"* | **State Machine (Statechart)** | Lifecycle states & guards | Initial `[*]`, guards `[paymentAuthorized]`, terminal states, idempotent loops | Leaving ambiguous transitions or missing `COMPENSATING` / `EXPIRED` states |
| *"Where do microservices run & how do they scale?"* | **UML Deployment Diagram** | Cloud nodes, AZs, trust zones | VPC, Public/Private subnets, ALB, EKS Pods, Multi-AZ RDS, MSK | Ignoring trust boundaries (TLS/mTLS, PCI-DSS scope) |
| *"Why are these services separate & who owns what?"* | **DDD Context Map** | Bounded Contexts & translations | Core/Supporting/Generic tags, OHS/PL, Customer-Supplier, ACL | Splitting microservices by technical tier instead of Bounded Context |

---

## 3. Architecture Trade-Off Cheatsheet

### 3.1 Architectural Style & Topology

| Choice | When to Pick It | When to Reject It |
|--------|-----------------|-------------------|
| **Layered Monolith** | Simple CRUD admin apps, early MVP, < 5 engineers | Complex domain rules, heavy external integrations, high concurrency |
| **Modular Monolith (Hexagonal + Spring Modulith)** | **Default starting point** for 5–25 engineers; enforces Bounded Contexts with zero network tax | Independent PCI-DSS compliance isolation or wildly divergent scaling (e.g., 50x traffic on `Inventory` reads vs `Order` writes) |
| **Microservices + EDA (Kafka + Outbox)** | Independent team autonomy (Conway's Law), isolated blast radius, distinct scaling/compliance needs | Small team without mature observability (OTel), CI/CD, and distributed debugging skill |

### 3.2 Communication, Consistency & Patterns

| Decision | Option A | Option B | Rule of Thumb |
|----------|----------|----------|---------------|
| **Sync vs. Async** | REST / gRPC | Kafka / RabbitMQ + Outbox | Use **Sync** when the caller *must* block for the answer (`Stock` check, `Payment` auth). Use **Async** for side effects (`Notification`, `Analytics`, `Fulfillment`). |
| **Saga Coordination** | **Orchestration** (Order Saga Coordinator) | **Choreography** (Pure event reaction) | **Orchestration** for complex multi-step Checkout with compensation; **Choreography** for simple 1–2 hop downstream reactions. |
| **Consistency** | **Strong (ACID / Locking)** | **Eventual (Outbox + Saga)** | **Strong** inside a single Aggregate (`Order`, `PaymentIntent`); **Eventual** across Bounded Contexts (`Order` -> `Notification` / `Search`). |
| **Build vs. Buy (DDD)** | Build in-house (Hexagonal + Rich DDD) | Buy SaaS + wrap in **ACL** | Build **Core** differentiators (Checkout/Pricing); buy **Generic** commodities (Stripe PSP, Auth0/Cognito, SendGrid). |
| **Design Pattern Pairing** | Naive `if/else` or direct SDK calls | **Strategy + Factory** / **Adapter (ACL)** / **Proxy** | Use **Strategy** for swappable rules (PSP routing, discounts); **Adapter** for external ACLs; **Decorator** for cross-cutting retries/metrics. |

---

## 4. 14 YoE Staff / Principal Architecture Interview Q&A

### Q1. *"You spent the last 2 years in Enterprise Architecture. How do you ensure you're still grounded in hands-on engineering?"*
> **Model Answer:** *"My EA stint sharpened how I reason about Bounded Contexts, NFR trade-offs, TCO/FinOps, and cross-system integration—the macro view that many purely code-focused engineers miss. At the same time, architecture that ignores runtime mechanics fails in production. So I translate every EA boundary directly into executable constraints: **Hexagonal Ports & Adapters**, **Java 21 records and sealed types**, **ArchUnit fitness functions** in CI, **HikariCP/Resilience4j timeouts** calibrated via Little's Law, and **Transactional Outbox** tables rather than hand-wavy 'event bus' arrows."*

### Q2. *"When would you push back against Microservices and DDD?"*
> **Model Answer:** *"Whenever team size, domain complexity, or NFRs don't justify the distributed-systems tax. Microservices buy deployment autonomy and blast-radius isolation at the cost of network latency, partial failures, eventual consistency, and distributed tracing overhead. For a new product or a 6-person team, I default to a **Modular Monolith** using Spring Modulith and package-level Bounded Contexts. We only extract a service—like `Payment` for PCI-DSS scope or `Inventory` for read-heavy scaling—when the operational benefit outweighs the serialization and observability tax."*

### Q3. *"How do you draw system architecture in a 45-minute interview without drowning in UML ceremony?"*
> **Model Answer:** *"I treat diagrams as progressive zoom levels using the **C4 Model** plus two behavioral views. First 3 minutes: **NFRs & constraints** (RPS, p99, availability, consistency). Next 5 minutes: **C2 Container / High-Level Architecture** showing ingress, services, separate DBs, cache, and Kafka. Then I zoom into **one Sequence Diagram** for the critical write path (including an `alt` failure/compensation branch) and **one State Machine or ERD** where correctness lives (e.g., `Order` + `Outbox` + `idempotency_key`). I never draw exhaustive UML Class or C4-Code diagrams on a whiteboard unless asked to design an extensible pattern like a PSP Strategy/ACL."*

### Q4. *"How do you decide microservice boundaries? Why not split by technical layers or entities?"*
> **Model Answer:** *"Splitting by technical layers (`ControllerService`, `DataService`) creates a distributed monolith where every feature touches every service. Splitting by naive nouns (`OrderService`, `OrderItemService`) shatters **Aggregate invariants** across network boundaries. Instead, I align services to **DDD Bounded Contexts**—boundaries where **Ubiquitous Language**, **data ownership**, **team ownership (Conway's Law)**, and **NFR profiles** cohere. For example, `Payment` is separate from `Order` because it has strict PCI-DSS compliance, external Stripe ACL mechanics, and ledger durability requirements."*

### Q5. *"Order Service synchronously calls Inventory, Fraud, Stripe, and Notification. `p99` hit 1.8s and availability dropped. Fix it."*
> **Model Answer:** *"Two structural flaws are biting us: **serial availability math** (`A1 × A2 × A3 × A4`) and **tail-latency amplification**. First, I immediately remove non-critical steps like `Notification` and async `Analytics` off the synchronous critical path via **Transactional Outbox -> Kafka**. Second, for synchronous dependencies (`Inventory` hot-SKU check, `Fraud` scoring), I add **Redis read-through caching**, run independent checks in **parallel** (`StructuredTaskScope` / `CompletableFuture` with bounded timeouts), and wrap external `Stripe` calls in **Resilience4j Circuit Breakers + Bulkheads** so slow PSP responses don't exhaust HikariCP threads (Little's Law)."*

### Q6. *"How do you guarantee zero double-charges and zero lost fulfillment events without Two-Phase Commit (2PC)?"*
> **Model Answer:** *"2PC locks resources across heterogeneous systems (Postgres + Stripe + Kafka) and stalls under coordinator failure. Instead, I combine **Idempotency** with the **Transactional Outbox + Saga**:
> 1. Client sends an `Idempotency-Key` stored with a unique constraint in `orders_db` and forwarded to Stripe's idempotency API, preventing duplicate charges on retries.
> 2. `Order` state transitions are guarded by a deterministic **State Machine** + optimistic `@Version` locking.
> 3. Updating `Order` to `CONFIRMED` and inserting the `OrderConfirmedEvent` into `outbox_events` happen in **one local PostgreSQL ACID transaction**, relayed via Debezium CDC to Kafka (`at-least-once`), while downstream consumers deduplicate using `eventId`."*

### Q7. *"How do you prevent Hexagonal / Clean Architecture boundaries from rotting over 2 years?"*
> **Model Answer:** *"Code review guidelines alone fail under delivery pressure. I enforce boundaries as **CI Fitness Functions**:
> 1. **ArchUnit** tests fail the build if `..domain..` imports `jakarta.persistence.*`, `org.springframework.*`, or `..adapter..`.
> 2. **Spring Modulith** verifies module encapsulation and forbids direct cross-module repository access.
> 3. **ADR discipline** in Git (`docs/adr/`) ensures intentional deviations—like bypassing Hexagonal for a read-only CQRS reporting query—are documented explicitly rather than silently eroding the pattern."*

### Q8. *"Stripe deprecates a webhook field or changes status semantics. How do you insulate your core domain?"*
> **Model Answer:** *"Through an **Anti-Corruption Layer (ACL)** implementing a domain-owned **Outbound Port** (`PaymentGatewayPort`). All Stripe DTOs, status strings (`"requires_capture"`), minor-unit cent conversions, and webhook signature verification live strictly inside `StripePaymentAclAdapter`. Our `PaymentIntent` aggregate only speaks our **Ubiquitous Language** (`AuthorizationResult.Authorized` / `Declined`). Adding Adyen later simply means writing a second Adapter and selecting it via a **Strategy + Factory**."*

### Q9. *"Where should State Machine rules live—Java enum/domain class, PostgreSQL constraints, or a workflow engine like Temporal?"*
> **Model Answer:** *"Defense in depth, proportional to complexity:
> - **Domain Aggregate (Primary):** Encode valid transitions inside the `Order` aggregate (`OrderStatus.canTransitionTo(...)`) so business rules are unit-tested in milliseconds.
> - **Database (Safety Net):** Pair with optimistic locking (`@Version`) or conditional updates (`UPDATE orders SET status = 'CONFIRMED' WHERE id = ? AND status = 'PENDING_PAYMENT'`) to stop concurrent race conditions.
> - **Workflow Engine (Temporal / Camunda):** Only adopt when sagas span hours/days with human approvals, timers, and complex compensating branches where rolling custom state tables becomes fragile."*

### Q10. *"How do you run an ADR process that engineers actually use rather than ignore?"*
> **Model Answer:** *"Keep ADRs **short (1 page MADR), stored in Git next to the code, and tied to real PRs**—never buried in a corporate wiki. An ADR is only written for **architecturally significant decisions** (hard to reverse, cross-team impact, or major NFR trade-off). It must list **Decision Drivers**, at least **2 rejected options**, **Negative Consequences**, and a **Fitness Function** (alert or test) that proves the decision holds in production. Once accepted, ADRs are immutable; changing direction creates a new ADR that supersedes the old one."*

---

## 5. Rapid Pre-Phase-2 Self-Check

Before moving to **Phase 2 (`Core Java & Modern JVM`)**, confirm you can whiteboard/explain all 6 without peeking:
- [ ] Draw **C1 -> C2 -> Sequence (`alt`/`par`)** for Checkout in under 10 minutes.
- [ ] Explain why **Hexagonal Ports & Adapters** invert compile-time dependencies toward the domain.
- [ ] Distinguish **Bounded Context**, **Aggregate Root**, **Value Object**, and **Anti-Corruption Layer** with examples.
- [ ] Compute **serial availability** (`A1 × A2`) and **tail-latency amplification** (`1 - (1 - p)^N`) on the spot.
- [ ] Explain **Little's Law** (`L = λ × W`) and why Virtual Threads still require bounded HikariCP pools & Bulkheads.
- [ ] Walk through a 1-page **MADR ADR** justifying Hybrid Sync Auth + Transactional Outbox Saga.
