# 07 — SOLID Principles & High-ROI Backend Design Patterns

> **Tracker ID:** `AC-01`  
> **Prerequisites:** `05-uml-class-component-deployment-diagrams.md` (`AD-05`)  
> **Pinned Standards & Stack:** Java 21 · Spring Boot 3.4 · Spring Core AOP / Proxies · Checkout & Payment Fulfillment Platform

---

## 1. Concept / Mental Model

At 14 YoE, interviewers do **not** want textbook Gang of Four definitions or memorized UML class templates. They are testing **coupling judgment**:

1. Can you spot *why* a Spring Boot codebase has turned rigid or untestable?
2. Can you apply **SOLID** and **high-ROI patterns** to isolate the exact axis of change?
3. Equally important: **do you know when a pattern is over-engineering (YAGNI)?**

```text
  Coupling Trap                          Targeted Remedy
  ──────────────────────────────────────────────────────────────────────────────
  "God Service" changing for 5 actors    ──► SRP + Domain/Application split
  Giant if/else per PSP or discount rule ──► OCP + Strategy (Spring Map injection)
  Subtype throws UnsupportedOperation    ──► LSP + ISP (role-specific ports)
  Business logic imports Stripe SDK      ──► DIP + Adapter (Anti-Corruption Layer)
  Cross-cutting txn/retry clutter        ──► Proxy (Spring AOP) & Decorator
```

> **Core Mental Model:** Every pattern trades **simplicity today** (fewer files, direct calls) for **flexibility along a specific axis tomorrow**. If that axis never changes, the pattern is pure tax.

---

## 2. SOLID Principles in Spring Boot 3.4 (Violations & Fixes)

| Principle | Real Backend Meaning | Classic Spring/Java Violation | Pragmatic Fix |
|-----------|----------------------|-------------------------------|---------------|
| **S — Single Responsibility** | A class/module should have **one actor / one reason to change** (not "one method per class"). | `CheckoutService` validates HTTP headers, computes tax, calls Stripe HTTP API, builds HTML email, and writes JPA entities. | Keep `PlaceOrderService` focused on **use-case orchestration**; delegate tax, PSP HTTP mapping, and notification rendering to cohesive collaborators. |
| **O — Open/Closed** | Add a new behavior variant (e.g., Adyen PSP, VIP discount) **without modifying** tested orchestrator code. | `if (psp == STRIPE) ... else if (psp == ADYEN) ...` duplicated across charge, refund, and webhook handlers. | Inject `Map<PspType, PaymentGatewayPort>` (or `List<DiscountRule>`) via Spring DI; adding a new `@Component` registers automatically. |
| **L — Liskov Substitution** | Any implementation of an interface/base class must honor its **behavioral contract** (preconditions, postconditions, exceptions). | `GiftCardPaymentGateway implements PaymentGateway` throws `UnsupportedOperationException("No refunds")` on `refund()`. | Do not force non-refundable instruments into a `refund()` contract. Split into `ChargePort` and `RefundPort` (LSP + ISP together). |
| **I — Interface Segregation** | Clients should not be forced to depend on methods they do not use. | Fat `OrderRepositoryPort` with 18 methods shared by `OrderPlacementHandler`, `AdminAnalyticsJob`, and `CustomerPortal`. | Split into narrow role interfaces: `OrderWritePort`, `OrderSummaryQueryPort`, `OrderExportPort` (naturally aligns with CQRS reads). |
| **D — Dependency Inversion** | High-level business policy **must not** depend on low-level infrastructure details; **both depend on abstractions** owned by the policy layer. | `OrderService` directly imports `com.stripe.StripeClient` and `OrderJpaRepository` (tightly coupling domain logic to vendor SDK & SQL schema). | Domain/Application defines `PaymentGatewayPort` & `OrderPersistencePort`; `StripePaymentAdapter` and `OrderJpaAdapter` implement them inward. |

---

## 3. High-ROI Backend Design Patterns (Java 21 & Spring Boot 3.4)

### 3.1 Strategy + Spring DI Map Injection (Replacing `if/else` Switches)

**Problem:** Checkout supports multiple Payment Service Providers (Stripe, Adyen, Wallet) selected dynamically at runtime by merchant region or payment method.

