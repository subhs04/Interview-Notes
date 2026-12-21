# 03 — High-Level Architecture (HLA) & Flow / Activity Diagrams

> **Tracker ID:** `AD-03`  
> **Prerequisites:** `01-c4-model-diagrams.md` (`AD-01`), `02-sequence-diagrams.md` (`AD-02`)  
> **Pinned Standards & Stack:** C4 + HLA Topology · UML 2.5 Activity Diagrams · Mermaid / ASCII · Java 21 · Spring Boot 3.4

---

## 1. Concept / Mental Model

In real-world system design interviews and Architecture Review Boards (ARBs), two diagrams carry almost the entire "executive + engineering" narrative before you ever zoom into code:

1. **High-Level Architecture (HLA) Topology Diagram:** Unlike a strict C2 Container diagram (which focuses purely on logical processes and data stores), an **HLA** layers **network topology, trust boundaries, data plane vs. control plane, ingress/edge defenses, and cross-cutting observability** onto the runtime containers. It answers: *"How does a packet enter our perimeter, cross trust zones, hit compute/data tiers, and stay observable?"*
2. **Flow / Activity Diagram (UML 2.5):** Unlike a Sequence Diagram (`AD-02`, which emphasizes *chronological inter-service RPC ordering*), an **Activity / Flow Diagram** models **business and workflow control flow**—branching decisions, parallel fork/join execution, cross-team/service **swimlanes**, and exception/compensation routing. It answers: *"What are all the paths, parallel branches, and decision gates a checkout request can take from initiation to settlement?"*

```text
  Diagram          Primary Lens                    Core Question Answered
  ───────────────────────────────────────────────────────────────────────────────
  C2 Container     Logical deployables             "What services & DBs exist?"
  HLA Topology     Perimeter + Zones + Planes      "Where are trust boundaries,
                                                    edge controls & data/control paths?"
  Sequence         Time-ordered RPCs               "Who calls whom & what fails on timeout?"
  Activity / Flow  Workflow logic & parallelism    "What branches, swimlanes & fork/joins
                                                    govern end-to-end fulfillment?"
```

> **Core Mental Model:** Use an **HLA** to anchor the whiteboard in the first 10 minutes of a System Design round (showing edge security, sync request path, async backbone, and observability side-cars). Switch to an **Activity Diagram with Swimlanes** whenever the interviewer asks about **business rules, parallel processing, or multi-actor workflow orchestration** (e.g., Fraud Check + Inventory Lock + Payment Capture + Fulfillment split).

---

## 2. How It Works (Notation & Mechanics)

### 2.1 High-Level Architecture (HLA) Anatomy

A production-grade HLA cleanly separates **five architectural planes/zones** so reviewers never confuse internet-facing components with internal data stores:

| Zone / Plane | Purpose | Checkout Platform Examples |
|--------------|---------|---------------------------|
| **Edge / DMZ (Untrusted → Edge)** | Terminate TLS, absorb DDoS, filter OWASP payloads, route static vs. API traffic | CloudFront CDN, AWS WAF, ALB / Envoy API Gateway |
| **Trust Boundaries** | Explicit dashed security perimeters where identity, encryption, or network ACLs change | Public Internet ↔ Edge DMZ ↔ Private App Subnet ↔ Isolated Data Subnet ↔ 3rd-Party SaaS |
| **Data Plane (Hot Path)** | Handles live shopper checkout traffic; strict latency SLO (`p99 < 400 ms`), stateless compute, horizontally scaled | `Order Service`, `Payment Service`, `Inventory Service`, Redis, PostgreSQL, Kafka |
| **Control Plane (Management / Config)** | Governs routing rules, feature flags, secrets, schemas, rate-limit policies, service discovery | Okta/Keycloak IdP, Spring Cloud Config / AWS Secrets Manager, Schema Registry, Admin Ops Portal |
| **Observability & Ops Plane** | Out-of-band telemetry collection so monitoring never blocks the request path | OpenTelemetry Collector, Prometheus/Micrometer, Loki/ELK, Jaeger/Tempo, PagerDuty |

