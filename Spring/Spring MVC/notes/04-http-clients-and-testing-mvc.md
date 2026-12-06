# 04 — HTTP Clients & Testing Spring MVC

> **Prerequisites:** [01 — `DispatcherServlet` & Request Lifecycle](01-dispatcher-servlet-and-request-lifecycle.md), [03 — REST API Design, Validation & Error Handling](03-rest-api-design-validation-and-error-handling.md)  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x · `RestClient` · `@HttpExchange` · `@WebMvcTest`

---

## 1. Concept / Mental Model

If you haven't coded in Spring for 2+ years, **HTTP clients are one of the biggest modern upgrades**:
- **`RestTemplate`** is in maintenance mode (verbose, awkward API).
- **`WebClient`** requires pulling in reactive Reactor/Netty (`spring-boot-starter-webflux`) just to call `.block()` in a servlet app.
- **`RestClient` (Spring 6.1 / Boot 3.2+):** The **modern, synchronous, fluent HTTP client** built directly into `spring-boot-starter-web`. Pairs seamlessly with **Java 21 Virtual Threads** and **`@HttpExchange`** declarative interfaces (Spring's native replacement for OpenFeign!).

```text
OrderService
   │  calls paymentClient.charge(req)
   ▼
@HttpExchange Interface (Dynamic Proxy)   ── OR ──   RestClient (Fluent API)
   │
   ▼
ClientHttpRequestFactory (Apache HttpClient 5 / Java HttpClient)
   ├── Connect Timeout (e.g., 2s)
   ├── Read Timeout    (e.g., 5s)   ◄── NEVER leave timeouts infinite!
   └── Connection Pool + Keep-Alive + Micrometer Tracing (auto-propagates traceparent!)
```

---

## 2. How It Works (Internals)

### `RestClient` & `RestClient.Builder`
- Spring Boot auto-configures a **prototype-scoped `RestClient.Builder`** pre-wired with:
  - Boot's `ObjectMapper` (`HttpMessageConverter`s)
  - Automatic **Micrometer metrics & OpenTelemetry trace propagation** (`traceparent` header injected automatically!)
  - Auto-detected HTTP client library (Apache HttpClient 5 → Jetty → Java 11+ `java.net.http.HttpClient` → `SimpleClientHttpRequestFactory`).
- **Always inject `RestClient.Builder`** rather than calling `RestClient.create()` directly—`RestClient.create()` skips Boot's observability and Jackson customizations!

### Declarative HTTP Interfaces (`@HttpExchange`)
- Define a plain Java interface annotated with `@HttpExchange`, `@GetExchange`, `@PostExchange`.
- `HttpServiceProxyFactory` generates a dynamic proxy backed by `RestClient`—giving you OpenFeign-like ergonomics with **zero** Spring Cloud / Feign dependency.

### Timeouts & Connection Pooling (Non-Negotiable in Production)
- **Never rely on default timeouts** (some factories default to infinite read timeout, causing thread starvation during downstream brownouts!).
- Configure **both** `connectTimeout` (TCP/TLS handshake, e.g., 1–2s) and `readTimeout` (response wait, e.g., 3–5s) via Boot 3.4's `ClientHttpRequestFactorySettings` / `ClientHttpRequestFactoryBuilder` (or Apache HttpClient 5 `PoolingHttpClientConnectionManager` for high-throughput connection pooling).

### MVC Slice Testing: `@WebMvcTest` + `MockMvc` / `MockMvcTester`
- **`@WebMvcTest(OrderController.class)`** starts **only** the web layer (`DispatcherServlet`, Jackson, Validation, `@RestControllerAdvice`, Filters/Interceptors, Security)—**no** JPA, DB, or full service graph. Boots in < 1 second.
- Mock `OrderService` with **`@MockitoBean`** *(replaces deprecated `@MockBean` in Spring Boot 3.4!)*.
- **Spring Framework 6.2 / Boot 3.4** also introduces **`MockMvcTester`**, an AssertJ-style fluent wrapper over `MockMvc` that reads much cleaner than nested Hamcrest matchers.

---

## 3. Practical Code / Config Example

Configuring `RestClient` with explicit timeouts + `@HttpExchange` + Boot 3.4 `@WebMvcTest`:

```java
// 1. Declarative HTTP Client Interface (replaces OpenFeign!)
@HttpExchange(url = "/v1/payments", accept = MediaType.APPLICATION_JSON_VALUE)
public interface PaymentGatewayClient {

    @PostExchange(contentType = MediaType.APPLICATION_JSON_VALUE)
    PaymentReceipt charge(@RequestBody ChargeRequest request);

    @GetExchange("/{paymentId}")
    PaymentReceipt getPayment(@PathVariable String paymentId);
}

// 2. Wiring RestClient with explicit timeouts + Boot's auto-configured Builder (preserves OTel tracing!)
@Configuration(proxyBeanMethods = false)
public class PaymentClientConfig {

    @Bean
    PaymentGatewayClient paymentGatewayClient(
            RestClient.Builder builder,
            OrderServiceProperties props) {

        var factorySettings = ClientHttpRequestFactorySettings.defaults()
                .withConnectTimeout(Duration.ofSeconds(2))
                .withReadTimeout(props.paymentTimeout());

        RestClient restClient = builder
                .baseUrl(props.paymentGatewayUrl())
                .requestFactory(ClientHttpRequestFactoryBuilder.detect().build(factorySettings))
                .defaultStatusHandler(HttpStatusCode::is5xxServerError, (req, res) -> {
                    throw new PaymentGatewayUnavailableException("Gateway returned " + res.getStatusCode());
                })
                .build();

        return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(restClient))
                .build()
                .createClient(PaymentGatewayClient.class);
    }
}
```

```java
// 3. Fast MVC Slice Test (Spring Boot 3.4: @MockitoBean + MockMvcTester)
@WebMvcTest(OrderController.class)
class OrderControllerTest {

    @Autowired
    MockMvcTester mvc; // Boot 3.4 AssertJ-fluent MockMvc

    @MockitoBean       // Replaces deprecated @MockBean in Spring Boot 3.4
    OrderService orderService;

    @Test
    void returns400ProblemDetailWhenItemsEmpty() {
        assertThat(mvc.post().uri("/api/v1/orders")
                .contentType(MediaType.APPLICATION_JSON)
                .header("Idempotency-Key", "idem-123")
                .content("""
                        {"customerId": 1, "items": []}
                        """))
                .hasStatus(HttpStatus.BAD_REQUEST)
                .bodyJson()
                .extractingPath("$.title").isEqualTo("Invalid Request");
    }
}
```

---

## 4. Trade-offs & Comparisons

### `RestClient` vs `RestTemplate` vs `WebClient` vs `@HttpExchange`

| Client | Programming Model | Extra Dependency? | Status in Boot 3.4 | Best Fit |
|--------|-------------------|-------------------|--------------------|----------|
| **`RestClient`** | Synchronous, fluent | None (`starter-web`) | **Recommended default** | Servlet MVC apps (especially with Java 21 Virtual Threads) |
| **`@HttpExchange`** | Declarative interface | None (`starter-web`) | **Recommended for typed APIs** | Clean service-to-service clients (replaces OpenFeign) |
| **`WebClient`** | Reactive (`Mono`/`Flux`) | `starter-webflux` | Active (Reactive) | True non-blocking WebFlux apps or streaming SSE |
| **`RestTemplate`** | Synchronous, template | None (`starter-web`) | Maintenance mode | Legacy codebases only |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Using `RestClient.create()` Instead of Injecting `RestClient.Builder`:**  
> `RestClient.create()` creates a bare client without Spring Boot's `ObservationRegistry`—so **distributed tracing (`traceparent` headers) and HTTP client metrics silently disappear** on outbound calls!

> **⚠️ Gotcha 2 — Missing Timeouts Causing Cascading Thread Starvation:**  
> If `PaymentGateway` hangs and your `RestClient` has no `readTimeout`, every Tomcat worker thread blocks indefinitely waiting on sockets—exhausting `server.tomcat.threads.max` (200) and taking down *unrelated* endpoints like `/health` or `GET /orders`. Always set connect + read timeouts and wrap calls with Resilience4j Circuit Breaker / Bulkhead.

> **⚠️ Gotcha 3 — `SimpleClientHttpRequestFactory` (`HttpURLConnection`) Does Not Support `PATCH` or Proper Pooling:**  
> If neither Apache HttpClient 5 nor Java 11 `HttpClient` is configured, `SimpleClientHttpRequestFactory` lacks connection pooling and fails on HTTP `PATCH`. Include `org.apache.httpcomponents.client5:httpclient5` (or use `JdkClientHttpRequestFactory`) in production.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Modernizing Outbound HTTP in Boot 3.4:**  
> *"In Spring Boot 3.4, I use `RestClient` (backed by Apache HttpClient 5 or JDK `HttpClient`) and `@HttpExchange` interfaces instead of `RestTemplate`, `WebClient.block()`, or OpenFeign. I always build from Boot's injected `RestClient.Builder` so Micrometer metrics and OpenTelemetry trace propagation work automatically, and I always enforce explicit connect and read timeouts."*

> **🎯 Interview Tip 2 — Why `@WebMvcTest` Beats `@SpringBootTest` for Controller Tests:**  
> *"`@WebMvcTest` slices just the web layer—validating routing, Jackson serialization, `@Valid` rules, `@RestControllerAdvice` `ProblemDetail` mapping, and security rules in under a second without spinning up PostgreSQL or Hibernate. I reserve `@SpringBootTest` + Testcontainers for end-to-end happy/failure path integration tests."*
