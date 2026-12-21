# 04 — Resilience Patterns (Timeouts, Retries, Circuit Breakers, Bulkheads & Rate Limiting)

> **Tracker ID:** `MS-04`  
> **Prerequisites:** `MS-02` (Inter-Service Communication)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x (`RestClient`) · Resilience4j 2.2.x · Micrometer

---

## 1. Concept / Mental Model

In distributed systems, **slowness is harder to survive than outright crashes**. When `inventory-service` takes 30 seconds instead of 20ms, callers keep sockets, DB connections, and request threads tied up waiting—causing latency to back up across `order-service` and `api-gateway` until the entire platform collapses in a **cascading failure**.

Resilience patterns enforce **fail-fast boundaries**, **fault isolation**, and **controlled recovery** so a partial outage in one non-critical or struggling dependency degrades gracefully rather than taking down healthy services.

```text
  WITHOUT RESILIENCE (Cascading Collapse)        WITH RESILIENCE (Isolated Blast Radius)
  [Gateway] ──► [order-service] ──(30s hang)──► [inventory]   [Gateway] ──► [order-service] ──► [Circuit OPEN]
   (threads      (threads + HikariCP              (slow DB)                  (Bulkhead + 300ms   (Fast fail /
    full)         pool exhausted -> 503!)                                     timeout keeps       degraded fallback;
                                                                              other endpoints UP)  catalog/auth stay UP)
```

> **Core Mental Model:** Every outbound I/O call is an **untrusted dependency** that must have a strict **time budget (Timeout)**, **bounded concurrency (Bulkhead)**, **circuit protection (Circuit Breaker)**, **safe backoff (Retry + Jitter)**, and **admission control (Rate Limiter / Load Shedding)**.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Timeouts & Deadline Propagation
Never rely on library defaults (many HTTP clients default to **infinite read timeout**). Set three distinct timeouts:
- **Connection Timeout:** Time to establish TCP + TLS handshake (e.g., `200ms–500ms`).
- **Read / Socket Timeout:** Max wait for response bytes once connected (e.g., `500ms–2s` for sync APIs).
- **End-to-End Deadline Propagation:** If `api-gateway` gives a request `1000ms` total budget, and `order-service` spends `400ms` before calling `inventory-service`, it propagates the **remaining `600ms`** (`grpc-timeout` or `X-Request-Deadline` header). If the deadline expires, downstream aborts in-flight DB queries instead of doing wasted work for a caller that already timed out.

### 2.2 Retries with Exponential Backoff & Full Jitter
Retrying immediately on a busy service turns a minor hiccup into a **Retry Storm** (thundering herd).
- **Retry Only Transient, Idempotent Failures:** Network timeouts, `502`, `503`, `504`, `429`. **Never** retry `400`, `401`, `403`, `404`, `422`—they will fail identically every time. Only retry `POST` if an `Idempotency-Key` is enforced.
- **Exponential Backoff + Full Jitter:**
  $$\text{sleep} = \text{random}(0,\ \min(\text{cap},\ \text{base} \times 2^{\text{attempt}}))$$
  Jitter spreads retry waves evenly over time rather than hammering the recovering dependency in synchronized spikes.
- **Retry Amplification Rule:** If 3 services in a chain each retry 3 times, a single user click generates $3 \times 3 \times 3 = 27\times$ traffic at the leaf! **Retry only at one layer** (typically the immediate caller or edge), never at every hop.

### 2.3 Circuit Breaker (State Machine)
A Circuit Breaker stops calling a failing dependency so it can recover and callers fail fast in microseconds instead of waiting for timeouts.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN : failureRate >= threshold OR slowCallRate >= threshold (minCalls met)
    OPEN --> HALF_OPEN : waitDurationInOpenState elapsed
    HALF_OPEN --> CLOSED : permittedCalls succeed below threshold
    HALF_OPEN --> OPEN : permittedCalls fail above threshold
