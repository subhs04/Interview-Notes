# 04 — Spring Advanced Patterns & Staff/Principal Interview Q&A

> **Tracker ID:** `S-06`–`S-08` | **Prerequisites:** `01`–`03` in `Spring/Spring Advanced/notes/`  
> **Pinned Stack:** Java 21 (LTS) · Spring Boot 3.4.x · Spring Cloud 2024.0.x · Resilience4j 2.2.x · Spring Batch 5.2.x · WebFlux 6.2.x

---

## 1. Concept / Mental Model

At Staff/Principal level (14 YoE), interviewers rarely quiz Spring Cloud annotation trivia or Reactor operator names. They test **architectural judgment under real production constraints**:
1. **What to discard vs keep** when running Spring on modern cloud/Kubernetes (`S-06`).
2. **How to survive partial failures and scale** in multi-million-row batch jobs (`S-07`).
3. **When to pick Virtual Threads vs WebFlux**, and what breaks when you pick wrong (`S-08`).

```text
                        ┌────────────────────────────────────┐
  Client / Partner ───▶ │  order-gateway                     │  S-06: SCG (MVC vs WebFlux)
                        │  RateLimit + Resilience4j CB       │        + K8s DNS (no Eureka!)
                        └────────┬──────────────────┬────────┘
                                 │                  │
                 ┌───────────────▼──┐            ┌──▼─────────────────────────┐
                 │  order-service   │            │  catalog-stream-service    │  S-08: MVC + Loom vs
                 │  (Boot 3.4 MVC + │            │  (WebFlux + Reactor Flux   │        WebFlux SSE
                 │   VirtualThreads)│            │   backpressure stream)     │
                 └───────┬──────────┘            └────────────────────────────┘
                         │
                         ▼
               ┌──────────────────────────────────────┐
               │  settlement-batch-job                │  S-07: Batch 5.2 Chunk(500)
               │  Partitioned + Idempotent Upsert     │        + ExecutionContext + DLQ
               └──────────────────────────────────────┘
```

---

## 2. How It Works (Closing Decision Cheatsheets)

### A. `S-06` — Spring Cloud vs Kubernetes-Native Decision Matrix

| Need | K8s-Only / Mesh Answer | Spring Cloud Answer | 14 YoE Production Verdict |
|------|------------------------|---------------------|--------------------------|
| **Service Discovery & L4 LB** | K8s `Service` DNS + `kube-proxy` | Eureka + Spring Cloud LoadBalancer | **Drop Eureka on K8s** (eliminates 90s stale cache & JVM control plane) |
| **gRPC Load Balancing** | Headless K8s Service + Envoy / Client LB | Spring Cloud LoadBalancer / gRPC LB | **Never rely on `kube-proxy` L4 for HTTP/2 gRPC** (pins to 1 pod!) |
| **Config & Secrets** | `ConfigMap` / `Secret` + Vault / ESO + Reloader | Spring Cloud Config Server + Bus | **Use K8s ConfigMaps + ESO**, unless supporting hybrid VMs + Git-audit hierarchy |
| **Edge Gateway / BFF** | Ingress / Envoy Gateway API | Spring Cloud Gateway (MVC or WebFlux) | **Keep SCG** when you need Java OAuth2 `TokenRelay`, custom BFF logic, or Redis rate limiting |
| **Resilience** | Istio/Envoy transport retries & outliers | Resilience4j (`CircuitBreaker`, `Bulkhead`, `Retry`) | **Keep Resilience4j** for business-exception filtering (`ignoreExceptions` on 4xx), fallbacks & per-method bulkheads |

### B. `S-07` — Spring Batch Failure & Scaling Cheatsheet