> **Data Plane vs. Control Plane Principle:** If the **Control Plane** goes down (e.g., Config Server, Feature Flag UI, or Schema Registry admin API), the **Data Plane** MUST keep serving live checkouts using cached configs, cached JWKS public keys, and local circuit-breaker states.

---

### 2.2 UML 2.5 Activity / Flow Diagram Notation

| Element | Visual / Mermaid Shape | Semantics & Rules |
|---------|------------------------|-------------------|
| **Initial Node** | Filled black circle `●` / `((Start))` | Single entry point of the activity |
| **Action / Activity** | Rounded rectangle `(Action)` | Atomic step or sub-activity (`Validate Cart & Idempotency`) |
| **Decision / Merge Diamond** | Diamond `{Condition?}` | **Decision:** 1 incoming, 2+ guarded outgoing (`[Valid]`, `[Invalid]`). **Merge:** 2+ incoming, 1 outgoing. |
| **Fork / Join Bar** | Thick horizontal/vertical bar `════════` | **Fork:** 1 incoming splits into **parallel** concurrent flows. **Join:** Synchronizes—blocks until **all** incoming parallel branches complete! |
| **Swimlane (Partition)** | Vertical or horizontal lanes (`subgraph`) | Assigns ownership of actions to an actor, bounded context, or microservice (`Shopper`, `Order`, `Inventory`, `Payment`) |
| **Send / Accept Signal** | Convex pentagon / concave notch | Async event emission (`Publish OrderConfirmed`) or waiting for external callback (`Await Stripe Webhook`) |
| **Activity Final / Flow Final** | Bullseye `◉` / Circle with `X` | **Activity Final** terminates the *entire* workflow; **Flow Final** terminates only *one* parallel branch |

---

## 3. Practical Mermaid & ASCII Diagrams (Checkout & Payment Fulfillment)

### 3.1 High-Level Architecture (HLA) — Trust Boundaries, Data vs. Control Plane

This diagram shows how a 14 YoE engineer structures a system topology on a whiteboard: **explicit trust zones**, **stateless Data Plane**, **decoupled Control Plane**, and **out-of-band Observability**.

```mermaid
flowchart TB
    subgraph PUBLIC["Trust Zone 1: Public Internet (Untrusted)"]
        Shopper["Shopper Web / Mobile App"]
        Stripe["Stripe PSP (External SaaS)"]
        Comms["SendGrid / Twilio (External SaaS)"]
    end

    subgraph EDGE["Trust Zone 2: Edge / DMZ Perimeter"]
        WAF["CDN + WAF + DDoS Shield"]
        GW["API Gateway (TLS 1.3, JWT AuthN, Rate Limit)"]
    end

    subgraph APP["Trust Zone 3: Private App VPC (Data Plane — Hot Path)"]
        direction LR
        OrderSvc["Order Service<br/>(Spring Boot 3.4 / Java 21)"]
        InvSvc["Inventory Service<br/>(Spring Boot 3.4 / Java 21)"]
        PaySvc["Payment Service<br/>(Spring Boot 3.4 / Java 21)<br/>+ Stripe ACL"]
        NotifSvc["Notification Service<br/>(Async Consumer)"]
    end

    subgraph DATA["Trust Zone 4: Isolated Data Subnet (No Public IP)"]
        OrdersDB[("Orders PG 16 + Outbox")]
        InvDB[("Inventory PG 16")]
        PayDB[("Payments PG 16")]
        Redis[("Redis 7.4<br/>Idempotency & Hot SKU")]
        Kafka[["Apache Kafka 3.x<br/>Event Backbone"]]
    end

    subgraph CTRL["Control Plane (Out-of-Band / Cached Locally by Data Plane)"]
        IdP["Identity Provider (OIDC / JWKS)"]
        ConfigSecrets["Config, Feature Flags & KMS/Secrets"]
        SchemaReg["Kafka Schema Registry"]
    end

    subgraph OBS["Observability Plane (Async Telemetry)"]
        OTel["OTel Collector -> Metrics / Traces / Logs"]
    end

    Shopper -->|"HTTPS"| WAF -->|"Filtered HTTPS"| GW
    GW -->|"Sync REST + traceparent"| OrderSvc
    Stripe -->|"Signed Webhook (HMAC)"| GW -->|"Route /webhooks/stripe"| PaySvc

    OrderSvc -->|"Sync REST (300ms)"| InvSvc
    OrderSvc -->|"Sync REST (2s)"| PaySvc
    PaySvc -->|"HTTPS + Idempotency-Key"| Stripe

    OrderSvc --> OrdersDB
    OrderSvc --> Redis
    InvSvc --> InvDB
    InvSvc --> Redis
    PaySvc --> PayDB

    OrdersDB -.->|"Outbox Relay / CDC"| Kafka
    PayDB -.->|"Outbox Relay / CDC"| Kafka
    Kafka -->|"Consume order.*, payment.*"| NotifSvc
    NotifSvc -->|"HTTPS"| Comms

    GW -.->|"Fetch JWKS (Cached)"| IdP
    APP -.->|"Pull Secrets/Flags at Boot + Refresh"| ConfigSecrets
    APP -.->|"Validate Avro/JSON Schemas"| SchemaReg
    APP -.->|"Async OTLP (Non-blocking)"| OTel
```

