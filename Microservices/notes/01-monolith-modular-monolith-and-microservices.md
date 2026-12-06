# 01 — Monolith vs Modular Monolith vs Microservices

> **Tracker ID:** `MS-01`  
> **Prerequisites:** None *(Foundation for `MS-02`–`MS-07`)*  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Modulith 1.3.x · Spring Cloud Gateway 4.2.x

---

## 1. Concept / Mental Model

The most common architectural mistake is conflating **code modularity** (how code is structured logically) with **deployment topology** (how many runtime processes you deploy).

- **Traditional Monolith (Big Ball of Mud):** Single deployable unit, single database, tangled cross-module imports and SQL joins across every table. Fast to start, painful to change at scale.
- **Modular Monolith:** Single deployable unit, **strictly enforced internal module boundaries** (no cross-module internal class access, no cross-module table joins, communication only via explicit module APIs or in-process events). Gives you 80% of microservices' maintainability with **zero network latency, ACID transactions, and simple operations**.
- **Microservices:** Multiple independently deployable processes, each owning a **Bounded Context** and its **private database**, communicating over the network (REST, gRPC, Kafka). Solves **organizational and independent scaling bottlenecks**—at the cost of distributed systems complexity.

```text
  TRADITIONAL MONOLITH          MODULAR MONOLITH               MICROSERVICES
 ┌─────────────────────┐    ┌────────────────────────┐    ┌──────────┐   ┌──────────┐
 │  Orders ◄──► Pay    │    │ ┌────────┐  ┌────────┐ │    │  order-  │   │ payment- │
 │    ▲  ╲    ╱  ▲     │    │ │ Orders │─►│  Pay   │ │    │ service  │◄─►│ service  │
 │    │   ╲  ╱   │     │    │ │ (API)  │  │ (API)  │ │    └────┬─────┘   └────┬─────┘
 │    ▼    ╳     ▼     │    │ └───┬────┘  └───┬────┘ │         │ (Net)        │
 │  Inv  ◄──► Notify   │    │     │           │      │    ┌────▼─────┐   ┌────▼─────┐
 └──────────┬──────────┘    │  (schema_o) (schema_p) │    │Orders DB │   │  Pay DB  │
            ▼               └───────────┬────────────┘    └──────────┘   └──────────┘
    [ Single Shared DB ]                ▼
     (Cross-table JOINs)       [ 1 DB, Isolated Schemas ]  (Independent Deploy & Scale)
```

> **Core Mental Model:** Microservices are an **organizational and scaling architecture**, not a default starting point. If you cannot build a clean Modular Monolith, splitting it over the network will only produce a **Distributed Monolith**.

---

## 2. How It Works (Internals & Architectural Mechanics)

### 2.1 Conway's Law & the Inverse Conway Maneuver
- **Conway's Law:** Organizations design systems that mirror their communication structures. If you have separate UI, Backend, and DBA teams, you naturally get a 3-tier monolith with handoff bottlenecks.
- **Inverse Conway Maneuver:** Intentionally organize teams into small, cross-functional, stream-aligned squads (e.g., *Checkout Squad*, *Payments Squad*, *Fulfillment Squad*) around business domains so the software architecture naturally evolves into decoupled services with clear ownership.

### 2.2 Decomposition Heuristics (How to Draw Service Boundaries)
A good microservice boundary optimizes for **High Cohesion** (things that change together live together) and **Low Coupling** (changing one service rarely requires changing another).

1. **By Business Capability:** Align services to stable *what the business does* (Order Management, Inventory Control, Payment Processing, Customer Notification). Capabilities change much slower than org charts or tech stacks.
2. **By DDD Subdomain & Bounded Context:**
   - **Core Domain** (competitive differentiator, e.g., Pricing/Recommendation engine) → highest investment, isolated for rapid iteration.
   - **Supporting Subdomain** (necessary, e.g., Order Fulfillment) → clean service or module.
   - **Generic Subdomain** (commodity, e.g., Auth, Email, Payments) → buy/SaaS (Stripe, Auth0) rather than over-engineering.
   - **Bounded Context rule:** The same word means different things in different contexts. An `Order` in *Checkout* has cart items and coupons; an `Order` in *Fulfillment* is a shipment manifest with weight and warehouse bin. Never force a single global canonical `Order` entity across services.
