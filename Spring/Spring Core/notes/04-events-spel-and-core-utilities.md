# 04 — Events, SpEL & Core Utilities

> **Prerequisites:** [02 — Bean Lifecycle & Scopes](02-bean-lifecycle-and-scopes.md), [03 — Spring AOP & Proxy Internals](03-spring-aop-and-proxy-internals.md)  
> **Pinned Stack:** Java 21 · Spring Framework 6.2.x · Spring Boot 3.4.x

---

## 1. Concept / Mental Model

Beyond DI and AOP, `ApplicationContext` provides four high-leverage building blocks that keep production services decoupled and operationally clean:
1. **Application Events (`ApplicationEventPublisher`):** In-process pub/sub to decouple side effects (sending email, updating metrics, invalidating caches) from core domain logic—without introducing circular dependencies.
2. **`@TransactionalEventListener`:** Binds event execution to the **database transaction lifecycle** (`AFTER_COMMIT`, `BEFORE_COMMIT`, `AFTER_ROLLBACK`) so you never notify a customer about an order whose DB commit rolled back.
3. **SpEL (Spring Expression Language):** Runtime expression evaluation powering `@Value`, `@Cacheable`, `@PreAuthorize`, and `@EventListener(condition = ...)`.
4. **`FactoryBean` & `SmartLifecycle`:** Low-level extension hooks for complex object construction and ordered graceful startup/shutdown.

```text
OrderService.placeOrder()  [@Transactional]
   │
   ├── 1. orderRepository.save(order)
   ├── 2. publisher.publishEvent(new OrderPlacedEvent(order.getId(), ...))
   │        ├──► @EventListener               ──► Runs IMMEDIATELY (same thread, same Tx!)
   │        └──► @TransactionalEventListener  ──► Registered as TransactionSynchronization
   └── 3. Transaction COMMITS ────────────────────────┐
                                                      ▼
                                       AFTER_COMMIT fires NotificationListener
                                       (safe: Order is guaranteed committed in DB)
```

---

## 2. How It Works (Internals)

### `@EventListener` vs `@TransactionalEventListener`
- **`@EventListener`:** Synchronous by default, runs on the **caller's thread** inside the **caller's transaction**. If the listener throws an unchecked exception, the publisher's transaction **rolls back**.
- **`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`:**
  - Registers a `TransactionSynchronization` callback with `TransactionSynchronizationManager`.
  - Only fires if the enclosing transaction actually **commits** (default phase is `AFTER_COMMIT`; alternatives: `BEFORE_COMMIT`, `AFTER_ROLLBACK`, `AFTER_COMPLETION`).
  - **Crucial default:** If `publishEvent()` is called when **no transaction is active**, the listener is **silently skipped** unless `fallbackExecution = true` is set.
  - **Combining with `@Async`:** Ideal for non-critical side effects (emails, analytics) so HTTP response latency isn't blocked. Note: `@Async` does **not** guarantee delivery across JVM crashes—for guaranteed delivery, use the **Transactional Outbox** pattern (`M-04`).

### `Environment`, `PropertySource`, and `Resource`
- **`Environment`:** Unifies active **Profiles** and an ordered stack of **`PropertySource`s** (CLI args → env vars → `application.yml` → defaults).
- **`Resource`:** Uniform abstraction over `classpath:`, `file:`, `https:` (`ResourceLoader` / `@Value("classpath:templates/invoice.html")`).

### SpEL (Spring Expression Language)
Evaluated via `SpelExpressionParser` against an `EvaluationContext`:
- **Property placeholder `${...}`** resolves from `Environment` (`application.yml` / env vars).
- **SpEL `#{...}`** evaluates expressions, bean references, and method calls: e.g., `@Value("#{${order.timeout-seconds:5} * 1000}")`, `@Cacheable(key = "#orderId", condition = "#amount > 100")`, `@PreAuthorize("#order.customerId == authentication.name")`.

### `FactoryBean<T>` & `SmartLifecycle`
- **`FactoryBean<T>`:** Creates complex objects (like `JpaRepositoryFactoryBean` or `SqlSessionFactoryBean`). Calling `ctx.getBean("myFactory")` returns the **produced object** (`getObject()`); calling `ctx.getBean("&myFactory")` returns the `FactoryBean` itself.
- **`SmartLifecycle`:** Ordered startup/shutdown hook (`getPhase()`). Unlike `@PreDestroy` (which has no guaranteed cross-bean order), `SmartLifecycle` lets you stop Kafka consumers *before* closing DB pools or shutting down thread pools.