---

### 3.2 Swimlane Activity Diagram — End-to-End Checkout & Parallel Fulfillment

Here we model the **Checkout & Payment Fulfillment workflow** using **swimlanes** (ownership boundaries), **decision diamonds**, **parallel fork/join bars**, and **exception/compensation exits**.

```text
  [Shopper/SPA]       [API GW & Order]         [Inventory]            [Payment / Stripe]
        │                    │                      │                         │
   (● Start)                 │                      │                         │
        │──Submit Checkout──►│                      │                         │
        │                    ▼                      │                         │
        │          ◇ Idempotent & Valid?            │                         │
        │           ├─[No / Dup]─►(Return Cached/4xx)──►(◉ End)               │
        │           └─[Yes]                         │                         │
        │                    ▼                      │                         │
        │          ══════[ FORK ]══════             │                         │
        │          │                  │             │                         │
        │          ▼                  ▼             │                         │
        │   (Fraud Score       (Reserve Stock ─────►│                         │
        │    Pre-Check)         with 5m TTL)        │                         │
        │          │                  │◄────────────┘                         │
        │          ▼                  ▼                                       │
        │          ══════[ JOIN ]══════  (Wait for BOTH branches)             │
        │                    │                                                │
        │                    ▼                                                │
        │         ◇ Risk & Stock OK?                                          │
        │          ├─[No]──►(Release Stock if held)──►(Order FAILED)──►(◉)    │
        │          └─[Yes]                                                    │
        │                    │                                                │
        │                    └──────Authorize & Capture Payment──────────────►│
        │                                                                     ▼
        │                                                           ◇ PSP Approved?
        │                    ┌───────[Timeout/Ambiguous]──────────────────────┤
        │                    ▼                                   [Declined]   │ [Approved]
        │       (Mark PENDING_VERIFICATION)                          │        │
        │       (Enqueue Reconciler Job)──►(◉)                       ▼        ▼
        │                                               (Release Stock)   (Commit Order +
        │                                               (Mark CANCELLED)   Outbox Event)
        │                                                      │              │
        │                                                      ▼              ▼
        │                                                     (◉)      ════[ FORK ]════
        │                                                              │              │
        │                                                              ▼              ▼
        │                                                       (Send Receipt)  (Trigger ERP
        │                                                        Email/SMS)      Warehouse Pick)
        │                                                              │              │
        │                                                              └──────┬───────┘
        │                                                                     ▼
        │                                                                  (◉ End)
```

#### Mermaid Activity Flow (with Parallel Fork/Join & Decision Nodes)

