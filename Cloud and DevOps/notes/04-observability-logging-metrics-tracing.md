# 04 — Observability (Structured Logging, Micrometer Metrics, OpenTelemetry & SLOs)

> **Tracker ID:** `CL-04`  
> **Prerequisites:** `CL-01` (AWS Services), `CL-03` (Docker & Kubernetes)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Micrometer 1.14 · OpenTelemetry 1.x · Prometheus / Grafana

---

## 1. Concept / Mental Model

**Monitoring** answers *"Is the system up or down based on known failure modes?"* **Observability** answers *"Why is `POST /api/v1/orders` taking 2.8 seconds for 3% of EU mobile users right now—a failure mode we have never seen before?"*

In a distributed `order-service` → `SNS/SQS` → `payment-service` → `PSP` architecture, no single pillar is enough. Each of the **Three Pillars** plays a distinct role and is glued together by **Correlation (`traceId` / `spanId`)**:

1. **Metrics (Aggregatable numbers over time):** Cheap, fast, powers dashboards and SLO burn-rate alerts (*"Checkout p99 spiked from 120ms to 2.5s at 14:02"*).
2. **Distributed Traces (End-to-end request waterfall):** Pinpoints *where* in the call graph time or errors occurred (*"92% of that 2.5s was inside `payment-service` waiting on an unindexed DynamoDB query or PSP TLS handshake"*).
3. **Structured Logs (High-context discrete events):** Explains *why* inside that specific span (*"PSP returned 429 Rate Limited for `merchantId=M-99` on `orderId=ord-4821`"*).

> **Core Mental Model:** **Metrics tell you *what* broke and *when*; Traces tell you *where* across services; Logs tell you *why* for a specific request.** Never alert on logs if a metric can express the symptom, and never log unindexed blobs without a `traceId`.

---

## 2. How It Works (Internals & Architecture)

### 2.1 End-to-End Telemetry Pipeline (`order-service` → `payment-service`)

```text
  Client ──(HTTP + traceparent)──► [ order-service (Spring Boot 3.4) ]
                                     ├── Logs (JSON + traceId) ──► STDOUT ──► FluentBit ──► OpenSearch/Loki
                                     ├── Metrics (/actuator/prometheus) ◄── Scraped by Prometheus
                                     └── OTLP Spans ──► [ OTel Collector ] (Tail Sampling) ──► Tempo/Jaeger
                                                             ▲
  [ order-service ] ──(SQS MessageAttribute: traceparent)──► [ payment-service ]
```

---

### 2.2 Pillar 1 — Structured JSON Logging & MDC Context Propagation

12-Factor apps write logs as **single-line JSON events** to `STDOUT` (never to local files inside containers, which fill ephemeral disk and bypass FluentBit/CloudWatch).

#### Spring Boot 3.4 Native Structured Logging
Prior to Boot 3.4, teams had to configure `logstash-logback-encoder` XML boilerplate. **Spring Boot 3.4 introduces first-class structured logging** via a single property:
`logging.structured.format.console=ecs` *(Elastic Common Schema)* or `logstash` (or `gelf`), automatically emitting `@timestamp`, `log.level`, `process.thread.name`, `traceId`, `spanId`, and any **MDC (Mapped Diagnostic Context)** keys as flat JSON.

