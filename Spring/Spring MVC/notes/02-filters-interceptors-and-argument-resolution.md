# 02 — Filters, Interceptors & Argument Resolution

> **Prerequisites:** [01 — `DispatcherServlet` & Request Lifecycle](01-dispatcher-servlet-and-request-lifecycle.md)  
> **Pinned Stack:** Java 21 · Spring MVC 6.2.x · Spring Boot 3.4.x · Jakarta Servlet 6.0

---

## 1. Concept / Mental Model

A common interview question—and real-world architectural mistake—is putting cross-cutting web logic in the **wrong layer**. Spring MVC gives you **four concentric extension points** around a controller method, each seeing progressively richer Spring context:

```text
Incoming HTTP Request
  │
  ▼
1. Servlet Filter (OncePerRequestFilter)         ◄── Outside DispatcherServlet!
   │  Sees: raw HttpServletRequest/Response           Ideal for: Security, CORS, MDC/CorrelationId,
   │  Can wrap/mutate request/response streams         compression, raw body caching, rate limiting
   ▼
  DispatcherServlet
   │
   ▼
2. HandlerInterceptor.preHandle()                ◄── Inside Spring MVC!
   │  Sees: resolved HandlerMethod (annotations!)     Ideal for: AuthZ checks on custom annotations,
   │  Cannot wrap raw request body easily              idempotency-key enforcement, tenant context
   ▼
3. HandlerMethodArgumentResolver /               ◄── Binding layer!
   RequestBodyAdvice / ResponseBodyAdvice             Ideal for: Injecting CurrentUser/TenantId DTO,
   │                                                   wrapping/signing JSON response envelopes
   ▼
4. Spring AOP (@Aspect on Controller/Service)    ◄── Pure Java method invocation!
   │  Sees: deserialized Java arguments & return val   Ideal for: Domain auditing, @Transactional,
   ▼                                                   method-level metrics & retries
  OrderController.createOrder()
```

---

## 2. How It Works (Internals)

### Servlet `Filter` & `OncePerRequestFilter`
- Part of the **Jakarta Servlet spec** (`jakarta.servlet.Filter`), executed by Tomcat **before** `DispatcherServlet`.
- **Why extend `OncePerRequestFilter`?** During internal forwards (`FORWARD`), error dispatches (`/error`), or async dispatches (`ASYNC`), a plain `Filter` can execute **twice** on the same request. `OncePerRequestFilter` guarantees single execution per request thread.
- **MDC (Correlation ID) cleanup:** Always put `MDC.clear()` (or `MDC.remove(...)`) in a `finally` block inside a `Filter`. Tomcat reuses worker threads—forgetting cleanup leaks one customer's `correlationId` into the next customer's logs!
- **Ordering:** Register with `@Order(Ordered.HIGHEST_PRECEDENCE)` or via `FilterRegistrationBean<T>` (recommended when you want explicit URL patterns and order without auto-registering twice).

### `HandlerInterceptor`
- Part of **Spring MVC** (`org.springframework.web.servlet.HandlerInterceptor`).
- Three callbacks:
  1. `preHandle(req, res, handler)`: Runs *before* the controller. `handler` is a `HandlerMethod`, so you can inspect controller annotations (e.g., `@Idempotent`). Return `false` to short-circuit.
  2. `postHandle(req, res, handler, modelAndView)`: Runs *after* the controller returns, **skipped if the controller throws an exception** (and for `@RestController`, response body is already committed!).
  3. `afterCompletion(req, res, handler, ex)`: Always runs (like `finally`) after response rendering—safe for cleanup.
