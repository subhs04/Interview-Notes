# 01 — `DispatcherServlet` & Request Lifecycle

> **Prerequisites:** `S-01` (Spring Core), `S-02` (Spring Boot)  
> **Pinned Stack:** Java 21 · Spring MVC 6.2.x · Spring Boot 3.4.x · Embedded Tomcat 10.1 (`jakarta.servlet.*`) · Jackson 2.18

---

## 1. Concept / Mental Model

Spring MVC is built around the **Front Controller** pattern: a single Jakarta `HttpServlet` called **`DispatcherServlet`** receives every HTTP request (after Servlet Filters run) and orchestrates a pluggable pipeline of specialized components—**never** doing routing, serialization, or error rendering itself.

```text
HTTP Request (POST /api/v1/orders)
   │
   ▼
Servlet Container (Tomcat) ──► Servlet Filter Chain (Security, CORS, MDC)
                                      │
                                      ▼
                            ┌───────────────────┐
                            │ DispatcherServlet │  (Front Controller)
                            └─────────┬─────────┘
        ┌─────────────────────────────┼─────────────────────────────┐
        │ 1. Find handler             │ 2. Execute handler          │ 3. On exception
        ▼                             ▼                             ▼
HandlerMapping               HandlerAdapter                HandlerExceptionResolver
(RequestMappingHandlerMapping)(RequestMappingHandlerAdapter)(ExceptionHandlerExceptionResolver)
  returns HandlerExecutionChain  ├── HandlerInterceptor.preHandle     │
  (Controller method +           ├── HandlerMethodArgumentResolver    ▼
   matching Interceptors)        ├── HttpMessageConverter (JSON→DTO) @RestControllerAdvice
                                 ├── OrderController.createOrder()   → RFC 7807 ProblemDetail
                                 ├── HttpMessageConverter (DTO→JSON)
                                 └── HandlerInterceptor.postHandle / afterCompletion
                                      │
                                      ▼
                            HTTP Response (201 Created + JSON)
```

---

## 2. How It Works (Internals)

### Step-by-Step Request Execution
1. **`HandlerMapping` (`RequestMappingHandlerMapping`):** Matches the HTTP method, URI template, headers, and `Content-Type`/`Accept` against pre-indexed `@RequestMapping` metadata built at startup. Returns a **`HandlerExecutionChain`** (the target `HandlerMethod` + all matching `HandlerInterceptor`s).
2. **`HandlerAdapter` (`RequestMappingHandlerAdapter`):** Decouples `DispatcherServlet` from how a handler is invoked (annotated `@Controller` vs functional `RouterFunction`).
3. **Argument Resolution & Deserialization:**
   - Runs `HandlerMethodArgumentResolver`s for `@PathVariable`, `@RequestParam`, `@RequestHeader`, `@AuthenticationPrincipal`, etc.
   - For `@RequestBody`, **`RequestResponseBodyMethodProcessor`** selects a matching **`HttpMessageConverter`** (typically `MappingJackson2HttpMessageConverter`) based on the request's `Content-Type` header (`application/json`) and invokes Jackson's `ObjectMapper` to deserialize JSON into your Java 21 `record`.
