# 05 — Spring Core Patterns & Interview Q&A

> **Prerequisites:** [01](01-ioc-container-and-dependency-injection.md)–[04](04-events-spel-and-core-utilities.md)  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x

---

## 1. Production Debugging Playbook (Senior Scenarios)

| Symptom in Production / Startup | Root Cause | Diagnostic / Fix |
|---------------------------------|------------|------------------|
| `@Transactional` / `@Cacheable` / `@Async` silently ignored | Self-invocation (`this.method()`), `private`/`final` method under CGLIB, or called inside `@PostConstruct` | Extract to collaborator bean; remove `final`; move startup DB work to `ApplicationReadyEvent` |
| `BeanCurrentlyInCreationException` at startup | Circular dependency (banned by default in Boot 2.6+/3.x) | Break cycle via shared third service, interface inversion, or `ApplicationEventPublisher` (avoid `@Lazy` band-aid) |
| Data corruption across concurrent HTTP requests | Mutable field in a `singleton` `@Service` or a `prototype` injected directly into a `singleton` | Keep singletons stateless; use local variables or `ObjectProvider<T>` |
| `ScopeNotActiveException: No thread-bound request` | `@RequestScope` bean accessed inside `@Async` or `CompletableFuture` | Extract plain DTO/values on the request thread before spawning async work |
| `BeanNotOfRequiredTypeException` | Injecting concrete class when a JDK Dynamic Proxy was created (e.g., `proxyTargetClass=false`) | Inject by interface, or keep Boot's default `proxy-target-class=true` |
| DB write inside `AFTER_COMMIT` listener never persisted | Original transaction already committed; default `REQUIRED` joins dead Tx context | Use `@Transactional(propagation = Propagation.REQUIRES_NEW)` or `@Async` |

---

## 2. Top Senior-Level Interview Q&A

### Q1. Walk me through what happens from `ApplicationContext` startup to a proxied `@Service` serving its first request.
**Answer:**  
1. `ConfigurationClassPostProcessor` (a `BeanFactoryPostProcessor`) scans `@Component`s and parses `@Configuration` classes, registering `BeanDefinition`s into `DefaultListableBeanFactory`.
2. Other `BeanFactoryPostProcessor`s run (e.g., resolving `${...}` placeholders in definitions).
3. All `BeanPostProcessor`s are registered first (including `AutowiredAnnotationBeanPostProcessor`, `CommonAnnotationBeanPostProcessor`, and `AnnotationAwareAspectJAutoProxyCreator`).
4. Non-lazy singletons are instantiated in dependency order via constructors, `Aware` callbacks fire, `postProcessBeforeInitialization` triggers `@PostConstruct`, `afterPropertiesSet()` runs, and **`postProcessAfterInitialization` wraps eligible beans in CGLIB/JDK AOP proxies**.
5. Proxied singletons are stored in the `singletonObjects` cache, and `ContextRefreshedEvent` / `ApplicationReadyEvent` fires.

---

### Q2. Why did Spring Boot make circular dependencies fail by default, and how do you break one cleanly?
**Answer:**  
Circular dependencies indicate tangled responsibilities, make startup order fragile, and can cause `BeanCurrentlyInCreationException` or subtle half-initialized proxy bugs when combined with AOP (`@Async` / `@Transactional`).  
To break a cycle between `OrderService` and `PaymentService`:
1. **Extract a third domain service** (e.g., `CheckoutOrchestrator` calls both `OrderService` and `PaymentService`).
2. **Decouple via `ApplicationEventPublisher`** (`OrderService` publishes `OrderPlacedEvent`; `PaymentService` listens).
3. **Invert via an interface** if only a narrow callback is needed.  
I avoid `spring.main.allow-circular-references=true` or `@Lazy` except as a temporary migration bridge.

---

### Q3. Explain the difference between `@Configuration(proxyBeanMethods = true)` and `false`. When does it matter?
**Answer:**  
With `proxyBeanMethods = true` (Full Mode, default), Spring generates a CGLIB subclass of the `@Configuration` class so that if `@Bean` method `A()` directly calls `@Bean` method `B()`, Spring intercepts `B()` and returns the container's singleton rather than creating a new instance. With `proxyBeanMethods = false` (Lite Mode), no CGLIB subclass is created—faster startup and lower metaspace—so inter-bean dependencies **must** be passed as method parameters rather than direct method calls. Spring Boot 3's own auto-configurations use Lite Mode everywhere.

---

### Q4. How does Spring's singleton bean safely use a non-thread-safe `EntityManager` or `HttpServletRequest`?
**Answer:**  
Spring injects a **thread-aware proxy** (`SharedEntityManagerCreator` for JPA, or a CGLIB `ScopedProxyMode` proxy for `@RequestScope` / `HttpServletRequest`). The singleton holds the immutable proxy reference; on every method call, the proxy looks up the actual per-thread/per-request instance from a `ThreadLocal` (`TransactionSynchronizationManager` or `RequestContextHolder`).

---

### Q5. When would you choose `ObjectProvider<T>` over `@Scope(..., proxyMode = TARGET_CLASS)`?
**Answer:**  
- For **`prototype`** beans injected into a singleton: **always `ObjectProvider<T>`**. A scoped proxy on a prototype creates a brand-new instance on *every single method call*, which is almost never what you want.
- For **`request` / `session`** scoped beans: `@RequestScope` (scoped proxy) is ergonomic because all calls within the same HTTP request resolve to the same request-bound instance—just remember not to pass it across `@Async` thread boundaries.

---

### Q6. You have both `@Retryable` and `@Transactional` on a service method, plus a custom `@Audited` aspect. How do you ensure they run in the right order?
**Answer:**  
Spring orders advisors using `@Order` (lower number = outermost ring). I ensure:  
`AuditAspect` (outermost, e.g., `@Order(10)`) → `@Retryable` (`@Order(20)`) → `@Transactional` (`@Order(Ordered.LOWEST_PRECEDENCE)` default).  
This guarantees each retry executes in a **fresh transaction** (instead of retrying inside a rollback-only transaction), and `AuditAspect` logs the overall outcome once.

---

### Q7. How do you implement a clean Strategy Pattern in Spring without a giant `switch` statement?
**Answer:**  
Define an interface (`PaymentGateway`) with a discriminator method (`providerCode()`), annotate each implementation with `@Component`, and inject `List<PaymentGateway>` or `Map<String, PaymentGateway>` via constructor injection into a router/service. Adding a new provider (e.g., Apple Pay) requires **zero changes** to existing classes (Open/Closed Principle).

---

## 3. Quick Revision Checklist

- [ ] Can draw the 8-step Bean Lifecycle and pinpoint where `@PostConstruct` vs AOP proxy creation happen.
- [ ] Can explain `BeanFactoryPostProcessor` vs `BeanPostProcessor` with one built-in example each.
- [ ] Can explain Full vs Lite `@Configuration` (`proxyBeanMethods`).
- [ ] Can explain JDK Dynamic Proxy vs CGLIB, why Boot defaults to CGLIB, and the 3 proxy traps (self-invocation, `final`, `private`).
- [ ] Can explain `ObjectProvider<T>` vs `ScopedProxyMode` for singleton-to-prototype/request injection.
- [ ] Can explain `@TransactionalEventListener(AFTER_COMMIT)` vs `@EventListener` vs Transactional Outbox (and the `REQUIRES_NEW` trap).
