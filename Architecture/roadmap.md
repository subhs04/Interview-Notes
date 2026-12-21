# Architecture Diagrams & Core Architectural Concepts — Topic Roadmap

> **Folder:** `Architecture/`  
> **Tracker IDs:** `AD-01` through `AD-06` and `AC-01` through `AC-04`  
> **Note on Existing Domain Notes:** `AC-05` (ERP Systems — [`Architecture/ERP/01_ERP_Systems_Overview.md`](ERP/01_ERP_Systems_Overview.md)) and `AC-06` (Telecom BSS / Billing — [`Architecture/Telecom/BSS/01_Billing_Systems.md`](Telecom/BSS/01_Billing_Systems.md)) are already drafted in their respective subfolders and remain untouched.  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — translating 2 years of Enterprise Architecture fluency back into crisp, production-grounded system diagrams, design patterns, DDD boundaries, NFR trade-offs, and Java/Spring implementation reality.

---

## 1. Pinned Tools, Standards & Reference Stack

All diagrams, code examples, and architectural decision artifacts in this topic target:

| Component | Pinned Standard / Version | Notes |
|-----------|---------------------------|-------|
| **Architecture Diagramming** | **C4 Model** (Simon Brown) | Hierarchical zoom levels: C0 System Landscape, C1 Context, C2 Container, C3 Component, C4 Code |
| **Behavioral & Structural Modeling** | **UML 2.5** | Sequence, Activity/Flow, Class, Component, Deployment, and State Machine diagrams |
| **Diagram-as-Code** | **Mermaid**, **PlantUML**, **Structurizr DSL** | Version-controllable text diagrams; Mermaid for Markdown-native rendering, PlantUML/Structurizr for enterprise/IDE tooling |
| **Application Stack** | **Java 21 (LTS)** · **Spring Boot 3.4.x** | Records, sealed interfaces, pattern matching, Spring WebMVC/RestClient, Spring Data JPA, Spring Kafka |
| **Decision Records** | **ADR** (Michael Nygard / **MADR** v3/v4) | Lightweight Architecture Decision Records capturing context, options, decision, and consequences |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **AD-01 — C4 Model:** C0 Landscape, C1 System Context, C2 Container, C3 Component, C4 Code; audience mapping, abstraction boundaries, Mermaid & Structurizr DSL syntax, and diagramming anti-patterns.
- **AD-02 — Sequence Diagrams:** Lifelines, sync vs. async arrows, activation bars, combined fragments (`alt`, `opt`, `loop`, `par`, `break`, `ref`), OAuth2 PKCE + Gateway auth flows, Saga checkout happy path, and failure/compensation flows.
- **AD-03 — High-Level Architecture (HLA) & Flow / Activity Diagrams:** End-to-end system topology diagrams (ingress, compute, data, async backbone, observability) and UML Activity/Swimlane diagrams with decision diamonds, fork/join bars, and exception flows.
- **AD-04 — ER Diagrams & Data Modeling:** Conceptual vs. Logical vs. Physical data models, Crow's Foot cardinality, normalization vs. intentional denormalization, polymorphic/inheritance mapping, and microservice DB-per-service boundary ERDs.
- **AD-05 — UML Class, Component & Deployment Diagrams:** Class relationships (association, aggregation, composition, inheritance, realization) mapped to Java 21, Component interfaces/ports, and AWS/Kubernetes Deployment nodes/artifacts.
- **AC-01 — SOLID & Backend Design Patterns:** SRP, OCP, LSP, ISP, DIP in Spring Boot services; Strategy, Factory/Abstract Factory, Proxy (JDK/CGLIB), Decorator, Builder, Adapter, Template Method, Chain of Responsibility, and Observer/Domain Events.
- **AC-02 — Architectural Styles:** Layered (N-Tier), Hexagonal (Ports & Adapters), Clean Architecture, Modular Monolith, and Event-Driven Architecture (EDA) — dependency rules, package layout, and migration paths.
- **AC-03 — Domain-Driven Design (DDD) Essentials:** Ubiquitous Language, Strategic Design (Bounded Contexts, Context Mapping: ACL, Customer-Supplier, Open Host Service, Published Language), Tactical Design (Entities, Value Objects, Aggregates & Invariants, Repositories, Domain Services, Domain Events).
- **AC-04 — NFRs, Quality Attributes & ADRs:** Scalability vs. Elasticity, Availability (99.9%–99.999% math, RTO/RPO), Latency (p50/p95/p99, tail-latency amplification), Throughput, Consistency, Security, Cost/FinOps, Fitness Functions, and MADR/Nygard ADRs.

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **AD-06 — State Machine Diagrams:** UML Statecharts (initial/final states, transitions, guards `[condition]`, entry/exit actions, composite/orthogonal states) for Order and Payment Intent lifecycles, preventing invalid state transitions in DB/code.

