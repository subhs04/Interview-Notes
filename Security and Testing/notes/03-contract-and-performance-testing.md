# 03 — Contract Testing & Performance / Load Testing (Pact, k6 & Bottleneck Analysis)

> **Tracker ID:** `ST-03`  
> **Prerequisites:** `02` (`ST-02` — Backend Testing Strategy)  
> **Pinned Stack:** Pact 4.6.x · Pact Broker (`can-i-deploy`) · Spring Cloud Contract · k6 (JS) · Apache JMeter · Java 21 · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Unit and single-service Testcontainers tests (`ST-02`) prove `order-service` works **against its own assumptions** (WireMock stubs and local event DTOs). They do **not** answer two critical production questions:

1. **Integration Drift Across Independent Teams (Contract Testing):** If `inventory-service` renames `reservedQuantity` → `qty` or changes a Kafka `OrderCreatedEvent` field, how do we catch the breaking change in **CI in seconds**, without maintaining a fragile, multi-team E2E staging cluster?
2. **Behavior Under Real Concurrency & Saturation (Performance Testing):** A checkout endpoint passing at 1 RPS in Testcontainers can collapse at 500 RPS due to **HikariCP exhaustion**, **GC pauses**, **DB lock contention**, or **downstream thread starvation**.

> **Core Mental Model:** **Contract testing replaces expensive cross-team E2E environments for schema/API compatibility; Load testing validates non-functional SLOs (`p95`/`p99`, error rate, saturation knees) using an open-arrival model that avoids Coordinated Omission.**

---

## 2. How It Works (Internals & Architecture)

### 2.1 Consumer-Driven Contract Testing (CDCT) with Pact 4.6

In a traditional E2E environment, 10 microservices must all be deployed together at compatible versions—one broken service blocks every team's pipeline. **Pact** flips this into an asynchronous, decoupled CI handshake mediated by the **Pact Broker**:

```text
  [order-service] (Consumer)                            [inventory-service] (Provider)
         │                                                             │
  1. Runs unit test vs Pact Mock Server                         4. Downloads Pact JSON
     (POST /reservations -> 201)                                   from Pact Broker
         │                                                             │
         ▼                                                      5. Replays interactions
  2. Generates Pact JSON file                                      against real Provider
         │                                                         (+ @State setup)
         ▼                                                             │
  3. Publishes Pact ──► ┌──────────────────────────┐ ◄── 6. Publishes ─┘
     (git SHA + branch) │       Pact Broker        │     Verification Result
                        │  Matrix: Consumer x      │
                        │  Provider x Environment  │
                        └────────────┬─────────────┘
                                     │
                 7. CI Gate: `pact-broker can-i-deploy --to-environment prod`
                    (Blocks deploy if verified Consumer/Provider matrix fails!)
```

#### Two Modes of Pact
1. **HTTP / Synchronous Pact:** Consumer (`order-service`) defines request + expected minimal response (using **flexible matchers** like `stringType`, `uuid`, `integer` instead of brittle hardcoded values) → Pact Mock Server verifies consumer client code → Provider (`inventory-service`) replays the request against `@WebMvcTest` or `@SpringBootTest` with `@State("SKU sku-1 has 10 units in stock")` setup callbacks.
2. **Asynchronous Message Pact (Kafka / SQS):** There is no HTTP request/response. Consumer (`inventory-service`) defines the expected `OrderCreatedEvent` JSON payload and metadata → Provider (`order-service`) invokes its actual event-serializer/producer method (`@PactVerifyProvider`) and Pact verifies the serialized Kafka payload matches what every consumer expects.

#### Why `can-i-deploy` Matters
Publishing a Pact isn't enough—you need to know if `order-service@sha-abc` is compatible with **what is currently running in `prod`** for `inventory-service` (not just `inventory-service@main`). `pact-broker can-i-deploy` queries the verification matrix and prevents deploying a consumer ahead of its provider (or breaking an older still-deployed consumer).

---

### 2.2 Performance Testing Types

