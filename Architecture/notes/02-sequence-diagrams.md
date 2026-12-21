# 02 — Sequence Diagrams (Sync, Async, Auth & Saga Flows)

> **Tracker ID:** `AD-02`  
> **Prerequisites:** `01-c4-model-diagrams.md` (`AD-01`)  
> **Pinned Standards & Stack:** UML 2.5 Sequence Diagrams · Mermaid / PlantUML · Java 21 · Spring Boot 3.4 · OAuth2/PKCE · Kafka

---

## 1. Concept / Mental Model

C4 diagrams (`AD-01`) show **structural truth** (*which containers exist and can talk to each other*), but they are blind to **time, ordering, concurrency, and failure branches**. Two microservices connected by an arrow in C2 could execute sequentially, in parallel, over a 300 ms blocking call, or asynchronously 5 seconds later via Kafka.

A **Sequence Diagram** rotates the architecture onto a **time axis (top-to-bottom)**:
- **Horizontal axis:** Collaborating participants (Actors, Gateways, Services, Brokers, DBs, 3rd-party APIs).
- **Vertical axis:** Chronological execution order, exposing **exact call ordering, blocking wait windows, parallel fan-out, idempotency checkpoints, and failure/compensation paths**.

```text
  C2 Container View (Static)                 Sequence View (Dynamic over Time)
  [Order] ──► [Payment] ──► [Stripe]         Order        Payment        Stripe
                                               │             │             │
                                               │──Authorize─►│             │
                                               │  (idempKey) │──POST /pay─►│
                                               │             │◄──Timeout!──│
                                               │◄──504/Retry─│             │
```

> **Core Mental Model:** In a Senior/Staff interview, draw a Sequence Diagram **whenever correctness depends on ordering or failure handling**—specifically **Auth/Token handshakes**, **distributed Saga transactions**, **webhook reconciliation**, and **race conditions**.

---

## 2. How It Works (Internals & UML 2.5 Notation)

### 2.1 Lifelines, Arrows & Activation Bars

| Notation Element | Mermaid Syntax | UML Meaning & When to Use |
|------------------|---------------|---------------------------|
| **Participant / Actor** | `actor Shopper` / `participant OS as Order Service` | Lifelines across the top; use `actor` for humans, `participant` for services/DBs/brokers |
| **Synchronous Call** | `A->>B: POST /reserve` | Caller **blocks** waiting for response (solid line, filled arrowhead in UML) |
| **Synchronous Return** | `B-->>A: 200 OK (Reservation)` | Control returns to caller (dashed line, open arrowhead) |
| **Asynchronous / Fire-and-Forget** | `A-)B: Publish OrderConfirmed` | Non-blocking send (Kafka publish, webhook enqueue); caller continues immediately |
| **Self-Call** | `A->>A: Validate State & Sign` | Internal step (e.g., local DB transaction, JWT signature check, state transition) |
| **Activation Bar** | `activate B` / `deactivate B` (or `+`/`-` shorthand) | Shows **how long a participant holds a thread/resource** (vital for spotting thread-pool starvation!) |
| **Note** | `Note over A,B: ...` / `Note right of B: ...` | Highlights invariants (`Single DB TX`, `Idempotency-Key = uuid`, `TTL 5m`) |

### 2.2 Combined Fragments (Control Flow Operators)

Never draw only the happy path. UML 2.5 provides framed **Combined Fragments** to capture branching, concurrency, and early exits:

| Fragment | Meaning | Production Use Case |
|----------|---------|---------------------|
| **`alt` / `else`** | Mutually exclusive branches (`if / else`) | `200 OK` vs `402 Card Declined` vs `504 PSP Timeout`; Cache Hit vs Cache Miss |
| **`opt`** | Optional single branch (`if`) | Refresh expired access token; emit audit event only for high-value orders |
| **`loop`** | Repeated execution (`for / while`) | Exponential backoff retries (`loop 3x with jitter`); polling Outbox table |
| **`par` / `and`** | Concurrent execution | Reserve inventory across 2 warehouses in parallel; parallel fan-out of Email + SMS |
| **`break`** | Exits enclosing fragment/sequence immediately | Invalid JWT signature → return `401 Unauthorized` immediately without calling downstream |
| **`critical`** | Atomic / serialized region | `SELECT ... FOR UPDATE` or Redis distributed lock acquisition |
| **`ref`** | Reference to another sequence diagram | `ref over Shopper, IdP: OAuth2 PKCE Login` (keeps main checkout diagram clean) |

