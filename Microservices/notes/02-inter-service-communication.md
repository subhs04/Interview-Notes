# 02 — Inter-Service Communication (REST, gRPC, GraphQL & Contract Evolution)

> **Tracker ID:** `MS-02`  
> **Prerequisites:** `MS-01` (Service Boundaries & Bounded Contexts)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x (`RestClient`, `@HttpExchange`) · OpenAPI 3.1 · gRPC (Protobuf v3) · Apache Kafka 3.x

---

## 1. Concept / Mental Model

Every remote call between microservices crosses a **unreliable network boundary** with latency, partial failures, and independent release schedules. Choosing *how* services talk determines your **temporal coupling**, **latency budget**, and **deployment independence**.

- **Synchronous Request/Response (REST, gRPC, GraphQL):** Caller blocks (or suspends a virtual thread) waiting for an immediate answer. Great for queries and commands that genuinely require an immediate decision (e.g., `order-service` reserving stock in `inventory-service`). Risk: **temporal coupling** and cascading latency/failures.
- **Asynchronous Messaging (Kafka Events / Queues):** Producer publishes a fact (`OrderPlaced`) and moves on. Consumers process independently. Eliminates temporal coupling and absorbs traffic spikes, at the cost of **eventual consistency** and harder end-to-end debugging.

```text
  SYNCHRONOUS (Temporal Coupling)             ASYNCHRONOUS (Temporal Decoupling)
 ┌───────────────┐  gRPC / HTTP2  ┌─────────────────┐     ┌───────────────┐  Kafka Event   ┌──────────────────────┐
 │ order-service │───────────────►│inventory-service│     │ order-service │───────────────►│ notification-service │
 │               │◄───────────────│  (must be UP)   │     │               │  (OrderPlaced) │  (processes async)   │
 └───────────────┘   20ms / 503   └─────────────────┘     └───────────────┘                └──────────────────────┘
```

> **Core Mental Model:** Default to **sync only at the edge and for immediate read/validation decisions** (short, shallow call trees); use **async events for cross-domain side effects and fan-out** (`OrderPlaced` → payments, notifications, analytics).

---

## 2. How It Works (Internals & Protocol Mechanics)

### 2.1 REST Best Practices (Production-Grade HTTP APIs)
1. **Standardized Errors — RFC 9457 / RFC 7807 (`ProblemDetail`):**
   Never return ad-hoc `{"error": "bad request"}` strings. Spring Boot 3.4 natively supports `ProblemDetail` (`application/problem+json`) with `type`, `title`, `status`, `detail`, `instance`, and custom extension fields (e.g., `traceId`, `errorCode`).
2. **Idempotency Keys for Non-Idempotent Writes (`POST`):**
   `GET`, `PUT`, and `DELETE` are naturally idempotent; `POST /api/v1/orders` is **not**. If a client times out after the server committed the order, a retry creates a duplicate order or double charge.
   - **Pattern:** Client generates a UUID `Idempotency-Key` header per logical user action. Server stores `(idempotency_key, request_hash, response_status, response_body)` in the **same DB transaction** (or atomic Redis lock + DB table) with a TTL (e.g., 24h).
   - **Replay:** Same key + same payload → return cached response (`201 Created`). Same key + different payload → reject with `422 Unprocessable Entity` / `409 Conflict`.
3. **Pagination — Keyset (Cursor) vs Offset:**
   - `OFFSET 100000 LIMIT 20` forces the DB to scan and discard 100k rows ($O(N)$) and suffers from **row drift** (duplicates/skips) when rows are inserted mid-scroll.
   - **Keyset/Cursor pagination** (`WHERE (created_at, id) < (:ts, :id) ORDER BY created_at DESC, id DESC LIMIT 20`) uses a B-Tree index seek ($O(\log N)$) and stays consistent under concurrent writes.
4. **API Versioning Strategies:**
   - **URI Path (`/api/v1/orders`):** Explicit, cache-friendly, easy to route at API Gateway / ALB. Industry default for external/public APIs.
   - **Custom Header / Media Type (`Accept: application/vnd.commerce.v2+json`):** Pure REST, keeps URIs clean, harder to test in browsers/logs.
   - **Best Practice:** Prefer **additive, backward-compatible evolution** (new optional fields) over bumping major versions; only bump to `v2` for breaking semantic changes, and run `v1` + `v2` concurrently with a published deprecation header (`Deprecation`, `Sunset`).

