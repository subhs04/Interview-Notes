# 06 — API Gateway, Service Discovery, Load Balancing & BFF Pattern

> **Tracker ID:** `MS-06`  
> **Prerequisites:** `MS-02` (Inter-Service Communication), `MS-04` (Resilience Patterns)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Cloud Gateway (2024.0.x) · Kubernetes Services / DNS · AWS ALB / Envoy

---

## 1. Concept / Mental Model

Clients (web SPAs, iOS/Android apps, B2B partners) should never know the internal IP topology, microservice boundaries, or internal protocols (like gRPC) of your platform. At the edge, **traffic management** solves four distinct problems:

1. **Ingress & Cross-Cutting Edge Control (API Gateway):** Terminate TLS, validate JWTs, enforce rate limits, and route `/api/orders/**` to the right backend.
2. **Client-Tailored Aggregation (BFF — Backend for Frontend):** Reshape and aggregate internal calls per client type so mobile doesn't pay for desktop payloads or multiple round-trips.
3. **Dynamic Endpoint Resolution (Service Discovery):** Track ephemeral pod/container IPs as instances autoscale, crash, or roll out.
4. **Traffic Distribution & Drain (Load Balancing + Graceful Shutdown):** Spread requests across healthy instances without dropping in-flight checkouts during deploys.

```text
  Web SPA ──────► [ Web BFF ] ──────┐
                                    ├──► [ API Gateway / Ingress ] ──► L7 Routing + Auth + Rate Limit
  Mobile App ───► [ Mobile BFF ] ───┘              │
                                                   ▼ (Service Discovery: K8s DNS / Endpoints)
                              ┌────────────────────┼────────────────────┐
                              ▼                    ▼                    ▼
                      [order-service #1]   [order-service #2]   [catalog-service]
                       (gRPC / REST)        (Draining: 503       (Healthy: 200 OK)
                                             readiness fail)
```

> **Core Mental Model:** Keep **infrastructure routing & edge policy** (TLS, WAF, coarse rate-limiting, JWT verification) at the **Edge / Gateway**, **experience-specific payload shaping** in a thin **BFF**, and **service-to-service discovery** in the platform (Kubernetes / Envoy) rather than baking Eureka clients into every microservice.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 Reverse Proxy vs. API Gateway vs. BFF

| Layer | Primary Responsibility | What Belongs Here | What Does **NOT** Belong Here |
|-------|------------------------|-------------------|-------------------------------|
| **Reverse Proxy / Ingress** (Nginx, AWS ALB, Envoy) | L4/L7 routing, TLS termination, HTTP/2 multiplexing, WAF | Host/path routing, TLS certs, header sanitization, connection pooling | Business logic, JWT claim parsing, DB calls |
| **API Gateway** (Spring Cloud Gateway, Kong, AWS API GW) | Centralized API edge & cross-cutting policy enforcement | AuthN/JWT validation, per-tenant/user rate limiting, request ID injection, API versioning, coarse circuit breaking | Complex multi-service business orchestration, per-screen UI formatting |
| **BFF (Backend for Frontend)** | Experience-specific API adapter owned by each frontend team | Fan-out aggregation (`Order` + `Catalog` + `Shipment` in 1 mobile call), payload trimming, session/cookie-to-token translation (OAuth2 BFF) | Core domain invariants (pricing, stock reservation), shared cross-client state |

> **Security Bonus (OAuth2 BFF Pattern):** Modern SPAs avoid storing JWTs in `localStorage` (vulnerable to XSS). A **Web BFF** holds the OAuth2 tokens server-side (or encrypted HTTP-only `SameSite` cookie) and attaches the `Authorization: Bearer <jwt>` header only on internal calls.

### 2.2 Service Discovery: Client-Side vs. Server-Side

```text
  CLIENT-SIDE DISCOVERY (Eureka / Consul)         SERVER-SIDE DISCOVERY (K8s Service / AWS ALB)
  ┌───────────────┐   1. Poll registry            ┌───────────────┐
  │ order-service │◄────────────────► [Registry]  │ order-service │
  │ + Ribbon/LB   │   2. Pick IP & call directly  └───────┬───────┘
  └───────┬───────┘                                       │ 1. Call virtual IP / DNS
          │                                               ▼
          ▼                                       [ K8s Service / kube-proxy / Envoy ]
  [inventory #1..N]                                       │ 2. Route to ready Endpoint
                                                          ▼
                                                  [inventory #1..N]
```

- **Client-Side (Netflix Eureka / Consul + Spring Cloud LoadBalancer):** Services register via heartbeats; clients cache the registry locally and choose an instance in-process.
  - *Hidden flaw:* **Stale registry caches** + heartbeat TTLs mean clients keep hitting dead pods for 30–90s unless actively evicted; every polyglot client (Go, Python, Node) needs its own LB library.