4. **Controller Invocation & Serialization:** Your `@RestController` returns a DTO (or `ResponseEntity<T>`). Because `@RestController = @Controller + @ResponseBody`, `DispatcherServlet` **skips `ViewResolver`** and uses `HttpMessageConverter` (matching the client's `Accept` header) to serialize the return value directly to the HTTP response stream.
5. **Exception Resolution:** Any exception thrown from the controller (or argument binding/validation) is caught by `DispatcherServlet` and handed to `HandlerExceptionResolver`s—specifically `ExceptionHandlerExceptionResolver`, which dispatches to your `@RestControllerAdvice`.

### Jackson (`ObjectMapper`) Internals & Production Defaults
Spring Boot auto-configures a single, **thread-safe** `ObjectMapper` bean (after configuration; never mutate it at runtime!):
- **Java 21 `record` support:** Works out of the box—canonical constructor parameters match JSON field names.
- **`JavaTimeModule`:** Auto-registered by Boot; serializes `Instant`/`OffsetDateTime` as ISO-8601 strings (`"2026-12-06T09:30:00Z"`), not numeric timestamps (`write-dates-as-timestamps: false`).
- **Unknown JSON properties:** Boot sets `FAIL_ON_UNKNOWN_PROPERTIES=false` by default (tolerant reader pattern—safe for forward-compatible API evolution).
- **Customizing safely:** Register a **`Jackson2ObjectMapperBuilderCustomizer`** bean instead of declaring a raw `new ObjectMapper()` bean (which wipes out all of Boot's auto-configured modules!).

### Content Negotiation
Spring selects the response representation (`application/json`, `application/xml`, `text/csv`) via the `Accept` HTTP header (standard REST). Path-extension negotiation (`/orders.json`) and suffix matching (`/orders/` == `/orders`) are **disabled by default in Spring 6 / Boot 3** for security and predictability.

---

## 3. Practical Code / Config Example

Configuring Jackson safely via `Jackson2ObjectMapperBuilderCustomizer` and a clean `@RestController` in our **Order Management** domain:

```yaml
# application.yml — Spring Boot 3.4 MVC & Jackson baseline
spring:
  jackson:
    default-property-inclusion: non_null        # Omit null fields to keep payloads lean
    deserialization:
      fail-on-unknown-properties: false         # Tolerant reader (default, explicit for clarity)
    serialization:
      write-dates-as-timestamps: false          # ISO-8601 dates
  mvc:
    problemdetails:
      enabled: true                             # Auto-render Spring MVC errors as RFC 7807 ProblemDetail
```

```java
// Safe way to customize Boot's ObjectMapper without losing auto-configured modules
@Configuration(proxyBeanMethods = false)
public class JacksonConfig {

    @Bean
    Jackson2ObjectMapperBuilderCustomizer strictMoneyCustomizer() {
        return builder -> builder
                // Prevent silent precision loss when deserializing floats into BigDecimal
                .featuresToEnable(DeserializationFeature.USE_BIG_DECIMAL_FOR_FLOATS);
    }
}

// Lean Java 21 DTO record (never expose JPA @Entity directly!)
public record OrderResponse(
        Long id,
        String orderNumber,
        String status,
        BigDecimal totalAmount,
        Instant createdAt
) {}
```

---

## 4. Trade-offs & Comparisons

### `@Controller` vs `@RestController`

| Aspect | `@Controller` | `@RestController` |
|--------|---------------|-------------------|
| **Composition** | Base stereotype | `@Controller` + `@ResponseBody` |
| **Return value handling** | Logical view name → `ViewResolver` (unless method has `@ResponseBody`) | Serialized directly via `HttpMessageConverter` (JSON/XML) |
| **Use case** | Server-rendered HTML (rare in microservice APIs) | All REST / JSON APIs |

### Returning Raw DTO vs `ResponseEntity<T>`

| Approach | When to Use |
|----------|-------------|
| **Raw DTO + `@ResponseStatus(HttpStatus.CREATED)`** | Simple endpoints with fixed status code and no dynamic headers |
| **`ResponseEntity<T>`** | When setting dynamic headers (`Location`, `ETag`, `Cache-Control`) or conditional status codes (`201 Created`, `304 Not Modified`, `202 Accepted`) |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Returning JPA `@Entity` Classes Directly from Controllers:**  
> Serializing a Hibernate `@Entity` triggers `LazyInitializationException` (with `open-in-view: false`), infinite recursion (`Order` → `Customer` → `orders` → `Order`), accidental N+1 queries (with `open-in-view: true`), and mass-assignment security vulnerabilities when used as `@RequestBody`. **Always map to dedicated `record` DTOs.**

> **⚠️ Gotcha 2 — Defining `@Bean ObjectMapper` Replaces Boot's Auto-Configured One:**  
> Writing `@Bean ObjectMapper objectMapper() { return new ObjectMapper(); }` triggers `@ConditionalOnMissingBean` and **destroys** Boot's `JavaTimeModule`, `ParameterNamesModule`, and `application.yml` Jackson settings. Always use `Jackson2ObjectMapperBuilderCustomizer`.

> **⚠️ Gotcha 3 — Spring 6 Trailing Slash Breaking Change:**  
> In Spring Boot 2.x, `/api/v1/orders` and `/api/v1/orders/` matched the same handler. In Spring Framework 6 / Boot 3, trailing slash matching is **removed by default**—`/api/v1/orders/` returns `404` unless explicitly mapped.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Summarizing `DispatcherServlet` Cleanly:**  
> *"Every HTTP request passes through the Servlet Filter chain first, then hits `DispatcherServlet`. It delegates to `HandlerMapping` to find the controller method and interceptors, `HandlerAdapter` to resolve arguments and run Jackson `HttpMessageConverter`s, executes the controller, and routes any thrown exception through `HandlerExceptionResolver` to `@RestControllerAdvice`."*

> **🎯 Interview Tip 2 — Why `ObjectMapper` Is Thread-Safe (With a Caveat):**  
> *"Jackson's `ObjectMapper` is thread-safe for concurrent reads and writes once configured, so Spring shares it as a singleton. Mutating its config at runtime breaks thread safety—so if an endpoint needs special serialization rules, I create a lightweight, immutable `ObjectReader` / `ObjectWriter` from it rather than mutating the shared mapper."*