```

- **Sliding Window:** Resilience4j tracks outcomes in either a **Count-Based** ring buffer (last $N$ calls, e.g., 100) or **Time-Based** circular buckets (last $T$ seconds, e.g., 60s).
- **Slow-Call Detection:** Crucial! A dependency returning `200 OK` in 8 seconds exhausts pools just as fatally as `500` errors. Configure `slowCallDurationThreshold` + `slowCallRateThreshold`.

### 2.4 Bulkheads (Fault & Resource Isolation)
Named after ship hull compartments: if `recommendation-service` hangs, it shouldn't sink `checkout` in the same `order-service` JVM.
- **Semaphore Bulkhead (`AtomicInteger` / `Semaphore`):** Limits max concurrent calls on the caller thread (`maxConcurrentCalls: 25`). Lightweight, zero thread-switch overhead, **ideal with Java 21 Virtual Threads**—because virtual threads are cheap, the real bottleneck to protect is downstream sockets and connection pools!
- **Thread-Pool Bulkhead:** Uses a dedicated bounded `ExecutorService` + queue (`maxThreadPoolSize`, `queueCapacity`). Necessary when the downstream call uses blocking non-interruptible native code or you need strict caller-thread isolation with `CompletableFuture` + `TimeLimiter`.

### 2.5 Rate Limiting & Load Shedding
- **Rate Limiting (Protect Services / Enforce Quotas):**
  - **Token Bucket:** Tokens refill at rate $r$, bucket capacity $b$ allows controlled **bursts**. (Standard for API Gateways).
  - **Leaky Bucket (Queue):** Smooths traffic to a constant outflow rate; smooths downstream spikes.
  - **Sliding Window Counter:** Weighted combination of previous and current fixed windows—eliminates fixed-window boundary $2\times$ burst spikes with $O(1)$ memory per key in Redis.
- **Load Shedding (Self-Protection):** When a service's own queue depth, CPU, or latency crosses a threshold, **immediately reject** excess traffic with `503 Service Unavailable` + `Retry-After` header—shedding low-priority traffic (e.g., analytics, product recommendations) first while preserving critical `checkout` capacity.

### 2.6 Resilience4j Decorator Execution Order
This is one of the most tested practical details in Spring/Resilience4j. The **default Spring Boot / Resilience4j order** (outermost → innermost) is:

```text
  Caller ──► Bulkhead ──► TimeLimiter ──► RateLimiter ──► CircuitBreaker ──► Retry ──► [Target Call]
  Wait! Watch carefully:
  Default Aspect Order in Resilience4j Spring Boot starter:
  Outer: Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( Target ) ) ) ) ) :Inner
```
Wait—verify the consequence of **Retry outside CircuitBreaker** vs **CircuitBreaker outside Retry**:
- **Default (`Retry` outside `CircuitBreaker`):** Each retry attempt goes *through* the CircuitBreaker. If the circuit trips `OPEN` on attempt 1, attempts 2 and 3 immediately get `CallNotPermittedException` (if `Retry` doesn't ignore it, or if configured to abort on `CallNotPermittedException`), AND every individual failed attempt updates CB metrics.
- **If `CircuitBreaker` is outside `Retry`:** The CB only sees **one** failure after *all* 3 retries fail—which delays tripping the circuit and hides transient flapping from the CB metrics. Usually **Retry outside CircuitBreaker** (Resilience4j default) is preferred, **provided `CallNotPermittedException` is in `ignoreExceptions` of `Retry`** so Retry stops immediately once the circuit opens!

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Spring Boot 3.4 `RestClient` Timeouts + Resilience4j 2.2 YAML

```yaml
resilience4j:
  circuitbreaker:
    instances:
      inventoryClient:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 50
        minimumNumberOfCalls: 20
        failureRateThreshold: 50        # Open if >= 50% fail
        slowCallDurationThreshold: 800ms
        slowCallRateThreshold: 60       # Or >= 60% slower than 800ms
        waitDurationInOpenState: 15s
        permittedNumberOfCallsInHalfOpenState: 5
        recordExceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
          - org.springframework.web.client.HttpServerErrorException
        ignoreExceptions:
          - com.commerce.order.InsufficientStockException # Business 4xx is NOT a circuit failure!

  retry:
    instances:
      inventoryClient:
        maxAttempts: 3
        waitDuration: 150ms
        enableExponentialBackoff: true
        exponentialBackoffMultiplier: 2
        enableRandomizedWait: true      # Adds jitter to avoid retry storms
        randomizedWaitFactor: 0.5
        retryExceptions:
          - java.io.IOException
          - org.springframework.web.client.ResourceAccessException
        ignoreExceptions:
          - io.github.resilience4j.circuitbreaker.CallNotPermittedException # Stop retrying once circuit opens!

  bulkhead:
    instances:
      inventoryClient:
        maxConcurrentCalls: 40          # Semaphore bulkhead bounds downstream pressure even on Virtual Threads
        maxWaitDuration: 50ms
```

### 3.2 `RestClient` Timeout Config + Annotated Client in `order-service`

```java
@Configuration
class ResilienceHttpConfig {

    @Bean
    RestClient inventoryRestClient(RestClient.Builder builder) {
        // Explicit timeouts using Java 21 HttpClient (virtual-thread friendly)
        var httpClient = HttpClient.newBuilder()
                .connectTimeout(Duration.ofMillis(300))
                .build();
        var requestFactory = new JdkClientHttpRequestFactory(httpClient);
        requestFactory.setReadTimeout(Duration.ofMillis(800));

        return builder
                .baseUrl("http://inventory-service")
                .requestFactory(requestFactory)
                .build();
    }
}

@Service
public class InventoryGateway {

    private final RestClient restClient;