- **Server-Side (Kubernetes `Service` + CoreDNS / AWS ALB):** Caller hits a stable virtual IP (`inventory-service.prod.svc.cluster.local`). The control plane updates `EndpointSlice` objects asynchronously when readiness probes pass/fail, and `kube-proxy` (IPVS/iptables), eBPF (Cilium), or an L7 proxy routes to healthy pods.
- **The gRPC / HTTP/2 Catch:** Because HTTP/2 multiplexes all streams over **one long-lived TCP connection**, L4 (connection-level) load balancing pins an `order-service` pod to a single `inventory-service` pod forever—even after scaling `inventory-service` from 2 to 10 pods! Solutions: **L7 proxy** (Envoy/Linkerd per-request LB), **headless K8s Service + gRPC client-side `round_robin`**, or **`maxConnectionAge`** on gRPC servers to force periodic reconnects.

### 2.3 L4 vs. L7 Load Balancing & Algorithms

- **L4 (Transport — TCP/UDP, AWS NLB, IPVS):** Routes packets by `(srcIP, srcPort, dstIP, dstPort)` without decrypting TLS or parsing HTTP. Ultra-low latency (microseconds), millions of RPS, preserves client IP—**but** cannot inspect HTTP headers/paths and cannot split multiplexed HTTP/2/gRPC streams per RPC.
- **L7 (Application — HTTP/gRPC, AWS ALB, Envoy, Spring Cloud Gateway):** Terminates TLS/HTTP, inspects URL, headers, cookies, JWT claims, and routes per request. Enables path routing, canary weights, header-based routing, and HTTP/2 per-stream load balancing—at the cost of TLS termination CPU and slightly higher latency.

**Load-Balancing Algorithms:**
- **Round Robin / Weighted Round Robin:** Simple cyclic rotation; assumes identical instance capacity and uniform request cost. Fails when some requests take 5ms and others take 2s (long-tail stalls).
- **Least Connections:** Sends next request to the instance with fewest active requests/connections. Adapts naturally to slow nodes or heterogeneous pods.
- **Peak EWMA (Exponentially Weighted Moving Average) / Power of Two Choices (P2C):** Samples 2 random backends and picks the one with lower EWMA-smoothed latency $\times$ active requests. Prevents **herd behavior** (everyone piling onto a newly started node with 0 connections) and routes around grey failures. Used by Envoy, Linkerd, and Finagle.
- **Consistent Hash (Ring Hash / Maglev):** Routes by `hash(tenantId)` or `hash(sku)`. Maximizes **local L1/Caffeine cache hit rate** in stateful/caching tiers (e.g., `catalog-service` product cache) without duplicating full datasets everywhere.

### 2.4 Health Checks & Zero-Downtime Graceful Shutdown

Kubernetes / load balancers rely on **three distinct probes**—conflating them causes cascading outages:

| Probe | Purpose | Failure Action | What to Check |
|-------|---------|----------------|---------------|
| **Startup** | Slow-booting JVM/Spring apps | Wait before running liveness | App context started |
| **Liveness** (`/actuator/health/liveness`) | Detect deadlocked/wedged JVM | **Kill & restart container** | JVM responsiveness, deadlocked threads — **NEVER check external DB/Kafka here!** |
| **Readiness** (`/actuator/health/readiness`) | Can this pod accept traffic now? | **Remove from Service/LB endpoints** (no restart) | Critical local pools (DB, Kafka consumer joined), graceful shutdown drain state |

**Graceful Shutdown Sequence (No Dropped Checkouts):**

```mermaid
sequenceDiagram
    participant K8s as Kubernetes / LB
    participant Pod as order-service Pod
    K8s->>Pod: 1. Send SIGTERM & mark Pod Terminating
    Note over K8s: Simultaneously removes Pod from EndpointSlice
    Note over Pod: 2. Readiness flips OUT_OF_SERVICE (or preStop sleep 5-10s!)
    Note over K8s,Pod: 3. Race window: kube-proxy/ALB rules propagate asynchronously!
    K8s--xPod: In-flight + straggler requests handled during preStop grace
    Pod->>Pod: 4. Tomcat/Netty stops accepting new connections
    Pod->>Pod: 5. Wait up to timeout-per-shutdown-phase (e.g., 30s) for active HTTP/gRPC requests
    Pod->>Pod: 6. Close HikariCP pool & commit/close Kafka consumers cleanly
    Pod-->>K8s: Process exits 0
```

