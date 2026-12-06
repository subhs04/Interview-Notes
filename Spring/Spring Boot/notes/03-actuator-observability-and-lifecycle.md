# 03 — Actuator, Observability & Lifecycle

> **Prerequisites:** [01 — Boot Architecture & Auto-Configuration](01-boot-architecture-and-auto-configuration.md), [02 — Configuration Properties & Profiles](02-configuration-properties-and-profiles.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Micrometer 1.14.x · OpenTelemetry

---

## 1. Concept / Mental Model

In production, code that you cannot observe or safely shut down is an incident waiting to happen. Spring Boot 3.x bakes production operability into three pillars:
1. **Actuator (`/actuator/*`):** Operational HTTP/JMX endpoints for health, Kubernetes probes, metrics, and runtime log-level changes.
2. **Unified Observability (Micrometer `Observation` API):** Introduced in Boot 3.x—**instrument once** and get **both** Prometheus metrics (counters, timers, histograms) **and** OpenTelemetry distributed trace spans (`traceId`/`spanId`) automatically.
3. **Graceful Lifecycle:** Coordinating Kubernetes readiness probes with Tomcat's `server.shutdown=graceful` so zero in-flight requests are dropped during rolling deployments.

```text
SIGTERM (Rolling Deploy / Scale-In)
   │
   ├── 1. ReadinessState → REFUSING_TRAFFIC (/actuator/health/readiness = 503)
   │      (K8s stops sending NEW traffic to this pod)
   ├── 2. Tomcat stops accepting new connections; drains in-flight requests
   │      up to spring.lifecycle.timeout-per-shutdown-phase (default 30s)
   ├── 3. SmartLifecycle.stop() (e.g., Kafka consumers stop polling)
   └── 4. @PreDestroy / HikariCP closes DB pool cleanly ──► JVM exits 0
```

---

## 2. How It Works (Internals)

### Liveness vs Readiness Probes (Kubernetes-Native)
Spring Boot Actuator exposes dedicated probe groups when `management.endpoint.health.probes.enabled=true` (auto-enabled on Kubernetes):
- **`/actuator/health/liveness` (`LivenessState`):** *"Is the JVM/app alive or wedged?"* If this fails, Kubernetes **restarts** the pod. **NEVER include external dependencies (DB, Redis, Payment Gateway) in liveness!** Otherwise a brief DB blip triggers a catastrophic cluster-wide restart storm.
- **`/actuator/health/readiness` (`ReadinessState`):** *"Can this pod accept traffic right now?"* If this fails, Kubernetes removes the pod from the Service load balancer without restarting it. Safe to include critical local readiness checks (e.g., cache warmup complete, DB pool reachable—though be careful with downstream HTTP services to avoid cascading outages).

### Micrometer `Observation` API (Boot 3.x)
- **Before Boot 3:** Spring Cloud Sleuth handled tracing; Micrometer handled metrics separately.
- **In Boot 3.x:** Sleuth is retired. Micrometer's **`ObservationRegistry`** (and `@Observed` annotation) creates a single `Observation` around an operation—automatically emitting:
  - A **Timer** (`order.checkout.seconds` with p95/p99 percentiles)
  - A **Distributed Trace Span** exported via OpenTelemetry (`micrometer-tracing-bridge-otel` + OTLP exporter)
  - Automatic `traceId` / `spanId` injection into MDC logs.

### Structured Logging (Built-in in Spring Boot 3.4!)
Spring Boot 3.4 added native, zero-dependency structured JSON logging (`logging.structured.format.console=ecs` or `logstash` or `gelf`)—no need for custom Logback XML encoders just to emit JSON logs for ELK/Datadog/CloudWatch.

### Securing Actuator Endpoints
- **Never** expose `management.endpoints.web.exposure.include=*` on the public internet! Endpoints like `/actuator/heapdump`, `/actuator/env`, and `/actuator/mappings` leak secrets, memory, and internal topology.
- Expose only what you need (`health`, `info`, `prometheus`), and bind management endpoints to an **internal-only port** (`management.server.port=8081`) blocked at the Ingress/ALB.

---

## 3. Practical Code / Config Example

Production Actuator config + custom `HealthIndicator` + Micrometer `@Observed` in `order-service`:

```yaml
# application.yml — Production observability & graceful shutdown
server:
  shutdown: graceful

spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s

logging:
  structured:
    format:
      console: ecs # Built-in JSON structured logging in Spring Boot 3.4

management:
  server:
    port: 8081 # Isolate Actuator on internal port (not routed by public ALB/Ingress)
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  endpoint:
    health:
      probes:
        enabled: true
      group:
        readiness:
          include: readinessState,db
        liveness:
          include: livenessState # NEVER include external DB/HTTP checks here!
  tracing:
    sampling:
      probability: 0.1 # Sample 10% of traces in high-throughput prod
```

```java
// Custom HealthIndicator for external dependency monitoring (not in liveness!)
@Component("paymentGateway")
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGatewayClient client;

    public PaymentGatewayHealthIndicator(PaymentGatewayClient client) {
        this.client = client;
    }

    @Override
    public Health health() {
        return client.isReachable()
                ? Health.up().withDetail("provider", "stripe").build()
                : Health.down().withDetail("provider", "stripe").build();
    }
}

// Unified Metrics + Distributed Tracing via Micrometer Observation API
@Service
public class CheckoutService {

    @Observed(name = "order.checkout",
              contextualName = "checkout-order",
              lowCardinalityKeyValues = {"channel", "web"})
    public OrderReceipt checkout(Order order) {
        // Automatically records timer + OTel trace span + propagates traceId
        return ...;
    }
}
```

---

## 4. Trade-offs & Comparisons

### Liveness vs Readiness vs Startup Probes

| Probe | Endpoint | Failure Action (K8s) | What Belongs Inside |
|-------|----------|----------------------|---------------------|
| **Startup** | `/actuator/health/liveness` | Delays liveness/readiness until app finishes booting | Slow-booting JVM apps (prevents premature kill) |
| **Liveness** | `/actuator/health/liveness` | **Kills & restarts pod** | Internal process state only (`livenessState`) |
| **Readiness** | `/actuator/health/readiness` | **Removes pod from Service LB** | `readinessState`, essential local/DB readiness |

### `ApplicationRunner` vs `CommandLineRunner` vs `@EventListener(ApplicationReadyEvent.class)`

| Hook | Runs When | Best For |
|------|-----------|----------|
| `ApplicationRunner` | Before `ApplicationReadyEvent` (receives parsed `ApplicationArguments`) | Structured startup initialization / CLI jobs |
| `CommandLineRunner` | Same phase (receives raw `String... args`) | Simple scripts / demos |
| `ApplicationReadyEvent` | **After** all runners complete and app is serving | Background warmups, non-blocking notifications |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — High-Cardinality Metric Tags OOMing Prometheus / JVM:**  
> Never put unbounded values (`orderId`, `userId`, `email`, `requestId`) in Micrometer **low-cardinality** metric tags (`lowCardinalityKeyValues`). Every unique tag combination creates a new time series in memory and in Prometheus, crashing both your JVM and monitoring stack. Put IDs in **high-cardinality** trace span attributes (`highCardinalityKeyValues`) or logs instead.

> **⚠️ Gotcha 2 — Putting External Downstream Services in Liveness Probes:**  
> If `PaymentGatewayHealthIndicator` is part of `/actuator/health/liveness`, a 10-second Stripe outage causes Kubernetes to crash-loop every `order-service` pod simultaneously—turning a partial degradation into a total outage.

> **⚠️ Gotcha 3 — Graceful Shutdown Race with Kubernetes Endpoint Propagation:**  
> When K8s sends `SIGTERM`, removing the pod IP from kube-proxy/ALB happens **asynchronously** (can take 2–5 seconds). Pair `server.shutdown=graceful` with a K8s `preStop: sleep 5` hook so in-flight LB routing finishes before Tomcat closes its listener.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Boot 3 Observability:**  
> *"Spring Boot 3 replaced Spring Cloud Sleuth with Micrometer's `Observation` API. By instrumenting once with `@Observed` or `Observation.createNotStarted()`, we get both Prometheus RED metrics and OpenTelemetry trace spans with correlated `traceId` logs—while keeping metric tags strictly low-cardinality to avoid time-series explosion."*

> **🎯 Interview Tip 2 — Explaining Zero-Downtime Shutdown:**  
> *"We enable `server.shutdown=graceful` with a 30s shutdown timeout, separate Actuator probes onto an internal port, keep liveness strictly internal so downstream blips don't cause restart storms, and add a short K8s `preStop` delay so load balancers stop routing before Tomcat stops accepting connections."*
