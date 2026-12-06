# Microservices & Distributed Systems — Topic Roadmap

> **Folder:** `Microservices/`  
> **Tracker IDs:** `MS-01` through `MS-07`  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — architectural trade-offs, failure modes, distributed data consistency, resilience, and practical Java 21 / Spring Boot 3.4 patterns.

---

## 1. Pinned Versions & Reference Stack

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Virtual threads, records, sealed types |
| **Spring Boot** | 3.4.x | `RestClient`, Observability/Micrometer, Virtual Threads |
| **Spring Cloud** | 2024.0.x (Moorgate) | Spring Cloud Gateway, OpenFeign / HTTP Interfaces |
| **Resilience4j** | 2.2.x | Circuit Breaker, Retry, Bulkhead, TimeLimiter, RateLimiter |
| **Messaging / Broker** | Apache Kafka 3.x | Event-driven choreography & outbox examples *(deep dive in `M-02`/`M-04`)* |
| **RPC / API** | HTTP/2, REST (OpenAPI 3.1), gRPC (Protobuf v3) | External REST + internal gRPC / async events |
| **Infrastructure** | Kubernetes / AWS ALB / Envoy | Service discovery, L4/L7 LB, sidecar service mesh concepts |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **MS-01 — Architectural Evolution & Decomposition:** Monolith vs Modular Monolith vs Microservices, Conway's Law, DDD Bounded Contexts, decomposition heuristics (business capability vs subdomain), Distributed Monolith anti-pattern, Strangler Fig & Branch by Abstraction migration patterns, Spring Modulith concept.
- **MS-02 — Inter-Service Communication:** Sync vs Async trade-offs, REST maturity & best practices (RFC 7807 ProblemDetail, pagination, idempotency keys), API versioning strategies, gRPC vs REST vs GraphQL, contract compatibility (Tolerant Reader, backward/forward compatibility).
- **MS-03 — Distributed Data & Transactions:** Database-per-Service pattern, why 2PC/XA fails at scale, Saga pattern (Choreography vs Orchestration, pivot/compensatable/retriable transactions), Transactional Outbox (overview & link to `M-04`), CQRS & Materialized Views, dual-write problem.
- **MS-04 — Resilience & Fault Tolerance:** Failure cascades, Timeouts & Deadlines (budget propagation), Retries with Exponential Backoff + Full Jitter, Circuit Breaker (Closed/Open/Half-Open), Bulkhead (Thread Pool vs Semaphore), Rate Limiting (Token Bucket, Leaky Bucket, Sliding Window), Load Shedding & Graceful Degradation, Resilience4j decorator ordering.
- **MS-05 — Distributed Systems Theory:** Fallacies of Distributed Computing, CAP & PACELC theorems, Consistency models (Strong/Linearizable, Sequential, Causal, Read-Your-Writes, Eventual), Consistent Hashing (virtual nodes), Distributed Locks (Redis Redlock/SET NX EX, fencing tokens, ZooKeeper/etcd leases), Leader Election & Split-Brain, Clocks (NTP drift, Lamport/Vector clocks, Snowflake/ULID).
- **MS-06 — Edge, Discovery & Traffic Management:** API Gateway vs Reverse Proxy vs BFF (Backend for Frontend), Client-Side vs Server-Side Service Discovery (Eureka/Consul vs Kubernetes DNS/Service), L4 vs L7 Load Balancing, algorithms (Round Robin, Least Connections, EWMA, Consistent Hash), health checks & graceful shutdown.

### 🟡 Good-to-Have (Brief, High-Signal Coverage)
- **MS-07 — Service Mesh & Multi-Tenancy:** Sidecar proxy model (Istio/Envoy), data plane vs control plane, mTLS, traffic shifting (Canary/Blue-Green), Ambient Mesh (sidecarless), Multi-Tenancy isolation models (Silo, Bridge, Pool) & noisy-neighbor mitigation.

