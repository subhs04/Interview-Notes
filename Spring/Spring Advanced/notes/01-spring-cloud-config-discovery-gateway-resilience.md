# 01 — Spring Cloud: Config, Discovery, Gateway & Resilience4j

> **Tracker ID:** `S-06` | **Prerequisites:** `S-02` (Spring Boot 3.x), `S-03` (Spring MVC), `MS-04` (Resilience), `MS-06` (API Gateway & Discovery)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Cloud 2024.0.x (Moorgate) · Spring Cloud Gateway 4.2.x (MVC & WebFlux) · Resilience4j 2.2.x

---

## 1. Concept / Mental Model

Spring Cloud started as a **JVM-level distributed systems toolkit** (mostly wrapping Netflix OSS: Config, Eureka, Ribbon, Hystrix, Zuul) for environments where infrastructure was "dumb" (VMs, bare EC2, early Cloud Foundry) and applications had to solve discovery, routing, and resilience themselves.

In **Spring Cloud 2024.0 (Moorgate)**, the landscape has shifted dramatically:
1. **Legacy Netflix OSS is gone:** Ribbon → **Spring Cloud LoadBalancer**; Hystrix → **Resilience4j**; Zuul → **Spring Cloud Gateway**; Sleuth → **Micrometer Tracing**.
2. **Kubernetes absorbed half of Spring Cloud:** K8s provides `Service` DNS, `kube-proxy`/Ingress, `ConfigMap`/`Secret`, and Service Mesh (Istio/Envoy) — making Eureka and often Config Server redundant in pure K8s shops.
3. **Edge & App-Level Resilience remain relevant:** **Spring Cloud Gateway** (now available in **both Servlet/MVC + Virtual Threads** and **Reactive/WebFlux** flavors) and **Resilience4j** still shine because L7 business routing, per-tenant rate limiting, and fine-grained client resilience belong close to application semantics.

```text
Legacy VM / Cloud Foundry Era              Modern Kubernetes + Spring Boot 3.4 Era
─────────────────────────────              ─────────────────────────────────────
[Config Server]  (Git-backed)      ───▶    K8s ConfigMap / Secret + Vault / ESO
[Eureka Server]  (Client registry) ───▶    K8s Service DNS + kube-proxy / Envoy
[Ribbon]         (Client LB)       ───▶    K8s ClusterIP / Envoy (or SC LoadBalancer)
[Zuul 1]         (Blocking proxy)  ───▶    Spring Cloud Gateway (MVC/WebFlux) or Ingress
[Hystrix]        (Dead)            ───▶    Resilience4j 2.2.x (App) / Mesh (Infra)
[Sleuth]         (Retired)         ───▶    Micrometer Tracing + OpenTelemetry
```

---

## 2. How It Works (Internals)

### A. Spring Cloud Config Server + `@RefreshScope`
- **Startup Fetch (`spring.config.import`):** In Boot 3.x / Spring Cloud 2024.0, legacy `bootstrap.yml` is **disabled by default**. Services fetch config via `spring.config.import=optional:configserver:http://config-server:8888`, which registers a high-precedence `PropertySource` in Spring's `Environment`.
- **Dynamic Refresh (`@RefreshScope`):** Beans annotated with `@RefreshScope` are wrapped in a **CGLIB proxy** backed by `RefreshScope` (a custom Spring `Scope` cache).
  1. Calling `POST /actuator/refresh` (or broadcasting `RefreshRemoteApplicationEvent` over Kafka/RabbitMQ via **Spring Cloud Bus**) fetches new properties from Config Server and updates `Environment`.
  2. `RefreshScope` **evicts cached bean instances** for affected `@RefreshScope` beans and fires `EnvironmentChangeEvent` (which also rebinds `@ConfigurationProperties` beans automatically!).
  3. On the next method call, the proxy lazily instantiates a fresh bean with the updated properties.

