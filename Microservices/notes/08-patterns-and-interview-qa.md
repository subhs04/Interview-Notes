# 08 — Microservices Patterns Cheatsheet, Failure Playbooks & Interview Q&A

> **Tracker ID:** `MS-01`–`MS-07` *(Closing Synthesis)*  
> **Prerequisites:** `01` through `07`  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Cloud 2024.0.x · Resilience4j 2.2.x · Kafka 3.x · PostgreSQL · Envoy/K8s

---

## 1. Concept / Mental Model

At Staff / Principal interviews (14 YoE), interviewers rarely grade you on memorizing pattern definitions—they evaluate **judgment under constraints**:
1. **Why not a Modular Monolith?** (Justify every network boundary with independent scaling, deployment, or data ownership.)
2. **Where does state live, and how does it stay consistent without 2PC?** (DB-per-service + Saga + Outbox + Idempotency.)
3. **What breaks at 3:00 AM when a downstream hangs or partitions?** (Timeouts, Bulkheads, Circuit Breakers, Jitter, Fencing, Graceful Drain.)

```text
                       ┌──────────────────────┐
  Web / Mobile ───────►│  API Gateway / BFF   │  TLS, JWT, Tenant Rate-Limit, Thin Aggregation
                       └──────────┬───────────┘
                                  │ HTTP/2 (K8s Service / Envoy mTLS + L7 LB)
         ┌────────────────────────┼────────────────────────┐
         ▼                        ▼                        ▼
┌─────────────────┐      ┌─────────────────┐      ┌─────────────────┐
│  order-service  │─gRPC─►│inventory-service│     │ catalog-service │
│  • Resilience4j │      │ • Fencing token │      │ • Consistent    │
│  • Saga Orch.   │      │   stock guard   │      │   hash cache    │
│  • Outbox table │      └─────────────────┘      └─────────────────┘
└────────┬────────┘
         │ Debezium / Outbox Poller ─► Kafka (Idempotent Consumers + DLQ)
         ▼
┌─────────────────┐      ┌──────────────────────┐
│ payment-service │─────►│ notification-service │
│ • Idempotency-  │      │ • Eventual / At-     │
│   Key + Stripe  │      │   least-once         │
└─────────────────┘      └──────────────────────┘
```

---

## 2. Master Architecture Decision Cheatsheet

| Decision Area | Choose Option A | When to Choose A | Choose Option B | When to Choose B |
|---------------|-----------------|------------------|-----------------|------------------|
| **Architecture Style** (`MS-01`) | **Modular Monolith** (Spring Modulith) | Small/mid org, coupled domain, want ACID joins & zero network tax | **Microservices** | Independent team autonomy, distinct scaling/compliance SLAs |
| **Communication** (`MS-02`) | **Sync (REST / gRPC)** | Caller needs immediate answer (stock check, auth) | **Async (Kafka Events)** | Decoupled workflows, traffic smoothing, fan-out |
| **Internal RPC** (`MS-02`) | **REST / JSON + `RestClient`** | Simple CRUD, human debugging, external/partner APIs | **gRPC / Protobuf** | Low-latency internal calls, strict schema, streaming |
| **Saga Coordination** (`MS-03`) | **Choreography (Events)** | 2–3 steps, simple fan-out, minimal branching | **Orchestration** (Temporal / State Machine) | 4+ steps, complex compensation, need central visibility |
| **Consistency** (`MS-03`, `MS-05`) | **Strong / Linearizable** (`CP/EC`) | Money ledger, inventory reservation, unique constraints | **Eventual / Session** (`PA/EL`) | Order history read models (CQRS), catalogs, notifications |
| **Distributed Lock** (`MS-05`) | **Redis `SET NX` + Lua** | Best-effort efficiency (avoid duplicate cron work) | **etcd / ZooKeeper / DB Lock + Fencing Token** | Strict mutual exclusion where split-brain corrupts data |
| **Service Discovery** (`MS-06`) | **Server-Side (K8s DNS / ALB)** | Modern cloud-native / polyglot workloads | **Client-Side (Eureka)** | Legacy VM deployments without K8s/orchestrator LB |
| **Resilience** (`MS-04`, `MS-07`) | **Resilience4j (In-App)** | Business-aware fallbacks, semaphores with Virtual Threads | **Service Mesh (Envoy)** | Polyglot mTLS, L7 gRPC balancing, canary traffic splits |

---

## 3. Production Failure Playbooks (War-Room Scenarios)

Use this **Symptom → Root Cause → Fix** mental checklist for architecture & debugging rounds:

| Production Symptom | Likely Root Cause | Immediate Mitigation & Permanent Fix |
|--------------------|-------------------|--------------------------------------|
| **1. `inventory-service` slows to 5s → `catalog` & `order` return `503`** | **Cascading Thread/Pool Exhaustion:** Missing timeouts + unbounded retries exhausted Tomcat threads & HikariCP pool. | Set strict `connect/read` timeouts, isolate `inventory` behind a Resilience4j **Semaphore Bulkhead** + **Circuit Breaker** (with slow-call threshold), remove multi-hop retries. |
| **2. Order saved in DB, but `payment-service` never got the Kafka event** | **Dual-Write Bug:** DB committed, then JVM crashed or Kafka broker timed out before `kafkaTemplate.send()` completed. | Persist `Order` + `OutboxEvent` in the **same local `@Transactional` DB commit**; publish asynchronously via Debezium CDC or polling relay with consumer idempotency. |
| **3. Duplicate charges on flaky mobile 4G retries** | **Non-Idempotent `POST /payments`:** Retry created a second payment row instead of returning the first outcome. | Require `Idempotency-Key` header, store `(key, request_hash, response_snapshot)` with a `UNIQUE` DB constraint; return `422` if key reused with different payload. |
| **4. Inventory oversold despite Redis distributed lock** | **GC Pause / Zombie Lock:** Worker A paused > lock TTL, Worker B acquired lock and updated stock, Worker A woke up and overwrote it. | Attach a monotonic **Fencing Token** to every lock acquisition and guard writes in SQL: `WHERE last_fencing_token < :token` (or use DB optimistic locking `@Version`). |
| **5. Scaling `inventory-service` from 2 → 10 pods gives 0% latency improvement** | **HTTP/2 / gRPC L4 Pinning:** `kube-proxy` balanced TCP connections once at startup; all gRPC streams stay pinned to the old 2 pods. | Put an L7 proxy (Envoy/mesh) in front, or use headless K8s Service + gRPC client-side `round_robin` with server `maxConnectionAge`. |
| **6. Rolling deploy causes 2% `502 Bad Gateway` errors for 5 seconds** | **Shutdown Race Condition:** Pod killed Tomcat immediately on `SIGTERM` before ALB/kube-proxy finished draining `EndpointSlice`. | Enable Spring `server.shutdown=graceful`, separate `/liveness` from `/readiness`, and add K8s `preStop: sleep 10` < `terminationGracePeriodSeconds`. |
| **7. Customer places order and refreshes page, sees `404 Order Not Found`** | **Read-Replica Lag (`MS-05`):** Write went to PostgreSQL primary; immediate `GET` hit an async replica lagging 300ms. | Enforce **Read-Your-Writes**: route reads for 5s after mutation to primary (sticky cookie/version token), or return full created resource from `POST` for client cache. |
| **8. One B2B tenant's bulk upload stalls all other tenants** | **Noisy Neighbor in Pooled Architecture:** Shared gateway rate limit and shared HikariCP/Kafka consumer pool. | Key API Gateway `RedisRateLimiter` by `tenantId`, enforce per-tenant concurrency limits/quotas, and protect pooled DB rows with PostgreSQL RLS (`SET LOCAL`). |

---

## 4. Senior / Staff Interview Q&A (`MS-01` – `MS-07`)

### Q1 (`MS-01`): "We have a painful 500k-line Spring monolith. Should we rewrite it into 20 microservices?"
- **Strong Answer:** **No — big-bang rewrites fail.** Start by establishing **Modular Monolith** boundaries (enforce module encapsulation with **Spring Modulith** / ArchUnit, eliminate cross-module table joins, communicate via internal Spring events). Extract a service using **Strangler Fig** *only* when a specific module proves a clear driver—e.g., `notification-service` or `checkout` needs independent scaling, burst isolation, or separate deploy cadence. Splitting too early without domain clarity just creates a **Distributed Monolith** (network latency + shared DB coupling).

### Q2 (`MS-02`): "When do you choose gRPC over REST, and what operational headache does gRPC introduce?"
- **Strong Answer:** Use **REST/JSON** for external/public APIs, BFFs, and low-QPS CRUD where browser support, HTTP caching, and curl-ability matter. Use **gRPC (HTTP/2 + Protobuf)** for high-QPS internal east-west calls (`order-service` → `inventory-service`), strict binary contracts, or deadline propagation (`grpc-timeout`). **Operational catch:** gRPC uses persistent HTTP/2 connections, which breaks naive L4 load balancing (`kube-proxy`) and requires L7 proxies (Envoy) or client-side balancing + `maxConnectionAge`.

### Q3 (`MS-03`): "Why shouldn't we use Two-Phase Commit (2PC / XA) across Order, Inventory, and Payment?"
- **Strong Answer:** 2PC is a **blocking protocol**: if the coordinator crashes after the `PREPARE` phase, participants hold row locks indefinitely, destroying throughput and availability (violating CAP availability under partition). Furthermore, modern cloud services (Stripe API, Kafka, DynamoDB, PostgreSQL) don't participate in a single cross-vendor XA transaction. Instead, use **Database-per-Service + Saga** (local ACID transactions + compensating actions) paired with the **Transactional Outbox** pattern to eliminate dual-writes.

