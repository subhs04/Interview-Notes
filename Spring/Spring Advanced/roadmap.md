# Spring Advanced (Cloud, Batch & Reactive) — Topic Roadmap

> **Folder:** `Spring/Spring Advanced/`  
> **Tracker IDs:**  
> - `S-06`: Spring Cloud (Config, Discovery, Gateway, Resilience4j)  
> - `S-07`: Spring Batch (Chunk vs Tasklet, Restartability, Partitioning)  
> - `S-08`: Spring WebFlux & Reactive (Conceptual: WebFlux vs Java 21 Virtual Threads)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — architectural trade-offs, production failure modes, K8s vs Spring Cloud overlap, batch restartability/scaling, and reactive vs Loom runtime decisions.

---

## 1. Pinned Versions

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | Virtual Threads (`Executors.newVirtualThreadPerTaskExecutor()`), Records, Pattern Matching |
| **Spring Boot** | 3.4.x | `spring.config.import`, `BatchAutoConfiguration`, Virtual Threads toggle |
| **Spring Cloud** | 2024.0.x (Moorgate) | Spring Cloud Config, Discovery, Gateway (MVC & WebFlux), CircuitBreaker |
| **Spring Cloud Gateway** | 4.2.x (MVC & WebFlux) | Servlet-based `gateway-mvc` (Loom-friendly) & Netty-based `gateway` (WebFlux) |
| **Resilience4j** | 2.2.x | CircuitBreaker, Retry, Bulkhead, TimeLimiter, RateLimiter |
| **Spring Batch** | 5.2.x | `JobBuilder`/`StepBuilder` (no `Factory`), explicit `PlatformTransactionManager`, Boot 3 auto-config |
| **Spring WebFlux / Reactor** | 6.2.x / 3.6.x | Netty event loop, `Mono`/`Flux`, backpressure, WebClient |

---

## 2. Locked Scope

### 🟡 Good-to-Have (In Scope — Core for `S-06`, `S-07`, `S-08`)
- **`S-06` (Spring Cloud):**
  - Spring Cloud Config Server (`spring.config.import`, Git/Vault backends, `@RefreshScope`, Spring Cloud Bus) vs Kubernetes `ConfigMap`/`Secret` + External Secrets Operator / Vault Agent
  - Client-side discovery & load balancing (Eureka/Consul + Spring Cloud LoadBalancer) vs Kubernetes DNS / kube-proxy / Service Mesh
  - Spring Cloud Gateway: routes, predicates, filters, Redis token-bucket rate limiting, and the modern split between **Gateway MVC** (`spring-cloud-starter-gateway-mvc` on Servlet + Virtual Threads) vs **Gateway WebFlux** (`spring-cloud-starter-gateway` on Netty)
  - Spring Cloud CircuitBreaker with **Resilience4j 2.2.x** (state machine, sliding windows, bulkhead, fallback pitfalls)
  - Clear architectural rubric: what parts of Spring Cloud are obsolete on Kubernetes vs what still earns its keep
- **`S-07` (Spring Batch):**
  - Domain & metadata model: `Job`, `Step`, `JobInstance`, `JobExecution`, `StepExecution`, `JobParameters`, `JobRepository` (`BATCH_*` tables)
  - Chunk-oriented processing (`ItemReader` → `ItemProcessor` → `ItemWriter`, commit-interval transactions) vs `Tasklet`
  - Restartability & `ExecutionContext` checkpoints (`saveState`, identifying vs non-identifying `JobParameters` in Batch 5)
  - Fault tolerance: `skip`/`retry` policies, `noRollback`, `SkipListener`, idempotent writers
  - Scaling strategies: Multi-threaded Steps (thread-safety trade-offs), Local/Remote Partitioning, Remote Chunking
