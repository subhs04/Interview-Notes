# 06 — State Machine Diagrams & Lifecycle Enforcement

> **Tracker ID:** `AD-06`  
> **Prerequisites:** `02-sequence-diagrams.md` (`AD-02`), `05-uml-class-component-deployment-diagrams.md` (`AD-05`)  
> **Pinned Standards & Stack:** UML 2.5 Statecharts · Mermaid `stateDiagram-v2` · Java 21 (`sealed interface`, `enum`, Pattern Matching) · Spring Boot 3.4 · PostgreSQL / Spring Data JPA

---

## 1. Concept / Mental Model

Every non-trivial backend entity—an `Order`, a `PaymentIntent`, a `StockReservation`, a `LoanApplication`—moves through a finite set of business states over time. Teams that model lifecycles with ad-hoc boolean flags (`isPaid`, `isCancelled`, `isRefunded`, `isDisputed`) inevitably ship **impossible states** (`isPaid = true && isCancelled = true && isRefunded = false`) and race-condition bugs.

A **Finite State Machine (FSM)**—and its richer UML 2.5 form, the **Harel Statechart**—makes illegal states and illegal transitions explicit, visible, and enforceable:

```text
  Ad-Hoc Status Flags (Fragile)               Explicit State Machine (Safe)
  ──────────────────────────────               ─────────────────────────────
  isAuthorized = true                          Current State: AUTHORIZED
  isCaptured   = false                         Event:         CAPTURE_REQUESTED
  isCancelled  = true   <-- Impossible?        Guard:         [amount <= authorizedAmount]
  if (!isCancelled && isAuth...) { ... }       Transition:    AUTHORIZED ──► CAPTURED
                                               Action:        emit PaymentCapturedEvent
```

> **Core Mental Model:** A State Machine diagram answers *"What states can this single entity be in, which events trigger transitions, under what guard conditions, and what side-effect actions fire?"* Use **Sequence Diagrams (`AD-02`)** for cross-service conversations, and **State Machine Diagrams (`AD-06`)** to lock down the legal lifecycle of a single Aggregate Root.

---

## 2. How It Works (UML 2.5 Statechart Internals)

### 2.1 Core Building Blocks

| Element | UML Notation | Meaning | Checkout Platform Example |
|---------|--------------|---------|---------------------------|
| **Initial Pseudostate** | Filled black circle `●` (`[*]` in Mermaid) | Entry point when the entity is first instantiated | `[*] --> CREATED` |
| **Simple State** | Rounded rectangle | Stable resting condition awaiting an event | `PAYMENT_PENDING`, `AUTHORIZED` |
| **Transition** | Arrow labeled `event [guard] / action` | Deterministic move from Source → Target state | `authorize [validCard] / reserveStock()` |
| **Guard Condition** | Square brackets `[boolean expr]` | Pure predicate evaluated *before* transition fires; no side effects | `[retries < 3]`, `[expiresAt > now]` |
| **Effect / Action** | Slash `/ action()` | Atomic side effect or domain event emitted during transition | `/ recordOutbox("order.confirmed")` |
| **Internal Behaviors** | `entry / ...`, `exit / ...`, `do / ...` | Actions run upon entering/exiting a state, or ongoing activity while in it | `entry / startExpiryTimer(15m)` |
| **Composite State** | Nested rounded box | Groups sub-states sharing a common outbound transition (e.g., `cancel`) | `ActiveFulfillment` enclosing `AUTHORIZED` + `RESERVED` |
| **Orthogonal Regions** | Dashed divider inside composite state | Independent concurrent sub-lifecycles within one entity | Payment status vs. Fraud Review status |
| **Final State** | Bullseye `◉` (`[*]` target in Mermaid) | Terminal absorbing state; no outbound transitions | `REFUNDED --> [*]`, `CANCELLED --> [*]` |

### 2.2 From Diagram to Production Enforcement

A diagram on Confluence does not prevent a buggy microservice pod or out-of-order Kafka webhook from corrupting production data. Enforcement requires **three layers working together**:

1. **Domain Model Layer (Pure Java 21):** State transitions live inside the `Order` or `PaymentIntent` aggregate (not scattered across services), rejecting illegal transitions deterministically.
2. **Persistence Concurrency Layer (PostgreSQL):** Two concurrent requests (e.g., a Stripe `payment_intent.succeeded` webhook arriving at the exact millisecond a user clicks `POST /orders/{id}/cancel`) must never both read `PAYMENT_PENDING` and overwrite each other. Protect with **Optimistic Locking (`@Version`)** or an **atomic conditional `UPDATE ... WHERE id = :id AND status = :expected`**.
3. **Side-Effect Layer (Transactional Outbox):** Never execute external HTTP calls (Stripe capture) *inside* a DB transaction holding the state lock. Transition to an intermediate state (`CAPTURE_REQUESTED`), commit + outbox, call PSP, then transition to `CAPTURED` or `FAILED`.

---

## 3. Practical Diagrams & Java 21 / Spring Boot 3.4 Implementation

### 3.1 `Order` Lifecycle (Composite & Terminal States)

Notice how placing `PAYMENT_PENDING`, `INVENTORY_RESERVED`, and `PAYMENT_CAPTURED` inside a **Composite State (`ActiveCheckout`)** lets a single `cancelRequested` transition cancel any pre-shipment state cleanly without drawing 3 duplicate arrows:

```mermaid
stateDiagram-v2
    [*] --> CREATED : createOrder()

    state ActiveCheckout {
        [*] --> PAYMENT_PENDING
        PAYMENT_PENDING --> INVENTORY_RESERVED : stockReserved [allSkusAvailable]
        INVENTORY_RESERVED --> PAYMENT_CAPTURED : paymentCaptured [amountMatches]
        PAYMENT_PENDING --> PAYMENT_CAPTURED : paymentCaptured [virtualItemOnly]
    }

    CREATED --> ActiveCheckout : submitCheckout() / start15mTimer()

    ActiveCheckout --> CANCELLED : cancelRequested [notShipped] / releaseStockAndVoid()
    ActiveCheckout --> EXPIRED : ttlElapsed [now > expiresAt] / releaseStock()

    PAYMENT_CAPTURED --> CONFIRMED : confirmOrder() / emitOrderConfirmed()
    CONFIRMED --> SHIPPED : shipmentDispatched [trackingAssigned]
    CONFIRMED --> REFUND_PENDING : refundRequested [withinReturnWindow]

    SHIPPED --> DELIVERED : carrierDelivered
    DELIVERED --> REFUND_PENDING : returnApproved
    REFUND_PENDING --> REFUNDED : refundSettled / emitOrderRefunded()

    CANCELLED --> [*]
    EXPIRED --> [*]
    REFUNDED --> [*]
```

### 3.2 `PaymentIntent` Lifecycle (Handling PSP Timeouts & Webhooks)

Payment state machines must model **uncertainty** (`AMBIGUOUS_TIMEOUT`) rather than pretending every network timeout means failure—otherwise you double-charge customers:

```mermaid
stateDiagram-v2
    [*] --> CREATED : initIntent(idempotencyKey)

    CREATED --> AUTHORIZING : submitToPsp()
    AUTHORIZING --> REQUIRES_ACTION : psp3dsRequired / returnClientSecret()
    REQUIRES_ACTION --> AUTHORIZING : customer3dsCompleted

    AUTHORIZING --> AUTHORIZED : pspApproved
    AUTHORIZING --> FAILED : pspDeclined [hardDecline]
    AUTHORIZING --> AMBIGUOUS_TIMEOUT : networkTimeout / scheduleReconciliation()

    AMBIGUOUS_TIMEOUT --> AUTHORIZED : pollPspSucceeded
    AMBIGUOUS_TIMEOUT --> FAILED : pollPspNotFound

    AUTHORIZED --> CAPTURING : captureRequested
    AUTHORIZED --> VOIDED : cancelBeforeCapture / pspVoid()

    CAPTURING --> CAPTURED : pspCaptureWebhook / emitPaymentCaptured()
    CAPTURING --> CAPTURE_FAILED : pspCaptureError

    CAPTURED --> PARTIALLY_REFUNDED : refundSucceeded [refunded < captured]
    CAPTURED --> REFUNDED : refundSucceeded [refunded == captured]
    PARTIALLY_REFUNDED --> REFUNDED : refundSucceeded [totalRefunded == captured]

    FAILED --> [*]
    VOIDED --> [*]
    REFUNDED --> [*]
```

