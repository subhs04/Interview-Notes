# 01 — C4 Model Diagrams (C0 to C4)

> **Tracker ID:** `AD-01`  
> **Prerequisites:** None *(Foundation for `AD-02`–`AC-04`)*  
> **Pinned Standards & Stack:** C4 Model (Simon Brown) · Mermaid / Structurizr DSL / PlantUML · Java 21 · Spring Boot 3.4

---

## 1. Concept / Mental Model

Traditional "boxes-and-arrows" architecture diagrams fail in interviews and production reviews for one predictable reason: **they mix abstraction levels on the same canvas**. You see a "Customer" actor sitting next to a Kafka topic, a `PaymentController` Java class, and an AWS Availability Zone—leaving reviewers confused about whether a box is a team boundary, a deployable process, or a package.

Simon Brown's **C4 Model** solves this using the **"Google Maps" zoom metaphor** for software architecture:

```text
  Zoom Level          Abstraction Unit            Core Question Answered
  ──────────────────────────────────────────────────────────────────────────────
  C0 · System         Enterprise Systems          "How does our system fit into the
       Landscape      & User Personas              wider enterprise IT ecosystem?"
         │
         ▼ (Zoom into 1 Software System)
  C1 · System         1 Software System +         "What does this system do, who uses it,
       Context        Users + External Systems     and what external systems does it touch?"
         │
         ▼ (Zoom inside our Software System)
  C2 · Container      Deployable/Runnable Units   "What services, apps, databases, and
                      (Apps, APIs, DBs, Queues)    brokers make up this system & talk over network?"
         │
         ▼ (Zoom inside 1 Container)
  C3 · Component      Logical Modules / Packages  "What are the major structural building
                      inside 1 running process     blocks inside Order Service?"
         │
         ▼ (Zoom inside 1 Component)
  C4 · Code           Classes, Interfaces,        "How is this module implemented?"
                      Records (Auto-generated!)    (Rarely hand-drawn!)
```

> **Core Mental Model:** Every C4 diagram answers **only one zoom level's questions**. When transitioning between levels in a 45-minute system design interview, explicitly tell the interviewer: *"Let me start with a C1 Context view to lock external boundaries, then zoom into C2 Containers to show our microservices, databases, and Kafka topology."*

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Strict Vocabulary & Abstraction Rules

| Level | Primary Elements | Boundary Box | Arrows Represent |
|-------|-----------------|--------------|------------------|
| **C0 (System Landscape)** | People + Multiple Software Systems (internal & 3rd-party) | Enterprise / Organization boundary | High-level business/integration flows |
| **C1 (System Context)** | 1 Target Software System + People + External Systems | Optional enterprise boundary | User interactions & system-to-system API/event contracts |
| **C2 (Container)** | Applications, Microservices, SPAs, Mobile Apps, Databases, Caches, Message Brokers | **Software System boundary** | **Inter-process network calls** (HTTPS/REST, gRPC, JDBC, Kafka, RESP) |
| **C3 (Component)** | Logical groupings of code inside *one* Container (Controllers, Use Cases, Adapters, Repositories) | **Container boundary** (e.g., `Order Service`) | **In-process calls** (method calls, Spring DI interfaces) + calls out to external Containers |
| **C4 (Code)** | Classes, Interfaces, Enums, Java Records | Component / Package | Inheritance, composition, method invocation |

### 2.2 Critical C4 Discipline Rules
1. **A C4 "Container" is NOT a Docker Container:** In C4, a **Container** is any **separately runnable/deployable unit or data store** (a Spring Boot JAR, a PostgreSQL schema/cluster, a Redis cluster, a Kafka topic cluster, or an Angular SPA). Docker/Kubernetes pods belong in a **Deployment Diagram** (`AD-05`).
2. **Every Element Needs 3–4 Labels:** Name, Element Type/Scope, Technology (mandatory from C2 downward, e.g., `[Container: Java 21 / Spring Boot 3.4]`), and a 1-line Responsibility.
3. **Every Arrow Needs Direction, Action, and Protocol:** Never draw an unlabeled line. Write `Places order via [HTTPS/JSON]` or `Publishes OrderConfirmed [Kafka / Avro]`, not just `-->`.
4. **C3 & C4 Are Selective, Never Exhaustive:** Never draw C3 diagrams for trivial CRUD services or C4 class diagrams by hand—code changes daily, so hand-drawn C3/C4 diagrams rot immediately. Generate C4 from code/IDE when needed.