### B. Service Discovery (Eureka / Consul vs Kubernetes)
- **Client-Side Discovery (Eureka + Spring Cloud LoadBalancer):**
  - Services register heartbeat leases (`eureka.instance.lease-renewal-interval-in-seconds=30`) with the Eureka server.
  - Consumers cache the service registry locally (refreshing every 30s) and `LoadBalancerClient` resolves logical URI `http://order-service/orders` to `http://10.0.1.14:8080/orders` using Round-Robin or Reactor-based `ServiceInstanceListSupplier`.
- **Why Eureka Uses AP (Availability over Consistency):** Eureka servers replicate peer-to-peer asynchronously and enter **Self-Preservation Mode** if >15% of heartbeats stop arriving within 1 minute — refusing to evict instances during a network partition so transient network blips don't wipe the registry.
- **Consul:** Uses Raft consensus (CP — strong consistency), health-check agents, and also provides a distributed KV store.

### C. Spring Cloud Gateway: WebFlux vs New Gateway MVC
Spring Cloud Gateway acts as a programmable L7 reverse proxy built around three primitives:
1. **Route:** ID + destination `URI` + collection of Predicates + collection of Filters.
2. **Predicate:** Matches incoming request attributes (`Path`, `Method`, `Header`, `Host`, `After`).
3. **Filter:** Mutates request/response (`AddRequestHeader`, `StripPrefix`, `CircuitBreaker`, `RequestRateLimiter` via Redis Lua token-bucket script, `TokenRelay`).

**The Major 2024 Shift — Two Gateway Engines:**
- **Gateway WebFlux (`spring-cloud-starter-gateway`):** Runs on **Netty + Project Reactor**. Non-blocking event loop, native WebSocket/SSE and massive concurrent idle connection handling, but all custom filters must be non-blocking reactive code (`GatewayFilter`, `Mono<Void>`).
- **Gateway MVC (`spring-cloud-starter-gateway-mvc`):** Introduced in Spring Cloud 2023.0 and matured in 2024.0. Runs on **Servlet stack (Tomcat/Jetty) + `RestClient`**, integrates seamlessly with **Java 21 Virtual Threads** (`spring.threads.virtual.enabled=true`), and lets teams write standard imperative Spring MVC `HandlerFilterFunction`s without Reactor complexity.

```text
Incoming Request ──▶ Gateway Handler Mapping (Matches Route Predicates)
                           │
                           ▼
                     Filter Chain (Pre-filters: Auth, RateLimit, RewritePath)
                           │
                           ▼
                     Resilience4j CircuitBreaker + LoadBalancer / K8s DNS
                           │
                           ▼
                     Downstream Proxy Call (Netty WebClient OR Servlet RestClient)
                           │
                           ▼
                     Filter Chain (Post-filters: AddHeader, Metrics, Fallback)
```

