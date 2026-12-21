# 09 — Domain-Driven Design (DDD) Essentials

> **Tracker ID:** `AC-03`  
> **Prerequisites:** [`04-er-diagrams-and-data-modeling.md`](04-er-diagrams-and-data-modeling.md) (`AD-04`), [`07-solid-and-backend-design-patterns.md`](07-solid-and-backend-design-patterns.md) (`AC-01`), [`08-architectural-styles-layered-hexagonal-clean-eda.md`](08-architectural-styles-layered-hexagonal-clean-eda.md) (`AC-02`)  
> **Pinned Standards & Stack:** Java 21 · Spring Boot 3.4 · Spring Data JPA · Checkout & Payment Fulfillment Platform

---

## 1. Concept / Mental Model

Most backend systems fail not because of algorithmic complexity, but because **business terminology fragments across teams, databases, and APIs**—creating a single bloated `Order` table with 80 nullable columns used differently by Checkout, Payments, Warehouse, and Billing.

Domain-Driven Design (Eric Evans) splits into two halves—and **Strategic DDD matters 10x more than Tactical DDD**:

```text
  STRATEGIC DDD (Macro Architecture)          TACTICAL DDD (Micro / Code Design)
  ──────────────────────────────────          ──────────────────────────────────
  • Ubiquitous Language                       • Value Objects (Java 21 records)
  • Subdomains (Core / Supporting / Generic)  • Entities & Aggregate Roots (invariants)
  • Bounded Contexts (model boundaries)       • Repositories (aggregate persistence)
  • Context Mapping (ACL, OHS, PL, Conformist)• Domain Services & Domain Events
```

> **Core Mental Model:** A **Bounded Context** is a semantic boundary within which a particular model and **Ubiquitous Language** hold true. Inside a context, an **Aggregate** is the unit of transactional consistency: **one transaction = one Aggregate Root**. Across contexts, teams integrate via explicit **Context Maps** and **Anti-Corruption Layers (ACL)** rather than sharing database schemas or JPA entities.

---

## 2. How It Works (Internals)

### 2.1 Strategic DDD: Subdomains, Ubiquitous Language & Bounded Contexts

1. **Ubiquitous Language:** Domain experts and engineers use the **exact same terms** in architecture diagrams, Jira tickets, Java class/method names, and Kafka event schemas. You don't call it `OrderUpdateStatusDto` if the business calls it `CapturePayment` or `ReserveInventory`.
2. **Subdomains (Where to Invest Engineering Talent):**
   - **Core Subdomain (Differentiator — Build Best-in-Class):** Checkout orchestration, dynamic pricing/promotions, fraud scoring rules. Use Hexagonal + rich Tactical DDD here.
   - **Supporting Subdomain (Necessary Business Logic — Keep Clean & Simple):** Inventory reservation tracking, notification dispatch. Standard CRUD or lightweight Hexagonal suffices.
   - **Generic Subdomain (Solved Commodity — Buy / Adopt SaaS):** Payment processing (Stripe PSP), Identity/AuthN (Keycloak/Auth0/Cognito), email delivery (SES/SendGrid). Wrap behind an **Anti-Corruption Layer (ACL)**.
3. **Bounded Contexts:** One word means different things in different contexts:
   - In **Checkout Context**, an `Order` has `lineItems`, `promoCode`, `totalMoney`, and `OrderStatus`.
   - In **Payment Context**, there is no `Order` entity—only a `PaymentIntent` keyed by `orderId` (external reference), `Money`, and `pspReference`.
   - In **Fulfillment/Shipping Context**, an "order" is a `ShipmentParcel` with `weightGrams`, `dimensions`, and `carrierTrackingId`.

### 2.2 Context Mapping Patterns (Checkout Platform)

Context Mapping documents **who has power over the contract** and **how models translate** between Bounded Contexts:

```mermaid
flowchart LR
    Checkout["Checkout Context (Core)<br/>Order Aggregate"]
    Inventory["Inventory Context (Supporting)<br/>StockReservation Aggregate"]
    Payment["Payment Context (Supporting)<br/>PaymentIntent Aggregate"]
    Stripe["Stripe PSP (Generic / External)"]
    Notify["Notification Context (Supporting)<br/>NotificationDispatch"]

    Checkout -- "Customer-Supplier / OHS + PL (REST)" --> Inventory
    Checkout -- "Customer-Supplier / OHS + PL (REST)" --> Payment
    Payment -- "ACL (Anti-Corruption Layer)" --> Stripe
    Checkout -. "Published Language (Kafka: order.confirmed)" .-> Notify
    Payment -. "Published Language (Kafka: payment.captured)" .-> Notify
```

