# 10 — NFRs, Quality Attributes & Architecture Decision Records (ADRs)

> **Tracker ID:** `AC-04`  
> **Prerequisites:** [`01`–`09`](../roadmap.md) (`AD-01`–`AD-06`, `AC-01`–`AC-03`)  
> **Pinned Standards & Stack:** Java 21 · Spring Boot 3.4 · Micrometer / Resilience4j · MADR v3/v4 ADRs · Checkout & Payment Fulfillment Platform

---

## 1. Concept / Mental Model

Functional requirements decide **what** the system does ("place an order, charge a card"). **Non-Functional Requirements (NFRs) / Quality Attributes** decide **how the architecture looks**—whether it is a single Spring Boot monolith on one Postgres node or a multi-AZ, cache-fronted, Outbox-backed microservice topology.

```text
  Business Goal  ──►  Quantified NFRs (SLIs/SLOs)  ──►  Architectural Tactics  ──►  ADR (Recorded Trade-off)
  "No lost sales"     99.99% availability (<52m/yr)     Multi-AZ + Async Saga      "ADR-004: Hybrid Sync Auth
                      p99 checkout < 400 ms             + Outbox + Circuit Breaker  + Async Fulfillment Saga"
```

> **Core Mental Model:** Architecture is **trade-off engineering under constraints**. Every tactic you add to improve one quality attribute (e.g., multi-region active-active for **Availability**) degrades another (**Consistency**, **Latency**, or **Cost/FinOps**). A Staff/Principal engineer quantifies NFRs with math, picks the minimal architecture that hits them, and documents the decision—and its rejected alternatives—in an **ADR**.

---

## 2. How Quality Attributes Work (Internals & Math)

### 2.1 Availability, Reliability, SLIs/SLOs/SLAs & Disaster Recovery

- **Availability Formula:** `Availability = Uptime / (Uptime + Downtime)`.
- **The "Nines" Cheat Sheet (Per Year / Per Month):**

| Availability Target | Max Downtime / Year | Max Downtime / Month (30d) | Typical Architectural Requirement |
|---------------------|---------------------|----------------------------|-----------------------------------|
| **99.9% (3 nines)** | 8.76 hours | 43.8 minutes | Single region, managed RDS Multi-AZ, automated health checks |
| **99.95% (3.5 nines)** | 4.38 hours | 21.9 minutes | Stateless multi-AZ compute, zero-downtime blue/green deploys |
| **99.99% (4 nines)** | **52.6 minutes** | **4.38 minutes** | Automated failover, circuit breakers, graceful degradation (Checkout intake target) |
| **99.999% (5 nines)** | **5.26 minutes** | **26.3 seconds** | Active-active multi-region, automated traffic steering, strict blast-radius isolation |

- **Dependency Math (Why Sync Chains Kill Availability):**
  - **Serial (Synchronous Chain):** If `OrderService` depends synchronously on `Inventory` (99.95%) AND `Payment` (99.95%) AND `Notification` (99.9%):
    - `A_total = 0.9995 × 0.9995 × 0.9990 = 99.80%` (nearly **17.5 hours/year** downtime—failing a 99.99% target!).
  - **Parallel (Redundant Failover):** Two independent instances/zones each at `99.9%`:
    - `A_parallel = 1 - (1 - 0.999) × (1 - 0.999) = 99.9999%`.
  - **Takeaway:** Never put non-critical steps (`Notification`, `Loyalty`, `Analytics`) on the **synchronous critical path** of Checkout.
- **SLI vs. SLO vs. SLA & Error Budgets:**
  - **SLI (Indicator):** Measured metric (`http_server_requests_seconds` p99, success rate).
  - **SLO (Objective):** Internal target (`99.99%` of `POST /orders` succeed in `< 400 ms` over a rolling 28-day window).
  - **SLA (Agreement):** External legal/contractual promise with financial penalties—always looser than the SLO (e.g., SLA `99.9%`, SLO `99.99%`).
  - **Error Budget:** `100% - SLO` (e.g., `0.01%` = ~4 minutes/month). When the budget burns fast, feature releases pause and reliability work takes priority.