| Test Type | Traffic Shape | Duration | Primary Goal | What It Catches in Checkout API |
|-----------|--------------|----------|--------------|---------------------------------|
| **Load Test** | Ramp to expected peak (e.g., 300 RPS), hold steady | 15–30 min | Validate SLOs (`p95 < 200ms`, `p99 < 500ms`, err < 0.1%) at expected peak | Missing DB indexes, slow serialization, N+1 queries |
| **Stress Test** | Step-up load past peak (300 → 600 → 1200 RPS) until failure | 20–45 min | Find **breaking point**, knee of latency curve, & graceful degradation | Thread pool saturation, cascading timeouts, missing circuit breakers |
| **Spike Test** | Sudden 5x–10x burst (50 → 1000 RPS in seconds) | 5–15 min | Verify autoscaling lag, connection pool burst, rate limiters | Cold JVM JIT/warmup, HPA slow scale-up, HikariCP timeouts |
| **Soak (Endurance) Test** | Moderate steady load (e.g., 70% peak) | 4–24 hours | Detect slow resource leaks & cumulative degradation | Memory leaks, unclosed HTTP/DB connections, disk/log growth, GC fragmentation |

---

### 2.3 The Coordinated Omission Trap (Closed vs Open Load Models)

**Coordinated Omission** (coined by Gil Tene) is the #1 bug in naive load testing:

- **Closed Model (Default in JMeter Thread Groups & simple k6 `vus` loops):**  
  A fixed pool of 50 Virtual Users sends a request, **waits for the response**, sleeps 1s, and sends the next request.
  - **The Bug:** Suppose `order-service` freezes for **10 seconds** during a Stop-The-World GC pause or PostgreSQL lock. All 50 VUs pause and send **zero new requests** during those 10 seconds! Only 50 requests record the 10s delay instead of the 500 real users who would have piled up in the queue—artificially making `p99` look clean when the service actually stalled!
- **Open Model (k6 `constant-arrival-rate` / `ramping-arrival-rate`):**  
  Requests arrive at a fixed **target RPS** regardless of whether previous requests have finished. If the server stalls for 10s, requests queue up (or time out/drop), exposing true queueing delay and realistic `p99`/`p99.9` tail latency.

```text
  Closed Model (Fixed VUs) — Hides stalls!
  Req1 ──[10s GC Stall]──► Resp1   (VU waited; 0 requests sent during stall!)

  Open Model (Constant Arrival Rate = 100 RPS) — Exposes reality!
  t=0s: 100 reqs ─┐
  t=1s: 100 reqs ─┼──► [10s Stall] ──► 1,000 queued requests, timeouts, true p99 spike!
  t=2s: 100 reqs ─┘
```

---

### 2.4 Diagnosing Bottlenecks: Throughput, p99, Saturation & GC Pauses

Use **Little's Law** to sanity-check concurrency and queueing:
$$L = \lambda \times W$$
*(Concurrent in-flight requests $L$ = Arrival Rate $\lambda$ × Average Response Time $W$.)*  
Example: At $\lambda = 500\text{ RPS}$ and $W = 0.04\text{s}$ ($40\text{ ms}$), $L = 20$ concurrent requests. If a downstream PSP slows down to $W = 2\text{s}$, $L$ jumps to **1,000 concurrent requests**—instantly exhausting a 200-thread Tomcat pool or 20-connection HikariCP pool unless timeouts and bulkheads trip first!

**Key Signals to Correlate (App Metrics + JVM + DB):**
1. **Throughput plateaus while CPU stays low (~20%) & `p99` spikes:** Lock or pool contention! Check `hikaricp.connections.pending` (waiting for DB connections), PostgreSQL `pg_stat_activity` (`wait_event_type = Lock`), or Java 21 **virtual thread pinning** (`synchronized` block around I/O).
2. **Periodic sawtooth `p99`/`p99.9` spikes every few minutes:** JVM GC pauses (`jvm.gc.pause`) or HikariCP `maxLifetime` simultaneous connection churn. Switch to ZGC (`-XX:+UseZGC -XX:+ZGenerational`) or tune G1GC pause targets (`-XX:MaxGCPauseMillis=100`).
3. **CPU 100% + rising `p95`:** Compute saturation (JSON serialization, bcrypt/JWT crypto, regex, or tight retry loops). Scale horizontally or optimize hot paths.

---

## 3. Practical Code Examples

### 3.1 Pact 4.6 Consumer Test (`order-service` calling `inventory-service`)