#### The Virtual Threads & Async Context Propagation Trap
Historically, Slf4j `MDC` stored `traceId` and `orderId` in a **`ThreadLocal`**.
- **Reactor / WebFlux / `@Async` / `CompletableFuture`:** Switching threads loses `ThreadLocal` MDC unless you propagate it via **Micrometer Context Propagation** (`io.micrometer:context-propagation`, `ContextSnapshotFactory`), which Spring Boot 3.4 wires automatically when `spring.reactor.context-propagation=auto` or via `ContextPropagatingTaskDecorator`.
- **Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`):** Virtual threads still support `ThreadLocal`, *however*, never pool or cache heavy objects in `ThreadLocal`, and prefer passing correlation IDs via **Micrometer Observation / OpenTelemetry Context** (or Java 21+ `ScopedValue` where applicable) when spawning child virtual threads (`StructuredTaskScope` does not inherit `ThreadLocal`!).

---

### 2.3 Pillar 2 — Metrics (`RED` vs. `USE`, Micrometer 1.14 & Prometheus)

#### Methodologies: What to Measure
- **`RED` Method (Request-Driven Services — Tom Wilkie):** For `order-service` HTTP endpoints and `payment-service` SQS consumers:
  - **R**ate: Requests/messages per second (`http_server_requests_seconds_count`)
  - **E**rrors: Failed requests per second (`status="5xx"`, `outcome="SERVER_ERROR"`)
  - **D**uration: Latency distribution (`p50`, `p95`, `p99` via Histograms)
- **`USE` Method (Infrastructure / Finite Resources — Brendan Gregg):** For RDS CPU, HikariCP connection pool, JVM Heap, Kafka consumer lag, SQS queue depth:
  - **U**tilization: % of resource busy (`hikaricp_connections_active / hikaricp_connections_max`)
  - **S**aturation: Queue depth / waiting work (`hikaricp_connections_pending`, CPU run queue / CFS throttling)
  - **E**rrors: Hardware/pool timeouts (`hikaricp_connections_timeout_total`)

#### Micrometer 1.14 Meter Types & Histogram Internals
1. **`Counter`:** Monotonically increasing count (`orders_created_total`). In PromQL, always query with `rate(orders_created_total[5m])` so Prometheus handles pod restarts (counter resets to 0) smoothly.
2. **`Gauge`:** Point-in-time snapshot that goes up and down (`hikaricp_connections_active`, `jvm_memory_used_bytes`).
3. **`Timer` / `DistributionSummary`:** Measures latency/sizes.

> **Why Server-Side Histograms Beat Client-Side Percentiles (`p99`):**  
> Never compute `p99` inside the JVM (`percentiles: 0.99`) when running 10 Pods—**you cannot mathematically average `p99` across 10 Pods!** Instead, enable **Prometheus Histograms** (`percentiles-histogram: true`), which emit cumulative bucket counters (`le="0.1"`, `le="0.25"`, `le="0.5"`, ...). Prometheus then sums the buckets across all 10 Pods (`sum by (le) (rate(http_server_requests_seconds_bucket[5m]))`) and computes a true fleet-wide `histogram_quantile(0.99, ...)`.

#### The High-Cardinality Metric Trap
Every unique combination of `(metric_name, label_key=label_value)` creates a **separate Time Series** in Prometheus's RAM index (TSDB).
- **Safe labels (bounded):** `status="500"`, `payment_provider="stripe"`, `region="us-east-1"` (< 50 values).
- **Fatal labels (unbounded):** `order_id="ord-991823"`, `user_id`, `trace_id`, raw URL `/api/v1/orders/991823` (instead of templated `/api/v1/orders/{id}`). One unbounded tag with 1M orders creates 1M time series and **OOMs Prometheus**. Put high-cardinality IDs in **Logs and Traces**, never Metrics!

---

### 2.4 Pillar 3 — Distributed Tracing (OpenTelemetry 1.x & W3C `traceparent`)

Spring Boot 3.x unified tracing under **Micrometer Observation API** (`@Observed`), bridged to **OpenTelemetry (`micrometer-tracing-bridge-otel`)** and exported over **OTLP (gRPC/HTTP)** to an OpenTelemetry Collector.

#### W3C Trace Context Propagation (Sync + Async)
When a request hits `order-service`, OTel generates/parses the W3C standard HTTP header:
```text
traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
             │  └────────── 128-bit Trace ID ──────┘ └── 64-bit Span ─┘ └─ flags (01=sampled)
             └─ version 00
```
- **Sync HTTP (`RestClient` / `WebClient`):** Spring Boot auto-instruments `RestClient.Builder` (if injected as a bean—*never* `new RestClient()` manually!) to inject `traceparent` automatically.
- **Async Messaging (`SNS` / `SQS` / `Kafka`):** `order-service` injects `traceparent` into SQS `MessageAttributes` (or Kafka headers); `payment-service` extracts it and creates a **child Span** linked to the same `Trace ID`, giving one continuous waterfall spanning sync checkout + async payment!

#### Head-Based vs. Tail-Based Sampling
Tracing 100% of 50,000 RPS costs a fortune in network + storage.
- **Head-Based Sampling:** Decided at the *entry point* (`order-service`) using `sampling.probability=0.05` (5%). Fast and stateless, **but** you drop 95% of rare `500` errors and `p99` slow traces!
- **Tail-Based Sampling (Production Gold Standard):** Services emit 100% of spans to an **OpenTelemetry Collector** (`groupbytrace` + `tail_sampling` processor), which buffers spans in RAM for ~10–30 seconds until the trace finishes, then **keeps 100% of traces with errors or latency > 500ms**, and keeps only **1–5% of normal fast `200 OK` traces**.

---

### 2.5 SLIs, SLOs, SLAs & Error Budget Burn-Rate Alerting

- **SLI (Service Level Indicator):** Quantitative ratio measured from the user's perspective:
  $$\text{Availability SLI} = \frac{\text{Valid HTTP responses (non-5xx)}}{\text{Total valid HTTP requests}} \times 100\%$$
  $$\text{Latency SLI} = \frac{\text{Requests completing} < 300\text{ ms}}{\text{Total requests}} \times 100\%$$
- **SLO (Service Level Objective):** Internal reliability target over a rolling window (e.g., **99.9% availability over 30 days**).
  - **Error Budget:** $100\% - 99.9\% = 0.1\%$ allowed failure → **~43.2 minutes** of total downtime (or 1,000 failed requests per 1,000,000) per 30 days.
  - **Governance:** If error budget remains, ship features fast; if error budget is exhausted, freeze risky releases and prioritize reliability fixes.
- **SLA (Service Level Agreement):** Legal/contractual commitment with customers (usually looser than SLO, e.g., **99.5%**, with financial credit penalties if breached).

> **Alert on Symptoms, Not Causes:** Don't page an on-call engineer at 3 AM because Pod #2 had high CPU or restarted once (`cause` — Kubernetes self-healed it). Page ONLY when the **user-facing SLO error budget is burning dangerously fast** (e.g., Google SRE **Multi-Window, Multi-Burn-Rate Alert**: 2% of 30-day budget burned in 1 hour = **14.4x burn rate** → page immediately!).

---

## 3. Practical Code / Config Examples

### 3.1 Spring Boot 3.4 `application.yml` (Structured JSON + Micrometer + OTel)

```yaml
spring:
  application:
    name: order-service