    public InventoryGateway(RestClient inventoryRestClient) {
        this.restClient = inventoryRestClient;
    }

    @Retry(name = "inventoryClient")
    @CircuitBreaker(name = "inventoryClient", fallbackMethod = "reserveFallback")
    @Bulkhead(name = "inventoryClient")
    public ReservationResult reserveStock(UUID orderId, List<LineItem> items) {
        return restClient.post()
                .uri("/api/v1/reservations")
                .header("Idempotency-Key", orderId.toString())
                .body(new ReserveRequest(orderId, items))
                .retrieve()
                .body(ReservationResult.class);
    }

    // Graceful degradation: accept order into async verification queue instead of failing checkout
    private ReservationResult reserveFallback(UUID orderId, List<LineItem> items, Throwable ex) {
        if (ex instanceof InsufficientStockException businessEx) {
            throw businessEx; // Never swallow deterministic business rejections!
        }
        return ReservationResult.pendingAsyncVerification(orderId);
    }
}
```

---

## 4. Trade-offs & Comparisons

### Semaphore Bulkhead vs. Thread-Pool Bulkhead

| Dimension | Semaphore Bulkhead | Thread-Pool Bulkhead |
|---|---|---|
| **Execution Thread** | Runs on caller thread (no context switch) | Offloads to dedicated bounded `ExecutorService` |
| **Java 21 Virtual Threads Fit** | **Ideal** — bounds downstream concurrency cleanly | Often redundant overhead if using Virtual Threads |
| **Timeout / Interruption** | Relies on socket/driver read timeout | Supports `TimeLimiter` cancelling hung non-socket work |
| **Context Propagation** | `ThreadLocal` (MDC, SecurityContext) works automatically | Requires explicit context propagation (`ContextPropagator`) |

### Rate Limiting Algorithms

| Algorithm | Burst Handling | Memory / State | Best Use Case |
|---|---|---|---|
| **Token Bucket** | Allows bursts up to bucket size `b` | $O(1)$ per key (tokens + timestamp) | Public REST APIs, user/tenant quotas |
| **Leaky Bucket** | Smooths bursts to constant outflow | Queue of size `b` | Protecting fragile legacy backends from spikes |
| **Fixed Window Counter** | Allows up to $2\times$ burst across window edge | $O(1)$ per key | Coarse internal limits |
| **Sliding Window Counter** | Smooth, prevents boundary $2\times$ spikes | $O(1)$ (2 counters per key) | Production distributed rate limiting in Redis |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — Counting `4xx` Business Errors as Circuit Breaker Failures:**  
> If `inventory-service` returns `409 Conflict` (`InsufficientStock`) during a flash sale and your Circuit Breaker records `HttpClientErrorException`, legitimate out-of-stock responses will trip the circuit open and reject *all* customers! Always put business `4xx` exceptions in `ignoreExceptions`.

> **⚠️ Gotcha — Java 21 Virtual Threads Do NOT Eliminate Bulkheads:**  
> Virtual threads prevent Tomcat thread-pool starvation, **not** downstream overload. Without a Semaphore Bulkhead, 50,000 virtual threads can simultaneously open connections to `inventory-service` or exhaust a 20-connection HikariCP pool, causing massive queue wait timeouts.

> **⚠️ Gotcha — Retrying Non-Idempotent Calls or Ignoring `CallNotPermittedException`:**  
> Retrying `POST /payments/charges` without an `Idempotency-Key` causes double charges. And forgetting to add `CallNotPermittedException` to `retry.ignoreExceptions` means a `Retry` wrapping a `CircuitBreaker` wastes cycles retrying calls the circuit already rejected.

> **⚠️ Gotcha — Spring AOP Self-Invocation & Aspect Ordering:**  
> Calling `this.reserveStock(...)` from another method in the same bean bypasses Spring's `@CircuitBreaker`/`@Retry` proxy completely. Also, if `@Retry` triggers *inside* `@Transactional`, you risk retrying with a dead/rolled-back Hibernate session—keep `@Retry` *outside* `@Transactional`.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Explain Retry Amplification Math:**  
> *"We cap retries at 2–3 attempts with **exponential backoff and full jitter**, retry only idempotent transient failures (`503/timeout`), and enforce retries **only at a single hop** (never on every layer of a 3-hop chain where $3^3 = 27\times$ load amplification can turn a blip into a self-inflicted DDoS)."*

> **🎯 Interview Tip — Discuss Graceful Degradation Over Blind Fallbacks:**  
> When asked what a Circuit Breaker fallback should do, avoid saying *"just return null or an empty list."* Give concrete domain fallbacks: *"For `catalog-recommendations`, fallback to a cached popular-items list; for `inventory-service` during checkout, either fail fast with `503 Retry-After` if synchronous reservation is a hard business invariant, or accept the order in `PENDING_VERIFICATION` via an async Saga."*