---

## 3. Practical Code / Config Example

Decoupling post-checkout notifications cleanly with Java 21 `record` events and `@TransactionalEventListener`:

```java
// 1. Immutable domain event (no need to extend ApplicationEvent since Spring 4.2)
public record OrderPlacedEvent(Long orderId, String customerEmail, BigDecimal totalAmount) {}

// 2. Publisher inside transactional service
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher eventPublisher;

    public OrderService(OrderRepository orderRepository, ApplicationEventPublisher eventPublisher) {
        this.orderRepository = orderRepository;
        this.eventPublisher = eventPublisher;
    }

    @Transactional
    public Order placeOrder(Order order) {
        Order saved = orderRepository.save(order);
        // Published now, but AFTER_COMMIT listeners won't run until DB commit succeeds
        eventPublisher.publishEvent(new OrderPlacedEvent(
                saved.getId(), saved.getCustomerEmail(), saved.getTotalAmount()));
        return saved;
    }
}

// 3. Listener — runs ONLY after commit, asynchronously, with SpEL filter
@Component
public class OrderNotificationListener {

    private final EmailClient emailClient;

    public OrderNotificationListener(EmailClient emailClient) {
        this.emailClient = emailClient;
    }

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT, condition = "#event.totalAmount > 0")
    public void onOrderPlaced(OrderPlacedEvent event) {
        emailClient.sendConfirmation(event.customerEmail(), event.orderId());
    }
}
```

---

## 4. Trade-offs & Comparisons

### `@EventListener` vs `@TransactionalEventListener` vs Transactional Outbox

| Approach | Runs After DB Commit? | Survives JVM Crash? | Best For |
|----------|-----------------------|---------------------|----------|
| **`@EventListener`** | No (same Tx) | N/A (atomic with Tx) | In-Tx domain invariants, synchronous audit rows |
| **`@TransactionalEventListener(AFTER_COMMIT)`** | Yes | **No** (in-memory) | Best-effort side effects: cache eviction, metrics, non-critical emails |
| **Transactional Outbox + Kafka/CDC** | Yes (committed in DB table) | **Yes** (at-least-once) | Business-critical cross-service events (billing, shipping, inventory) |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Writing to the DB Inside `@TransactionalEventListener(AFTER_COMMIT)`:**  
> By the time `AFTER_COMMIT` runs, the original transaction has **already committed** (though its `TransactionSynchronization` resources are still bound to the thread). If your listener calls a `@Transactional` (default `REQUIRED`) repository method to save a record, **it silently fails to commit**!  
> **Fix:** Annotate the listener method with `@Transactional(propagation = Propagation.REQUIRES_NEW)` (or run it `@Async`).

> **⚠️ Gotcha 2 — SpEL Injection Vulnerability:**  
> Never pass untrusted user input into `SpelExpressionParser.parseExpression(userInput)` with a `StandardEvaluationContext`—it allows arbitrary Java code execution (`T(java.lang.Runtime).getRuntime().exec(...)`). If dynamic expressions are ever needed, use `SimpleEvaluationContext` (read-only property access).

> **⚠️ Gotcha 3 — `@TransactionalEventListener` Silently Skipped Outside a Transaction:**  
> If you call `publishEvent()` from a non-transactional method (e.g., a unit test or read path), `@TransactionalEventListener` does **nothing** by default. Set `fallbackExecution = true` if it should still fire when no transaction is active.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — In-Process Events vs Outbox:**  
> *"I use `@TransactionalEventListener(AFTER_COMMIT)` for best-effort in-process side effects like cache eviction or metrics so we don't act on rolled-back data. For business-critical events like publishing `OrderPlaced` to Kafka, in-process listeners aren't durable—a crash right after commit loses the event—so I use the Transactional Outbox pattern instead."*

> **🎯 Interview Tip 2 — The `AFTER_COMMIT` + DB Write Trap:**  
> *"A classic production bug with `@TransactionalEventListener(AFTER_COMMIT)` is doing another DB write with default `REQUIRED` propagation—the original transaction is already committed, so the write is silently discarded. You must open a fresh transaction with `Propagation.REQUIRES_NEW` or execute asynchronously."*