> **The `preStop` Hook Rule:** Removing a pod from `EndpointSlice` and propagating iptables/ALB target-group updates happens **asynchronously** with sending `SIGTERM`. If the JVM shuts down Tomcat immediately on `SIGTERM`, callers receive `Connection Reset` for 2–5 seconds! Always configure a Kubernetes `preStop: exec: command: ["sh", "-c", "sleep 10"]` alongside Spring Boot graceful shutdown so in-flight network propagation finishes while the server still accepts stragglers.

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Spring Cloud Gateway (Routes, JWT Relay, Redis Rate Limiting & Circuit Breaker)

```yaml
# api-gateway/src/main/resources/application.yml
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      httpclient:
        connect-timeout: 500
        response-timeout: 3s            # Global edge guard; override per route for slow reports
      default-filters:
        - DedupeResponseHeader=Access-Control-Allow-Credentials Access-Control-Allow-Origin
        - TokenRelay=                   # Propagates OAuth2/JWT access token downstream
      routes:
        - id: order-service-route
          uri: http://order-service.prod.svc.cluster.local:8080 # Server-side K8s DNS discovery
          predicates:
            - Path=/api/v1/orders/**
            - Method=GET,POST,DELETE
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 50   # Steady tokens/sec per key
                redis-rate-limiter.burstCapacity: 100  # Allows checkout burst
                key-resolver: "#{@tenantOrUserKeyResolver}"
            - name: CircuitBreaker
              args:
                name: orderServiceEdgeCB
                fallbackUri: forward:/fallback/orders
```

```java
// Edge KeyResolver: isolates rate limit buckets per authenticated user or tenant (prevents noisy neighbor)
@Configuration
public class GatewayRateLimitConfig {

    @Bean
    KeyResolver tenantOrUserKeyResolver() {
        return exchange -> exchange.getPrincipal()
                .map(Principal::getName)
                .defaultIfEmpty(
                        Optional.ofNullable(exchange.getRequest().getHeaders().getFirst("X-Tenant-Id"))
                                .orElseGet(() -> Objects.requireNonNull(
                                        exchange.getRequest().getRemoteAddress()).getAddress().getHostAddress())
                );
    }
}
```

### 3.2 Thin Mobile BFF Using Java 21 Virtual Threads + `RestClient`

```java
// mobile-bff: aggregates order + catalog summary + shipment tracking in parallel, returns lean DTO
@RestController
@RequestMapping("/bff/mobile/v1/orders")
public class MobileOrderBffController {

    private final RestClient orderClient;
    private final RestClient catalogClient;
    private final ExecutorService vtExecutor = Executors.newVirtualThreadPerTaskExecutor();

    public MobileOrderBffController(RestClient.Builder builder) {
        this.orderClient = builder.baseUrl("http://order-service.prod.svc.cluster.local:8080").build();
        this.catalogClient = builder.baseUrl("http://catalog-service.prod.svc.cluster.local:8080").build();
    }

    @GetMapping("/{orderId}")
    public MobileOrderSummary getOrderSummary(@PathVariable String orderId,
                                              @RequestHeader("Authorization") String bearerToken) {
        // Fan out concurrently on cheap Java 21 virtual threads (bounded by downstream timeouts)
        CompletableFuture<OrderDto> orderFuture = CompletableFuture.supplyAsync(() ->
                orderClient.get().uri("/api/v1/orders/{id}", orderId)
                        .header("Authorization", bearerToken)
                        .retrieve()
                        .body(OrderDto.class), vtExecutor);

        OrderDto order = orderFuture.join();

        CompletableFuture<Map<String, CatalogThumbnail>> catalogFuture = CompletableFuture.supplyAsync(() ->
                catalogClient.post().uri("/api/v1/catalog/thumbnails")
                        .body(order.skuIds())
                        .retrieve()
                        .body(new ParameterizedTypeReference<>() {}), vtExecutor);

        Map<String, CatalogThumbnail> thumbs = catalogFuture.exceptionally(ex -> Map.of()).join();
        // Degrade gracefully: mobile still renders the order even if product thumbnails fail!
        return MobileOrderSummary.from(order, thumbs);
    }
}
```

### 3.3 Spring Boot 3.4 Probes & Graceful Shutdown (`order-service`)

```yaml
# order-service/src/main/resources/application.yml
server:
  shutdown: graceful                    # Stops accepting new traffic, drains active requests

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s     # Must be < K8s terminationGracePeriodSeconds (e.g., 45s)

management:
  endpoint:
    health:
      probes:
        enabled: true                   # Exposes /actuator/health/liveness & /readiness
      group:
        readiness:
          include: readinessState,db    # Only critical dependencies for serving traffic
        liveness:
          include: livenessState        # Never include DB/Redis/downstream HTTP here!
```