```java
@ExtendWith(PactConsumerTestExt.class)
@PactTestFor(providerName = "inventory-service", pactVersion = PactSpecVersion.V4)
class InventoryClientPactConsumerTest {

    @Pact(consumer = "order-service")
    V4Pact reserveInventoryPact(PactDslWithProvider builder) {
        return builder
            .given("SKU 11111111-1111-1111-1111-111111111111 has 10 units available")
            .uponReceiving("a valid inventory reservation request")
                .path("/api/v1/reservations")
                .method("POST")
                .headers("Content-Type", "application/json")
                .body(new PactDslJsonBody()
                    .uuid("orderId")
                    .uuid("skuId", UUID.fromString("11111111-1111-1111-1111-111111111111"))
                    .integerType("quantity", 2))
            .willRespondWith()
                .status(201)
                .headers(Map.of("Content-Type", "application/json"))
                .body(new PactDslJsonBody()
                    .uuid("reservationId")
                    .stringValue("status", "RESERVED"))
            .toPact(V4Pact.class);
    }

    @Test
    @PactTestFor(pactMethod = "reserveInventoryPact")
    void reservesInventoryViaRealClient(MockServer mockServer) {
        // Test the REAL Spring RestClient + Jackson DTOs against Pact's mock server
        InventoryClient client = new InventoryClient(RestClient.create(mockServer.getUrl()));
        ReservationResponse response = client.reserve(
            UUID.randomUUID(), UUID.fromString("11111111-1111-1111-1111-111111111111"), 2);

        assertThat(response.status()).isEqualTo("RESERVED");
    }
}
```

### 3.2 Pact 4.6 Provider Verification (`inventory-service`)

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Provider("inventory-service")
@PactBroker(url = "${PACT_BROKER_URL}")
class InventoryPactProviderVerificationTest {

    @LocalServerPort int port;
    @MockitoBean InventoryRepository inventoryRepository; // Or real Testcontainers DB

    @BeforeEach
    void setTarget(PactVerificationContext context) {
        context.setTarget(new HttpTestTarget("localhost", port));
    }

    @State("SKU 11111111-1111-1111-1111-111111111111 has 10 units available")
    void setupStock() {
        when(inventoryRepository.findAvailableQty(any())).thenReturn(Optional.of(10));
    }

    @TestTemplate
    @ExtendWith(PactVerificationInvocationContextProvider.class)
    void verifyPact(PactVerificationContext context) {
        context.verifyInteraction();
    }
}
```

### 3.3 k6 Open-Model Load & SLO Threshold Script (`checkout-load.js`)

```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { uuidv4 } from 'https://jslib.k6.io/k6-utils/1.4.0/index.js';

export const options = {
  scenarios: {
    // Open model (arrival-rate) avoids Coordinated Omission!
    checkout_load: {
      executor: 'ramping-arrival-rate',
      startRate: 20,
      timeUnit: '1s',
      preAllocatedVUs: 50,
      maxVUs: 400,
      stages: [
        { target: 200, duration: '2m' },  // Ramp up to 200 RPS
        { target: 200, duration: '10m' }, // Steady state load
        { target: 0, duration: '1m' },    // Ramp down
      ],
    },
  },
  thresholds: {
    http_req_failed: ['rate<0.005'],        // < 0.5% errors
    http_req_duration: ['p(95)<200', 'p(99)<450'], // Fail CI if SLO regresses
  },
};