| Context Map Pattern | Direction / Relationship | Checkout Platform Example | When to Use |
|---------------------|--------------------------|---------------------------|-------------|
| **Open Host Service (OHS) + Published Language (PL)** | Upstream exposes a clean, versioned public protocol/schema | `Payment Service` REST API + Avro/JSON `payment.captured` Kafka contract | Multiple downstream consumers; prevents bespoke per-client endpoints |
| **Anti-Corruption Layer (ACL)** | Downstream builds a translator adapter to protect its domain | `StripePaymentAdapter` mapping Stripe's `PaymentIntent` JSON + `"requires_capture"` status into our `AuthorizationResult` | Integrating with external vendors (Stripe) or messy legacy ERPs |
| **Customer-Supplier** | Downstream (Customer) negotiates requirements with Upstream (Supplier) | `Checkout` (Customer) and `Inventory` (Supplier) agree on reservation TTL APIs | Two internal teams in the same org with aligned roadmaps |
| **Conformist** | Downstream blindly adopts Upstream's model as-is | Analytics warehouse ingesting raw upstream events without translation | Upstream won't change (e.g., government tax feed or reporting ETL) |
| **Shared Kernel** | Two contexts share a small, co-owned code/schema library | Shared `Money` & `CurrencyCode` artifact *(use sparingly!)* | Tightly coupled teams; creates deployment/release coordination tax |
| **Separate Ways** | Zero integration; duplicate small logic independently | Checkout vs. Marketing Loyalty Portal | Integration cost exceeds duplication cost |

### 2.3 Tactical DDD: Building Blocks & Transaction Boundaries

1. **Value Objects (VOs):** Immutable, no identity, defined strictly by their attributes (`Money`, `ShippingAddress`, `Sku`, `OrderId`). Self-validating at construction. Two `Money(1999, USD)` instances are equal.
2. **Entities:** Defined by a persistent unique **identity** (`OrderId`, `PaymentId`) that survives attribute mutations over time.
3. **Aggregates & Aggregate Roots (The Hardest & Most Important Rule):**
   - An **Aggregate** is a cluster of Entities and Value Objects treated as a single unit for data changes (e.g., `Order` root + `OrderLineItem` child entities).
   - **Rule 1 (Single Entry Point):** External callers only hold a reference to the **Aggregate Root** (`Order`), never mutate `OrderLineItem` directly.
   - **Rule 2 (True Invariants Protected Synchronously):** `Order.totalAmount` must always equal the sum of `lineItems` minus `discount`. `Order` enforces this in memory before persistence.
   - **Rule 3 (One Transaction = One Aggregate):** Never update `Order` and `StockReservation` in one cross-aggregate ACID transaction if they live in separate contexts or even separate aggregates within a modular monolith. Reference other aggregates **by ID only** (`UUID customerId`, `UUID orderId`), and propagate cross-aggregate effects via **Domain Events + Outbox**.
   - **Rule 4 (Keep Aggregates Small):** Avoid massive collections inside an aggregate (`Customer` holding 50,000 `Orders` causes memory bloat and optimistic locking contention).
4. **Domain Services vs. Application Services:**
   - **Domain Service:** Pure stateless business logic spanning multiple domain objects that doesn't fit inside one entity (e.g., `DiscountEligibilityPolicy.applyBestPromo(order, customerTier)`). Zero DB/HTTP calls.
   - **Application Service:** Thin orchestrator (`PlaceOrderService`) managing `@Transactional`, loading aggregates via `Repository`, invoking aggregate methods, and saving/publishing events.
5. **Repositories vs. DAOs:**
   - **DAO:** Table-centric (`OrderLineItemDao.updatePriceByOrderId(...)`), encourages bypassing aggregate invariants.
   - **Repository:** Aggregate-Root-centric (`OrderRepository.findById(OrderId)`, `save(Order)`), acts like an in-memory collection of complete aggregates.
6. **Domain Events:** Immutable past-tense facts (`OrderPlaced`, `PaymentAuthorized`, `StockReservationExpired`) emitted when an aggregate transitions state.

---

## 3. Practical Java 21 / Spring Boot 3.4 Code (Checkout Platform)

### 3.1 Value Objects (`Java 21 Records`) & Typed IDs

Using Java 21 `record` with compact constructors makes Value Objects concise, immutable, and self-validating—eliminating primitive obsession (`UUID`, `BigDecimal`, `String` swapped by mistake):