---

## 4. Trade-offs & Comparisons

### 4.1 Single Shared API Gateway vs. Per-Client BFFs

| Dimension | Single API Gateway Only | Gateway + Dedicated BFFs (Web, Mobile, Partner) |
|-----------|------------------------|--------------------------------------------------|
| **Payload Efficiency** | Over-fetching for mobile or bloating shared DTOs | Tailored minimal payloads per client form factor |
| **Team Autonomy** | Bottleneck: all UI teams wait on central gateway team | Mobile/Web teams own their BFF release cadence |
| **Operational Cost** | 1 service to deploy, secure, monitor | $N$ extra services + risk of duplicating auth/logic if not kept thin |
| **Best Choice When** | Homogeneous REST clients or early-stage platform | Web + Mobile + B2B partners have diverging UX & aggregation needs |

### 4.2 Client-Side vs. Server-Side Discovery

| Dimension | Client-Side (Eureka / Consul) | Server-Side (K8s Service / ALB / Envoy) |
|-----------|------------------------------|-----------------------------------------|
| **Network Hops** | 1 hop (direct client → target pod) | 2 hops (or 1 via iptables/eBPF kernel routing) |
| **Polyglot Support** | Hard — every language needs discovery + LB SDK | Native — caller just uses standard DNS/HTTP |
| **Staleness / Failure Detection** | Slow (registry TTL + client cache refresh lag) | Fast (K8s readiness probe updates endpoints within seconds) |
| **Modern Default** | Legacy VM / Spring Cloud Netflix era | **Kubernetes / Cloud-native default** |

---

## 5. ⚠️ Gotchas

1. **Turning the API Gateway into a "Gateway Monolith":** Putting cross-service joins, pricing calculations, or Saga orchestration inside Spring Cloud Gateway turns it into a single point of failure and deployment bottleneck. Keep the gateway purely declarative (routing, auth, rate limit, headers); push aggregation to BFFs or backend composition.
2. **Shallow vs. Deep Liveness Checks:** Including PostgreSQL or `inventory-service` in `/actuator/health/liveness` causes a **restart death spiral**: when the DB blips for 5 seconds, Kubernetes kills and restarts every `order-service` pod simultaneously, and cold JVM restarts hammer the recovering DB with connection storms.
3. **Spring Cloud Gateway Blocking I/O Trap:** Classic `spring-cloud-starter-gateway` runs on **Netty / WebFlux** (non-blocking event loop). Performing any JDBC query or blocking `RestTemplate`/`RestClient` call inside a custom `GlobalFilter` blocks Netty's few I/O threads and collapses gateway throughput. *(Note: Spring Cloud 2024.0 also offers `spring-cloud-starter-gateway-mvc` for Servlet + Java 21 Virtual Threads when Servlet filters are preferred.)*
4. **L4 Load Balancing Breaking HTTP/2 & gRPC Scaling:** Scaling `inventory-service` from 2 to 8 pods gives **zero throughput relief** if `order-service` holds persistent HTTP/2 connections routed at L4—all RPCs stay pinned to the original 2 pods. Use L7 load balancing (Envoy/mesh) or client-side gRPC balancing with headless DNS + connection age rotation.
5. **Forgetting `terminationGracePeriodSeconds` > Spring Shutdown Timeout:** If K8s `terminationGracePeriodSeconds` is default `30s`, `preStop` takes `10s`, and Spring `timeout-per-shutdown-phase` is `30s`, K8s sends `SIGKILL` at 30s (`10s + 20s`)—killing active payment callbacks mid-flight! Always enforce: `terminationGracePeriodSeconds >= preStop + springShutdownTimeout + buffer`.

---

## 6. 🎯 Interview Tips

- **How to frame Gateway vs. BFF concisely:** *"I treat the API Gateway as a thin, infrastructure-owned security and traffic policy perimeter (TLS, JWT validation, rate limiting, routing), and introduce BFFs only when distinct client experiences—like Mobile vs. Web—need different aggregation or OAuth2 cookie-session handling. Domain logic never lives in either."*
- **Standout detail on Kubernetes & gRPC:** *"Many teams assume Kubernetes `Service` load-balances everything evenly, which breaks with HTTP/2 and gRPC because kube-proxy operates at L4 connection level. For gRPC East-West traffic, you need L7 balancing—either via a service mesh like Envoy or headless Services with client-side gRPC load balancing and `maxConnectionAge`."*
- **Probe & Shutdown discipline:** Explicitly separate **liveness** (is the JVM deadlocked? -> restart) from **readiness** (can it serve traffic? -> remove from LB), and mention the async `SIGTERM` vs `EndpointSlice` race solved by a `preStop` sleep.