### 2.2 gRPC & Protobuf Internals (East-West Internal RPC)
Why `order-service` → `inventory-service` often uses **gRPC** instead of REST/JSON:
- **HTTP/2 Transport:** Binary framing, **stream multiplexing** over a single TCP connection (no HTTP/1.1 head-of-line blocking), HPACK header compression, and native bidirectional streaming.
- **Protobuf Wire Format:** Encodes field **tag numbers** (`1`, `2`, `3`) + varints instead of repeating JSON field names on every message — typically **3–5x smaller payloads** and **5–10x faster serialization** with far lower GC pressure.
- **Built-in Deadlines:** Client attaches an absolute deadline (`withDeadlineAfter(300, MILLISECONDS)`) propagated over HTTP/2 `grpc-timeout` header so downstream services stop wasted work if the caller already timed out.

### 2.3 Contract Compatibility & Tolerant Reader
In microservices, **independent deployment requires backward AND forward compatibility** (because during a rolling deploy, `v1` and `v2` instances coexist):
- **Safe (Non-Breaking) Changes:** Adding an optional field (with sensible default), adding a new endpoint/RPC method, relaxing validation.
- **Breaking Changes:** Renaming/removing a field, changing a field's type or Protobuf field number, adding a new **required** request field, tightening validation.
- **Tolerant Reader Pattern:** Consumers ignore unknown fields (`@JsonIgnoreProperties(ignoreUnknown = true)` in Jackson; default behavior in Protobuf) and never fail on extra data.
- **Expand-and-Contract (Parallel Change):** To rename `totalAmount` → `grandTotal`: (1) **Expand** — emit both fields / accept either; (2) **Migrate** all consumers to `grandTotal`; (3) **Contract** — stop emitting and remove `totalAmount` in a later release.

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Modern Spring Boot 3.4 Declarative `RestClient` + Idempotency Key
Spring Boot 3.4 replaces legacy `RestTemplate` with fluent **`RestClient`** and declarative **`@HttpExchange`** interfaces (great with Java 21 Virtual Threads — no WebFlux needed):

```java
// Declarative HTTP Interface for order-service -> payment-service
@HttpExchange("/api/v1/payments")
public interface PaymentClient {

    @PostExchange("/charges")
    ChargeResponse charge(
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @RequestBody ChargeRequest request);
}

@Configuration
class HttpClientConfig {

    @Bean
    PaymentClient paymentClient(RestClient.Builder builder,
                                @Value("${clients.payment.base-url}") String baseUrl) {
        // Always set explicit connect + read timeouts; never rely on infinite defaults
        var requestFactory = new SimpleClientHttpRequestFactory();
        requestFactory.setConnectTimeout(Duration.ofMillis(500));
        requestFactory.setReadTimeout(Duration.ofSeconds(2));

        RestClient restClient = builder
                .baseUrl(baseUrl)
                .requestFactory(requestFactory)
                .defaultStatusHandler(HttpStatusCode::is5xxServerError, (req, res) -> {
                    throw new DownstreamUnavailableException("payment-service 5xx: " + res.getStatusCode());
                })
                .build();

        return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(restClient))
                .build()
                .createClient(PaymentClient.class);
    }
}
```

### 3.2 RFC 9457 `ProblemDetail` Error Handling (`@RestControllerAdvice`)

```java
@RestControllerAdvice
class OrderExceptionHandler {

    @ExceptionHandler(InsufficientStockException.class)
    ProblemDetail handleInsufficientStock(InsufficientStockException ex, HttpServletRequest req) {
        ProblemDetail problem = ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, ex.getMessage());
        problem.setType(URI.create("https://api.commerce.example/errors/insufficient-stock"));
        problem.setTitle("Insufficient Inventory");
        problem.setProperty("sku", ex.sku());
        problem.setProperty("requestedQty", ex.requestedQty());
        return problem;
    }
}
```

### 3.3 Protobuf Contract for Internal `order-service` → `inventory-service` gRPC Call