- **RPO vs. RTO (Disaster Recovery):**
  - **RPO (Recovery Point Objective):** Maximum acceptable **data loss** measured in time (e.g., `RPO = 0` for financial `PaymentIntent` ledger via synchronous Multi-AZ replication; `RPO = 5 min` for analytics).
  - **RTO (Recovery Time Objective):** Maximum acceptable **downtime** to restore service (e.g., `RTO < 60 sec` via RDS Multi-AZ automatic DNS/standby promotion vs. `RTO = 1 hour` for cold cross-region restore).

### 2.2 Latency, Percentiles & Tail-Latency Amplification

- **Never use averages (`mean`):** A bimodal distribution (99 requests at 20 ms, 1 GC pause at 10,000 ms) averages ~120 ms and hides the catastrophic 10-second tail. Use **`p50`** (typical user), **`p95`**, **`p99`** (heavy/paying users with big carts!), and **`p99.9`**.
- **Tail-Latency Amplification (Fan-Out Tax):** If Checkout fans out synchronously to `N = 10` backend shards/services, and each individual call has `p99 = 50 ms` (1% chance of >50 ms), the probability that *at least one* call hits the slow tail is:
  - `P(slow request) = 1 - (1 - 0.01)^10 = 1 - 0.904 = 9.6%`! Now **1 in 10 users** experiences tail latency.
- **Mitigations:** Bounded timeouts, async decoupling (Kafka/Outbox), local Caffeine/Redis caching, hedged requests (retry idempotent read to another replica after `p95` threshold), and avoiding N+1 RPC/SQL loops.

### 2.3 Throughput, Scalability & Little's Law

- **Scalability vs. Elasticity:** *Scalability* is the system's ability to handle increased load gracefully by adding resources; *Elasticity* is scaling **up and down automatically** with traffic spikes (e.g., Black Friday flash sales).
- **Little's Law:** `L = λ × W` (`Concurrency = Arrival Rate × Avg Response Time`).
  - *Checkout Math:* At `1,000 RPS` (`λ`) with an average Checkout latency of `200 ms` (`0.2 s`), you hold `200` concurrent active requests/threads (`1000 × 0.2`). If Stripe degrades to `2.0 s` (`W`) without timeouts, concurrency jumps 10x to **`2,000`**, exhausting Tomcat threads or HikariCP DB connections (`maximum-pool-size: 20`) and cascading into total outage.
- **Scale Cube (AKF):**
  - **X-axis (Horizontal Cloning):** Stateless Spring Boot replicas behind an ALB.
  - **Y-axis (Functional Decomposition):** Splitting `Order`, `Payment`, `Inventory`, `Notification` services.
  - **Z-axis (Data Partitioning/Sharding):** Sharding `orders_db` by `customer_id` or `region`, or Kafka topics by `orderId`.

### 2.4 Durability, Consistency, Security & FinOps (Cost)

- **Durability:** Ensuring committed writes survive crashes (`WAL` + `fsync` + synchronous Multi-AZ replica). Async cross-region replication introduces `RPO > 0` (data loss window).
- **Consistency Spectrum:**
  - **Strong / Linearizable:** `PaymentIntent` state & `StockReservation` decrement (avoid overselling or double-charging).
  - **Eventual Consistency:** `OrderHistory` search index, email notifications, merchant dashboards.
  - **Read-Your-Writes:** Customer places order and immediately hits `GET /orders/{id}`—route reads to primary DB or return full state in `201 Created` / `202 Accepted` response so UI doesn't hit a lagging read replica.
- **Security (Quality Attribute, Not an Afterthought):** Least-privilege IAM, TLS 1.3 + mTLS internally, PCI-DSS scope isolation (never store/log raw PANs; tokenize at client via Stripe SDK), and mandatory `Idempotency-Key` headers on payment mutations.
- **Cost / FinOps:** Watch the hidden cloud multipliers: cross-AZ network egress between chatty microservices, NAT Gateway charges, over-provisioned multi-region Active-Active DBs, and unbounded Kafka/log retention.

### 2.5 Trade-Off Analysis & Architectural Fitness Functions