---

## 3. Practical Mermaid & ASCII Sequence Diagrams (Checkout Platform)

### 3.1 Flow 1 — OAuth2 Authorization Code + PKCE & Gateway JWT Validation

Authentication flows are classic interview traps because candidates forget **where tokens are exchanged** (client + IdP, *not* proxied through Order Service) and **how the API Gateway validates JWTs without calling the IdP on every request** (cached JWKS public keys).

```mermaid
sequenceDiagram
    autonumber
    actor Shopper
    participant SPA as Storefront SPA (Web/Mobile)
    participant IdP as Identity Provider (OIDC)
    participant GW as API Gateway (Spring Cloud GW)
    participant Redis as Redis (Rate Limit / Revocation)
    participant OS as Order Service

    Note over SPA,IdP: One-time login via OAuth2 Authorization Code + PKCE
    SPA->>SPA: Generate code_verifier & code_challenge (SHA-256)
    Shopper->>SPA: Clicks "Checkout / Sign In"
    SPA->>IdP: GET /authorize (code_challenge, state, scope=orders:write)
    IdP-->>Shopper: Login + MFA Prompt
    Shopper->>IdP: Submits credentials
    IdP-->>SPA: 302 Redirect with authorization_code
    SPA->>IdP: POST /oauth/token (code + code_verifier)
    IdP-->>SPA: access_token (JWT, 15m TTL) + refresh_token (opaque)

    Note over SPA,OS: Authenticated Checkout API Call
    SPA->>GW: POST /api/v1/orders (Authorization: Bearer <JWT>, Idempotency-Key)
    activate GW
    GW->>GW: Verify JWT signature via cached JWKS public keys (in-memory)

    alt JWT invalid or expired
        GW-->>SPA: 401 Unauthorized (Client uses refresh_token silently)
    else JWT valid
        GW->>Redis: Check sliding-window rate limit for sub (userId)
        alt Rate limit exceeded
            GW-->>SPA: 429 Too Many Requests (Retry-After)
        else Allowed
            GW->>OS: POST /internal/orders (X-User-Id, X-Roles, traceparent)
            activate OS
            OS-->>GW: 201 Created / 202 Accepted
            deactivate OS
            GW-->>SPA: 201 Created / 202 Accepted
        end
    end
    deactivate GW
```

### 3.2 Flow 2 — Checkout Happy Path (Sync Edge + Async Saga & Outbox)

Notice the architectural split:
- **Synchronous edge (`~250–350 ms` budget):** Validate order, reserve inventory (`Inventory Service`), authorize payment (`Payment Service` -> `Stripe PSP`), commit `Order` + `OutboxEvent` in one ACID transaction, and return `201 Created` to the shopper.
- **Asynchronous tail (Kafka):** Outbox relay publishes `OrderConfirmed` -> `Notification Service` sends email/SMS and `ERP/WMS` begins warehouse fulfillment **without blocking the HTTP checkout response**.