### Q4 (`MS-04`): "What is the exact Resilience4j order between Retry and Circuit Breaker, and why does it matter with Virtual Threads?"
- **Strong Answer:** By default, Spring Boot / Resilience4j wraps **`Retry` outside `CircuitBreaker`**. That means each retry attempt hits the CircuitBreaker—so the CB tracks individual failures and opens immediately, and `Retry` must ignore `CallNotPermittedException` to stop retrying once open. With **Java 21 Virtual Threads**, use a **Semaphore Bulkhead** (not a heavy Thread-Pool Bulkhead) because virtual threads are cheap; what you actually need to bound is **concurrent in-flight sockets and DB connections** against a struggling downstream.

### Q5 (`MS-05`): "Why is Redis `SET key val NX PX` insufficient for strict distributed locking?"
- **Strong Answer:** A TTL lease does not protect against **long Stop-The-World GC pauses** or network delays. Client A can acquire the lock, pause for 12s while the 10s TTL expires, wake up, and overwrite Client B's newer write. For strict correctness, you need a consensus-backed lock (etcd/ZooKeeper) issuing a **monotonic Fencing Token**, and the **storage layer** (`inventory_stock`) must reject any update whose token is `<= last_fencing_token`. For simple duplicate-job suppression, Redis `SET NX` + atomic Lua release is fine.

### Q6 (`MS-06` & `MS-07`): "How do you decide what goes into the API Gateway vs. BFF vs. Service Mesh?"
- **Strong Answer:**
  - **API Gateway (North-South perimeter):** TLS termination, WAF, JWT verification, per-tenant/user rate limiting, path routing.
  - **BFF (Experience adapter):** Owned by Web/Mobile teams to aggregate multiple backend calls into one payload and manage OAuth2 HTTP-only session cookies.
  - **Service Mesh (East-West infrastructure):** Transparent mTLS (SPIFFE), L7 gRPC load balancing, and canary/mirroring traffic splits across polyglot pods—only adopted when scale or compliance justifies the proxy tax, ideally using **Ambient Mode** to avoid per-pod sidecar bloat.

---

## 5. ⚠️ Cross-Cutting Anti-Patterns & Gotchas

1. **Multi-Hop Retry Amplification:** Retrying `3x` at Gateway + `3x` at Order + `3x` at Inventory turns 1 slow blip into **$27\times$ traffic**. Retry at **one** layer only, with **Exponential Backoff + Full Jitter**.
2. **Distributed Monolith (Shared DB or Sync Chains):** Sharing one database schema across 6 services—or chaining 6 synchronous REST calls to fulfill 1 checkout—gives you the operational overhead of microservices with the coupling and availability of a monolith ($0.99^6 \approx 94.1\%$).
3. **Ignoring Clocks & Random UUIDs:** Using `System.currentTimeMillis()` across nodes for conflict resolution loses updates due to NTP drift. Using random **UUIDv4** as PostgreSQL clustered PKs causes B-Tree page fragmentation; prefer **UUIDv7 / ULID** (time-ordered).
4. **Conflating Liveness & Readiness Probes:** Putting external DB/downstream checks inside `/actuator/health/liveness` causes Kubernetes to restart healthy pods during a brief DB outage, amplifying recovery into a connection-storm death spiral.

---

## 6. 🎯 Closing Interview Framing Tips (14 YoE Senior / Staff Positioning)

- **Always anchor decisions in failure modes & cost:** Instead of saying *"We use Kafka and Sagas,"* say *"We keep checkout synchronous up to inventory reservation for immediate UX feedback, then hand off payment and fulfillment via a Transactional Outbox + Orchestrated Saga so transient Stripe latency doesn't hold HTTP threads or DB locks."*
- **Use numbers & concrete defaults:** Mention concrete orders of magnitude—`connectTimeout: 300ms`, `readTimeout: 1.5s`, `waitDurationInOpenState: 15s`, `preStop: sleep 10` < `terminationGracePeriodSeconds: 45s`, `0.99^5 = 95%` availability compounding—this signals real production scars, not textbook memorization.
- **Bridge the 2-year EA gap cleanly:** Frame your Enterprise Architecture experience as an asset—you naturally evaluate **bounded contexts, NFRs, multi-tenancy isolation, and total cost of ownership**—while demonstrating crisp command of modern execution details (**Java 21 Virtual Threads + Semaphore Bulkheads, Spring Boot 3.4 `RestClient` / Graceful Shutdown, Ambient Mesh, UUIDv7, and PostgreSQL RLS**).