3. **By Non-Functional Requirements (NFRs):** Split when two modules have radically different scaling profiles (e.g., `catalog-service` is 100:1 read-heavy; `order-service` is write-heavy and PCI/audit-sensitive), security compliance boundaries (PCI-DSS for `payment-service`), or deployment cadences.

### 2.3 Enforcing Modular Monolith Boundaries
"We'll just keep our packages clean" fails within 6 months under deadline pressure. Enforce boundaries mechanically:
- **Java Visibility:** Keep repositories, entities, and internal services **package-private** (no `public` modifier). Expose only a thin public facade/API + DTOs/events per module.
- **Automated Architecture Tests:** Use **Spring Modulith** (`ApplicationModules.of(App.class).verify()`) or **ArchUnit** in CI to fail the build if `order` imports `payment.internal.*`.
- **Database Schema Isolation:** Give each module its own PostgreSQL schema (`orders.*`, `payments.*`) with separate DB credentials or Liquibase/Flyway changelogs—no cross-schema foreign keys or `JOIN`s. When you later extract `payment-service`, the database split is already 90% done.

### 2.4 The Distributed Monolith Anti-Pattern
A system deployed as multiple services that still behaves like a monolith—giving you **all the operational pain of microservices with none of the agility**.

**Classic Symptoms:**
- **Lockstep Deployments:** Deploying `order-service` v2 breaks `payment-service` unless both are deployed together in a coordinated release window.
- **Shared Database:** Multiple services reading/writing the same tables (any schema migration breaks unknown consumers).
- **Chatty Synchronous Call Chains:** A single user request triggers `A → B → C → D → E` synchronously; latency compounds and a blip in `E` brings down `A`.
- **Shared Domain Library:** A `common-domain-models.jar` containing JPA entities shared by 10 services—forcing every service to upgrade simultaneously.

### 2.5 Incremental Migration: Strangler Fig & Branch by Abstraction
Never do a "Big Bang Rewrite"—it freezes feature delivery for 12–18 months and almost always fails.

#### A. Strangler Fig Pattern (External / Edge Migration)
Incrementally intercept traffic at an **Edge Proxy / API Gateway** and route migrated capabilities to the new microservice while the legacy monolith handles the rest:

```text
                        ┌──────────────────────┐
Client Requests ───────►│   API Gateway / LB   │
                        └──────────┬───────────┘
                   ┌───────────────┴───────────────┐
                   │ /api/v1/payments/**           │ /api/v1/orders/** (legacy)
                   ▼                               ▼
          ┌─────────────────┐             ┌────────────────────┐
          │ payment-service │◄──CDC/Sync─►│ commerce-monolith  │
          │  (Payments DB)  │             │   (Legacy DB)      │
          └─────────────────┘             └────────────────────┘
```

**4 Safe Phases of Strangler Fig:**
1. **Carve & Shadow (Dark Launch):** Deploy `payment-service`; mirror/shadow read traffic to compare outputs against `commerce-monolith` without affecting users.
2. **Data Sync (Dual-Write or CDC):** Keep legacy and new DBs in sync during transition—prefer **CDC (Debezium)** over application-level dual-writes to avoid partial-failure drift.
3. **Incremental Cutover (Canary):** Shift 1% → 10% → 50% → 100% of live `/api/v1/payments/**` traffic via the API Gateway. Keep instant rollback ready.
4. **Retire Legacy:** Stop reverse-sync, delete dead payment code and tables from `commerce-monolith`.

#### B. Branch by Abstraction (Internal Refactoring)
Used when migrating a deeply coupled internal component *before* extracting it out of the monolith:
1. Introduce an interface (`PaymentPort`) in front of legacy `LegacyPaymentProcessor`.
2. Migrate all callers inside `commerce-monolith` to use `PaymentPort`.
3. Implement `RemotePaymentAdapter` (calling the new `payment-service`) behind a feature flag.
4. Flip the feature flag progressively, verify, and delete `LegacyPaymentProcessor`.