```mermaid
sequenceDiagram
    autonumber
    participant Client as Storefront SPA
    participant GW as API Gateway
    participant OS as Order Service
    participant ODB as Orders DB (PG + Outbox)
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Stripe as Stripe PSP
    participant Kafka as Kafka (Event Bus)
    participant Notif as Notification Service

    Client->>GW: POST /api/v1/orders (Idempotency-Key: k-123)
    GW->>OS: Forward request + traceparent
    activate OS

    OS->>ODB: INSERT order (status=PENDING) [Unique on idempotency_key]
    activate ODB
    ODB-->>OS: Order persisted (orderId=ord-99)
    deactivate ODB

    OS->>Inv: POST /reservations (orderId=ord-99, items, ttl=5m)
    activate Inv
    Inv-->>OS: 200 OK (reservationId=res-44)
    deactivate Inv

    OS->>Pay: POST /payments/authorize (orderId=ord-99, amount, Idempotency-Key: k-123)
    activate Pay
    Pay->>Pay: Persist PaymentIntent (status=PENDING)
    Pay->>Stripe: POST /v1/payment_intents (Idempotency-Key: k-123)
    activate Stripe
    Stripe-->>Pay: 200 OK (pspRef=pi_abc, status=CAPTURED)
    deactivate Stripe
    Pay->>Pay: Single TX: Update PaymentIntent=CAPTURED + Insert Outbox(PaymentSucceeded)
    Pay-->>OS: 200 OK (paymentId=pay-77, status=CAPTURED)
    deactivate Pay

    Note over OS,ODB: Single ACID Transaction — zero dual-write split!
    OS->>ODB: UPDATE order=CONFIRMED + INSERT outbox(OrderConfirmed)
    OS-->>GW: 201 Created (orderId=ord-99, status=CONFIRMED)
    deactivate OS
    GW-->>Client: 201 Created

    par Async Event Fan-out via Outbox Relay / CDC
        OS-)Kafka: Publish OrderConfirmed (partition key = ord-99)
        Pay-)Kafka: Publish PaymentSucceeded (partition key = ord-99)
    end

    Kafka-)Notif: Deliver OrderConfirmed
    activate Notif
    Notif->>Notif: Deduplicate by eventId, send email/SMS receipt
    deactivate Notif
```

#### Sync vs. Async Latency Budget (ASCII Timeline View)

```text
  t=0ms     t=25ms    t=85ms          t=310ms       t=330ms (HTTP Response Returned!)
  ├─────────┼─────────┼───────────────┼─────────────┼──────────────────────────────────►
  │ Gateway │ Order   │ Inv. Reserve  │ Stripe Auth │ Commit Order+Outbox -> 201 OK
  │ + Auth  │ PENDING │ (Sync ~60ms)  │ (~225ms)    │
                                                    │
                                                    └── Async Kafka Tail (t=350ms..2s):
                                                        • Email/SMS receipt
                                                        • ERP/WMS picking event
```

### 3.3 Flow 3 — Failure, Ambiguous Timeout & Saga Compensation

This is what separates a 14 YoE backend engineer from a mid-level candidate: **explicitly modeling ambiguous timeouts** (where Stripe *might* have charged the card even though our HTTP call timed out) and **compensating inventory** on hard decline.

```mermaid
sequenceDiagram
    autonumber
    participant OS as Order Service
    participant ODB as Orders DB
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Stripe as Stripe PSP
    participant Kafka as Kafka

    Note over OS,Inv: Step 1 already succeeded: res-44 holds stock for 5 min
    OS->>Pay: POST /payments/authorize (orderId=ord-99, Idempotency-Key: k-123)
    activate Pay
    Pay->>Stripe: POST /v1/payment_intents (Idempotency-Key: k-123)
    activate Stripe

    alt Case A: Hard Card Decline (402 Payment Required)
        Stripe-->>Pay: 402 Card Declined (insufficient_funds)
        Pay->>Pay: TX: PaymentIntent=FAILED + Outbox(PaymentFailed)
        Pay-->>OS: 422 Unprocessable Entity (PAYMENT_DECLINED)

        Note over OS,Kafka: Saga Compensation — Release Reserved Stock!
        OS->>ODB: TX: Order=PAYMENT_FAILED + Outbox(OrderCancelled)
        OS-->>OS: Return 402/422 to Client (retry with new card)
        OS-)Kafka: Publish OrderCancelled (reservationId=res-44)
        Kafka-)Inv: Consume OrderCancelled -> Release res-44 immediately

    else Case B: Ambiguous Network Timeout (504 / ReadTimeout)
        Stripe--xPay: SocketTimeoutException after 2000ms (Charge outcome UNKNOWN!)
        deactivate Stripe
        Pay->>Pay: TX: PaymentIntent=UNKNOWN_PENDING_RECONCILE
        Pay-->>OS: 504 Gateway Timeout / PENDING_CONFIRMATION
        deactivate Pay

        OS->>ODB: TX: Order=PAYMENT_PENDING_VERIFICATION
        OS-->>OS: Return 202 Accepted ("Payment processing, check status")

        Note over Pay,Stripe: Async Reconciliation (Webhook OR Polling Job)
        alt Stripe actually succeeded and sends Webhook
            Stripe-)Pay: POST /webhooks/stripe (payment_intent.succeeded, HMAC)
            Pay->>Pay: Verify HMAC, TX: PaymentIntent=CAPTURED + Outbox(PaymentSucceeded)
            Pay-)Kafka: Publish PaymentSucceeded
            Kafka-)OS: Consume PaymentSucceeded -> Order=CONFIRMED
        else Stripe never received request (Reconciliation poll after 30s)
            Pay->>Stripe: GET /v1/payment_intents?idempotency=k-123 -> Not Found / Expired
            Pay-)Kafka: Publish PaymentFailed
            Kafka-)OS: Consume PaymentFailed -> Order=CANCELLED
            Kafka-)Inv: Release res-44 (or TTL expires cleanly at 5m)
        end
    end
```