- **Quality Attribute Scenario (SEI/ATAM):** Structure every NFR concretely:
  - *Source:* Black Friday checkout traffic surge (`5,000 RPS`)
  - *Stimulus:* Stripe PSP latency degrades from `150 ms` to `4,000 ms`
  - *Artifact:* `Order Service` + `Payment Service`
  - *Environment:* Production Multi-AZ cluster
  - *Response:* Circuit breaker opens after failure threshold; checkout sheds payment capture or fails fast cleanly without exhausting HikariCP pool
  - *Response Measure:* `Order Service` read/health endpoints stay `p99 < 100 ms`; error budget preserved for non-payment APIs.
- **Fitness Functions:** Automated checks that verify architectural NFRs continuously:
  - *Structural:* ArchUnit tests (enforcing Hexagonal dependencies).
  - *Latency/Load:* CI k6 gate asserting `POST /orders` `p99 < 400 ms` under synthetic load.
  - *Reliability:* Micrometer SLO burn-rate alerts + automated chaos/failover drills.

---

## 3. Practical Implementation: Spring Boot NFR Guardrails & MADR Example

### 3.1 Translating NFRs into Spring Boot 3.4 Config & Code

NFR targets (`p99 < 400 ms`, `99.99%` availability, Little's Law thread/pool protection) must live in actual runtime config—not just slide decks:

```yaml
# application.yml — Concrete NFR Guardrails for Order Service
spring:
  threads:
    virtual:
      enabled: true                  # Java 21 Virtual Threads: high I/O concurrency without OS thread exhaustion
  datasource:
    hikari:
      maximum-pool-size: 20          # Bounded DB connections (never match 200+ web threads blindly!)
      connection-timeout: 1500       # Fail fast (ms) rather than queuing forever

resilience4j:
  timelimiter:
    instances:
      stripeAuth:
        timeoutDuration: 350ms       # Tight budget to preserve Checkout p99 < 400ms
  circuitbreaker:
    instances:
      stripeAuth:
        slidingWindowSize: 50
        failureRateThreshold: 40
        waitDurationInOpenState: 15s
  bulkhead:
    instances:
      stripeAuth:
        maxConcurrentCalls: 40       # Caps Little's Law blast radius when Stripe slows down

management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true   # Enables accurate p95/p99 SLO tracking in Prometheus/Grafana
```

### 3.2 Complete Checkout Platform ADR (MADR Format)

```markdown
# ADR-004: Hybrid Sync Payment Pre-Auth + Outbox-Backed Async Fulfillment Saga

- **Status:** Accepted
- **Date:** 2026-03-15
- **Deciders:** Staff Backend Engineer, Payments Tech Lead, SRE Lead

## Context and Problem Statement
Checkout (`POST /api/v1/orders`) must achieve `p99 < 400 ms` (excluding external PSP spikes),
`99.99%` intake availability, and zero double-charges or lost fulfillment orders.
Previously, a synchronous chain (`Order -> Inventory -> Stripe -> Notification`) suffered
tail-latency amplification (`p99 = 1.6s`) and dropped to `99.7%` combined availability.

## Decision Drivers
* **Availability:** Order intake must survive transient Notification/Fulfillment slowdowns.
* **Latency:** User-facing checkout response `p99 < 400 ms` under 2,000 RPS peak load.
* **Consistency:** Zero unrecorded orders after payment authorization; idempotent retries.
* **Cost & Complexity:** Avoid distributed 2PC locks and heavy workflow-engine ops overhead initially.

## Considered Options
1. **Option A — Full Synchronous REST Chain:** Order calls Inventory, Payment, and Notification inline.
2. **Option B — Pure Async Choreography (202 Accepted Immediately):** Enqueue order to Kafka; validate stock and authorize card asynchronously.
3. **Option C — Hybrid Sync Stock/Payment Auth + Transactional Outbox Async Fulfillment (Selected).**

## Decision Outcome
Chosen **Option C**:
1. `OrderService` atomically validates idempotency key, creates `Order` (`PENDING_FULFILLMENT`),
   and writes an `OrderConfirmedEvent` into the `outbox_events` table in **one local PostgreSQL transaction**
   after synchronous `StockReservation` (Redis + PG) and `PaymentIntent` auth (bounded by 350ms timeout + circuit breaker).
2. Debezium CDC / Outbox relay publishes `order.confirmed` to Kafka (`at-least-once`).
3. `NotificationService`, `ShippingService`, and ledger projection consume asynchronously with idempotency.

### Consequences
* **Positive:** Removes `Notification` and `Shipping` from sync critical path (restoring `99.99%` intake SLO);
  eliminates dual-write loss between Postgres and Kafka; fast user UX with instant payment feedback.
* **Negative / Trade-offs:** Customer UI sees `CONFIRMED` order while shipment tracking populates seconds later
  (eventual consistency); requires Outbox table cleanup/archival job and idempotent Kafka consumers.
* **Fitness Function:** k6 nightly load test asserts `POST /orders` `p99 < 400 ms` with Notification broker paused;
  Outbox lag Prometheus alert fires if `max(outbox_age_seconds) > 5s`.
```

---

## 4. Trade-offs & Comparisons

| Quality Attribute Pair | Typical Conflict | Checkout Platform Resolution |
|------------------------|------------------|------------------------------|
| **Availability vs. Consistency (CAP/PACELC)** | During network partition or PSP outage, reject checkouts (CP) vs. accept orders for delayed capture (AP) | **CP** for Inventory decrement & instant Payment Auth; **AP / Eventual** for Notifications, Analytics & Search indexing |
| **Latency vs. Durability** | Synchronous multi-AZ quorum + `fsync` adds 3–10 ms per write vs. async in-memory ACK | Pay the ~5 ms synchronous Multi-AZ DB write cost for `Order` and `PaymentIntent`; use async Kafka/Redis for ephemeral telemetry |
| **Modularity vs. Latency / Cost** | Splitting into 10 fine-grained microservices adds network hops, serialization, and cross-AZ egress cost | Co-locate cohesive Bounded Contexts in a **Modular Monolith** until independent scaling or compliance (PCI-DSS `Payment`) justifies network hop |
| **Multi-Region Active-Active vs. Cost/Complexity** | 99.999% regional survival vs. 2x–3x infra spend, cross-region replication lag, and conflict resolution | Use **Multi-AZ Active-Active** inside 1 primary region (`99.99%` SLO) + warm standby DR (`RTO < 15m`) until revenue justifies multi-region complexity |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Promising 99.99% While Calling a 99.9% Dependency Synchronously:** Your service's availability is bounded by the *product* of every synchronous dependency on its critical path. Either decouple it asynchronously (Outbox + Kafka), cache it with stale-while-revalidate fallback, or explicitly downgrade your SLO.

> **⚠️ Gotcha 2 — Sizing Connection Pools to Match Virtual Threads:** Enabling Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`) lets you handle 10,000 concurrent HTTP requests—which will instantly **DDoS your own PostgreSQL database** if `hikari.maximum-pool-size` is raised blindly. Keep DB connection pools small (`10–30` per instance) and let virtual threads park cleanly or shed load via Bulkheads.

> **⚠️ Gotcha 3 — Treating ADRs as Ceremonial Write-Once PDFs:** An ADR stored in Confluence without `Considered Options`, `Consequences` (negatives!), or a **Fitness Function** becomes stale shelfware. Keep ADRs in Git alongside the code (`docs/adr/0004-*.md`), treat them as immutable (supersede with a new ADR rather than editing history), and review them in PRs.

> **⚠️ Gotcha 4 — Ignoring Coordinated Omission in Load Tests:** Testing with a fixed concurrency client that waits for each slow response before sending the next hides queueing delays and massively under-reports real-world `p99` latency. Use open-workload generators (e.g., `k6` constant-arrival-rate executor) for SLO validation.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (Quantifying NFRs Upfront):** *"Before drawing boxes in a system design interview, I anchor 4 numbers: expected **RPS** (peak vs. average), **Latency SLO** (`p99`), **Availability** target (`99.9%` vs `99.99%`), and **Consistency/RPO** rules per data type. Those four numbers immediately justify why `Notification` goes behind Kafka while `PaymentIntent` gets a synchronous Multi-AZ PostgreSQL write with an Outbox."*

> **🎯 Interview Tip (Using ADRs to Show 14 YoE Leadership):** *"As a Staff/Principal engineer, my job isn't to pick the 'best' pattern in a vacuum—it's to make the **trade-off explicit**. When we chose Hybrid Sync + Outbox over 2PC or pure choreography, we wrote a 1-page MADR in Git capturing the rejected options, the eventual consistency UX trade-off, and the Prometheus Outbox-lag alert that enforces it."*