### D. Spring Cloud CircuitBreaker + Resilience4j 2.2.x
Spring Cloud provides the `CircuitBreakerFactory` abstraction over **Resilience4j** (lightweight functional decorators using atomic lock-free ring buffers / sliding windows — unlike Hystrix's heavy thread-pool-per-command model).
- **State Machine:** `CLOSED` → (failure rate or slow-call rate exceeds threshold over `slidingWindowSize`) → `OPEN` (fast-fail with `CallNotPermittedException` for `waitDurationInOpenState`) → `HALF_OPEN` (permits `permittedNumberOfCallsInHalfOpenState` probes) → `CLOSED` or `OPEN`.
- **Window Types:** `COUNT_BASED` (last $N$ calls) vs `TIME_BASED` (last $N$ seconds).
- **Decorator Order (Crucial!):** `Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( target ) ) ) ) )`. Notice `CircuitBreaker` is *inside* `Retry` by default in Resilience4j auto-config, or outside depending on order property (`aspectOrder`) — if `Retry` wraps `CircuitBreaker`, each retry attempt is recorded separately by the breaker; if `CircuitBreaker` wraps `Retry`, all retries count as one logical failure.

---

## 3. Practical Code / Config Example

Using our **`order-gateway`** (`order-gateway` routing to `order-service` and `catalog-stream-service`):

### 1. Boot 3.4 Config Client + `@RefreshScope` (No `bootstrap.yml`)
```yaml
# order-service / application.yml
spring:
  application:
    name: order-service
  config:
    import: "optional:configserver:http://config-server:8888" # Replaces bootstrap.yml in Boot 3+
  cloud:
    config:
      fail-fast: true
      retry:
        max-attempts: 6

management:
  endpoints:
    web:
      exposure:
        include: health,info,refresh,circuitbreakers # Expose /actuator/refresh & breaker metrics
```

```java
// Prefer @ConfigurationProperties over @RefreshScope + @Value where possible:
// @ConfigurationProperties beans automatically rebind on EnvironmentChangeEvent without proxy overhead!
@ConfigurationProperties(prefix = "acme.order.checkout")
public record CheckoutPolicyProperties(
    Duration paymentTimeout,
    int maxCartItems,
    boolean fraudCheckEnabled
) {}

// Use @RefreshScope ONLY when a stateful/constructed bean (e.g., an external SDK client) must be recreated
@Bean
@RefreshScope
public FraudClient fraudClient(CheckoutPolicyProperties props) {
    return new FraudClient(props.paymentTimeout(), props.fraudCheckEnabled());
}
```

### 2. `order-gateway` Routes, Redis Rate Limiter & CircuitBreaker Fallback
```yaml
# order-gateway (Gateway WebFlux flavor for Redis RateLimiter + Netty edge scale)
spring:
  application:
    name: order-gateway
  cloud:
    gateway:
      routes:
        - id: order-service-route
          uri: http://order-service:8080 # On K8s: use K8s Service DNS directly (skip Eureka!)
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST,PUT
          filters:
            - StripPrefix=1 # /api/v1/orders/123 -> /v1/orders/123
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50   # steady tokens/sec per key
                redis-rate-limiter.burstCapacity: 100  # peak burst allowance
                key-resolver: "#{@userKeyResolver}"
            - name: CircuitBreaker
              args:
                name: orderServiceCB
                fallbackUri: forward:/fallback/orders

resilience4j:
  circuitbreaker:
    instances:
      orderServiceCB:
        slidingWindowType: COUNT_BASED
        slidingWindowSize: 20
        minimumNumberOfCalls: 10
        failureRateThreshold: 50          # Open if >=50% fail
        slowCallDurationThreshold: 2s
        slowCallRateThreshold: 80         # Also open on high tail latency (grey failure!)
        waitDurationInOpenState: 15s
        permittedNumberOfCallsInHalfOpenState: 5
        recordExceptions:
          - java.io.IOException
          - java.util.concurrent.TimeoutException
        ignoreExceptions:
          - com.acme.gateway.ClientBadRequestException # Never trip breaker on 4xx client errors!
  timelimiter:
    instances:
      orderServiceCB:
        timeoutDuration: 3s
```

```java
@Configuration
public class GatewayPoliciesConfig {

    // Rate-limit per authenticated subject (falls back to client IP for anonymous traffic)
    @Bean
    KeyResolver userKeyResolver() {
        return exchange -> exchange.getPrincipal()
            .map(Principal::getName)
            .defaultIfEmpty(
                Objects.requireNonNullElse(exchange.getRequest().getRemoteAddress(), new InetSocketAddress("unknown", 0))
                    .getAddress().getHostAddress()
            );
    }
}

@RestController
public class GatewayFallbackController {

    // Only provide read/degraded fallbacks; NEVER silently fake success on POST /orders!
    @RequestMapping("/fallback/orders")
    public ResponseEntity<ProblemDetail> orderFallback(ServerWebExchange exchange) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(
            HttpStatus.SERVICE_UNAVAILABLE,
            "Order service is temporarily degraded. Please retry shortly."
        );
        pd.setTitle("Upstream Unavailable");
        return ResponseEntity.status(HttpStatus.SERVICE_UNAVAILABLE).body(pd);
    }
}
```

### 3. Alternative: Gateway MVC (Servlet + Java 21 Virtual Threads)
```java
// When running spring-cloud-starter-gateway-mvc + spring.threads.virtual.enabled=true
@Configuration
public class OrderGatewayMvcRoutes {

    @Bean
    RouterFunction<ServerResponse> orderRoute() {
        return GatewayRouterFunctions.route("order-service-mvc")
            .GET("/api/v1/orders/**", HandlerFunctions.http("http://order-service:8080"))
            .before(BeforeFilterFunctions.stripPrefix(1))
            .filter(CircuitBreakerFilterFunctions.circuitBreaker("orderServiceCB", URI.create("forward:/fallback/orders")))
            .build();
    }
}
```

---

## 4. Trade-offs & Comparisons

### A. Spring Cloud vs Kubernetes-Native Infrastructure (What Is Obsolete on K8s?)

| Capability | Spring Cloud Component | Kubernetes / Cloud-Native Equivalent | Verdict on Kubernetes |
|------------|------------------------|--------------------------------------|-----------------------|
| **Config Management** | Spring Cloud Config Server + Bus | K8s `ConfigMap` / `Secret` + Vault / AWS Secrets Manager + Reloader | **Mostly Obsolete** — use ConfigMaps/ESO unless you need Git-versioned multi-env hierarchy across K8s + non-K8s VMs |
| **Service Discovery** | Eureka / Consul | K8s `Service` DNS (`order-service.prod.svc.cluster.local`) | **Obsolete on K8s** — removes JVM heartbeat & stale 90s Eureka cache issues |
| **Load Balancing** | Spring Cloud LoadBalancer | `kube-proxy` (L4) or Envoy/Istio / Gateway (L7) | **Obsolete for HTTP**, except for **gRPC** (HTTP/2 persistent connections need L7 LB or headless K8s service + client LB) |
| **API Gateway / BFF** | Spring Cloud Gateway (WebFlux/MVC) | K8s Ingress / Gateway API / Kong / Envoy | **Still Valuable** when you need Java/Spring Security OAuth2 `TokenRelay`, custom Java routing, or BFF aggregation |
| **Resilience** | Resilience4j (`CircuitBreaker`, `Bulkhead`, `RateLimiter`) | Istio / Envoy retry & circuit breaking | **Still Valuable** — Service Mesh only sees transport/HTTP status, whereas Resilience4j understands business exceptions, fallbacks, and per-method bulkheads |
| **Distributed Tracing** | ~~Spring Cloud Sleuth~~ (Retired) | Micrometer Tracing + OpenTelemetry Agent | **Use Micrometer + OTel** (`management.tracing.sampling.probability`) |

### B. Gateway WebFlux vs Gateway MVC

| Dimension | `spring-cloud-starter-gateway` (WebFlux) | `spring-cloud-starter-gateway-mvc` (Servlet + Loom) |
|-----------|------------------------------------------|-----------------------------------------------------|
| **Runtime Engine** | Netty (non-blocking event loop) | Tomcat/Jetty + `RestClient` (+ Java 21 Virtual Threads) |
| **Custom Filter Model** | Reactive (`Mono<Void>`, WebFlux `SecurityWebFilterChain`) | Imperative (`HandlerFilterFunction`, standard Spring MVC/Security) |
| **Built-in Redis RateLimiter** | Mature, out-of-the-box | Uses Bucket4j / Servlet filters (less unified than WebFlux starter) |
| **Best Fit** | High-concurrency edge gateway, SSE/WebSockets, reactive teams | Teams standardized on Servlet/Spring Security 6 + Java 21 Virtual Threads |

### C. Config Refresh: `@RefreshScope` vs Pod Restart (Immutable Deployments)

| Dimension | `@RefreshScope` + Spring Cloud Bus | Immutable ConfigMap + Rolling Pod Restart |
|-----------|------------------------------------|-------------------------------------------|
| **State Consistency** | Risk of partial/split-brain config across pods if a Bus message drops | Deterministic — every pod starts with exact versioned config |
| **Bean Safety** | HikariCP / Kafka consumers rarely support safe live re-creation | Safe for all pools, caches, and lifecycle-managed beans |
| **Best Use Case** | Feature flags / dynamic log levels / rate-limit thresholds | DB URLs, pool sizes, security keys, most app config |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Retrying Non-Idempotent `POST` Calls or Counting `4xx` as Circuit Failures:**  
> Never configure `Retry` on `POST /orders` unless the endpoint enforces an `Idempotency-Key`, and always put `4xx` business exceptions in `ignoreExceptions` on Resilience4j. Otherwise, bad user input trips the circuit breaker for *everyone* (self-inflicted outage).

> **⚠️ Gotcha 2 — `@RefreshScope` Breaking `final` Fields, HikariCP, and Startup-Only Beans:**  
> `@RefreshScope` creates a lazy CGLIB proxy that destroys and recreates the target bean on `/actuator/refresh`. Putting it on a `DataSource` (HikariCP) or `@Scheduled` bean can drop active DB connections or duplicate scheduled jobs. Prefer **LaunchDarkly/Unleash/DB-backed flags** for runtime toggles and rolling restarts (via K8s Reloader) for infrastructure config.

> **⚠️ Gotcha 3 — Eureka Stale Registry & Self-Preservation Confusion:**  
> Because Eureka clients cache the registry for 30s and servers also cache read-only responses for 30s, **a crashed pod can remain routable for up to 90 seconds** in Eureka. Always combine discovery with graceful shutdown (`server.shutdown=graceful`) and short timeouts + retries on idempotent reads.

> **⚠️ Gotcha 4 — Mixing `spring-boot-starter-web` and `spring-cloud-starter-gateway`:**  
> The classic `spring-cloud-starter-gateway` is **WebFlux/Netty** and fails to start if `spring-boot-starter-web` (Tomcat/Servlet) is on the classpath. If you want a Servlet-based gateway, you must explicitly depend on `spring-cloud-starter-gateway-mvc`.

> **⚠️ Gotcha 5 — Unconfigured `TimeLimiter` Hanging Forever:**  
> Resilience4j's `CircuitBreaker` by itself does **not** impose a timeout on downstream calls. Without pairing it with `TimeLimiter` (for async/WebFlux) or underlying `RestClient`/`HttpClient` read timeouts, slow downstream dependencies exhaust connections before the failure threshold is ever reached.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Frame Spring Cloud Through the Kubernetes Lens:**  
> *"On Kubernetes, I strip out Eureka, Ribbon, and usually Spring Cloud Config Server because K8s `Service` DNS, `kube-proxy`, and `ConfigMap`/`Secret` + Vault solve infrastructure plumbing natively without extra JVM control planes. What I **do** keep from Spring Cloud are **Resilience4j** for business-aware circuit breaking/bulkheads/fallbacks and **Spring Cloud Gateway** when we need an application-aware BFF or OAuth2 `TokenRelay`."*

> **🎯 Interview Tip 2 — Explain Resilience4j Ordering & Grey Failures:**  
> *"A classic production trap is configuring `CircuitBreaker` only on exceptions while ignoring **slow calls**. If a downstream DB locks up and hangs for 30s, exception count stays zero while threads exhaust. I always configure `slowCallDurationThreshold` + `slowCallRateThreshold` alongside `ignoreExceptions` for 4xx client errors."*

> **🎯 Interview Tip 3 — Highlight Gateway MVC + Virtual Threads:**  
> *"Historically, teams adopted Spring Cloud Gateway even in Servlet shops and had to swallow Reactor/Netty complexity for custom auth or enrichment filters. With Spring Cloud 2024's **Gateway MVC** plus Java 21 Virtual Threads, we can keep an imperative Servlet stack at moderate-to-high scale unless we specifically need Netty WebSockets or extreme connection fan-out."*