---

## 3. Practical Code / Config Example

### 3.1 Modular Monolith Boundary Enforcement (Java 21 + Spring Modulith)
In `commerce-monolith`, `orders` can only talk to `payments` through its public API or domain events—never its internal JPA repository.

```text
com.acme.commerce
├── orders
│   ├── OrderService.java            // public module entry point
│   ├── OrderPlacedEvent.java        // public domain event (record)
│   └── internal/
│       └── OrderRepository.java     // package-private / internal — blocked from other modules!
└── payments
    ├── PaymentApi.java              // public module API
    └── internal/
        ├── PaymentEventListener.java // listens to OrderPlacedEvent
        └── PaymentRepository.java    // isolated to payments schema
```

```java
// 1. Public domain event exposed by the `orders` module
package com.acme.commerce.orders;

import java.math.BigDecimal;
import java.util.UUID;

public record OrderPlacedEvent(UUID orderId, UUID customerId, BigDecimal amount) {}
```

```java
// 2. `payments` reacts via Spring's ApplicationModuleListener (async + transactional outbox-backed in Spring Modulith)
package com.acme.commerce.payments.internal;

import com.acme.commerce.orders.OrderPlacedEvent;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
class PaymentEventListener {

    private final PaymentRepository paymentRepository; // Never visible outside `payments.internal`

    PaymentEventListener(PaymentRepository paymentRepository) {
        this.paymentRepository = paymentRepository;
    }

    @ApplicationModuleListener // Runs in a new transaction AFTER Order's transaction commits
    void on(OrderPlacedEvent event) {
        paymentRepository.save(PaymentEntity.pending(event.orderId(), event.amount()));
    }
}
```

```java
// 3. CI architecture test — fails build if any module leaks into another module's `internal` package
class ModularityTest {
    @Test
    void verifyModuleBoundaries() {
        ApplicationModules modules = ApplicationModules.of(CommerceApplication.class);
        modules.verify(); // Fails on cyclic module dependencies or illegal internal imports
    }
}
```

### 3.2 Strangler Fig Edge Routing (Spring Cloud Gateway)
Once `payments` is extracted into standalone `payment-service`, the gateway reroutes traffic cleanly with zero client changes:

```yaml
spring:
  cloud:
    gateway:
      routes:
        # Extracted microservice — owns all payment traffic
        - id: payment-service-strangler
          uri: lb://payment-service
          predicates:
            - Path=/api/v1/payments/**

        # Legacy monolith — fallback for everything not yet extracted
        - id: commerce-monolith-fallback
          uri: lb://commerce-monolith
          predicates:
            - Path=/api/v1/**
```

---

## 4. Trade-offs & Comparisons

### Architecture Topology Comparison

| Dimension | Traditional Monolith | Modular Monolith | Microservices |
|-----------|---------------------|------------------|---------------|
| **Deployment Unit** | Single artifact | Single artifact | Many independent artifacts |
| **Inter-Module Call** | In-process (ns) | In-process (ns, via strict API) | Network RPC / Broker (ms–s) |
| **Data Consistency** | Local ACID transactions | Local ACID (or module events) | Eventual consistency (Saga/Outbox) |
| **Independent Scaling** | Whole app only | Whole app only | Per-service (granular cost/perf) |
| **Team Autonomy** | Low (merge conflicts, shared release) | Medium (code ownership, shared release) | High (independent deploy & tech stack) |
| **Operational Overhead** | Low | Low | High (CI/CD, tracing, k8s, retries, DR) |
| **Refactoring Cost** | High (tangled) | Low (IDE refactor across modules) | Very High (cross-service API migrations) |
| **Best Fit** | Prototypes, tiny teams (<5 devs) | **Default choice** for 5–40 devs, evolving domains | 40+ devs, proven domain boundaries, distinct NFRs |

### Decomposition Strategy Comparison