```protobuf
syntax = "proto3";
package commerce.inventory.v1;

service InventoryService {
  rpc ReserveStock (ReserveStockRequest) returns (ReserveStockResponse);
}

message ReserveStockRequest {
  string reservation_id = 1; // Idempotency key for safe retries
  string order_id = 2;
  repeated LineItem items = 3;
  // Never reuse removed field numbers; mark them reserved:
  reserved 4;
  reserved "legacy_warehouse_code";
}

message LineItem {
  string sku = 1;
  int32 quantity = 2;
}

message ReserveStockResponse {
  enum Status {
    STATUS_UNSPECIFIED = 0; // Always reserve 0 for unknown/default in proto3
    RESERVED = 1;
    INSUFFICIENT_STOCK = 2;
  }
  Status status = 1;
}
```

---

## 4. Trade-offs & Comparisons

### REST vs gRPC vs GraphQL

| Dimension | REST (HTTP/1.1 or 2 + JSON) | gRPC (HTTP/2 + Protobuf) | GraphQL (HTTP + JSON) |
|---|---|---|---|
| **Best Fit** | Public/external APIs, CRUD, browser & partner integrations | High-throughput internal east-west calls, polyglot services, streaming | BFF / mobile & web clients with varied UI data needs (avoids over/under-fetching) |
| **Payload & Performance** | Text JSON (human-readable, larger, higher CPU/GC) | Binary Protobuf (compact, very low latency & GC) | JSON; flexible queries can cause N+1 on backend without DataLoader |
| **Contract & Tooling** | OpenAPI 3.1 (optional unless enforced) | Strictly typed `.proto` schema + codegen | Strongly typed SDL schema + introspection |
| **HTTP Caching / CDN** | Native (`GET`, `ETag`, `Cache-Control`) | Not natively HTTP-cacheable (uses `POST`) | Hard at HTTP layer (typically `POST /graphql`); needs persisted queries |
| **Load Balancing** | Simple L7 HTTP LB | Needs **L7 HTTP/2-aware LB** (Envoy/ALB) or client-side LB — L4 sticks all RPCs to 1 pod! | Standard L7 HTTP LB |
| **Browser Support** | Native everywhere | Needs gRPC-Web / Envoy proxy | Native everywhere |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — L4 Load Balancing Breaks gRPC Scaling:**  
> gRPC multiplexes thousands of RPCs over a **single long-lived HTTP/2 TCP connection**. Behind a Kubernetes `ClusterIP` (L4 iptables/IPVS), all traffic from `order-service` pins to **one** `inventory-service` pod even if you scale to 10 pods. Fix: use an L7 HTTP/2-aware proxy (Envoy / Service Mesh / AWS ALB) or gRPC client-side load balancing with headless Kubernetes Services.

> **⚠️ Gotcha — Reusing Protobuf Field Numbers Silently Corrupts Data:**  
> Protobuf identifies fields on the wire by **tag number**, not name. Deleting field `4` and later assigning `4` to a new field causes old/new services to misinterpret bytes silently. Always add `reserved 4;` when retiring a field.

> **⚠️ Gotcha — Retrying Non-Idempotent `POST` Without an Idempotency Key:**  
> Network timeouts happen *after* the server commits just as often as before. Never enable automatic retries on `POST` endpoints unless the server enforces an `Idempotency-Key` (or natural unique business key like `(order_id, attempt_no)`).

> **⚠️ Gotcha — GraphQL Unbounded Query Depth (DoS Vector):**  
> Without query depth limits, complexity scoring, and persisted queries, a malicious or buggy client can craft deeply nested GraphQL queries that exhaust backend threads and DB connections.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Framing Protocol Selection (14 YoE Answer):**  
> *"We don't pick one protocol dogmatically. We expose **REST + OpenAPI** (or **GraphQL** as a BFF when mobile/web screens have divergent payloads) at the external edge for cacheability, debuggability, and partner ergonomics; we use **gRPC** for latency-sensitive, high-QPS internal east-west calls with strict `.proto` contracts and deadline propagation; and we use **Kafka events** for cross-domain side effects to avoid temporal coupling."*

> **🎯 Interview Tip — Handling Zero-Downtime API Changes:**  
> Always mention **Tolerant Reader** + **Expand-and-Contract** + **Consumer-Driven Contract Tests (Pact / Spring Cloud Contract)**. Explain that during a rolling Kubernetes deploy, `v1` and `v2` pods serve traffic simultaneously, so every schema change must be both backward- and forward-compatible across at least one release window.