### 3.3 Java 21 Implementation: Enum Transition Table + Sealed Command/Outcome

For 90% of Spring Boot domain aggregates, a **pure Java 21 `enum` with explicit allowed transitions** (or **`sealed interface` state classes** when states carry different data) beats heavy FSM frameworks:

```java
package com.platform.checkout.order.domain;

import java.time.Instant;
import java.util.EnumSet;
import java.util.Map;
import java.util.Set;

/**
 * Explicit lifecycle for Order.
 * Illegal transitions fail fast inside the domain before touching the DB.
 */
public enum OrderStatus {
    CREATED,
    PAYMENT_PENDING,
    INVENTORY_RESERVED,
    PAYMENT_CAPTURED,
    CONFIRMED,
    SHIPPED,
    DELIVERED,
    REFUND_PENDING,
    REFUNDED,
    CANCELLED,
    EXPIRED;

    private static final Map<OrderStatus, Set<OrderStatus>> ALLOWED_TRANSITIONS = Map.ofEntries(
        Map.entry(CREATED, EnumSet.of(PAYMENT_PENDING, CANCELLED)),
        Map.entry(PAYMENT_PENDING, EnumSet.of(INVENTORY_RESERVED, PAYMENT_CAPTURED, CANCELLED, EXPIRED)),
        Map.entry(INVENTORY_RESERVED, EnumSet.of(PAYMENT_CAPTURED, CANCELLED, EXPIRED)),
        Map.entry(PAYMENT_CAPTURED, EnumSet.of(CONFIRMED, REFUND_PENDING)),
        Map.entry(CONFIRMED, EnumSet.of(SHIPPED, REFUND_PENDING)),
        Map.entry(SHIPPED, EnumSet.of(DELIVERED)),
        Map.entry(DELIVERED, EnumSet.of(REFUND_PENDING)),
        Map.entry(REFUND_PENDING, EnumSet.of(REFUNDED)),
        Map.entry(REFUNDED, EnumSet.noneOf(OrderStatus.class)),
        Map.entry(CANCELLED, EnumSet.noneOf(OrderStatus.class)),
        Map.entry(EXPIRED, EnumSet.noneOf(OrderStatus.class))
    );

    public boolean canTransitionTo(OrderStatus target) {
        return ALLOWED_TRANSITIONS.getOrDefault(this, Set.of()).contains(target);
    }

    public boolean isTerminal() {
        return ALLOWED_TRANSITIONS.getOrDefault(this, Set.of()).isEmpty();
    }
}
```

When different states carry **different required fields** (e.g., `Shipped` always has a `trackingNumber`; `Cancelled` always has a `reason`), model the state itself as a **Java 21 `sealed interface`** so the compiler enforces state-specific invariants:

```java
package com.platform.checkout.payment.domain;

import java.time.Instant;
import java.util.UUID;

public sealed interface PaymentLifecycle permits
        PaymentLifecycle.Created,
        PaymentLifecycle.Authorizing,
        PaymentLifecycle.Authorized,
        PaymentLifecycle.AmbiguousTimeout,
        PaymentLifecycle.Captured,
        PaymentLifecycle.Failed {

    record Created(UUID paymentId, String idempotencyKey) implements PaymentLifecycle {}
    record Authorizing(UUID paymentId, Instant submittedAt) implements PaymentLifecycle {}
    record Authorized(UUID paymentId, String pspAuthRef, Instant expiresAt) implements PaymentLifecycle {}
    record AmbiguousTimeout(UUID paymentId, int reconcileAttempts) implements PaymentLifecycle {}
    record Captured(UUID paymentId, String pspCaptureRef, Instant capturedAt) implements PaymentLifecycle {}
    record Failed(UUID paymentId, String declineCode, boolean retryable) implements PaymentLifecycle {}

    /**
     * Pure state transition function: exhaustively checked by Java 21 compiler.
     */
    default PaymentLifecycle onEvent(PaymentEvent event) {
        return switch (this) {
            case Created c when event instanceof PaymentEvent.SubmitToPsp ->
                    new Authorizing(c.paymentId(), Instant.now());

            case Authorizing a when event instanceof PaymentEvent.PspApproved ok ->
                    new Authorized(a.paymentId(), ok.pspRef(), ok.authExpiresAt());

            case Authorizing a when event instanceof PaymentEvent.NetworkTimedOut ->
                    new AmbiguousTimeout(a.paymentId(), 0);

            case AmbiguousTimeout t when event instanceof PaymentEvent.PspApproved ok ->
                    new Authorized(t.paymentId(), ok.pspRef(), ok.authExpiresAt());

            case Authorized auth when event instanceof PaymentEvent.CaptureConfirmed cap ->
                    new Captured(auth.paymentId(), cap.captureRef(), Instant.now());

            case Created _, Authorizing _, Authorized _, AmbiguousTimeout _, Captured _, Failed _ ->
                    throw new IllegalStateTransitionException(
                            "Cannot apply %s in state %s".formatted(event.getClass().getSimpleName(), this));
        };
    }
}
```

### 3.4 Race-Condition-Proof Persistence in Spring Boot 3.4 + PostgreSQL

In-memory transition checks are not enough when two Kubernetes pods process concurrent events for the same `orderId`. Combine **JPA `@Version`** (for aggregate saves) or an **atomic compare-and-set `UPDATE`** (for high-contention webhook/worker transitions) plus an **immutable transition audit log**:

```java
package com.platform.checkout.order.adapter.out.persistence;

import com.platform.checkout.order.domain.OrderStatus;
import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Modifying;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import java.time.Instant;
import java.util.UUID;

public interface OrderJpaRepository extends JpaRepository<OrderJpaEntity, UUID> {

    /**
     * Atomic Compare-And-Swap (CAS) transition at the DB level.
     * Prevents lost updates when a Stripe webhook and a user cancel race.
     * Returns 1 if transition succeeded, 0 if another pod already moved the state.
     */
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
        UPDATE OrderJpaEntity o
           SET o.status = :nextStatus,
               o.version = o.version + 1,
               o.updatedAt = :now
         WHERE o.id = :orderId
           AND o.status = :expectedStatus
           AND o.version = :expectedVersion
        """)
    int transitionStatusCas(@Param("orderId") UUID orderId,
                            @Param("expectedStatus") OrderStatus expectedStatus,
                            @Param("nextStatus") OrderStatus nextStatus,
                            @Param("expectedVersion") long expectedVersion,
                            @Param("now") Instant now);
}
```

```java
// Inside Application Service (@Transactional):
int updatedRows = orderRepo.transitionStatusCas(
        order.id(), OrderStatus.PAYMENT_PENDING, OrderStatus.PAYMENT_CAPTURED, order.version(), Instant.now());

if (updatedRows == 0) {
    // Re-read current state: if already PAYMENT_CAPTURED (duplicate webhook), treat as idempotent no-op!
    // If CANCELLED, trigger compensation refund via Outbox instead of failing silently.
    throw new ConcurrentOrderStateException(order.id());
}
transitionAuditRepo.append(order.id(), OrderStatus.PAYMENT_PENDING, OrderStatus.PAYMENT_CAPTURED, actor);
outboxRepo.save(OrderPaymentCapturedEvent.from(order));
```

---

## 4. Trade-offs & Comparisons