```java
package com.platform.checkout.payment.domain;

public enum PspProvider { STRIPE, ADYEN, INTERNAL_WALLET }

public interface PaymentStrategy {
    PspProvider provider();
    PaymentResult authorize(AuthorizeCommand cmd);
}
```

```java
package com.platform.checkout.payment.adapter.out;

@Component
public class StripePaymentStrategy implements PaymentStrategy {
    @Override public PspProvider provider() { return PspProvider.STRIPE; }

    @Override
    public PaymentResult authorize(AuthorizeCommand cmd) {
        // Call Stripe SDK & map to domain PaymentResult
        return new PaymentResult.Approved("ch_123", cmd.amount());
    }
}

@Service
public class PaymentRouter {
    private final Map<PspProvider, PaymentStrategy> strategies;

    // Spring injects all PaymentStrategy beans; indexed once at startup (O(1) lookup)
    public PaymentRouter(List<PaymentStrategy> beans) {
        this.strategies = beans.stream()
                .collect(Collectors.toUnmodifiableMap(PaymentStrategy::provider, Function.identity()));
    }

    public PaymentResult authorize(PspProvider provider, AuthorizeCommand cmd) {
        PaymentStrategy strategy = Optional.ofNullable(strategies.get(provider))
                .orElseThrow(() -> new UnsupportedProviderException(provider));
        return strategy.authorize(cmd);
    }
}
```

*When it's over-engineering:* A 2-branch policy that never changes (e.g., `isExpressShipping ? $15 : $5`). A plain `switch` or method is clearer.

---

### 3.2 Factory & Builder (Safe Construction & Validation)

- **Factory / Static Factory Methods:** Encapsulate non-trivial instantiation or subtype selection (e.g., `PaymentResult.approved(...)` vs `PaymentResult.declined(...)`, or `TaxCalculatorFactory.forCountry(CountryCode)`).
- **Builder + Java 21 `record`:** Use **Java 21 `record` compact constructors** to enforce invariants at construction time, and reserve Builders for objects with **4+ optional parameters** (especially test data builders and outbound HTTP request payloads).

```java
public record Money(BigDecimal amount, Currency currency) {
    // Compact constructor: impossible to construct an invalid Money object
    public Money {
        Objects.requireNonNull(amount, "amount required");
        Objects.requireNonNull(currency, "currency required");
        if (amount.scale() > currency.getDefaultFractionDigits()) {
            throw new IllegalArgumentException("Scale exceeds currency precision");
        }
        if (amount.signum() < 0) {
            throw new IllegalArgumentException("Money cannot be negative: " + amount);
        }
    }
}
```

---

### 3.3 Proxy vs. Decorator (How Spring AOP Works & Clean Cross-Cutting Composition)

Both Proxy and Decorator implement the target interface and delegate to an inner object, but their **intent** differs:
- **Proxy:** Controls *access* or adds *framework lifecycle mechanics* transparently (`@Transactional`, `@Cacheable`, `@Async`, `@Retryable`). Spring creates either a **JDK Dynamic Proxy** (interface-based) or a **CGLIB subclass proxy** (default in Spring Boot via `proxyTargetClass=true`).
- **Decorator:** Dynamically stacks **composable business/resilience behaviors** around a port without polluting the core adapter.

```text
  Caller ──► [MetricsDecorator] ──► [IdempotencyDecorator] ──► [StripePaymentAdapter]
                   │                        │                          │
             records latency          checks Redis key           calls Stripe API
```

```java
public class IdempotentPaymentDecorator implements PaymentGatewayPort {
    private final PaymentGatewayPort delegate;
    private final IdempotencyStore idempotencyStore;

    public IdempotentPaymentDecorator(PaymentGatewayPort delegate, IdempotencyStore store) {
        this.delegate = delegate;
        this.idempotencyStore = store;
    }

    @Override
    public PaymentResult authorize(AuthorizeCommand cmd) {
        return idempotencyStore.findCachedResult(cmd.idempotencyKey())
                .orElseGet(() -> {
                    PaymentResult result = delegate.authorize(cmd);
                    idempotencyStore.save(cmd.idempotencyKey(), result);
                    return result;
                });
    }
}
```

Wire the decorator stack explicitly in a `@Configuration` class (`@Bean @Primary PaymentGatewayPort paymentGatewayPort(...)`) so the execution order is obvious, not hidden behind magic annotation precedence.

---

