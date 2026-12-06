# Spring MVC & Web — Topic Roadmap

> **Folder:** `Spring/Spring MVC/`  
> **Tracker ID:** `S-03` (Spring MVC & Web — DispatcherServlet, Filters vs Interceptors, `@ControllerAdvice`, RestClient)  
> **Target Depth:** Senior / Staff Backend Engineer (14 YoE) — compact, production-grade refresher on Spring Web MVC 6.2, REST API engineering, synchronous HTTP clients, and slice testing.

---

## 1. Pinned Versions

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java** | 21 (LTS) | `record` for Request/Response DTOs |
| **Spring Framework / MVC** | 6.2.x | `RestClient`, `@HttpExchange`, RFC 7807 `ProblemDetail`, `MockMvcTester` |
| **Spring Boot** | 3.4.x | Embedded Tomcat 10.1 (`jakarta.servlet.*`) |
| **Jackson** | 2.18.x | JSON serialization (`ObjectMapper`) |
| **Jakarta Validation** | 3.0 / Hibernate Validator 8 | `jakarta.validation.*` |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- `DispatcherServlet` architecture & full HTTP request/response lifecycle (`HandlerMapping`, `HandlerAdapter`, `HttpMessageConverter`, `HandlerExceptionResolver`)
- Jackson serialization/deserialization internals & production gotchas (Java Time, records, `FAIL_ON_UNKNOWN_PROPERTIES`, streaming large payloads)
- Servlet `Filter` (`OncePerRequestFilter`) vs Spring `HandlerInterceptor` vs AOP: exact execution order & where cross-cutting concerns belong
- Custom `HandlerMethodArgumentResolver` & `ResponseBodyAdvice`
- REST API design in Spring MVC: binding annotations, Bean Validation (`@Valid` vs `@Validated`, groups, custom constraints), centralized error handling (`@RestControllerAdvice` + RFC 7807 `ProblemDetail`), API versioning, idempotency, pagination & ETags
- Modern HTTP clients: `RestClient` (fluent replacement for `RestTemplate`), `@HttpExchange` declarative clients, timeouts & connection pooling, `WebClient` comparison
- Slice testing with `@WebMvcTest` + `MockMvc` / `MockMvcTester`

### 🟡 Good-to-Have (Brief Coverage Only)
- Async servlet processing (`Callable`, `DeferredResult`, `SseEmitter`) — brief overview of when to use vs Virtual Threads
- Content negotiation & HATEOAS trade-offs

### ⛔ Explicitly Out of Scope
- Server-side view templates (JSP, Thymeleaf, Freemarker)
- Reactive Spring WebFlux / Netty internals *(covered in `S-08`)*
- Spring Security filter chain internals *(covered in `Spring/Spring Security/` — `S-05`)*
- GraphQL & gRPC implementation details *(covered conceptually in `MS-02`)*

---

## 3. Shared Domain Model

Reuses the **Order Management** REST API (`OrderController`) calling an external `PaymentGatewayClient`:

```text
HTTP Request ──▶ Servlet Filters (MDC / CorrelationId / Security)
                     │
                     ▼
              DispatcherServlet
                     │
                     ├──▶ HandlerInterceptor (Idempotency / Metrics)
                     ├──▶ HttpMessageConverter (Jackson ↔ CreateOrderRequest record)
                     ├──▶ OrderController (@Valid) ──▶ OrderService ──▶ PaymentGatewayClient (RestClient / @HttpExchange)
                     └──▶ GlobalExceptionHandler (@RestControllerAdvice → ProblemDetail RFC 7807)
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------|----------------|---------------|----------|--------|
| 01 | `notes/01-dispatcher-servlet-and-request-lifecycle.md` | `DispatcherServlet` end-to-end flow, `HandlerMapping`/`HandlerAdapter`, `HttpMessageConverter`, Jackson gotchas, content negotiation | `S-01`, `S-02` | 🔴 Must-Know | Drafted |
| 02 | `notes/02-filters-interceptors-and-argument-resolution.md` | `Filter` (`OncePerRequestFilter`) vs `HandlerInterceptor` vs AOP execution order, MDC/correlation IDs, `HandlerMethodArgumentResolver`, `ResponseBodyAdvice` | `01` | 🔴 Must-Know | Drafted |
| 03 | `notes/03-rest-api-design-validation-and-error-handling.md` | Binding, `@Valid` vs `@Validated`, `@RestControllerAdvice` & RFC 7807 `ProblemDetail`, versioning, idempotency, pagination, ETags | `01`, `02` | 🔴 Must-Know | Drafted |
| 04 | `notes/04-http-clients-and-testing-mvc.md` | `RestClient` vs `RestTemplate` vs `WebClient`, `@HttpExchange`, timeouts & connection pools, `@WebMvcTest` & `MockMvc` | `01`, `03` | 🔴 Must-Know | Drafted |
| 05 | `notes/05-patterns-and-interview-qa.md` | Production REST pitfalls (timeouts, payload limits, error leaks, thread starvation), senior interview Q&A | `01`–`04` | 🔴 Must-Know | Drafted |