| Implementation Approach | Best For | Pros | Cons / Operational Risk |
|-------------------------|----------|------|-------------------------|
| **Java `Enum` Transition Map** | Standard 5–12 state Spring Boot aggregates (`Order`, `Reservation`) | Zero dependencies, trivial to test, fast, crystal clear in code reviews | Doesn't enforce state-specific fields at compile time |
| **Java 21 `sealed interface` + Pattern Matching** | Complex domains where each state owns distinct invariants (`PaymentLifecycle`) | Compiler exhaustiveness checks; impossible to read `trackingNumber` before `SHIPPED` | Slightly more mapping code to/from flat SQL `orders` table |
| **DB Atomic CAS (`WHERE status = :expected`) + Audit Table** | High-concurrency entities hit by webhooks + API calls + expiry jobs | Race-condition proof across pods without distributed locks | Requires explicit handling when `updatedRows == 0` (idempotent vs conflict) |
| **Spring Statemachine** | Complex hierarchical/orthogonal states, built-in timers, telecom/hardware protocols | Full UML statechart semantics (nested regions, fork/join, guards) | Heavy framework lock-in, non-trivial JPA persistence, awkward concurrency & debugging |
| **Durable Execution (Temporal / Camunda)** | Long-running multi-day cross-service sagas (Order + Fulfillment + Returns) | Built-in retries, durable timers, human-in-the-loop signals, visual history | Extra infrastructure cluster; overkill for single-aggregate state transitions |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Webhook vs. User Cancel Race (Lost Update):** If `OrderService` reads `status = PAYMENT_PENDING` in Pod A (handling user cancel) and Pod B reads `status = PAYMENT_PENDING` (handling `payment.captured` webhook) at the same time, naive `save()` overwrites the state and either leaks inventory or fails to refund a captured charge. **Always** guard transitions with `@Version` or `WHERE status = :expectedStatus` and handle `0 rows updated` explicitly (idempotent no-op vs. compensating refund).

> **⚠️ Gotcha 2 — Holding a `@Transactional` DB Lock During External PSP Calls:** Never call `stripeClient.capture()` *inside* a database transaction while transitioning `AUTHORIZED -> CAPTURED`. If Stripe hangs for 8 seconds, your HikariCP connection pool exhausts across all checkout traffic. Use the two-step state pattern: `AUTHORIZED -> CAPTURING` (commit DB) → call Stripe → `CAPTURING -> CAPTURED` (commit DB + Outbox).

> **⚠️ Gotcha 3 — Treating Out-of-Order Webhooks as Errors:** PSPs like Stripe can deliver `payment_intent.succeeded` *after* `charge.refunded` or deliver duplicate events. Your state machine must distinguish **idempotent replay** (already in target state → return `200 OK`) from **true illegal transition** (log + alert/DLQ or apply monotonic state precedence).

> **⚠️ Gotcha 4 — Over-Engineering with Spring Statemachine:** Dropping Spring Statemachine into a 6-state CRUD `Order` entity adds thread-safety traps (`StateMachine` instances are stateful and not thread-safe by default), painful serialization, and zero real benefit over a 30-line `enum` transition map + `@Version`.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip (14 YoE Framing):** *"In diagrams, I draw a `stateDiagram-v2` with composite states and `[guards]` whenever an entity has non-trivial failure or timeout paths—especially `PaymentIntent` (`AMBIGUOUS_TIMEOUT` reconciliation). In Java 21 / Spring Boot implementation, I keep the transition graph inside the aggregate using an `enum` transition matrix or `sealed interface`, enforce concurrency at PostgreSQL via `@Version` or conditional `UPDATE ... WHERE status = :expected`, and record every transition in an append-only audit table alongside an Outbox event."*

> **🎯 Interview Tip (Single-Entity FSM vs. Distributed Saga):** Clearly separate the two if asked: *"A State Machine governs the legal lifecycle of a **single aggregate** (`Order` or `PaymentIntent`). A **Saga (`AD-02` / `MS-03`)** coordinates transitions across **multiple services**—each participant still protects its own local state with its own FSM."*