```mermaid
flowchart TD
    Start((Start Checkout)) --> Validate{"Valid Payload &<br/>New Idempotency-Key?"}

    Validate -->|Duplicate Key| ReturnCached["Return Existing Checkout State"] --> EndEarly((End))
    Validate -->|Invalid Input| Reject400["Return 400 Bad Request"] --> EndEarly
    Validate -->|Valid & New| CreatePending["Persist Order = PENDING"]

    CreatePending --> Fork1[["FORK: Parallel Pre-Payment Checks"]]
    Fork1 --> FraudCheck["Order/Risk: Evaluate Fraud Score"]
    Fork1 --> ReserveStock["Inventory: Reserve SKU Stock (5m TTL)"]

    FraudCheck --> Join1[["JOIN: Await All Pre-Checks"]]
    ReserveStock --> Join1

    Join1 --> PreCheckOK{"Stock Reserved AND<br/>Fraud Score Acceptable?"}
    PreCheckOK -->|No| CompensatePre["Release Any Held Reservation<br/>Mark Order = REJECTED"] --> EndFail((End))
    PreCheckOK -->|Yes| CallPSP["Payment: Authorize/Capture via Stripe ACL"]

    CallPSP --> PSPOutcome{"Stripe Outcome?"}
    PSPOutcome -->|Declined 402| CompensatePay["Publish OrderFailed -> Release Stock<br/>Mark Order = CANCELLED"] --> EndFail
    PSPOutcome -->|Timeout / 5xx| Ambiguous["Mark Order = PENDING_VERIFICATION<br/>Await Webhook / Reconcile Poll"] --> EndPending((End))
    PSPOutcome -->|Approved 200| ConfirmTX["Single ACID TX:<br/>Order = CONFIRMED + Insert Outbox"]

    ConfirmTX --> Fork2[["FORK: Async Post-Checkout Fulfillment"]]
    Fork2 --> Notify["Notification Svc:<br/>Send Email + SMS Receipt"]
    Fork2 --> Warehouse["ERP / WMS:<br/>Create Pick & Pack Shipment"]
    Notify --> Join2[["JOIN"]]
    Warehouse --> Join2
    Join2 --> EndSuccess((End))
```

### 3.3 Mapping Fork/Join Parallelism to Java 21 (`StructuredTaskScope`)

In Java 21, the **Fork/Join** bar in the pre-payment check (`FraudCheck` + `ReserveStock`) maps cleanly to **Structured Concurrency** (or `CompletableFuture.allOf` with dedicated virtual-thread executors), ensuring **if one branch fails, the sibling is cancelled immediately** instead of leaking work:

```java
// Order Service — Java 21 Parallel Fork/Join for Pre-Payment Checks
public PreCheckResult runPrePaymentChecks(Order order, List<LineItem> items) throws InterruptedException {
    try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
        // FORK: Both I/O-bound checks run concurrently on virtual threads
        Subtask<FraudVerdict> fraudTask = scope.fork(() -> fraudClient.evaluate(order));
        Subtask<Reservation> stockTask  = scope.fork(() -> inventoryClient.reserve(order.id(), items));

        // JOIN: Wait for both to finish (or short-circuit if either fails)
        scope.join().throwIfFailed();

        return new PreCheckResult(fraudTask.get(), stockTask.get());
    } catch (ExecutionException ex) {
        // Clean compensation if stock succeeded before fraud failed
        compensatePartialReservation(order.id());
        throw new CheckoutPreCheckException("Pre-check failed", ex.getCause());
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 HLA vs. C2 Container vs. Deployment Diagram

| Dimension | C2 Container (`AD-01`) | High-Level Architecture (HLA) (`AD-03`) | Deployment Diagram (`AD-05`) |
|-----------|------------------------|-----------------------------------------|------------------------------|
| **Primary Audience** | Engineering team & architects | System design interviewers, ARB, Security/Infra leads | SRE, Platform/Cloud engineers |
| **Trust Boundaries** | System boundary only | Explicit DMZ, App VPC, Data Subnet, Control vs. Data Plane | Physical/Cloud AZs, Subnets, Security Groups, EKS Pods |
| **Tech Specificity** | Logical stack (`Spring Boot 3.4`, `PG 16`) | Logical + perimeter (`WAF`, `API GW`, `OTel`, `IdP`) | Concrete infra (`AWS EKS`, `RDS Multi-AZ`, `MSK`) |
| **Best Interview Slot** | Minutes 5–12 (Core architecture) | Minutes 5–15 (When security, scale, or NFRs are central) | Minutes 30–40 (HA, Multi-AZ failover, scaling deep dive) |

### 4.2 Activity / Flow Diagram vs. Sequence Diagram

| Dimension | Activity / Flow Diagram | Sequence Diagram |
|-----------|-------------------------|------------------|
| **Axes** | Graph (top-down/left-right) + optional swimlanes | Horizontal lifelines + strict vertical time axis |
| **Strength** | Complex branching (`if/else`), parallel **fork/join** gates, business workflows | Exact RPC ordering, sync blocking duration, HTTP/Kafka contracts, retry/timeout loops |
| **Weakness** | Poor at showing exact request/response payloads and network latency exposure | Cluttered when modelling 6+ nested business decisions inside one service |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Mixing Data Plane and Control Plane Dependencies on the Hot Path:**  
> Drawing a synchronous solid arrow from `Order Service` to `Config Server` or `IdP` for every checkout request creates a catastrophic availability bottleneck: if the Control Plane blips, checkout revenue stops immediately. Always mark Control Plane reads as **boot-time / periodic background refresh with local in-memory caching** (`JWKS` cache, local config snapshot).

> **⚠️ Gotcha 2 — Missing Compensation on Asymmetric Fork/Join Failure:**  
> In a parallel `FORK` (`FraudCheck` + `ReserveStock`), if `ReserveStock` commits in `Inventory DB` in 40 ms and `FraudCheck` rejects at 120 ms, the `JOIN` sees a failure—**but the stock is already reserved!** Always pair parallel state-mutating forks with explicit rollback/TTL compensation on the failure edge.

> **⚠️ Gotcha 3 — Unbounded Swimlane Crossing ("Ping-Pong Workflows"):**  
> If an Activity Diagram bounces back and forth between `Order` → `Inventory` → `Order` → `Payment` → `Order` → `Inventory` 8 times, it is exposing overly chatty, poorly bounded microservice ownership. Use swimlane crossings as an architectural smell detector to consolidate responsibilities or batch calls.

> **⚠️ Gotcha 4 — Exposing Databases in the Same Trust Zone as Public Gateways:**  
> In an HLA, placing `API Gateway`, `Order Service`, and `Orders DB` in a single unlabeled box fails any security-minded Staff review. Even a quick dashed box separating **DMZ (Gateway)**, **Private App Tier**, and **Isolated Data Tier** signals strong production hygiene.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Frame Your Whiteboard Around Data Plane vs. Control Plane:**  
> When presenting your HLA, say: *"I'm splitting the architecture into a stateless Data Plane for the 400 ms checkout hot path, an isolated Data Tier with no public routing, and an out-of-band Control/Observability Plane—so a telemetry or config-server outage can never take down order intake."*

> **🎯 Interview Tip 2 — Use Fork/Join Explicitly to Buy Latency Headroom:**  
> Point out sequential vs. parallel steps in your Activity Diagram: *"If Fraud Check takes 150 ms and Inventory Reservation takes 120 ms sequentially, we burn 270 ms before even calling Stripe. By placing them inside a parallel Fork/Join before Payment Authorization, we cut pre-payment latency to max(150, 120) = 150 ms—saving 120 ms of our 400 ms p99 budget."*

> **🎯 Interview Tip 3 — Know When to Switch From Flow to Sequence:**  
> Use an **Activity Diagram** to agree on business rules and parallel branches with Product/Business-leaning interviewers; switch to a **Sequence Diagram** the moment the interviewer asks: *"Okay, how do you prevent double-charging if Stripe times out here?"*
