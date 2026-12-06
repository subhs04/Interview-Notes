# 05 — Spring MVC Patterns & Interview Q&A

> **Prerequisites:** [01](01-dispatcher-servlet-and-request-lifecycle.md)–[04](04-http-clients-and-testing-mvc.md)  
> **Pinned Stack:** Java 21 · Spring MVC 6.2.x · Spring Boot 3.4.x

---

## 1. Production Pitfalls & Debugging Playbook

| Production Failure | Root Cause | Fix / Prevention |
|--------------------|------------|------------------|
| Entire service hangs when one downstream API slows down | Missing `readTimeout` on `RestClient` exhausting Tomcat's 200 worker threads | Enforce strict `connectTimeout` + `readTimeout` + Resilience4j Circuit Breaker / Bulkhead |
| Random `LazyInitializationException` or infinite JSON recursion | Returning JPA `@Entity` directly from `@RestController` | Map to dedicated Java 21 `record` DTOs; set `spring.jpa.open-in-view=false` |
| `HttpMessageNotReadableException: Required request body is missing` | Logging/HMAC Servlet `Filter` consumed `request.getInputStream()` | Wrap request in a caching wrapper before `chain.doFilter()` |
| Custom `Filter` runs **twice** per request | Annotated with `@Component` **and** registered via `FilterRegistrationBean` or Spring Security | Omit `@Component` or set `registration.setEnabled(false)` |
| Customer A's `correlationId` appears in Customer B's logs | `MDC.put(...)` in `Filter` without `MDC.remove(...)` in `finally` | Always clean up `MDC` / `ThreadLocal` in `finally` block |
| OOM under huge request/response payloads | Unbounded `?size=1000000` or buffering multi-MB uploads in memory | Cap `spring.data.web.pageable.max-page-size`, enforce `max-http-request-header-size` / `max-file-size`, stream large files (`StreamingResponseBody`) |
| `404` after upgrading from Spring Boot 2 to Boot 3 | Trailing slash matching (`/orders/`) removed in Spring 6 | Update clients to canonical paths or add explicit redirect filter |

---

## 2. Top Senior-Level Interview Q&A

### Q1. Walk me through how a `POST /api/v1/orders` JSON request is processed end-to-end in Spring MVC.
**Answer:**  
1. Tomcat accepts the connection and invokes the **Servlet Filter chain** (MDC correlation ID, CORS, Spring Security).
2. `DispatcherServlet` asks `RequestMappingHandlerMapping` for the matching `HandlerExecutionChain` (`OrderController.createOrder` + matching `HandlerInterceptor`s).
3. `RequestMappingHandlerAdapter` runs `HandlerInterceptor.preHandle()`, then resolves method arguments—using `MappingJackson2HttpMessageConverter` (backed by Jackson's singleton `ObjectMapper`) to deserialize the JSON body into `CreateOrderRequest`.
4. `@Valid` triggers Jakarta Bean Validation; violations throw `MethodArgumentNotValidException` before the controller body runs.
5. `OrderController` delegates to `OrderService` and returns `ResponseEntity<OrderResponse>` (`201 Created` + `Location`).
6. `HttpMessageConverter` serializes `OrderResponse` to JSON, `afterCompletion()` runs, and the Filter chain's `finally` blocks clean up `MDC` and `SecurityContext`. Any exception inside `DispatcherServlet` is caught by `ExceptionHandlerExceptionResolver` and mapped to RFC 7807 `ProblemDetail` via `@RestControllerAdvice`.

---

### Q2. When do you use a Servlet `Filter` vs a Spring `HandlerInterceptor` vs Spring AOP?
**Answer:**  
- **Servlet `Filter` (`OncePerRequestFilter`):** Runs *outside* `DispatcherServlet` with raw HTTP streams and headers. Best for Security, CORS, MDC correlation IDs, request/response stream wrapping, and rate limiting.
- **`HandlerInterceptor`:** Runs *inside* `DispatcherServlet` after handler matching, so it sees the `HandlerMethod` and its custom annotations (e.g., `@Idempotent`), and exceptions are handled by `@RestControllerAdvice`.
- **Spring AOP (`@Aspect`):** Runs at Java method invocation with full access to deserialized arguments and return values—best for domain auditing, `@Transactional`, caching, and retries.

---

### Q3. Why shouldn't you use `@Bean ObjectMapper` directly in Spring Boot, and is `ObjectMapper` thread-safe?
**Answer:**  
Declaring `@Bean ObjectMapper` disables Spring Boot's `JacksonAutoConfiguration` (`@ConditionalOnMissingBean`), silently losing `JavaTimeModule`, `ParameterNamesModule`, and `spring.jackson.*` properties. Instead, declare a `Jackson2ObjectMapperBuilderCustomizer` bean.  
`ObjectMapper` **is** thread-safe for concurrent serialization/deserialization *after* configuration—never mutate its config per request; create lightweight immutable `ObjectWriter`/`ObjectReader` instances if custom settings are needed.

---

### Q4. How do you design idempotent `POST` endpoints and prevent lost updates on `PUT`/`PATCH`?
**Answer:**  
- **Idempotent `POST`:** Require an `Idempotency-Key` header (UUID). Record the key + payload hash + response in the DB (with a unique constraint) in the same transaction as the order creation. Retries with the same key return the saved response; same key with a different payload returns `409`/`422`.
- **Lost-update prevention on `PUT`/`PATCH`:** Return an `ETag` header derived from the entity's `@Version` on `GET`. Clients send `If-Match: "<version>"` on updates; if the version no longer matches, return **`412 Precondition Failed`** (or `409 Conflict`).

---

### Q5. In Spring Boot 3.4, why choose `RestClient` + `@HttpExchange` over `RestTemplate` or `WebClient`?
**Answer:**  
`RestTemplate` is in maintenance mode with a clunky API, and `WebClient` forces pulling in Reactor/Netty (`spring-boot-starter-webflux`) only to call `.block()` in servlet apps. `RestClient` gives a clean fluent API natively in `spring-boot-starter-web`, pairs naturally with Java 21 Virtual Threads, preserves Boot's Micrometer/OTel tracing when built from `RestClient.Builder`, and powers `@HttpExchange` declarative interfaces without needing OpenFeign.

---

### Q6. What happens if an endpoint needs to return a 500 MB CSV export—how do you prevent OOM in Spring MVC?
**Answer:**  
Never build a `List<OrderResponse>` or `byte[]` in memory. Return a **`StreamingResponseBody`** (which writes directly to the HTTP `OutputStream` on an async task executor) backed by a database cursor/keyset pagination (`Stream<Order>` or chunked reads), flushing rows incrementally so heap usage stays constant regardless of export size.

---

## 3. Quick Revision Checklist

- [ ] Can trace a request through Filter → `DispatcherServlet` → `HandlerMapping` → `HandlerAdapter` → `HttpMessageConverter` → Controller → `@RestControllerAdvice`.
- [ ] Can explain `OncePerRequestFilter` vs `HandlerInterceptor` vs AOP (and why Filter exceptions bypass `@RestControllerAdvice`).
- [ ] Can explain `@Valid` (nested cascade) vs `@Validated` (groups & method params) and RFC 7807 `ProblemDetail`.
- [ ] Can explain `RestClient.Builder` (auto-tracing!), `@HttpExchange`, and mandatory connect/read timeouts.
- [ ] Know Boot 3.4 test updates: `@WebMvcTest` + `@MockitoBean` (replaces `@MockBean`) + `MockMvcTester`.