---

## 3. Practical Diagrams & Examples (Checkout & Payment Fulfillment Platform)

All diagrams below model our **Global E-Commerce Checkout & Payment Fulfillment Platform**.

### 3.1 C0 — System Landscape (Enterprise Architecture View)

Use **C0** when interviewing for Staff/Principal/EA-aligned roles or framing a complex enterprise modernization (e.g., Strangler Fig around an ERP).

```text
  ┌─────────────────────────────────────────────────────────────────────────┐
  │                        ENTERPRISE IT LANDSCAPE                          │
  │                                                                         │
  │   (Shopper) ──────► [ Checkout & Payment Fulfillment Platform ]         │
  │                              │              │             │             │
  │          Async Order Events  │              │ Sync/Async  │ Tax/Fraud   │
  │                              ▼              ▼             ▼             │
  │                     [ Enterprise ERP ]  [ CRM / CX ]  [ Risk & Fraud ]  │
  │                     (SAP S/4HANA GL)   (Salesforce)  (Internal ML)    │
  └──────────────────────────────┼──────────────────────────────┼───────────┘
                                 │                              │
                    External SaaS Integrations                  │
                                 ▼                              ▼
                        [ Stripe PSP ]                 [ SendGrid / Twilio ]
```

### 3.2 C1 — System Context Diagram (Mermaid C4)

Zooming into our single target system: **Checkout & Payment Fulfillment Platform**. Notice there are **no databases, no Redis, and no Kafka** at C1—those are internal implementation containers hidden behind the system boundary.

```mermaid
C4Context
    title C1 System Context — Checkout & Payment Fulfillment Platform

    Person(shopper, "Shopper", "Browses cart and completes checkout via Web or Mobile")
    Person(ops, "Finance / Ops Engineer", "Monitors failed settlements, refunds, and DLQs")

    System(checkoutPlatform, "Checkout & Payment Fulfillment Platform", "Orchestrates order creation, stock reservation, payment capture, and customer notifications")

    System_Ext(idp, "Identity Provider (Okta / Keycloak)", "Issues OIDC/OAuth2 JWTs for shoppers and internal ops")
    System_Ext(stripe, "Stripe PSP", "Processes card authorizations, captures, refunds, and webhooks")
    System_Ext(erp, "Enterprise ERP / WMS", "Handles downstream warehouse picking, invoicing, and GL posting")
    System_Ext(comms, "SendGrid / Twilio", "Delivers transactional email and SMS receipts")

    Rel(shopper, idp, "Authenticates via", "OIDC / PKCE")
    Rel(shopper, checkoutPlatform, "Places orders & tracks status via", "HTTPS / JSON")
    Rel(ops, checkoutPlatform, "Investigates failed orders & triggers refunds via", "HTTPS / Internal SSO")

    Rel(checkoutPlatform, stripe, "Authorizes, captures & refunds payments via", "HTTPS / REST + Webhooks")
    Rel(checkoutPlatform, erp, "Publishes confirmed orders for fulfillment via", "Kafka / Avro Events")
    Rel(checkoutPlatform, comms, "Sends order & payment alerts via", "HTTPS / REST")
```

### 3.3 C2 — Container Diagram (The Interview Workhorse)

This is the **single highest-ROI diagram** in any Senior/Staff backend interview. It exposes runtime boundaries, synchronous vs. asynchronous paths, data ownership (DB-per-service), and external integration isolation.