- **`S-08` (Spring WebFlux vs Java 21 Virtual Threads):**
  - Reactive Streams mental model (Netty event loop, non-blocking I/O, `Mono`/`Flux`, backpressure) vs Thread-per-Request vs Virtual Threads (`M:N` carrier threads)
  - When Virtual Threads obsolete WebFlux (blocking JDBC/RestClient CRUD microservices) vs where WebFlux/Reactor still wins (streaming, backpressure, SSE/WebSocket fan-out, edge gateways)
  - Pinning, reactive context propagation, and mixed-stack debugging trade-offs

### ⛔ Explicitly Out of Scope
- Retired Netflix OSS stack (Ribbon, Hystrix, Zuul 1, Archaius) and Spring Cloud Sleuth *(mentioned only as historical 1-line replacements)*
- Deep Resilience patterns math & distributed theory *(covered in `MS-04`)*
- Deep API Gateway / Service Mesh / Istio infrastructure *(covered in `MS-06`, `MS-07`)*
- Spring Batch Admin UI / legacy XML job configs / Spring Batch 4 `JobBuilderFactory` *(mentioned only as migration gotcha)*
- Writing complex Reactor operator pipelines from scratch *(conceptual & architectural comparison focus per `S-08`)*

---

## 3. Shared Domain Model

Extends the **E-Commerce Order Management** ecosystem used across `Spring/` with three specialized services/jobs:

```text
                        ┌────────────────────────────────────┐
  Client / Partner ───▶ │  order-gateway                     │  (S-06: Spring Cloud Gateway
                        │  - Auth / RateLimit / CircuitBreak │   MVC vs WebFlux + Resilience4j)
                        └────────┬──────────────────┬────────┘
                                 │                  │
                 ┌───────────────▼──┐            ┌──▼─────────────────────────┐
                 │  order-service   │            │  catalog-stream-service    │  (S-08: WebFlux vs
                 │  (Boot 3.4 MVC)  │            │  - Live inventory SSE/feed │   Java 21 Virtual Threads)
                 └───────┬──────────┘            └────────────────────────────┘
                         │ (Captured Order Payments DB)
                         ▼
               ┌──────────────────────────────────────┐
               │  settlement-batch-job                │  (S-07: Spring Batch 5.2)
               │  Step 1: Tasklet (acquire S3/manifest)│
               │  Step 2: Chunk (OrderSettlement →    │
               │          MerchantPayout, commit=500) │
               │  Step 3: Tasklet (publish ledger)    │
               └──────────────────────────────────────┘
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Tracker ID | Concept Cluster | Prerequisites | Priority | Status |
|---|------|-----------|----------------|---------------|----------|--------|
| 01 | `notes/01-spring-cloud-config-discovery-gateway-resilience.md` | `S-06` | Config Server + `@RefreshScope` vs K8s ConfigMaps/Vault; Eureka/Consul vs K8s DNS; Gateway (MVC vs WebFlux, routes, filters, rate-limiting); Resilience4j CircuitBreaker; what's obsolete on K8s | `S-02`, `S-03`, `MS-04`, `MS-06` | 🟡 Good-to-Have | Drafted |
| 02 | `notes/02-spring-batch-chunk-tasklet-restartability.md` | `S-07` | Job/Step/JobRepository metadata tables; Chunk vs Tasklet; Restartability & `ExecutionContext`; Skip/Retry fault tolerance; Multi-threaded Steps, Partitioning & Remote Chunking | `S-02`, `S-04` | 🟡 Good-to-Have | Drafted |
| 03 | `notes/03-spring-webflux-vs-virtual-threads.md` | `S-08` | Netty event loop & Reactor `Mono`/`Flux` backpressure vs Java 21 Virtual Threads; pinning & JDBC reality; architectural decision matrix | `J-01`, `S-02`, `S-03` | 🟡 Good-to-Have | Not Started |
| 04 | `notes/04-patterns-and-interview-qa.md` | `S-06`–`S-08` | Cloud-native vs Spring Cloud architecture decisions, Batch production operations, WebFlux vs Loom interview Q&A | `01`–`03` | 🟡 Good-to-Have | Not Started |