```java
// Strongly-typed ID Value Object
public record OrderId(UUID value) {
    public OrderId {
        Objects.requireNonNull(value, "orderId must not be null");
    }
    public static OrderId newId() { return new OrderId(UUID.randomUUID()); }
}

// Self-validating Money Value Object (minor units / BigDecimal with Currency)
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount required");
        Objects.requireNonNull(currency, "currency required");
        if (amount.scale() > currency.getDefaultFractionDigits()) {
            throw new IllegalArgumentException("Scale exceeds currency precision: " + currency);
        }
    }

    public static Money zero(Currency currency) {
        return new Money(BigDecimal.ZERO.setScale(currency.getDefaultFractionDigits()), currency);
    }

    public Money add(Money other) {
        if (!this.currency.equals(other.currency)) {
            throw new IllegalArgumentException("Currency mismatch: " + currency + " vs " + other.currency);
        }
        return new Money(this.amount.add(other.amount), this.currency);
    }

    public Money multiply(int quantity) {
        if (quantity < 0) throw new IllegalArgumentException("Quantity cannot be negative");
        return new Money(this.amount.multiply(BigDecimal.valueOf(quantity)), this.currency);
    }
}
```

### 3.2 Aggregate Root Protecting Invariants & Recording Domain Events

Notice how `Order` references `CustomerId` by ID (not a `@ManyToOne Customer` object graph), protects the non-empty line-item invariant, and records domain events cleanly without coupling to Kafka:

```java
public sealed interface OrderDomainEvent permits OrderConfirmedEvent, OrderCancelledEvent {
    OrderId orderId();
    Instant occurredAt();
}

public record OrderConfirmedEvent(OrderId orderId, UUID paymentId, Money total, Instant occurredAt)
        implements OrderDomainEvent {}

public record OrderCancelledEvent(OrderId orderId, String reason, Instant occurredAt)
        implements OrderDomainEvent {}

public class Order {
    private final OrderId id;
    private final UUID customerId;                 // Cross-aggregate reference BY ID ONLY
    private final List<OrderLineItem> items = new ArrayList<>();
    private Money totalAmount;
    private OrderStatus status;
    private long version;                          // Optimistic locking guard
    private final List<OrderDomainEvent> domainEvents = new ArrayList<>();

    private Order(OrderId id, UUID customerId, List<OrderLineItem> items, Currency currency) {
        if (items == null || items.isEmpty()) {
            throw new IllegalArgumentException("Order must contain at least one line item");
        }
        this.id = id;
        this.customerId = Objects.requireNonNull(customerId);
        this.items.addAll(items);
        this.totalAmount = recalculateTotal(currency);
        this.status = OrderStatus.PENDING_PAYMENT;
    }

    public static Order place(UUID customerId, List<OrderLineItem> items, Currency currency) {
        return new Order(OrderId.newId(), customerId, items, currency);
    }

    // Aggregate Root enforces invariant: cannot modify items after payment confirmation
    public void addItem(OrderLineItem newItem) {
        if (status != OrderStatus.PENDING_PAYMENT) {
            throw new IllegalStateException("Cannot modify items in status " + status);
        }
        this.items.add(newItem);
        this.totalAmount = recalculateTotal(this.totalAmount.currency());
    }

    public void confirmPayment(UUID paymentId) {
        if (status == OrderStatus.CONFIRMED) return; // Idempotent guard
        if (status != OrderStatus.PENDING_PAYMENT) {
            throw new IllegalStateException("Invalid transition to CONFIRMED from " + status);
        }
        this.status = OrderStatus.CONFIRMED;
        this.domainEvents.add(new OrderConfirmedEvent(id, paymentId, totalAmount, Instant.now()));
    }

    public List<OrderDomainEvent> pullDomainEvents() {
        List<OrderDomainEvent> copy = List.copyOf(domainEvents);
        domainEvents.clear();
        return copy;
    }

    private Money recalculateTotal(Currency currency) {
        return items.stream()
                .map(OrderLineItem::subtotal)
                .reduce(Money.zero(currency), Money::add);
    }
}
```

### 3.3 Anti-Corruption Layer (ACL) Around Stripe PSP

The **Payment Context** never leaks Stripe's terminology (`"requires_capture"`, `"succeeded"`, `amount` in minor-unit `long` cents) into `PaymentIntent`:

```java
// Domain Port owned by Payment Context
public interface PaymentGatewayPort {
    AuthorizationResult authorize(PaymentId paymentId, Money amount, String cardToken, String idempotencyKey);
}

public sealed interface AuthorizationResult permits AuthorizationResult.Authorized, AuthorizationResult.Declined {
    record Authorized(String pspReference, Instant authorizedAt) implements AuthorizationResult {}
    record Declined(String failureCode, boolean retryable) implements AuthorizationResult {}
}

// ACL Adapter translating Stripe's external model -> Payment Context's Ubiquitous Language
@Component
public class StripePaymentAclAdapter implements PaymentGatewayPort {
    private final StripeRestClient stripeClient;

    public StripePaymentAclAdapter(StripeRestClient stripeClient) {
        this.stripeClient = stripeClient;
    }

    @Override
    public AuthorizationResult authorize(PaymentId paymentId, Money amount, String cardToken, String idempotencyKey) {
        long minorUnits = amount.amount().movePointRight(amount.currency().getDefaultFractionDigits()).longValueExact();
        StripeCreateIntentReq req = new StripeCreateIntentReq(
                minorUnits,
                amount.currency().getCurrencyCode().toLowerCase(),
                cardToken,
                "manual" // Stripe-specific capture_method stays hidden inside ACL
        );

        StripeIntentResp resp = stripeClient.createPaymentIntent(req, idempotencyKey);
        return switch (resp.status()) {
            case "requires_capture", "succeeded" ->
                    new AuthorizationResult.Authorized(resp.id(), Instant.now());
            case "requires_payment_method" ->
                    new AuthorizationResult.Declined(mapDeclineReason(resp.lastPaymentErrorCode()), false);
            default ->
                    new AuthorizationResult.Declined("PSP_TEMPORARY_UNAVAILABLE", true);
        };
    }

    private String mapDeclineReason(String stripeCode) {
        return switch (stripeCode == null ? "" : stripeCode) {
            case "insufficient_funds" -> "INSUFFICIENT_FUNDS";
            case "expired_card" -> "CARD_EXPIRED";
            default -> "CARD_DECLINED";
        };
    }
}
```