### ⛔ Explicitly Out of Scope
- Deep Apache Kafka internals (ISR, partitions, consumer group rebalancing, Debezium CDC setup) *(covered in `M-02` and `M-04`)*
- Deep Redis internals & caching invalidation patterns *(covered in `C-01`–`C-04`)*
- Deep Kubernetes manifests, Helm charts, and AWS VPC/IAM setup *(covered in `CL-01` and `CL-03`)*
- OAuth2/JWT Spring Security filter chain internals *(covered in `S-05`)*
- Consensus algorithm proofs (full Raft/Paxos state-machine proofs — conceptual role only)

---

## 3. Shared Domain Model

Extends the **Order Management** domain used across `Spring/` into a realistic **E-Commerce Order Fulfillment Platform**:

```text
                       ┌──────────────────────┐
  Web / Mobile ───────►│   API Gateway / BFF  │  (Auth, Rate Limit, Routing)
                       └──────────┬───────────┘
                                  │ REST / HTTP
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  order-service  │─gRPC─►│inventory-service│     │ catalog-service │
│  (Orders DB)    │      │ (Inventory DB)  │      │  (Catalog DB)   │
└────────┬────────┘      └─────────────────┘      └─────────────────┘
         │ Kafka Events (OrderPlaced / PaymentFailed)
         ▼
┌─────────────────┐      ┌──────────────────────┐
│ payment-service │─────►│ notification-service │
│  (Payments DB)  │      │   (Email / SMS)      │
└─────────────────┘      └──────────────────────┘
```

- **Legacy starting point (MS-01):** A single `commerce-monolith` (Orders, Inventory, Payments, Notifications sharing one PostgreSQL schema) being incrementally modernized via **Modular Monolith** boundaries and **Strangler Fig** extraction.
- **Target microservices (MS-02–MS-07):** `order-service`, `inventory-service`, `payment-service`, `notification-service`, and `api-gateway`, each owning its own database and communicating via REST, gRPC, and Kafka events.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `MS-01` | `notes/01-monolith-modular-monolith-and-microservices.md` | Monolith vs Modular Monolith vs Microservices, Conway's Law, Bounded Contexts, Decomposition, Distributed Monolith, Strangler Fig | None | 🔴 Must-Know | Drafted |
| 02 | `MS-02` | `notes/02-inter-service-communication.md` | Sync vs Async, REST best practices, Idempotency keys, Versioning, gRPC vs REST vs GraphQL, Contract evolution | `01` | 🔴 Must-Know | Not Started |
| 03 | `MS-03` | `notes/03-distributed-data-and-transactions.md` | DB-per-Service, 2PC pitfalls, Saga (Choreography vs Orchestration), Dual-Write & Transactional Outbox, CQRS | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `MS-04` | `notes/04-resilience-patterns.md` | Timeouts, Retries + Jitter, Circuit Breaker, Bulkhead, Rate Limiting, Load Shedding, Resilience4j ordering | `02` | 🔴 Must-Know | Not Started |
| 05 | `MS-05` | `notes/05-distributed-systems-theory.md` | Fallacies, CAP/PACELC, Consistency models, Consistent Hashing, Distributed Locks & Fencing Tokens, Clocks & IDs | `03`, `04` | 🔴 Must-Know | Not Started |
| 06 | `MS-06` | `notes/06-api-gateway-discovery-load-balancing-and-bff.md` | API Gateway, BFF, Client vs Server Service Discovery, L4 vs L7 LB, Health Checks & Graceful Shutdown | `02`, `04` | 🔴 Must-Know | Not Started |
| 07 | `MS-07` | `notes/07-service-mesh-and-multi-tenancy.md` | Istio/Envoy Sidecar vs Ambient Mesh, mTLS, Traffic Shifting, Multi-Tenancy (Silo/Bridge/Pool) | `06` | 🟡 Good-to-Have | Not Started |
| 08 | `MS-01`–`MS-07` | `notes/08-patterns-and-interview-qa.md` | Architecture decision cheatsheet, production failure scenarios, senior/staff interview Q&A | `01`–`07` | 🔴 Must-Know | Not Started |