export default function () {
  const payload = JSON.stringify({
    items: [{ skuId: '11111111-1111-1111-1111-111111111111', quantity: 1 }],
    idempotencyKey: uuidv4(), // Unique per request so we don't hit cached idempotency fast-path!
  });

  const res = http.post(`${__ENV.BASE_URL}/api/v1/orders`, payload, {
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${__ENV.ACCESS_TOKEN}`,
    },
    timeout: '3s',
  });

  check(res, {
    'status is 201': (r) => r.status === 201,
  });
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Contract Testing Tools Comparison

| Dimension | **Pact (4.6)** | **Spring Cloud Contract** | **OpenAPI Spec Validation** |
|-----------|----------------|---------------------------|-----------------------------|
| **Direction** | **Consumer-Driven** (consumers dictate what they actually use) | **Provider-Driven** (usually) or Consumer PRs | Provider-Driven static schema |
| **Polyglot Support** | **High** (Java, Go, JS/TS, Python, .NET) | JVM-centric (Java/Spring) | Language-agnostic |
| **Async Events (Kafka/SQS)** | ✅ Message Pact | ✅ Messaging stubs | Limited (needs AsyncAPI) |
| **Deployment Matrix Gate** | ✅ Built-in **`can-i-deploy`** via Pact Broker | Manual / CI artifact versioning | ❌ No runtime compatibility matrix |
| **Best Fit** | Polyglot microservices & independent release cadences | Homogeneous Spring Cloud teams | Public external REST APIs |

### 4.2 Load Testing Tools: k6 vs Apache JMeter

| Dimension | **k6 (Grafana)** | **Apache JMeter** |
|-----------|------------------|-------------------|
| **Authoring Model** | Version-controlled **JavaScript ES modules** (Git/PR friendly) | XML `.jmx` files edited via GUI (hard to diff in PRs) |
| **Runtime & Efficiency** | Single **Go binary**; low CPU/RAM per thousand VUs | **JVM-based**; heavy memory per thread (needs distributed nodes sooner) |
| **Open-Model Arrival Rate** | Built-in (`constant-arrival-rate` / `ramping-arrival-rate`) | Requires plugins (Concurrency / Throughput Shaping Timer) |
| **CI/CD & Observability** | Native `thresholds` exit codes + Prometheus/OTel export | Good via Taurus/CLI, clunkier threshold gating |
| **Protocol Breadth** | HTTP/1.1/2, WebSockets, gRPC, GraphQL | Broadest legacy protocols (JMS, JDBC, FTP, SOAP, LDAP) |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Testing Contract Compliance Against Provider `Stub` Instead of Real Provider:**  
> In Pact, the **Consumer** tests against a mock server, which is right—but the **Provider** verification MUST run against the real provider controller/serialization logic. Also keep consumer assertions loose (`stringType`, `integerType`) rather than asserting exact fields the consumer doesn't even read—otherwise harmless provider additions break consumer pacts.

> **⚠️ Gotcha 2 — Load Testing with Identical Payloads or Warmed-Up Cache Hits Only:**  
> Reusing the same `idempotencyKey` or querying the same `orderId` turns a checkout load test into a Redis/L1 cache hit test, yielding fake 5 ms `p99`s while real writes, index updates, and lock contention go untested. Always parameterize unique IDs/SKUs and realistic distributions (Zipfian for hot SKUs).

> **⚠️ Gotcha 3 — Ignoring Response Body Assertions (`200 OK` Trap):**  
> Some gateways or fallback handlers return `200 OK` with an empty or error payload, or load generators run out of test data and silently test validation `400`s at 5,000 RPS. Always `check()` both status codes AND key response fields, and fail the test on `http_req_failed`.

> **⚠️ Gotcha 4 — Running Load Tests Against Shared/Unisolated Environments or Undersized Load Generators:**  
> A single laptop or tiny CI runner hitting NAT/ephemeral-port limits (`TIME_WAIT` exhaustion at ~28k ports) becomes the bottleneck itself. Monitor **load generator CPU/network** alongside the SUT (System Under Test).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explain Why Pact Beats Staging E2E for Microservices:**  
> *"Shared E2E staging environments fail as microservice count grows—one unstable team blocks everyone's deploys. Consumer-Driven Contracts with Pact + `can-i-deploy` let `order-service` and `inventory-service` verify HTTP and Kafka event compatibility independently in CI in seconds, guaranteeing safe independent deployments."*

> **🎯 Interview Tip 2 — Impress With Coordinated Omission & Little's Law:**  
> *"Default closed-loop VU tests suffer from Coordinated Omission—if the JVM freezes for a 5-second GC pause, VUs stop sending requests and hide the outage in p99 metrics. We use k6's `ramping-arrival-rate` open model, watch Little's Law ($L = \lambda W$) against HikariCP and Tomcat thread pools, and gate CI/staging releases on p95/p99 and error-rate thresholds."*

> **🎯 Interview Tip 3 — Connect Load Testing to Production Guardrails:**  
> *"A load test isn't just to see how fast the service is—it's how we calibrate HikariCP pool size, downstream PSP timeouts, Resilience4j circuit breakers, and HPA scale-out thresholds before Black Friday traffic hits."*