logging:
  structured:
    format:
      console: ecs                      # Spring Boot 3.4 native JSON logging (includes traceId, spanId)
  level:
    root: INFO
    com.ecommerce.order: INFO

management:
  endpoints:
    web:
      exposure:
        include: health,prometheus,metrics
  metrics:
    tags:
      application: ${spring.application.name}
      env: ${APP_ENV:prod}
    distribution:
      percentiles-histogram:
        http.server.requests: true      # Emit Prometheus buckets (NOT client-side percentiles)
        order.checkout.duration: true
      slo:
        http.server.requests: 50ms,150ms,300ms,1s # Explicit SLO bucket boundaries!
  tracing:
    sampling:
      probability: 1.0                  # Send 100% to OTel Collector; let Collector tail-sample
  otlp:
    tracing:
      endpoint: http://otel-collector.monitoring.svc:4318/v1/traces
```

### 3.2 Java 21 / Spring Boot 3.4 Instrumentation (`@Observed`, Bounded Tags & MDC)

```java
@Service
@RequiredArgsConstructor
public class OrderCheckoutService {

    private final MeterRegistry meterRegistry;
    private final RestClient inventoryRestClient; // Injected from RestClient.Builder -> auto-propagates W3C traceparent!

    // Micrometer @Observed automatically creates BOTH a Timer metric AND an OTel Span!
    @Observed(name = "order.checkout", contextualName = "checkout-order")
    public OrderResponse placeOrder(OrderRequest request) {
        // Put high-cardinality IDs in MDC (Logs) / Span attributes (Traces), NEVER in Metric tags!
        MDC.put("orderId", request.orderId());
        try {
            // Low-cardinality business counter (bounded enum: CARD, WALLET, BNPL)
            meterRegistry.counter("orders.submitted.total",
                    "payment_method", request.paymentMethod().name()).increment();

            return inventoryRestClient.post()
                    .uri("/api/v1/inventory/reserve")
                    .body(request)
                    .retrieve()
                    .body(OrderResponse.class);
        } finally {
            MDC.remove("orderId"); // Prevent ThreadLocal leakage across reused threads
        }
    }
}
```

### 3.3 PromQL SLO Query & OTel Collector Tail-Sampling Snippet

```yaml
# PromQL: 5-minute 5xx Error Rate for order-service (for Burn-Rate Alert)
# sum(rate(http_server_requests_seconds_count{application="order-service",status=~"5.."}[5m]))
# /
# sum(rate(http_server_requests_seconds_count{application="order-service"}[5m]))

# PromQL: Fleet-wide p99 checkout latency across all Pods using Histogram buckets
# histogram_quantile(0.99, sum by (le) (rate(http_server_requests_seconds_bucket{application="order-service",uri="/api/v1/orders"}[5m])))

# --- OTel Collector Tail-Sampling Config (otel-collector-config.yaml) ---
processors:
  tail_sampling:
    decision_wait: 15s                  # Buffer spans in memory up to 15s per trace
    policies:
      - name: errors-policy
        type: status_code
        status_code: { status_codes: [ERROR] }
      - name: slow-traces-policy
        type: latency
        latency: { threshold_ms: 500 }  # Keep 100% of slow traces > 500ms
      - name: baseline-sample
        type: probabilistic
        probabilistic: { sampling_percentage: 2 } # Keep 2% of fast healthy traffic