### 3.4 Adapter (Anti-Corruption Layer for External APIs)

External SDKs (Stripe, Legacy ERP SOAP/XML, Carrier APIs) evolve on their schedule and model concepts differently (`amountInCents` long vs `Money`, nullable fields, SDK-specific exceptions). An **Adapter** translates external models into your **domain's language** (`AC-03` Anti-Corruption Layer):

```java
@Component
public class StripePaymentAdapter implements PaymentGatewayPort {
    private final StripeRestClient stripeClient;

    public StripePaymentAdapter(StripeRestClient stripeClient) {
        this.stripeClient = stripeClient;
    }

    @Override
    public PaymentResult authorize(AuthorizeCommand cmd) {
        try {
            // Translate Domain -> Stripe wire model
            var req = new StripeChargeRequest(
                    cmd.amount().amount().movePointRight(2).longValueExact(),
                    cmd.amount().currency().getCurrencyCode().toLowerCase(),
                    cmd.idempotencyKey());
            var resp = stripeClient.createIntent(req);

            // Translate Stripe -> Java 21 Sealed Domain Result
            return switch (resp.status()) {
                case "succeeded", "requires_capture" -> new PaymentResult.Approved(resp.id(), cmd.amount());
                case "requires_payment_method"       -> new PaymentResult.Declined(resp.failureCode());
                default                              -> new PaymentResult.PendingAction(resp.id());
            };
        } catch (ResourceAccessException timeout) {
            return new PaymentResult.AmbiguousTimeout(cmd.idempotencyKey(), timeout.getMessage());
        }
    }
}
```

---

### 3.5 Chain of Responsibility (Ordered Validation / Filter Pipelines)

**Problem:** An incoming `PlaceOrderCommand` must pass sequential, independently testable checks: `IdempotencyCheck` → `FraudVelocityCheck` → `PromoEligibilityCheck` → `InventoryPreCheck`.

Spring Security's `SecurityFilterChain` and Spring MVC `HandlerInterceptor` are built on this exact pattern. In application code, a clean **ordered `List<CheckoutValidator>`** avoids messy deep nesting:

```java
public interface CheckoutValidationRule {
    void validate(PlaceOrderCommand cmd); // Throws specific DomainException to short-circuit
}

@Service
public class CheckoutValidationPipeline {
    private final List<CheckoutValidationRule> rules; // Ordered via @Order(1), @Order(2)...

    public CheckoutValidationPipeline(List<CheckoutValidationRule> rules) {
        this.rules = rules;
    }

    public void validateAll(PlaceOrderCommand cmd) {
        for (CheckoutValidationRule rule : rules) {
            rule.validate(cmd);
        }
    }
}
```

---

### 3.6 Template Method (Standardized Skeleton with Pluggable Steps)

**Problem:** Multiple webhook processors (`StripeWebhookProcessor`, `AdyenWebhookProcessor`, `FedExWebhookProcessor`) all share the exact same **reliability skeleton**: verify HMAC signature → check deduplication table → parse payload → invoke handler → record audit log.

Spring uses Template Method in `JdbcTemplate` and `TransactionTemplate` (modernized with functional callbacks instead of subclassing!). In modern Java 21, prefer **Template Method + Composition/Lambdas** over deep inheritance hierarchies:

```java
@Component
public class WebhookExecutionTemplate {
    private final WebhookDedupRepository dedupRepo;

    public WebhookExecutionTemplate(WebhookDedupRepository dedupRepo) {
        this.dedupRepo = dedupRepo;
    }

    @Transactional
    public void process(String eventId, Runnable signatureCheck, Runnable businessHandler) {
        signatureCheck.run();
        if (!dedupRepo.tryAcquire(eventId)) {
            return; // Idempotent duplicate webhook — safely ignored
        }
        businessHandler.run();
    }
}
```

---

### 3.7 Observer / Spring Domain Events (`@TransactionalEventListener`)

**Problem:** When `Order` is confirmed, you need to increment Prometheus counters, write an analytics audit row, and trigger a non-blocking cache warm-up—without bloating `PlaceOrderService`'s constructor with 6 ancillary dependencies.