| Scenario / Symptom | Root Cause | Production Fix |
|--------------------|------------|----------------|
| **Job fails at record 1.8M of 2M; re-run fails with `JobInstanceAlreadyCompleteException` or starts from row 0** | Missing `ExecutionContext` checkpoint, `saveState(false)`, or random `RunIdIncrementer`/timestamp used as identifying `JobParameter` | Use stateful `JdbcPagingItemReader` with unique deterministic `sortKeys`, `saveState(true)`, and identifying `settlementDate` param only |
| **Rows are silently skipped when updating the same table you read** | Offset-shift bug: `WHERE status='CAPTURED'` shrinks as writer marks rows `SETTLED`, shifting `OFFSET` | Use **keyset pagination** (`WHERE order_id > :lastId`) or **ID-range `Partitioner`** |
| **Pod evicted mid-chunk after business DB committed, before `BATCH_STEP_EXECUTION` updated** | Dual-write between business DB and `JobRepository` | Make `ItemWriter` **idempotent** (`INSERT ... ON CONFLICT DO NOTHING` / `MERGE`) so chunk replay is safe |
| **Adding `taskExecutor` made job faster but broke restartability** | Multi-threaded chunk step shares 1 reader across threads | Switch to **Local or Remote Partitioning** (1 `StepExecution` + checkpoint per partition) |
| **Upgrade to Boot 3.x stopped jobs from auto-running or creating `BATCH_*` tables** | Legacy `@EnableBatchProcessing` annotation left in config | **Remove `@EnableBatchProcessing`** so Boot 3's `BatchAutoConfiguration` activates |

### C. `S-08` — WebFlux vs Java 21 Virtual Threads Trap Matrix

| Trap | What Breaks in Production | How to Prevent / Fix |
|------|---------------------------|----------------------|
| **JDBC / `.block()` on Netty Event Loop** | Stalls 1 of ~8 Netty threads; latency spikes across *all* endpoints | Use MVC + Virtual Threads for JDBC/JPA; run **BlockHound** in WebFlux CI tests |
| **`synchronized` Pinning in Java 21** | Virtual thread blocks inside `synchronized` and pins its OS carrier thread | Replace `synchronized` around I/O with **`ReentrantLock`**; verify with `-Djdk.tracePinnedThreads=full` / JFR |
| **Unlimited Concurrency on Virtual Threads** | 10,000 Virtual Threads overwhelm HikariCP (`max=30`) or downstream services | Enforce **Semaphore / Resilience4j Bulkhead** (`maxConcurrentCalls`) as an explicit bulkhead |
| **Broken `MDC` / `SecurityContext` in WebFlux** | `ThreadLocal` disappears when Reactor switches threads | Use Reactor `Context` + Micrometer `Hooks.enableAutomaticContextPropagation()` |
| **Using `ThreadLocal` pools on Virtual Threads** | 20,000 Virtual Threads = 20,000 cached heavy objects (OOM) | Never pool per-thread buffers in `ThreadLocal` on Virtual Threads; share stateless beans or use `ScopedValue` |

---

## 3. Practical Code / Config Example (Resilience4j Decorator Order & Safe Batch/Loom Protection)

Two high-frequency Staff-level configuration patterns that connect `S-06` and `S-08`:

```yaml
# order-service / application.yml — Protecting HikariCP & downstream APIs when Virtual Threads are ON
spring:
  threads:
    virtual:
      enabled: true
  datasource:
    hikari:
      maximum-pool-size: 25
      connection-timeout: 2000

resilience4j:
  bulkhead:
    instances:
      paymentApiBulkhead:
        maxConcurrentCalls: 50   # Caps concurrent Virtual Threads hitting payment-service!
        maxWaitDuration: 100ms
  circuitbreaker:
    instances:
      paymentApiCB:
        slidingWindowType: TIME_BASED
        slidingWindowSize: 30
        slowCallDurationThreshold: 1500ms
        slowCallRateThreshold: 70
        ignoreExceptions:
          - com.acme.order.ValidationException # Never trip on 4xx client errors
  retry:
    instances:
      paymentApiRetry:
        maxAttempts: 3
        waitDuration: 200ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        retryExceptions:
          - java.io.IOException  # Retry ONLY idempotent reads or calls with Idempotency-Key!
```

```java
// Controlling Resilience4j aspect precedence explicitly in Spring Boot 3.4:
// Outer -> Inner: Retry wraps CircuitBreaker wraps Bulkhead
// Meaning: each retry is guarded by Bulkhead and individually recorded by CircuitBreaker!
@Service
public class PaymentGatewayClient {

    private final RestClient restClient;

    public PaymentGatewayClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("http://payment-service:8080").build();
    }

    @Retry(name = "paymentApiRetry", fallbackMethod = "authorizeFallback")
    @CircuitBreaker(name = "paymentApiCB")
    @Bulkhead(name = "paymentApiBulkhead")
    public PaymentAuth authorize(String idempotencyKey, PaymentRequest request) {
        return restClient.post()
            .uri("/v1/payments/authorize")
            .header("Idempotency-Key", idempotencyKey)
            .body(request)
            .retrieve()
            .body(PaymentAuth.class);
    }

    // Fallback runs ONLY after retries exhaust or breaker opens — return degraded/pending state, NEVER fake success
    private PaymentAuth authorizeFallback(String idempotencyKey, PaymentRequest request, Throwable ex) {
        return PaymentAuth.pendingManualReview(idempotencyKey, ex.getMessage());
    }
}
```