```mermaid
C4Container
    title C2 Container Diagram — Checkout & Payment Fulfillment Platform

    Person(shopper, "Shopper", "Web / iOS / Android user")
    System_Ext(stripe, "Stripe PSP", "External payment processor")
    System_Ext(comms, "SendGrid / Twilio", "Email & SMS gateway")
    System_Ext(erp, "Enterprise ERP / WMS", "Downstream fulfillment")

    Container_Boundary(platform, "Checkout & Payment Fulfillment Platform") {
        Container(webApp, "Storefront Web / Mobile", "Angular 18 / Swift / Kotlin", "Renders checkout UI, holds idempotency key per attempt")
        Container(gateway, "API Gateway", "Spring Cloud Gateway / Envoy", "TLS termination, JWT validation, rate limiting, routing")

        Container(orderSvc, "Order Service", "Java 21 / Spring Boot 3.4", "Checkout orchestrator, order state machine, outbox publisher")
        Container(paymentSvc, "Payment Service", "Java 21 / Spring Boot 3.4", "Stripe ACL, payment intents, idempotent capture/refund, webhooks")
        Container(inventorySvc, "Inventory Service", "Java 21 / Spring Boot 3.4", "Stock reservation with TTL expiry & stock deduction")
        Container(notifSvc, "Notification Service", "Java 21 / Spring Boot 3.4", "Consumes domain events and dispatches customer receipts")

        ContainerDb(ordersDb, "Orders DB", "PostgreSQL 16", "Stores orders, line items, and transactional outbox")
        ContainerDb(payDb, "Payments DB", "PostgreSQL 16", "Stores payment intents, ledger entries, PSP refs")
        ContainerDb(invDb, "Inventory DB", "PostgreSQL 16", "Authoritative SKU stock and reservation records")
        ContainerDb(redis, "Cache & Idempotency Store", "Redis 7.4 Cluster", "Hot SKU stock cache, gateway rate limits, idempotency locks")
        ContainerQueue(kafka, "Event Backbone", "Apache Kafka 3.x", "Durable domain event topics: order.*, payment.*, inventory.*")
    }

    Rel(shopper, webApp, "Uses", "HTTPS")
    Rel(webApp, gateway, "Submits checkout & queries order", "HTTPS / JSON + Bearer JWT")
    Rel(gateway, orderSvc, "Routes /api/v1/orders", "HTTPS / REST")
    Rel(gateway, paymentSvc, "Routes Stripe webhooks", "HTTPS / Webhook + HMAC")

    Rel(orderSvc, inventorySvc, "Reserves stock synchronously", "REST / HTTP (Timeout 300ms)")
    Rel(orderSvc, paymentSvc, "Requests payment authorization", "REST / HTTP (Idempotency-Key)")
    Rel(paymentSvc, stripe, "Charges & refunds cards", "HTTPS / REST")

    Rel(orderSvc, ordersDb, "Reads/writes orders + outbox", "JDBC / HikariCP")
    Rel(paymentSvc, payDb, "Reads/writes payment ledger", "JDBC / HikariCP")
    Rel(inventorySvc, invDb, "Reads/writes stock & reservations", "JDBC / HikariCP")
    Rel(inventorySvc, redis, "Reads hot SKU availability", "RESP / Lettuce")
    Rel(gateway, redis, "Checks distributed rate limits", "RESP")

    Rel(orderSvc, kafka, "Publishes OrderCreated / Confirmed", "Kafka Producer (Outbox)")
    Rel(paymentSvc, kafka, "Publishes PaymentSucceeded / Failed", "Kafka Producer (Outbox)")
    Rel(kafka, inventorySvc, "Consumes OrderCancelled to release stock", "Kafka Consumer")
    Rel(kafka, notifSvc, "Consumes OrderConfirmed / PaymentFailed", "Kafka Consumer")
    Rel(kafka, erp, "Streams OrderConfirmed", "Kafka Connect / Topic")
    Rel(notifSvc, comms, "Dispatches email/SMS", "HTTPS / REST")
```

### 3.4 C3 — Component Diagram (Zooming into `Payment Service`)

Only zoom into **C3** for a service with non-trivial internal architecture—such as `Payment Service`, which must isolate Stripe SDK quirks via an Anti-Corruption Layer (ACL), verify HMAC webhook signatures, and enforce idempotent ledger writes.