### ⛔ Explicitly Out of Scope
- Enterprise Architecture frameworks (TOGAF ADM phases, Zachman Matrix, ArchiMate exhaustive metamodel) — too ceremonial for Staff/Principal backend product interviews *(ERP/Telecom EA notes already live in `Architecture/ERP/` and `Architecture/Telecom/BSS/`)*.
- GoF UI/Desktop patterns (Flyweight, Memento, Interpreter, Visitor for ASTs unless directly tied to backend) and Gang of Four memorization trivia without production trade-offs.
- Deep distributed-systems mechanics (Kafka partition internals, Redis eviction, PostgreSQL MVCC internals) — covered in `Messaging/`, `Caching/`, `Databases/`, and `Microservices/`; here we focus on **how to model, diagram, structure, and trade them off architecturally**.

---

## 3. Shared Domain Model

Every diagram, UML snippet, Java 21 code example, DDD aggregate, and ADR in `Architecture/notes/` uses the **Global E-Commerce Checkout & Payment Fulfillment Platform**:

```text
  ┌──────────────┐       HTTPS / REST (TLS 1.3 + JWT)
  │ Web / Mobile │────────────────────────────────────────┐
  │   Clients    │                                        ▼
  └──────────────┘                           ┌─────────────────────────┐
                                             │   API Gateway (Edge)    │
                                             │ AuthN, Rate Limit, WAF  │
                                             └────────────┬────────────┘
                                                          │
                 ┌────────────────────┬───────────────────┼───────────────────┐
                 │ Sync REST          │ Sync REST         │                   │
                 ▼                    ▼                   ▼                   │
      ┌──────────────────┐ ┌──────────────────┐ ┌──────────────────┐          │
      │  Order Service   │ │ Payment Service  │ │Inventory Service │          │
      │ (Spring Boot 3.4)│ │ (Spring Boot 3.4)│ │ (Spring Boot 3.4)│          │
      └────────┬─────────┘ └────────┬─────────┘ └────────┬─────────┘          │
               │                    │                    │                    │
        ┌──────┴──────┐      ┌──────┴──────┐      ┌──────┴──────┐             │
        ▼             ▼      ▼             ▼      ▼             ▼             │
  ┌───────────┐  ┌────────┐ ┌───────────┐ ┌─────┐ ┌───────────┐ ┌───────────┐ │
  │PostgreSQL │  │ Redis  │ │PostgreSQL │ │Stripe│PostgreSQL │ │   Kafka   │◄┘
  │(orders_db)│  │(Idemp/ │ │(pay_db)   │ │ PSP │ │(inv_db)   │ │Event Bus  │
  └─────┬─────┘  │ Cache) │ └─────┬─────┘ └─────┘ └─────┬─────┘ └─────▲─────┘
        │        └────────┘       │                     │             │
        └─────────────────────────┴─────────────────────┴─────────────┘
                       Outbox / Domain Events (order.*, payment.*, inventory.*)
                                              │
                                              ▼
                                   ┌─────────────────────┐
                                   │Notification Service │──► Email / SMS / Push
                                   │  (Spring Boot 3.4)  │
                                   └─────────────────────┘
```