```

---

## 4. Trade-offs & Comparisons

### 4.1 The Three Pillars Comparison

| Dimension | Structured Logs | Metrics (Micrometer/Prometheus) | Distributed Traces (OTel) |
|-----------|-----------------|---------------------------------|---------------------------|
| **Data Shape** | Discrete JSON event (`orderId`, stack trace) | Numeric time series (`counter`, `histogram`) | Causal DAG of timed `Span`s |
| **Cardinality Tolerance** | High (`orderId`, `userId`, `email` hashed) | **Strictly Low** (< 100 label combinations) | High (Span attributes hold `orderId`) |
| **Storage Cost (at scale)** | High (GBs/day text indexing) | Very Low (compressed float64 pairs) | Medium–High (mitigated by tail sampling) |
| **Primary Role** | Root-cause forensics & audit | Alerting, SLO tracking, HPA scaling | Cross-service bottleneck & fan-out debugging |

### 4.2 Head-Based vs. Tail-Based Sampling

| Criterion | Head-Based Sampling | Tail-Based Sampling (OTel Collector) |
|-----------|---------------------|--------------------------------------|
| **Where Decision Happens** | At ingress (`order-service`) before execution | In OTel Collector *after* trace completes |
| **Captures Rare Errors / p99?** | No — drops `(1 - p)%` of errors blindly | **Yes — keeps 100% of errors & slow traces** |
| **Infra Complexity** | Zero (stateless) | Higher (Collector needs RAM + trace-ID load balancing) |

---

## 5. ⚠️ Gotchas & Production Traps

> **⚠️ Gotcha 1 — Manually Calling `new RestClient()` or `RestTemplate()` Breaks Distributed Tracing:**  
> Spring Boot's auto-configuration attaches OTel propagation interceptors only to the auto-configured **`RestClient.Builder` / `WebClient.Builder`** beans. If a developer writes `RestClient.create()`, `traceparent` headers vanish and every downstream service starts an orphaned trace!

> **⚠️ Gotcha 2 — High-Cardinality Metric Labels Crash Prometheus:**  
> Adding `Tags.of("orderId", orderId)` or logging un-templated URIs (`/orders/12345` instead of `/orders/{id}`) in Micrometer causes Prometheus TSDB cardinality explosion and OOM. Put `orderId` in **MDC logs** and **OTel Span attributes** (`Span.current().setAttribute("order.id", id)`).

> **⚠️ Gotcha 3 — Asynchronous SQS/Kafka Hides Trace Context Unless Instrumented:**  
> Unlike HTTP headers, messaging SDKs don't always carry `traceparent` automatically unless you enable Spring Cloud AWS SQS observation / Spring Kafka `template.setObservationEnabled(true)` and `listenerContainerFactory...setObservationEnabled(true)`. Always verify an end-to-end trace spans `order-service` → `SQS` → `payment-service`.

> **⚠️ Gotcha 4 — Logging PII or Unbounded Payloads in Sync Appenders:**  
> Logging full credit card numbers, JWT tokens, or 50 KB JSON payloads synchronously inside `order-service` creates GDPR/PCI compliance breaches **and** blocks application threads when stdout buffers back up. Mask sensitive fields at serialization and enforce strict log volume budgets.

---

## 6. 🎯 Interview Tips (14 YoE Framing)

> **🎯 Interview Tip — Explaining Histograms vs. Percentiles:**  
> *"We never calculate percentiles client-side in Spring Boot because you can't average p99 across 12 Kubernetes Pods. Instead, we configure Micrometer Prometheus histograms with explicit SLO buckets (`50ms, 150ms, 300ms, 1s`) and compute fleet-wide `histogram_quantile(0.99, ...)` in PromQL."*

> **🎯 Interview Tip — Explaining Alerting Philosophy:**  
> *"We moved away from noisy cause-based alerts like 'pod CPU > 80%' or '1 pod restarted'—Kubernetes handles transient pod failures automatically. Instead, we page on multi-window SLO error budget burn rates (for example, burning 2% of our monthly 99.9% checkout error budget in 1 hour), which directly reflects user pain."*

> **🎯 Interview Tip — Correlating Async Flows:**  
> *"In our `order-service` to `payment-service` flow over SQS, we propagate W3C `traceparent` through SQS message attributes and use Spring Boot 3.4's native ECS structured JSON logging so every log line in OpenSearch carries the exact `traceId` and `spanId`. An engineer can jump straight from a p99 spike in Grafana to the slow OTel waterfall, then click through to the exact error log."*