---

## 4. Trade-offs & Comparisons — 14 YoE Staff / Principal Interview Q&A

### Q1 (`S-06`): *"We're migrating our Spring Boot microservices from VMs to Kubernetes. Should we keep Eureka, Spring Cloud Config Server, and Spring Cloud Gateway?"*
- **Strong Answer:**
  - **Drop Eureka & Spring Cloud LoadBalancer** for HTTP services: K8s `Service` DNS + `kube-proxy` (or Envoy/Istio) replaces client-side heartbeats and removes Eureka's up-to-90-second stale registry cache. *(Exception: gRPC over HTTP/2 needs L7 LB or headless K8s service + client LB).*
  - **Usually replace Config Server** with K8s `ConfigMap`/`Secret` + External Secrets Operator (ESO) or Vault Agent + rolling pod restarts, unless you have a hybrid VM/K8s fleet or rely heavily on Spring Cloud Config's Git directory hierarchy. Avoid `@RefreshScope` on stateful pools like HikariCP.
  - **Keep Spring Cloud Gateway (MVC or WebFlux)** when you need application-aware routing, OAuth2 `TokenRelay`, custom Java BFF enrichment, or per-tenant Redis rate limiting—things a generic Ingress controller can't express cleanly.

### Q2 (`S-06`): *"Our Resilience4j CircuitBreaker tripped during a downstream slowdown, but only after Tomcat threads were already exhausted. Why, and how do you fix it?"*
- **Strong Answer:**
  - Two classic bugs cause this:
    1. **Missing timeout / `slowCallDurationThreshold`:** If the downstream DB hangs for 30s without timing out, calls don't fail fast—threads pile up with 0 exceptions recorded. Always pair `RestClient`/HTTP read timeouts with Resilience4j `slowCallDurationThreshold` + `slowCallRateThreshold` (detects **grey failures**).
    2. **No Bulkhead / wrong `ignoreExceptions`:** Add a `Bulkhead` (`maxConcurrentCalls`) so one slow dependency cannot consume all capacity, and ensure `4xx` business exceptions are in `ignoreExceptions` so bad client input never opens the circuit for healthy users.

### Q3 (`S-07`): *"A `settlement-batch-job` processes 50M rows nightly and got OOM-killed at row 38M. How do you redesign it for restartability and speed?"*
- **Strong Answer:**
  - **Checkpoints & Bounded Memory:** Never load rows into a `List` in a `Tasklet`. Use a **chunk-oriented step** (`chunk(500–1000)`) with **`JdbcPagingItemReader`** (or keyset pagination) and `JdbcBatchItemWriter`—bypassing Hibernate/JPA persistence-context bloat.
  - **Idempotent Writes:** Because `JobRepository` metadata and business writes can still race on a crash, write via `INSERT ... ON CONFLICT DO NOTHING` / `MERGE` so chunk replays never double-pay merchants.
  - **Scale via Partitioning (not Multi-Threaded Step):** Multi-threaded steps share one reader and corrupt `ExecutionContext` restart offsets. Use **`Partitioner`** (e.g., splitting `order_id` ranges across 8–16 partitions) so each worker has its own `StepExecution` and checkpoint, and scale from local threads to remote K8s/Kafka workers if needed.

### Q4 (`S-07`): *"In Spring Batch 5 / Boot 3.4, why did our job stop running at startup and ignore `spring.batch.job.enabled`?"*
- **Strong Answer:**
  - Someone kept **`@EnableBatchProcessing`** from Spring Batch 4 / Boot 2. In Boot 3.x, `BatchAutoConfiguration` backs off whenever `@EnableBatchProcessing` is present. Removing it restores Boot auto-configuration, `BATCH_*` schema initialization controls, and `JobLauncherApplicationRunner`. Also remember that `StepBuilder` and `JobBuilder` now require explicit `JobRepository` and `PlatformTransactionManager` (replacing `JobBuilderFactory`/`StepBuilderFactory`).