**Core Domain Entities & Architectural Boundaries:**
1. **`Order` (`Order Service` · `orders_db`):** Aggregate root (`orderId`, `customerId`, `items`, `totalMoney`, `shippingAddress`, `status`, `version`). Owns checkout orchestration, idempotency key validation, and Outbox events.
2. **`PaymentIntent` (`Payment Service` · `pay_db`):** Tracks payment authorization/capture/refund (`paymentId`, `orderId`, `amount`, `currency`, `pspReference`, `status`, `idempotencyKey`). Integrates with **Stripe PSP** via an Anti-Corruption Layer (ACL) and webhook receiver.
3. **`StockReservation` (`Inventory Service` · `inv_db`):** Manages SKU availability and time-bounded reservations (`reservationId`, `sku`, `orderId`, `qty`, `expiresAt`, `status`), backed by Redis hot-SKU read cache + PostgreSQL optimistic/pessimistic stock locking.
4. **`NotificationDispatch` (`Notification Service`):** Pure event-driven consumer listening to `order.confirmed`, `payment.failed`, and `shipment.dispatched` Kafka topics with retry + DLQ semantics.
5. **Cross-Cutting NFR Targets:** Checkout `p99 < 400 ms` (excluding async fulfillment), `99.99%` availability for order intake, **zero double-charges** (strict idempotency), and auditability for every financial state transition.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `AD-01` | `notes/01-c4-model-diagrams.md` | C4 Model (C0 Landscape, C1 Context, C2 Container, C3 Component, C4 Code), zoom levels, audience mapping, Mermaid/Structurizr examples & anti-patterns | None | 🔴 Must-Know | Drafted |
| 02 | `AD-02` | `notes/02-sequence-diagrams.md` | Sequence Diagrams: sync/async arrows, activation bars, `alt`/`opt`/`loop`/`par`/`break` fragments, OAuth2 PKCE, Checkout Saga & compensation flows | `01` | 🔴 Must-Know | Drafted |
| 03 | `AD-03` | `notes/03-hla-and-flow-activity-diagrams.md` | High-Level Architecture (HLA) system topology diagrams & UML Activity / Swimlane diagrams (decision diamonds, fork/join, exception paths) | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `AD-04` | `notes/04-er-diagrams-and-data-modeling.md` | ER Diagrams: Conceptual/Logical/Physical models, Crow's Foot notation, normalization vs. denormalization, DB-per-service ERDs | `01` | 🔴 Must-Know | Not Started |
| 05 | `AD-05` | `notes/05-uml-class-component-deployment-diagrams.md` | UML Class (relationships mapped to Java 21), Component (ports/interfaces), and Deployment diagrams (AWS/K8s/CF nodes & trust boundaries) | `01`, `04` | 🔴 Must-Know | Not Started |
| 06 | `AD-06` | `notes/06-state-machine-diagrams.md` | UML State Machine diagrams: states, guards, actions, composite states; Order & PaymentIntent lifecycle enforcement | `02`, `05` | 🟡 Good-to-Have | Not Started |
| 07 | `AC-01` | `notes/07-solid-and-backend-design-patterns.md` | SOLID principles & Spring/Java 21 backend design patterns (Strategy, Factory, Proxy, Decorator, Builder, Adapter, Template, Chain, Observer) | `05` | 🔴 Must-Know | Not Started |
| 08 | `AC-02` | `notes/08-architectural-styles-layered-hexagonal-clean-eda.md` | Layered vs. Hexagonal (Ports & Adapters) vs. Clean vs. Modular Monolith vs. Event-Driven Architecture | `01`, `07` | 🔴 Must-Know | Not Started |
| 09 | `AC-03` | `notes/09-domain-driven-design-essentials.md` | DDD Strategic (Bounded Contexts, Context Maps, ACL) & Tactical (Aggregates, Entities, Value Objects, Repositories, Domain Events) | `04`, `07`, `08` | 🔴 Must-Know | Not Started |
| 10 | `AC-04` | `notes/10-nfrs-quality-attributes-and-adrs.md` | NFRs & Quality Attributes (Availability, Latency, Throughput, Consistency, Cost, Fitness Functions) + MADR/Nygard ADRs | `01`–`09` | 🔴 Must-Know | Not Started |
| 11 | `AD-01`–`AC-04` | `notes/11-patterns-and-interview-qa.md` | End-to-end Checkout Platform architecture walkthrough, diagram selection cheat sheet & 14 YoE senior interview Q&A | `01`–`10` | 🔴 Must-Know | Not Started |