### 3.4 Mapping Sequence to Java 21 / Spring Boot 3.4 Orchestrator

A sequence diagram should map 1-to-1 to clean application code. Notice how every arrow, timeout, and compensation branch in Flow 2 & 3 corresponds to explicit constructs in `CheckoutOrchestrator`:

```java
// Order Service — Java 21 / Spring Boot 3.4 Checkout Orchestrator
@Service
public class CheckoutOrchestrator {

    private final OrderRepository orderRepo;
    private final InventoryClient inventoryClient; // RestClient with 300ms read timeout
    private final PaymentClient paymentClient;     // RestClient with 2s read timeout + idempotency key
    private final OutboxWriter outboxWriter;

    public CheckoutResult placeOrder(PlaceOrderCommand cmd) {
        // 1. Idempotent PENDING creation (unique constraint on idempotency_key)
        Order order = orderRepo.findByIdempotencyKey(cmd.idempotencyKey())
            .orElseGet(() -> orderRepo.savePending(Order.createPending(cmd)));

        if (order.isTerminalOrConfirmed()) {
            return CheckoutResult.fromExisting(order);
        }

        // 2. Sync Stock Reservation (with TTL fallback if compensation event is delayed)
        ReservationResponse reservation = inventoryClient.reserve(order.id(), cmd.items());

        // 3. Sync Payment Authorization forwarding SAME idempotency key
        try {
            PaymentResponse payment = paymentClient.authorize(
                order.id(), order.total(), cmd.idempotencyKey());

            // 4a. Happy Path: single local ACID TX (Order CONFIRMED + Outbox event)
            confirmOrderAndEmitEvent(order.id(), payment.paymentId(), reservation.reservationId());
            return CheckoutResult.confirmed(order.id());

        } catch (PaymentDeclinedException ex) {
            // 4b. Hard Decline: mark failed + emit OrderCancelled so Inventory releases stock
            failOrderAndCompensate(order.id(), reservation.reservationId(), ex.reason());
            throw ex;

        } catch (PaymentAmbiguousTimeoutException ex) {
            // 4c. Ambiguous Timeout: DO NOT cancel or auto-release yet; wait for Webhook/Reconciler
            markPendingVerification(order.id());
            return CheckoutResult.pendingVerification(order.id());
        }
    }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Choosing the Right Dynamic Diagram

| Diagram Type | Best Question Answered | When to Use | When to Avoid |
|--------------|------------------------|-------------|---------------|
| **Sequence Diagram (`AD-02`)** | *"In what exact time order do services talk, and what breaks on timeout?"* | Auth handshakes, distributed Sagas, webhook/race conditions, multi-hop latency analysis | Complex business branching with 15 conditions owned by 1 service |
| **Activity / Flow Diagram (`AD-03`)** | *"What is the end-to-end business workflow & parallel fork/join?"* | Multi-step business processes, human approvals, batch ETL pipelines | Low-level HTTP headers, retries, and exact inter-service RPC ordering |
| **State Machine Diagram (`AD-06`)** | *"What states and transitions are legal for an entity?"* | `Order` or `PaymentIntent` lifecycle invariants (`PENDING -> CONFIRMED -> REFUNDED`) | Multi-service network choreography |

### 4.2 Orchestration vs. Choreography in Sequence Diagrams

| Dimension | Saga Orchestration (Shown in Flow 2/3) | Saga Choreography (Pure Event-Driven) |
|-----------|----------------------------------------|--------------------------------------|
| **Visual Shape** | Central hub (`Order Service`) calls `Inventory` & `Payment` | Cascading staircase (`Order -> Kafka -> Inventory -> Kafka -> Payment`) |
| **Debuggability** | High — one orchestrator owns state & compensation sequence | Low — flow is scattered across 4 services' Kafka consumers |
| **Coupling** | Orchestrator knows downstream commands (mitigated via ports) | Services stay decoupled, but cyclic event dependencies creep in easily |
| **Checkout Recommendation** | **Preferred for Checkout:** Tight user-facing SLA (`<400 ms`), clear compensation ownership | **Preferred post-Checkout:** `OrderConfirmed` -> Notification, ERP, Analytics |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Drawing Synchronous Arrows for Kafka Events:**  
> Using a solid synchronous arrow (`OS->>Notif: Send Email`) or drawing a return arrow (`Notif-->>OS: Ack`) across Kafka misleads reviewers into thinking `Order Service` waits for email delivery before responding to the user. Always route async events through the broker lifeline (`OS-)Kafka: OrderConfirmed` and `Kafka-)Notif: Deliver`) using asynchronous arrows `-)` with **no return arrow**.

> **⚠️ Gotcha 2 — Treating Network Timeouts as Declines (Double-Charge Bug):**  
> Never issue a **Saga Compensation (`OrderCancelled`)** solely because an HTTP call to Stripe timed out! A `SocketTimeoutException` means the request might have succeeded at Stripe. Mark the order `PAYMENT_PENDING_VERIFICATION` and reconcile via webhook or `GET /payment_intents` with the same `Idempotency-Key`.

> **⚠️ Gotcha 3 — "God Sequence Diagrams" with 12+ Lifelines:**  
> Putting Browser, CDN, WAF, API Gateway, Auth Service, Order, Inventory, Payment, Stripe, Kafka, Notification, and ERP on one canvas produces unreadable spaghetti. Split flows along bounded phases using `ref` frames (e.g., Flow 1: Auth, Flow 2: Checkout Core, Flow 3: Post-Order Async Fulfillment).

> **⚠️ Gotcha 4 — Omitting Database + Outbox Atomicity:**  
> If your sequence diagram shows `1. UPDATE orders_db` followed by `2. Publish to Kafka` as two separate unlinked arrows without noting an **Outbox** or **CDC**, an experienced interviewer will immediately ask: *"What if the pod crashes between step 1 and step 2?"* Explicitly label `Single TX: Update Order + Insert Outbox`.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Always Trace One Happy Path and One Ambiguous Failure Path:**  
> After walking through a checkout sequence diagram, proactively say: *"Now let's stress-test step 6—what happens if Stripe charges the card, and the response times out before reaching Payment Service?"* Drawing that `alt` block unprompted demonstrates production scar tissue.

> **🎯 Interview Tip 2 — Call Out Activation Bars as Thread/Connection Pools:**  
> Point to long activation bars in synchronous chains: *"Notice how `Order Service`'s activation bar stays open across both `Inventory` and `Stripe`. Under Java 21 without Virtual Threads—or with bounded HikariCP connections—a slow Stripe endpoint (2s+) will exhaust `Order Service`'s Tomcat threads unless we enforce strict timeouts, bulkheads, and avoid holding DB transactions open during external HTTP calls."*

> **🎯 Interview Tip 3 — Never Hold a DB Transaction Across an External HTTP Call:**  
> Highlight in your sequence diagram that `Order Service` commits `PENDING` and **releases the DB connection** *before* calling `Inventory` and `Payment`, then opens a second short transaction to commit `CONFIRMED + Outbox`. Holding a PostgreSQL transaction open across a 300 ms Stripe call is a classic connection-pool exhaustion anti-pattern.