```java
// 1. Immutable Domain Event (Java 21 record)
public record OrderConfirmedEvent(UUID orderId, UUID customerId, Money total, Instant confirmedAt) {}

// 2. Published inside @Transactional PlaceOrderService
eventPublisher.publishEvent(new OrderConfirmedEvent(order.id(), order.customerId(), order.total(), Instant.now()));

// 3. Listener runs ONLY after PostgreSQL commit succeeds!
@Component
public class OrderConfirmedMetricsListener {
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void onOrderConfirmed(OrderConfirmedEvent event) {
        meterRegistry.counter("orders.confirmed", "currency", event.total().currency().getCurrencyCode()).increment();
    }
}
```

---

## 4. Trade-offs & Comparisons

| Pattern | Axis of Change Protected | Spring / Java 21 Idiom | When It Is Over-Engineering (Skip It) |
|---------|--------------------------|------------------------|--------------------------------------|
| **Strategy** | Interchangeable algorithms / providers | `Map<Enum, Strategy>` DI injection | Only 1–2 static branches that never grow |
| **Factory** | Complex creation / polymorphic choice | Static factory methods or `@Bean` factory | Simple DTO/Entity with `new` or compact `record` |
| **Builder** | Telescoping constructors (>4 optional fields) | `@Builder` / custom staged builder | Required-field invariants better enforced by `record` |
| **Proxy** | Transparent txn/cache/security enforcement | Spring AOP (`@Transactional`, CGLIB) | Hidden side-effect magic on internal domain helpers |
| **Decorator** | Stackable cross-cutting wrappers on ports | Explicit `@Configuration` wrapper chain | Wrapping a port with only 1 behavior that belongs in config |
| **Adapter (ACL)** | Isolating external/legacy models | Dedicated `@Component` translating DTO ↔ Domain | Wrapping a clean internal Spring Data repo needlessly |
| **Chain of Resp.** | Dynamic ordered validation/filter steps | Ordered `List<Rule>` (`@Order`) or Filters | Fixed 2-step sequential validation |
| **Template Method** | Shared reliability skeleton + custom step | Callback template (`TransactionTemplate` style) | Abstract base classes 4 levels deep |
| **Observer / Events** | Decoupling secondary in-process side effects | `ApplicationEventPublisher` + `AFTER_COMMIT` | Replacing direct calls for core business steps (obscures flow!) |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Spring Proxy Self-Invocation Trap:** Calling `this.processRefund()` from another method inside the same `OrderService` class **bypasses the Spring CGLIB proxy completely**—so `@Transactional`, `@Async`, `@Retryable`, and `@Cacheable` on `processRefund()` silently do nothing! Always move the annotated method to a separate Spring bean or inject `TransactionTemplate`.

> **⚠️ Gotcha 2 — `@EventListener` vs. `@TransactionalEventListener`:** Plain `@EventListener` runs **synchronously inside the caller's open transaction**—if the listener throws, it rolls back the order; if it sends an email, the email fires even if the DB commit later fails on constraint violation! Conversely, `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` runs *after* commit, meaning any **new DB writes** inside that listener won't commit unless annotated with `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

> **⚠️ Gotcha 3 — "Interface + Single Impl" Cargo-Culting:** Creating `UserService` + `UserServiceImpl` for every CRUD service when there will only ever be one implementation adds navigation friction with zero DIP benefit. Use interfaces **only at true architectural boundaries** (Ports to DB/PSP/Messaging, or polymorphic Strategies).

> **⚠️ Gotcha 4 — Lombok `@Builder` Bypassing Invariants:** Lombok's `@Builder` defaults omitted fields to `null`/`0` and skips validation unless you customize the constructor. For critical financial value objects (`Money`, `OrderId`), prefer Java 21 **`record` compact constructors**.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (Patterns Without Buzzword Bingo):** Never list patterns in isolation. Anchor each one to a **production mechanism**: *"In our Checkout platform, we used **Adapter** as an Anti-Corruption Layer around Stripe, **Strategy** via Spring `Map<PspProvider, PaymentStrategy>` injection to route regional PSPs, **Decorator** to stack idempotency and metrics cleanly around the gateway port, and **Chain of Responsibility** for ordered pre-checkout fraud/inventory validations."*

> **🎯 Interview Tip (Senior Restraint on YAGNI):** Interviewers love hearing what you *refused* to abstract: *"I don't put `Service` + `ServiceImpl` interfaces in front of internal CRUD helpers, and I don't replace clear 10-line sequential code with in-process `@EventListener` chains that destroy stack-trace readability."*