| Strategy | Basis for Split | Pros | Cons / Trap |
|----------|----------------|------|-------------|
| **Business Capability** | Stable business functions (Billing, Shipping) | Aligns with org strategy; rarely changes | Can become too coarse for huge domains |
| **DDD Subdomain / Bounded Context** | Ubiquitous language & domain model boundaries | Prevents entity conflicts; high cohesion | Requires real domain expertise & discovery |
| **Technical Layer** *(Anti-pattern)* | `ui-svc`, `logic-svc`, `db-svc` | None | Every feature touches all services (lockstep deploys) |
| **Entity / Noun CRUD** *(Anti-pattern)* | `user-svc`, `address-svc`, `line-item-svc` | Easy to draw on whiteboard | Anemic nanoservices, chatty joins over HTTP |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Premature Microservices ("Resume-Driven Development"):**
> Splitting a domain *before* you understand its boundaries is the #1 cause of microservices regret. Changing a boundary inside a Modular Monolith takes 10 minutes in an IDE; changing it across two live microservices requires dual-running APIs, data migrations, and multi-sprint coordination. **Start Modular Monolith; extract on proven pain.**

> **⚠️ Gotcha 2 — Extracting Code Without Splitting the Database:**
> If `payment-service` is deployed as its own container but still queries `commerce-monolith`'s database, you have **not** built a microservice—you've built a Distributed Monolith. Schema changes remain coupled, DB connection pools contend, and blast radius is still 100%.

> **⚠️ Gotcha 3 — Shared "Common Domain" JARs:**
> Sharing tiny utility libraries (logging, correlation-ID filters) is fine. Sharing domain entities or DTOs across services (`commerce-domain-common.jar`) creates **compile-time coupling** that forces lockstep releases. Duplicate small DTOs at service boundaries instead (prefer a little duplication over the wrong coupling).

> **⚠️ Gotcha 4 — Strangler Fig Split-Brain During Migration:**
> During a Strangler Fig cutover, the hardest problem is **never** HTTP routing—it is **data synchronization** while both old and new systems are live. Naive bidirectional dual-writes cause silent data corruption on partial failure. Design a **single source of truth per entity** at every migration step (use CDC + one-way sync, then flip the writer atomically).

> **⚠️ Gotcha 5 — Ignoring the "Microservices Prerequisite Tax":**
> Before extracting your first service, you **must** have automated CI/CD, centralized structured logging, distributed tracing (OpenTelemetry), and automated provisioning. Without them, debugging a single failed checkout across 6 services takes hours instead of minutes.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Lead With Trade-Offs, Not Dogma:**
> When asked *"Would you build this as a monolith or microservices?"*, **never** blindly say "Microservices." Answer: *"I'd start with a Modular Monolith with strict module boundaries and isolated schemas—especially while domain boundaries are still stabilizing—and extract specific services only when we hit a concrete trigger: independent team deployment bottlenecks, distinct scaling/NFR profiles (like read-heavy catalog vs write-heavy checkout), or compliance isolation (like PCI for payments)."*

> **🎯 Interview Tip 2 — Frame Decomposition Around Organizational & Change Axes:**
> Senior/Staff interviewers look for **Conway's Law** and **rate of change** reasoning: *"We decompose by DDD Bounded Contexts and Business Capabilities so that a single team owns a vertical slice end-to-end and can deploy without coordinating with three other teams."*

> **🎯 Interview Tip 3 — Anchor Strangler Fig to Real-World Migration Risk (Great for Bridging EA Experience):**
> Highlight the **data migration** side of Strangler Fig, not just the gateway routing: *"Routing `/api/v1/payments/**` at the API Gateway is the easy 10%. The real engineering risk is decoupling the database—identifying hidden cross-table joins, establishing a single source of truth via CDC during transition, running dark-launch shadow comparisons, and keeping a clean rollback path until the legacy code is retired."*

> **🎯 Interview Tip 4 — Pick the First Service to Extract Wisely:**
> If asked *"Which module would you extract first from a legacy monolith?"*, say: *"Not the most tangled core (like Orders) and not something trivial with zero value. Pick a **high-value, loosely coupled edge capability** with clear boundaries—like `notification-service` or `payment-service`—to prove out your CI/CD, observability, and Strangler Fig playbook safely before touching the core."*
