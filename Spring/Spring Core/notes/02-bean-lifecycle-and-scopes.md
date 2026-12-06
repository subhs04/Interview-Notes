# 02 — Bean Lifecycle & Scopes

> **Prerequisites:** [01 — IoC Container & Dependency Injection](01-ioc-container-and-dependency-injection.md)  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x · Jakarta Annotations (`jakarta.annotation.*`)

---

## 1. Concept / Mental Model

Every Spring bean follows a deterministic **birth-to-death lifecycle**. Understanding this sequence isn't trivia—it explains *where* `@Autowired` happens, *why* `@Transactional` fails inside `@PostConstruct`, and *when* AOP proxies actually wrap your bean.

**Key Mental Model:**  
`BeanFactoryPostProcessor` modifies **blueprints** (`BeanDefinition`) *before* any bean exists.  
`BeanPostProcessor` modifies **live instances** *around* initialization—and **AOP proxies are created in `postProcessAfterInitialization`**, *after* `@PostConstruct` has already run!

```text
1. Instantiate Bean (Constructor / @Bean factory method)
        │
        ▼
2. Populate Properties (Field / Setter DI if any)
        │
        ▼
3. Aware Callbacks (BeanNameAware → ApplicationContextAware)
        │
        ▼
4. BeanPostProcessor.postProcessBeforeInitialization()
   └─ CommonAnnotationBeanPostProcessor triggers @PostConstruct here!
        │
        ▼
5. Initialization Callbacks
   └─ InitializingBean.afterPropertiesSet() → custom @Bean(initMethod = "...")
        │
        ▼
6. BeanPostProcessor.postProcessAfterInitialization()
   └─ AnnotationAwareAspectJAutoProxyCreator WRAPS BEAN IN AOP PROXY HERE!
        │
        ▼
7. [ Bean Ready in Singleton Cache — Serving Requests ]
        │
        ▼  (On ApplicationContext.close() / SIGTERM)
8. Destruction Callbacks (ONLY for Singleton beans, NOT Prototype!)
   └─ @PreDestroy → DisposableBean.destroy() → @Bean(destroyMethod = "...")
```

---

## 2. How It Works (Internals)

### Why `@Transactional` Inside `@PostConstruct` Does Nothing
Look at steps 4 and 6 above:
- `@PostConstruct` executes in step 4 (`postProcessBeforeInitialization`) on the **raw target object**.
- The `@Transactional` AOP proxy is created in step 6 (`postProcessAfterInitialization`).
- Therefore, any DB work inside `@PostConstruct` runs **without a transaction proxy**. To run transactional warmup logic on startup, use `ApplicationReadyEvent` (`@EventListener(ApplicationReadyEvent.class)`) or `ApplicationRunner`, which fire **after** all proxies are built.

### Bean Scopes & The Singleton-to-Prototype Trap
Spring defines 2 core scopes (`singleton`, `prototype`) and 3 web-aware scopes (`request`, `session`, `application`):
- **`singleton` (default):** One instance **per `ApplicationContext`** (not per JVM!). Must be stateless or thread-safe.
- **`prototype`:** A brand-new instance every time the container is asked for the bean. **Spring does NOT manage its destruction**—`@PreDestroy` is never called on prototypes; the caller owns cleanup.
- **`request` / `session`:** Bound to the current HTTP request or session via `RequestContextHolder` (`ThreadLocal`).

**The Trap:** If a `singleton` (`OrderService`) injects a `prototype` (`OrderPricingContext`) via constructor injection, Spring resolves the dependency **once** at startup. The prototype silently becomes a de facto singleton shared across all concurrent threads!

### Three Ways to Safely Inject Narrower Scopes into a Singleton
1. **`ObjectProvider<T>` (Recommended — clean, zero proxies, testable):** Inject `ObjectProvider<OrderPricingContext>` and call `provider.getObject()` on each request.
2. **Scoped Proxy (`@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`):** Spring injects a CGLIB proxy into the singleton; every method call delegates to the current request/prototype instance. Great for `request`-scoped beans (e.g., `TenantContext`), **dangerous** for `prototype` beans because *every single method call* creates a new prototype instance!
3. **`@Lookup` Method Injection:** Spring overrides an abstract/stub method via CGLIB to fetch a fresh bean from the container. Rarely preferred over `ObjectProvider<T>`.

---

## 3. Practical Code / Config Example

Safe lifecycle callbacks + `ObjectProvider<T>` for prototype injection + `request`-scoped proxy in our **Order Management** domain:

```java
// 1. Prototype bean — holds mutable per-checkout calculation state
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class OrderPricingContext {
    private BigDecimal runningTotal = BigDecimal.ZERO;

    public void addLine(BigDecimal amount) {
        this.runningTotal = this.runningTotal.add(amount);
    }

    public BigDecimal total() { return runningTotal; }
}

// 2. Request-scoped bean — safe to inject directly into singletons via ScopedProxyMode
@Component
@RequestScope // shortcut for @Scope(value = WebApplicationContext.SCOPE_REQUEST, proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestCorrelationContext {
    private String correlationId;
    public String getCorrelationId() { return correlationId; }
    public void setCorrelationId(String id) { this.correlationId = id; }
}

// 3. Singleton service using ObjectProvider for prototype + proxy for request scope
@Service
public class OrderPricingService {

    private final ObjectProvider<OrderPricingContext> pricingContextProvider;
    private final RequestCorrelationContext correlationContext; // CGLIB scoped proxy

    public OrderPricingService(
            ObjectProvider<OrderPricingContext> pricingContextProvider,
            RequestCorrelationContext correlationContext) {
        this.pricingContextProvider = pricingContextProvider;
        this.correlationContext = correlationContext;
    }

    public BigDecimal calculateTotal(List<OrderItem> items) {
        // Fresh, isolated prototype instance per invocation — thread-safe!
        OrderPricingContext ctx = pricingContextProvider.getObject();
        items.forEach(item -> ctx.addLine(item.lineTotal()));
        return ctx.total();
    }

    @PostConstruct
    void init() {
        // Safe for lightweight local validation / cache warmup (NO @Transactional DB calls here!)
    }

    @PreDestroy
    void shutdown() {
        // Invoked on graceful shutdown (SIGTERM) for singleton beans
    }
}
```

---

## 4. Trade-offs & Comparisons

### `BeanFactoryPostProcessor` vs `BeanPostProcessor`

| Aspect | `BeanFactoryPostProcessor` (BFPP) | `BeanPostProcessor` (BPP) |
|--------|-----------------------------------|---------------------------|
| **Operates on** | `BeanDefinition` metadata (before instantiation) | Live bean instances (before & after init) |
| **Runs when** | Early container refresh | Once per bean during instantiation |
| **Built-in examples** | `ConfigurationClassPostProcessor`, `PropertySourcesPlaceholderConfigurer` | `AutowiredAnnotationBeanPostProcessor`, `AnnotationAwareAspectJAutoProxyCreator` |
| **Danger** | Calling `beanFactory.getBean()` inside a BFPP triggers premature instantiation, skipping BPPs (breaks AOP!) | Heavy logic slows startup for *every* bean |

### Prototype Injection Mechanisms

| Mechanism | Pros | Cons / Watch-outs |
|-----------|------|-------------------|
| **`ObjectProvider<T>`** | Explicit, zero CGLIB magic, easy to mock in unit tests | Slight Spring API coupling |
| **Scoped Proxy (`TARGET_CLASS`)** | Transparent injection (`@RequestScope`) | **Trap with `prototype`:** creates a new instance on *every method call*, not per request! |
| **`@Lookup`** | No Spring types in method signature | Requires non-`final` class/method (CGLIB), awkward to unit test |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Memory Leaks with `prototype` Beans Holding Resources:**  
> Because Spring does **not** hold references to `prototype` beans after returning them, it never calls `@PreDestroy` or `DisposableBean.destroy()`. If a prototype opens a stream, socket, or thread pool, **you** must close it explicitly (e.g., via `try-with-resources`).

> **⚠️ Gotcha 2 — `@RequestScope` Bean Accessed in an `@Async` Thread:**  
> `@RequestScope` resolves from `RequestContextHolder` (`ThreadLocal`). Handing that proxy to an `@Async` worker or `CompletableFuture` throws `ScopeNotActiveException: No thread-bound request found`. Extract plain values (like `String correlationId`) *before* crossing thread boundaries.

> **⚠️ Gotcha 3 — Premature Bean Instantiation via `BeanPostProcessor` Dependencies:**  
> If a custom `BeanPostProcessor` injects a regular `@Service` (like `OrderService`), Spring must instantiate `OrderService` early—**before** other `BeanPostProcessor`s (like `@Transactional` auto-proxy creator) are registered. `OrderService` silently loses AOP/transactions! Mark dependencies `@Lazy` or implement `ObjectProvider` inside BPPs.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — The Classic `@PostConstruct` + `@Transactional` Question:**  
> *"AOP proxies are applied in `BeanPostProcessor.postProcessAfterInitialization`, which runs **after** `@PostConstruct` (`postProcessBeforeInitialization`). So `@Transactional` on a `@PostConstruct` method is ignored. For transactional startup logic, I trigger it on `ApplicationReadyEvent` or `ApplicationRunner`."*

> **🎯 Interview Tip 2 — Singleton vs Thread Safety:**  
> *"Spring's `singleton` scope is per-`ApplicationContext`, not JVM-wide, and it's shared across all servlet threads. So singletons must never hold mutable request state. When I need per-invocation state, I use a plain local variable or `ObjectProvider<PrototypeBean>`, and for per-HTTP-request state I use `@RequestScope` (with awareness of `ThreadLocal` boundaries in `@Async`)."*