- **Note:** Exceptions thrown in a `Filter` are **not** caught by `@RestControllerAdvice` (because `DispatcherServlet` hasn't run yet!); exceptions thrown in a `HandlerInterceptor` **are** caught by `@RestControllerAdvice`.

### `HandlerMethodArgumentResolver` & `ResponseBodyAdvice`
- **`HandlerMethodArgumentResolver`:** Cleanly injects custom parameters into any controller method (e.g., `@CurrentTenant TenantContext tenant` resolved from headers/JWT) without cluttering every controller with `HttpServletRequest`.
- **`ResponseBodyAdvice<T>`:** Intercepts `@ResponseBody` / `ResponseEntity` right *before* Jackson serializes it (e.g., adding a standard header, computing a response HMAC signature, or masking sensitive fields).

---

## 3. Practical Code / Config Example

A production `CorrelationIdFilter` (`OncePerRequestFilter`) + custom `HandlerInterceptor` enforcing an `Idempotency-Key` header on `POST /api/v1/orders`:

```java
// 1. Servlet Filter: MDC Correlation ID (runs BEFORE Spring Security & DispatcherServlet)
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class CorrelationIdFilter extends OncePerRequestFilter {

    public static final String HEADER = "X-Correlation-Id";

    @Override
    protected void doFilterInternal(
            HttpServletRequest request, HttpServletResponse response, FilterChain chain)
            throws ServletException, IOException {
        String correlationId = Optional.ofNullable(request.getHeader(HEADER))
                .filter(s -> !s.isBlank())
                .orElseGet(() -> UUID.randomUUID().toString());

        MDC.put("correlationId", correlationId);
        response.setHeader(HEADER, correlationId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.remove("correlationId"); // CRITICAL: prevent ThreadLocal leak across reused Tomcat threads!
        }
    }
}

// 2. HandlerInterceptor: Enforces Idempotency-Key only on endpoints annotated with @Idempotent
@Component
public class IdempotencyInterceptor implements HandlerInterceptor {

    @Override
    public boolean preHandle(HttpServletRequest req, HttpServletResponse res, Object handler) {
        if (handler instanceof HandlerMethod hm && hm.hasMethodAnnotation(Idempotent.class)) {
            String key = req.getHeader("Idempotency-Key");
            if (key == null || key.isBlank()) {
                // Caught by @RestControllerAdvice and rendered as 400 ProblemDetail!
                throw new MissingIdempotencyKeyException("Idempotency-Key header is required");
            }
        }
        return true;
    }
}

// 3. Register Interceptor in WebMvcConfigurer
@Configuration(proxyBeanMethods = false)
public class WebMvcConfig implements WebMvcConfigurer {
    private final IdempotencyInterceptor idempotencyInterceptor;

    public WebMvcConfig(IdempotencyInterceptor idempotencyInterceptor) {
        this.idempotencyInterceptor = idempotencyInterceptor;
    }

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(idempotencyInterceptor).addPathPatterns("/api/**");
    }
}
```

---

## 4. Trade-offs & Comparisons

### `Filter` vs `HandlerInterceptor` vs `Spring AOP`

| Dimension | Servlet `Filter` | `HandlerInterceptor` | Spring AOP (`@Aspect`) |
|-----------|------------------|----------------------|------------------------|
| **Spec / Layer** | Jakarta Servlet (outside MVC) | Spring MVC (inside `DispatcherServlet`) | Spring Core (proxy on beans) |
| **Knows Controller Method / Annotations?** | No (raw URI only) | **Yes** (`HandlerMethod`) | **Yes** (`ProceedingJoinPoint`) |
| **Sees Deserialized Java Args?** | No (raw `InputStream`) | No (before binding) | **Yes** (typed Java objects) |
| **Can Wrap Request/Response Streams?** | **Yes** (`ContentCachingRequestWrapper`) | No | No |
| **Caught by `@RestControllerAdvice`?** | **No** (goes to `/error`) | **Yes** | **Yes** |
| **Best Use Cases** | Security, CORS, MDC, body logging, rate limiting | Custom endpoint annotation checks, idempotency, tenant setup | Domain audit logging, retries, caching, metrics |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Reading `request.getInputStream()` Inside a Filter Breaks `@RequestBody`:**  
> A Servlet `InputStream` can only be read **once**. If a logging or HMAC-verification `Filter` reads the body directly, Jackson later receives an empty stream and throws `HttpMessageNotReadableException`. Wrap the request in a caching wrapper (or `ContentCachingRequestWrapper` / custom buffered wrapper) before calling `chain.doFilter()`.

> **⚠️ Gotcha 2 — Double-Registering a `Filter` Bean:**  
> If you annotate a `Filter` with `@Component` **and** also register it in a `FilterRegistrationBean` (or inside `Spring Security`'s `addFilterBefore()`), Spring Boot automatically registers `@Component` filters in the main servlet chain too—causing your filter to execute **twice**! For filters registered via `FilterRegistrationBean` or Spring Security, either omit `@Component` or set `registration.setEnabled(false)`.

> **⚠️ Gotcha 3 — Throwing Exceptions in a Filter Expecting `@RestControllerAdvice` to Format Them:**  
> `@RestControllerAdvice` only handles exceptions inside `DispatcherServlet`. If a `Filter` throws a custom exception, it bypasses `@RestControllerAdvice` and falls through to Tomcat's `/error` handler unless you explicitly delegate to `HandlerExceptionResolver` (`resolver.resolveException(req, res, null, ex)`).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Cleanly Distinguishing Filter vs Interceptor vs AOP:**  
> *"I choose based on what information I need. If I need raw HTTP access, stream wrapping, or to run before Spring Security—like MDC correlation IDs or rate limiting—I use a `OncePerRequestFilter`. If I need to inspect which controller method or custom annotation matched—like `@Idempotent`—I use a `HandlerInterceptor`. If I need the deserialized Java arguments and return values—like domain auditing—I use Spring AOP."*

> **🎯 Interview Tip 2 — Calling Out ThreadLocal Hygiene:**  
> *"Whenever I set `MDC` or a custom `ThreadLocal` in a `OncePerRequestFilter`, I always clear it in a `finally` block—because Tomcat reuses worker threads, and stale `ThreadLocal` values cause subtle cross-request data leaks in logs or tenancy."*
