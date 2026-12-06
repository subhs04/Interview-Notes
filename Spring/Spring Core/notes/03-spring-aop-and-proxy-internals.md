# 03 — Spring AOP & Proxy Internals

> **Prerequisites:** [01 — IoC Container & Dependency Injection](01-ioc-container-and-dependency-injection.md), [02 — Bean Lifecycle & Scopes](02-bean-lifecycle-and-scopes.md)  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x · AspectJ 1.9.x

---

## 1. Concept / Mental Model

**Aspect-Oriented Programming (AOP)** modularizes **cross-cutting concerns**—transactions (`@Transactional`), caching (`@Cacheable`), security (`@PreAuthorize`), retries, and audit logging—so business services stay clean.

**Crucial Mental Model:** Spring AOP is **proxy-based, runtime, method-execution-only AOP**. It does **not** rewrite your bytecode at compile time (unlike full AspectJ). Instead, Spring wraps your bean in a **dynamic proxy** that intercepts external method calls, runs an interceptor chain (advice), and delegates to the real target object.

```text
Caller (OrderController)
   │
   │  1. calls orderService.placeOrder(cmd)
   ▼
┌────────────────────────────────────────────────────────┐
│              Spring AOP Proxy (CGLIB)                  │
│  ┌──────────────────────────────────────────────────┐  │
│  │ Interceptor Chain (ordered by @Order):           │  │
│  │  1. AuditAspect (@Around - Order 1)              │  │
│  │  2. TransactionInterceptor (@Transactional)      │  │
│  └───────────────────────┬──────────────────────────┘  │
│                          │ 2. delegates to target      │
│                          ▼                             │
│  ┌──────────────────────────────────────────────────┐  │
│  │           Real OrderService (Target)             │  │
│  │  placeOrder() ──► this.auditInternal()           │  │
│  │                      ▲                           │  │
│  │                      └─ BYPASSES PROXY!          │  │
│  └──────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────┘
```

---

## 2. How It Works (Internals)

### Core AOP Terminology
- **Aspect:** Class (`@Aspect`) bundling pointcuts + advice (e.g., `AuditAspect`).
- **Join Point:** A point during execution. In Spring AOP, **always a method execution** on a Spring bean.
- **Pointcut:** Predicate expression matching join points (e.g., `@annotation(Audited)` or `execution(* com.acme.order.service.*.*(..))`).
- **Advice:** Action taken at a join point: `@Before`, `@AfterReturning`, `@AfterThrowing`, `@After` (finally), `@Around` (most powerful—controls `pjp.proceed()`, return value, and exceptions).
- **Weaving:** Linking aspects to targets. Spring AOP weaves **at runtime** via `AnnotationAwareAspectJAutoProxyCreator` (a `BeanPostProcessor`).

### JDK Dynamic Proxy vs CGLIB Proxy
- **JDK Dynamic Proxy (`java.lang.reflect.Proxy`):**
  - Requires the target to implement at least one **interface**.
  - Generates an in-memory class implementing those interfaces.
  - Injecting by concrete class (`OrderServiceImpl`) fails with `BeanNotOfRequiredTypeException`.
- **CGLIB Proxy (`org.springframework.cglib` — repackaged inside `spring-core`):**
  - Generates a **subclass** of the target class at runtime (using Objenesis to allocate without calling the constructor twice).
  - Works with or without interfaces, and allows injecting by concrete class.
  - **Cannot proxy `final` classes, `final` methods, `private` methods, or `static` methods** (because subclasses cannot override them).
- **Spring Boot Default:** Since Spring Boot 2.0 (and in 3.4), `spring.aop.proxy-target-class=true` is the **default**—meaning **CGLIB is used everywhere** unless explicitly disabled, avoiding surprise `BeanNotOfRequiredTypeException` errors. (Exception: Spring Data JPA repositories are interfaces with no concrete class, so they still use JDK Dynamic Proxies.)

### Advice Execution Order (`@Order`)
When multiple aspects wrap the same method (e.g., `@Retryable`, `@Cacheable`, `@Transactional`, custom `AuditAspect`), they form concentric rings (Russian dolls):
- Lower `@Order` value = **outermost** ring (runs `@Before` / pre-proceed **first**, and `@After` / post-proceed **last**).
- Example: `@Retryable` **must** have a lower `@Order` (outer) than `@Transactional` (inner) so each retry gets a fresh database transaction instead of retrying inside a doomed, rolled-back transaction.

---

## 3. Practical Code / Config Example

A clean annotation-driven `@Around` audit/timing aspect for our **Order Management** domain:

```java
// 1. Custom marker annotation — decouples pointcuts from fragile package/method names
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Audited {
    String action();
}

// 2. Aspect with explicit ordering (outermost = runs before @Transactional)
@Aspect
@Component
@Order(10)
public class AuditAspect {

    private static final Logger log = LoggerFactory.getLogger(AuditAspect.class);

    @Around("@annotation(audited)")
    public Object auditExecution(ProceedingJoinPoint pjp, Audited audited) throws Throwable {
        long startNanos = System.nanoTime();
        try {
            Object result = pjp.proceed(); // MUST call proceed(), or target method never runs!
            long elapsedMs = TimeUnit.NANOSECONDS.toMillis(System.nanoTime() - startNanos);
            log.info("audit.success action={} method={} durationMs={}",
                    audited.action(), pjp.getSignature().toShortString(), elapsedMs);
            return result;
        } catch (Throwable ex) {
            log.warn("audit.failure action={} method={} error={}",
                    audited.action(), pjp.getSignature().toShortString(), ex.getMessage());
            throw ex; // Always rethrow unless intentionally translating
        }
    }
}

// 3. Usage in OrderService
@Service
public class OrderService {

    @Audited(action = "PLACE_ORDER")
    @Transactional
    public OrderReceipt placeOrder(PlaceOrderCommand cmd) {
        // Both AuditAspect (outer) and TransactionInterceptor (inner) wrap this call
        return ...;
    }
}
```

---

## 4. Trade-offs & Comparisons

### Spring AOP vs Full AspectJ

| Dimension | Spring AOP (Default) | Full AspectJ (CTW / LTW) |
|-----------|----------------------|--------------------------|
| **Mechanism** | Runtime dynamic proxies (CGLIB / JDK) | Compile-time or load-time bytecode weaving |
| **Supported Join Points** | Public/package-private Spring bean method calls only | Any method (`private`, `final`, `static`), constructors, field access |
| **Self-invocation** | **Bypasses proxy** (does not trigger advice) | Works (bytecode is woven directly into the method) |
| **Non-Spring objects (`new Order()`)** | Not supported | Supported |
| **Build / Runtime Complexity** | Zero extra build setup | Needs AspectJ compiler (`ajc`) or JVM `-javaagent` |
| **When to use** | 99% of Spring Boot apps | Rare: domain-object DI (`@Configurable`), ultra-low-overhead profiling |

### JDK Dynamic Proxy vs CGLIB

| Dimension | JDK Dynamic Proxy | CGLIB Proxy (Spring Boot Default) |
|-----------|-------------------|-----------------------------------|
| **Requires interface?** | Yes | No (subclasses target class) |
| **Can proxy `final` class/method?** | Interface methods only | **No** (silently skips `final` methods!) |
| **Injection by concrete type** | Fails (`BeanNotOfRequiredTypeException`) | Works |
| **GraalVM Native / AOT** | Supported (reflection hints) | Supported via Spring AOT build-time class generation |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — The Self-Invocation Trap (`this.method()`):**  
> Calling `this.saveAuditLog()` from inside `OrderService.placeOrder()` invokes the raw target directly, completely bypassing the AOP proxy. `@Transactional`, `@Async`, `@Cacheable`, `@Retryable`, and custom `@Aspect`s are **silently ignored**.  
> **Fixes (in order of preference):**  
> 1. Extract the method into a separate collaborator bean (`AuditLogService`) — cleanest OOP design.  
> 2. Inject `ObjectProvider<OrderService>` (or `@Lazy OrderService self`) — avoids circular-ref failure, though less clean.

> **⚠️ Gotcha 2 — `final` Methods on CGLIB-Proxied Beans:**  
> If you mark a `@Transactional` or `@Cacheable` method `final` (or `private`), CGLIB cannot override it. Worse: **Spring does not always throw an exception**—the proxy delegates nothing, and the method executes directly without a transaction or cache (and any `private` fields accessed on the proxy wrapper may even be `null`!).

> **⚠️ Gotcha 3 — Swallowing Exceptions or Forgetting `pjp.proceed()` in `@Around`:**  
> If an `@Around` advice catches an exception and does not rethrow it, an inner `@Transactional` interceptor may still have marked the transaction `rollback-only` (leading to `UnexpectedRollbackException`), or an outer `@Transactional` will commit a broken state.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explaining Why Spring Boot Defaults to CGLIB:**  
> *"Spring Framework historically preferred JDK dynamic proxies when a bean implemented an interface, which frequently broke when developers injected by concrete class or forgot an interface. Spring Boot flipped `proxy-target-class` to `true` (CGLIB) by default for predictability—at the cost of needing non-`final` classes and methods."*

> **🎯 Interview Tip 2 — Ordering Aspects Correctly:**  
> *"Whenever I combine `@Retryable` or `@Cacheable` with `@Transactional`, I explicitly check aspect ordering. Retry and cache must sit **outside** the transaction boundary (lower `@Order` value)—otherwise a retry runs inside an already-marked-rollback transaction, or a cache hit still acquires a DB connection."*