```text
  ┌───────────────────────── Payment Service (Spring Boot 3.4 Container) ─────────────────────────┐
  │                                                                                               │
  │   From API Gateway / Order Service                                                            │
  │         │                                 │                                                   │
  │         ▼                                 ▼                                                   │
  │  ┌──────────────────────┐       ┌─────────────────────────┐                                   │
  │  │ PaymentController    │       │ StripeWebhookController │                                   │
  │  │ (REST + Idempotency) │       │ (HMAC Sig Verification) │                                   │
  │  └──────────┬───────────┘       └────────────┬────────────┘                                   │
  │             │                                │                                                │
  │             ▼                                ▼                                                │
  │  ┌────────────────────────────────────────────────────────┐                                   │
  │  │            PaymentOrchestrationUseCase                 │  (Application Layer / Hexagonal Core)
  │  │  • Guards double-charge via idempotencyKey lookup      │                                   │
  │  │  • Enforces PaymentIntent state transitions            │                                   │
  │  └───────┬──────────────────────────┬─────────────────────┘                                   │
  │          │                          │                                                         │
  │          ▼ (Port: PaymentGateway)   ▼ (Port: LedgerRepository + Outbox)                       │
  │  ┌──────────────────────┐   ┌───────────────────────────────┐                                 │
  │  │ StripeGatewayAdapter │   │ JpaPaymentLedgerRepository    │                                 │
  │  │ (ACL + Resilience4j) │   │ + OutboxEventStore            │                                 │
  │  └──────────┬───────────┘   └──────────────┬────────────────┘                                 │
  └─────────────┼──────────────────────────────┼──────────────────────────────────────────────────┘
                │ HTTPS / TLS                  │ JDBC (Single TX: Ledger + Outbox)
                ▼                              ▼
         [ Stripe PSP ]                  [ Payments DB ]
```

### 3.5 C4 — Code Level & Structurizr DSL

At **C4 (Code)**, you do **not** manually draw boxes in Lucidchart or Mermaid. You either:
1. Point to the actual Java 21 interfaces/classes (e.g., `PaymentGateway` port implemented by `StripeGatewayAdapter`), or
2. Let your IDE / PlantUML / ArchUnit / Structurizr generate the class diagram directly from source.

**Structurizr DSL Example (Architecture-as-Code Best Practice):**  
In real engineering orgs, **Structurizr DSL** defines the *model once* (`orderService`, `paymentService`, relationships) and renders C1, C2, and C3 views automatically without duplicating box definitions across files:

```groovy
workspace "Checkout Platform" "C4 model for global checkout & fulfillment" {
    model {
        shopper = person "Shopper"
        stripe = softwareSystem "Stripe PSP" "External payment processor" "External"

        checkout = softwareSystem "Checkout & Payment Fulfillment Platform" {
            gateway = container "API Gateway" "Routes & enforces JWT/rate limits" "Spring Cloud Gateway"
            orderSvc = container "Order Service" "Orchestrates checkout" "Java 21 / Spring Boot 3.4"
            paymentSvc = container "Payment Service" "Processes payments & webhooks" "Java 21 / Spring Boot 3.4" {
                controller = component "PaymentController" "REST API" "Spring MVC"
                useCase = component "PaymentOrchestrationUseCase" "Idempotent payment core" "Java Service"
                stripeAcl = component "StripeGatewayAdapter" "Anti-Corruption Layer" "Resilience4j + Stripe SDK"
            }
            payDb = container "Payments DB" "Payment ledger & outbox" "PostgreSQL 16" "Database"
        }

        shopper -> gateway "Places orders" "HTTPS"
        gateway -> orderSvc "Routes /orders" "HTTPS"
        orderSvc -> paymentSvc "Authorizes payment" "HTTPS + Idempotency-Key"
        paymentSvc -> stripe "Charges card" "HTTPS"
        paymentSvc -> payDb "Persists ledger + outbox" "JDBC"
    }
    views {
        systemContext checkout "C1_Context" { include * ; autoLayout }
        container checkout "C2_Container" { include * ; autoLayout }
        component paymentSvc "C3_Payment_Components" { include * ; autoLayout }
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 C4 Levels: Audience, Cadence & When to Use

| Level | Primary Audience | Update Cadence | Whiteboarding / Interview Role | Skip When... |
|-------|-----------------|----------------|-------------------------------|--------------|
| **C0 (Landscape)** | C-Suite, Enterprise Architects, Product Leads | Quarterly / Yearly | Great 60-second opener for enterprise/brownfield roles | Greenfield single-product startup design |
| **C1 (Context)** | Product, Security, Compliance, Stakeholders, Devs | Slow (new external integration) | **Mandatory 2-minute opener** to lock scope & actors | Never skip in interviews (sets boundaries) |
| **C2 (Container)** | Backend/Platform Engineers, SREs, Architects | Moderate (new service/DB/topic) | **Core 15-minute centerpiece** of System Design | Never skip—exposes network, DB, & async topology |
| **C3 (Component)** | Feature Team Engineers | Fast (new modules/adapters) | Selective deep-dive into the **hardest** service | Simple CRUD / pass-through proxy services |
| **C4 (Code)** | Implementing Developers | Continuous (every PR) | **Almost never drawn** (write Java code/interfaces instead) | Always skip manual drawing; auto-generate if needed |

### 4.2 Diagram-as-Code Tooling Comparison

| Tool | Best For | Pros | Cons |
|------|----------|------|------|
| **Mermaid** | Markdown repos (`GitHub`, `GitLab`, `Notion`, `Interview-Notes`) | Zero build step, renders natively in GitHub/IDEs, fast syntax | Layout engine can get cramped on large C2/C3 diagrams; C4 plugin still experimental |
| **Structurizr DSL** | Real enterprise/team C4 documentation | **Single underlying model** generates C1/C2/C3 consistently; supports ADRs & themes | Requires Structurizr CLI/Lite Docker container to render |
| **PlantUML (C4-PlantUML)** | Mature Java/Spring engineering teams | Rich C4 macros, great UML sequence/class support, IntelliJ plugin | Verbose syntax; requires Graphviz/Java runtime to render |
| **Excalidraw / Miro** | Live 45-minute interactive System Design interviews | Fast freehand spatial layout during live conversation | Not version-controlled as text; easy to drift into messy boxes-and-arrows |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Confusing C4 "Container" with Docker/Kubernetes Containers:**  
> In C4, a Spring Boot microservice running across 12 Kubernetes Pods is **1 Container** (`Order Service`), not 12 boxes. Showing replicas, availability zones, pods, or load balancers inside C2 clutters the logical architecture. Put infrastructure topology in a **Deployment Diagram** (`AD-05`).

> **⚠️ Gotcha 2 — Leaking Internal Databases into C1 Context:**  
> Never put `Orders DB`, `Redis`, or `Kafka` on a **C1 System Context** diagram unless an *external system* directly connects to your Kafka cluster as a public integration contract. C1 treats your platform as a single black-box system.

> **⚠️ Gotcha 3 — Shared Database Smell Visible at C2:**  
> When drawing C2 for microservices, if two microservice boxes (`Order Service` and `Payment Service`) both have arrows pointing to the *same* `PostgreSQL` container box, any Staff/Principal interviewer will immediately call out tight schema coupling. Show separate database containers (`orders_db`, `pay_db`) or explicitly justify a **Modular Monolith** with schema separation.

> **⚠️ Gotcha 4 — "Anonymous Arrows" & Missing Failure/Async Distinction:**  
> Arrows without protocol labels (`HTTPS/REST` vs `Kafka Async` vs `gRPC`) hide latency and failure-domain coupling. Always distinguish synchronous blocking calls (`Order -> Inventory`) from asynchronous domain events (`Order -> Kafka -> Notification`).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Narrate Your Zoom Transitions Explicitly:**  
> Don't jump straight into drawing PostgreSQL tables and Redis clusters in minute 3. Say:  
> *"I'll start with a quick C1 Context view to confirm our actors and external dependencies like Stripe and the IdP, then zoom into C2 Containers to walk through service boundaries, data stores, and sync vs. async flows, and finally do a C3 Component deep dive on Payment Service's idempotency and Stripe ACL."*

> **🎯 Interview Tip 2 — Bridge Your 2-Year EA Background Without Sounding Ceremonial:**  
> Frame C0/C1 as **how you align product, security, and downstream enterprise systems (ERP/CRM)** before diving into C2/C3 engineering mechanics. Interviewers love an engineer who naturally spots external trust boundaries (PCI scope with Stripe, PII in Notification Service) at C1 before debating HikariCP pool sizing at C2/C3.

> **🎯 Interview Tip 3 — Defend Why You Stopped at C2/C3:**  
> If asked *"Should we draw C4 code diagrams for every microservice?"*, answer crisply: *"No—C4 Code diagrams rot on the first refactor. For code-level clarity, I enforce package/module boundaries with Hexagonal Architecture and ArchUnit tests, and let PlantUML/IDE tooling generate class views on demand."*