### Q5 (`S-08`): *"We enabled `spring.threads.virtual.enabled=true` in `order-service`, and under load our Postgres connections maxed out and latency degraded. Should we switch to WebFlux + R2DBC?"*
- **Strong Answer:**
  - **No—switching to WebFlux won't fix a saturated Postgres database!** Virtual Threads removed Tomcat's 200-thread ceiling, exposing the true downstream bottleneck (`HikariCP` pool and DB CPU/locks).
  - Fix by adding **backpressure/bulkheads** at the app layer (`Semaphore` / Resilience4j `Bulkhead`), tuning HikariCP (`maximum-pool-size` aligned to DB cores, short `connection-timeout`), and checking for **Java 21 carrier-thread pinning** (`-Djdk.tracePinnedThreads=full` or JFR `jdk.VirtualThreadPinned` for `synchronized` blocks).
  - Only adopt **WebFlux** when the workload genuinely needs **Reactive Streams backpressure**, **long-lived SSE/WebSocket fan-out** (`catalog-stream-service`), or **high-concurrency non-blocking edge proxying** (`order-gateway`).

### Q6 (`S-08`): *"How do `ThreadLocal`, `MDC` logging, and stack traces differ between Virtual Threads and WebFlux?"*
- **Strong Answer:**
  - With **Virtual Threads**, each request keeps its own dedicated virtual thread from entry to exit—so `MDC`, Spring `SecurityContextHolder`, and stack traces work imperatively just like platform threads (though you must never cache heavy objects in `ThreadLocal` across 50k virtual threads, and should look toward Java's `ScopedValue`).
  - With **WebFlux**, a single request hops across Netty event-loop threads on every async callback—so `ThreadLocal` / `MDC` silently lose data or leak across requests. You must propagate trace/tenant metadata via **Reactor `Context`** bridged with **Micrometer Context Propagation (`Hooks.enableAutomaticContextPropagation()`)**.

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Retrying Non-Idempotent Mutations Across Gateway + Service:**  
> Having Resilience4j `Retry` in `order-gateway` *and* in `order-service` multiplies retries exponentially ($3 \times 3 = 9$ calls) and causes duplicate orders if `POST` lacks an `Idempotency-Key`. Retry **only at one layer** (typically the immediate caller), and only on idempotent operations.

> **⚠️ Gotcha 2 — Confusing `RunIdIncrementer` With Restartability in Spring Batch:**  
> Using `RunIdIncrementer` (or passing `Instant.now()` as an identifying `JobParameter`) forces every invocation to create a **new `JobInstance`**. If yesterday's job failed at 80%, clicking "re-run" starts a brand-new job from 0% instead of restarting the failed `JobInstance` from its checkpoint!

> **⚠️ Gotcha 3 — Treating "Virtual Threads = Free Unlimited Parallelism":**  
> Virtual Threads make **I/O waiting** cheap, not **CPU work** or **downstream capacity**. Running CPU-heavy encryption/compression on 10,000 Virtual Threads still saturates the $N$ OS carrier threads (`ForkJoinPool`), starving everything else. Keep CPU-bound work on a bounded pool.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Always Anchor on Operational Ownership:**  
> When asked about Spring Cloud, Batch, or WebFlux, frame your choice around **who owns the operational complexity**: *"I don't introduce Config Server, Eureka, or Reactor/R2DBC unless the specific workload pays back the debugging, onboarding, and failure-mode tax. On Boot 3.4 + Java 21 + Kubernetes, K8s plumbing + MVC Virtual Threads + Resilience4j + Partitioned JDBC Batch covers 90% of enterprise needs cleanly."*

> **🎯 Interview Tip 2 — Connect the Three Topics Into One End-to-End Story:**  
> Use the shared architecture in interviews: *"At the edge (`order-gateway`), Netty WebFlux + Redis rate limiting + Resilience4j protects the perimeter; inside (`order-service`), Spring MVC + Java 21 Virtual Threads keeps JPA/JDBC development fast and debuggable; for high-fan-out live feeds (`catalog-stream-service`), Reactor `Flux` SSE gives us true backpressure; and overnight (`settlement-batch-job`), partitioned Spring Batch 5 with idempotent JDBC upserts reconciles millions of rows safely."*