---

## 4. Trade-offs & Comparisons

| Decision Axis | Option A | Option B | Principal Architect Guidance |
|---------------|----------|----------|------------------------------|
| **Domain Modeling Depth** | **Anemic Domain Model** (data-bag `@Entity` + fat `@Service`) | **Rich DDD Aggregate** (behavior + invariants inside domain classes) | Use Anemic/CRUD for **Supporting/Admin** slices; use **Rich Aggregates** for **Core** state machines (`Order`, `PaymentIntent`). |
| **Aggregate Sizing** | **Large Aggregate** (e.g., `Customer` contains `List<Order>`) | **Small Aggregate** (`Order` references `CustomerId`; eventual consistency across aggregates) | Default to **Smallest Aggregate** that still protects a true invariant. Large aggregates cause lock contention and OOMs. |
| **Cross-Context Integration** | **Shared Kernel / Shared DB** | **OHS + Published Language + ACL** | Avoid Shared DBs completely. Share only stable, primitive kernels (`Money`) if teams co-deploy; otherwise prefer OHS + ACL. |
| **Tactical DDD vs. Spring Data JPA** | Pure domain classes + separate `@Entity` + mapper | Direct JPA `@Entity` as Aggregate Root (with `@Embedded` VOs) | Direct JPA `@Entity` reduces boilerplate in a cohesive service, *provided* setters stay private and repositories only expose Roots. Separate them when Hibernate lifecycle fights domain purity. |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Confusing "Database Entity" with "DDD Bounded Context":** Creating a `UserService`, `OrderService`, and `OrderItemService` splits one Aggregate across microservices—forcing distributed joins and distributed transactions. **Aggregates must never be split across services;** a service owns one or more complete Bounded Contexts.

> **⚠️ Gotcha 2 — Giant Aggregates Causing Optimistic Lock Contention:** Putting `List<Order>` inside `Customer` or `List<StockReservation>` inside `SkuInventory` means every concurrent checkout on a hot SKU mutates the same root row and triggers `OptimisticLockException` storms. Model `StockReservation` as its own Aggregate referencing `skuId` and `orderId`.

> **⚠️ Gotcha 3 — Leaking Internal Domain Objects as Published Language:** Serializing your internal JPA `@Entity` or domain `Order` directly onto a Kafka topic couples all downstream consumers (`Notification`, `Analytics`, `ERP`) to your internal refactoring. Map to an explicit, versioned **Integration Event** (`OrderConfirmedV1`) at the Outbox boundary.

> **⚠️ Gotcha 4 — Doing Tactical DDD Without Strategic DDD:** Teams adopt Value Objects, Repositories, and Domain Events everywhere inside a tangled monolith whose Bounded Contexts are wrong. That just gives you *cleanly patterned spaghetti*. Always lock **Bounded Contexts and Context Maps first**.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (How to Frame DDD at 14 YoE):** *"At a Staff/Principal level, DDD is 80% Strategic and 20% Tactical. I start by identifying **Core vs. Supporting vs. Generic** subdomains so we don't over-engineer commodity integrations, define **Bounded Contexts** around language and business capabilities—not database tables—and protect boundaries with **Anti-Corruption Layers** and **Published Languages**. Inside Core contexts, I enforce **small Aggregates** where one transaction modifies one Aggregate Root and cross-aggregate consistency flows asynchronously via Domain Events + Transactional Outbox."*

> **🎯 Interview Tip (Bridging Enterprise Architecture to Code):** *"In my Enterprise Architecture work, Bounded Contexts and Context Maps were how we aligned multiple product teams and legacy ERPs without building a shared-database hairball. Back in Java 21, those exact boundaries map cleanly to **Spring Modulith** modules, Java `record` Value Objects, `sealed` Domain Events, and explicit Repository ports."*
