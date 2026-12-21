# 03 — End-to-End Staff System Design Walkthrough Case Studies

> **Tracker ID:** `SD-03`  
> **Prerequisites:** [`01-bridging-ea-gap-and-senior-positioning.md`](01-bridging-ea-gap-and-senior-positioning.md), [`02-system-design-interview-framework.md`](02-system-design-interview-framework.md)  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE)  
> **Reference Stack:** Java 21 · Spring Boot 3.4 · PostgreSQL 16 · Redis 7.4 · Apache Kafka 3.8 · AWS/Kubernetes

---

This note applies the 6-step framework from `SD-02` to the **three highest-probability Staff/Principal backend case studies**, complete with capacity math, API & PostgreSQL/Redis contracts, C2 & Sequence diagrams, and production failure deep dives.

---

## Case Study 1: Resilient Order & Payment Fulfillment System

### 1.1 Concept / Mental Model & Requirements
Design an e-commerce **Order & Payment Platform** that guarantees **zero lost orders, zero double-charges, and auditable financial state**, even when downstream Payment Service Providers (PSPs like Stripe/Adyen) time out, pods crash mid-checkout, or clients double-click "Pay".

| Requirement | Concrete Target / Constraint |
|-------------|------------------------------|
| **Functional Scope** | Place order, reserve inventory, authorize/capture payment via external PSP, query order status, handle async PSP webhooks. *(Out of scope: catalog search, cart UI, tax calculation)* |
| **Scale** | `5M` orders/day (`~60 avg RPS`, `600 peak RPS` at 10x flash sale); `6,000 peak read RPS` (10:1) |
| **Latency SLO** | Order placement ACK `p99 < 300ms` (decoupled from slow PSP) or sync auth `p99 < 1.5s`; Status read `p99 < 40ms` |
| **Consistency** | **Strict ACID** on Order state, Inventory reservation, and **Double-Entry Ledger**; Eventual consistency (`< 500ms`) across async Saga steps |
| **Availability** | `99.99%` Multi-AZ active-active; RPO = `0` for committed financial transactions |

### 1.2 Back-of-the-Envelope Capacity Math
- **Write Load:** `5M / 10^5 = 50–60 avg RPS`, `600 peak RPS`. Each order triggers ~4–6 DB writes (order + items + outbox + payment attempt + 2 ledger entries) = `~3,600 write ops/sec` at peak.
- **Storage (5 Years):** `~3 KB/order` across normalized tables + ledger = `15 GB/day` → `~27 TB` in 5 years (`~38 TB` with indexes). **Verdict:** Single **PostgreSQL 16** primary cluster (partitioned monthly by `created_at`) + Read Replicas handles 3,600 writes/sec comfortably, avoiding distributed 2PC complexity; archive partitions `> 12 months` to **Amazon S3 (Parquet)** for compliance/FinOps.
- **Redis Memory:** Hot order status cache (last 24h) + idempotency short-circuit cache ≈ `5 GB` → easily fits a replicated **Redis 7.4** cluster.

### 1.3 API Contract & Data Model (ER + Double-Entry Ledger)

```http
POST /v1/orders
Authorization: Bearer <jwt>
Idempotency-Key: 9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d
Content-Type: application/json

{
  "userId": "usr_1042",
  "currency": "USD",
  "totalCents": 14900,
  "items": [{ "skuId": "sku_99", "qty": 1, "unitPriceCents": 14900 }],
  "paymentMethodToken": "pm_tok_visa_4242"
}
```
- **Response:** `202 Accepted` (async Saga) or `201 Created` with `orderId`, `status: PAYMENT_PENDING`, and `Location: /v1/orders/{orderId}`. Reusing the same `Idempotency-Key` with the same payload hash returns the stored response; reusing it with a **different** payload hash returns `422 Unprocessable Entity`.

```text
  ┌───────────────────────────┐       ┌───────────────────────────────┐
  │ orders                    │       │ payments                      │
  ├───────────────────────────┤       ├───────────────────────────────┤
  │ PK id (UUIDv7)            │◄──1:N─│ PK id (UUIDv7)                │
  │ UK idempotency_key        │       │ FK order_id                   │
  │    request_hash           │       │ UK psp_idempotency_key        │
  │    user_id, total_cents   │       │    psp_tx_id (nullable)       │
  │    status (ENUM)          │       │    status (INIT/UNKNOWN/CAPT) │
  │    version (INT @Version) │       │    amount_cents, currency     │
  └─────────────┬─────────────┘       └──────────────┬────────────────┘
                │                                    │
                ▼ 1:N                                ▼ 1:N (Immutable Append-Only)
  ┌───────────────────────────┐       ┌───────────────────────────────┐
  │ outbox_events             │       │ ledger_entries (Double-Entry) │
  ├───────────────────────────┤       ├───────────────────────────────┤
  │ PK id (BIGSERIAL)         │       │ PK id (UUIDv7)                │
  │    aggregate_id           │       │    tx_group_id (UUID)         │
  │    event_type, payload    │       │    account_id (BUYER/MERCH)   │
  │    status (NEW/SENT)      │       │    direction (DEBIT / CREDIT) │
  └───────────────────────────┘       │    amount_cents (CHECK > 0)   │
                                      └───────────────────────────────┘
```

> **Why Double-Entry Ledger?** Never store balance as a mutable `UPDATE accounts SET balance = balance - 100` column alone. Every financial movement writes **two immutable rows** (`DEBIT` buyer clearing + `CREDIT` merchant payable) sharing a `tx_group_id` where `SUM(DEBIT) == SUM(CREDIT)`. Refunds/chargebacks append compensating entries—making audit reconciliation exact.

### 1.4 C2 Architecture & Saga Sequence Flow

```mermaid
sequenceDiagram
    autonumber
    actor C as Client
    participant GW as API Gateway
    participant OS as Order Service (Boot 3.4)
    participant PG as Postgres 16 (ACID)
    participant K as Kafka 3.8 (Outbox/Debezium)
    participant INV as Inventory Service
    participant PAY as Payment Service
    participant PSP as External PSP

    C->>GW: POST /v1/orders (Idempotency-Key)
    GW->>OS: Forward (JWT verified)
    OS->>PG: TX: Check idempotency_key + Insert Order(PENDING) + Insert Outbox
    PG-->>OS: Commit OK
    OS-->>C: 202 Accepted (orderId, PENDING)

    PG->>K: Debezium CDC publishes OrderCreated (key=orderId)
    K->>INV: Consume OrderCreated
    INV->>PG: Reserve stock (Optimistic / SKIP LOCKED)
    INV->>K: Publish InventoryReserved (or StockFailed)

    K->>PAY: Consume InventoryReserved
    PAY->>PG: TX1: Insert Payment(PROCESSING, psp_key)
    PAY->>PSP: POST /charges (psp_idempotency_key, 3s timeout)
    alt PSP Returns 200 Captured
        PSP-->>PAY: psp_tx_id = ch_123
        PAY->>PG: TX2: Payment=CAPTURED + Double-Entry Ledger + Outbox(PaymentSucceeded)
    else PSP Timeout / 504 (Ambiguous State!)
        PAY->>PG: TX2: Payment=UNKNOWN + Outbox(ReconcilePayment)
        Note over PAY,PSP: Reconciliation job polls PSP by psp_idempotency_key or waits for Webhook
    else PSP Returns 402 Declined
        PAY->>PG: TX2: Payment=FAILED + Outbox(PaymentFailed)
        K->>INV: Compensate: Release reserved stock
        K->>OS: Mark Order=CANCELLED
    end
```

### 1.5 Deep Dives, Failure Modes & Trade-offs

1. **Saga Pattern: Orchestration vs. Choreography:**
   - **Choreography** (event-driven above) works well for 3–4 steps (`Order → Inventory → Payment → Notification`) with loose coupling.
   - **Orchestration** (dedicated `OrderSagaOrchestrator` state machine or Temporal) becomes superior once workflows grow to `5+` steps (split shipments, partial refunds, fraud checks, loyalty points) because cyclic/dead-letter compensation rules are visible in one place.
2. **Preventing Double-Charges Under Partial Failures (3-Layer Defense):**
   - **Layer 1 (Client → Order API):** `Idempotency-Key` stored with a `UNIQUE` index in PostgreSQL (`ON CONFLICT DO NOTHING`) stops concurrent double-clicks.
   - **Layer 2 (Kafka Consumer):** Consumer stores `event_id` in `processed_events` inside the **same** local DB transaction as business state changes (handling Kafka at-least-once redelivery).
   - **Layer 3 (Payment → PSP):** Always pass a deterministic `psp_idempotency_key` (`payment.id`) to the PSP. If the HTTP call times out (`UNKNOWN`), **never create a new `payment.id` on retry**—reuse the same key or query PSP status first.
3. **Hot-SKU Inventory Contention:**
   - During a flash sale, 500 concurrent requests updating `WHERE sku_id = 'iphone_16'` serialize on a single Postgres row lock.
   - **Fix:** (a) Use atomic conditional update `UPDATE inventory SET available = available - ? WHERE sku_id = ? AND available >= ?` (no read-modify-write round trip), or (b) **Shard hot SKU rows** into `N=10` buckets (`sku_id, bucket_0..9`) or decrement pre-allocated stock counters in **Redis Lua** and asynchronously sync to Postgres.

---

## Case Study 2: High-Throughput Multi-Channel Notification Service

### 2.1 Concept / Mental Model & Requirements
Design a platform-wide **Notification Service** used by internal microservices (Auth, Orders, Marketing) to deliver **Push (FCM/APNs), Email (SES/SendGrid), and SMS (Twilio)** reliably at scale—without marketing blasts delaying critical login OTPs or blowing vendor rate limits.

| Requirement | Concrete Target / Constraint |
|-------------|------------------------------|
| **Functional Scope** | Ingest notification triggers, check user opt-in/preferences, render templates, route to channel vendors, track delivery status & retries. |
| **Scale** | `100M` notifications/day (`~1,150 avg RPS`); burst fan-out of **`50,000 RPS`** during breaking alerts / promo campaigns |
| **Latency SLO** | **P0 Critical (OTP / 2FA):** `< 2s` end-to-end; **P1 Transactional (Order Receipt):** `< 30s`; **P2 Marketing:** `< 5 min` |
| **Delivery Guarantee** | At-least-once delivery with client deduplication window (don't spam 5 identical SMSs on retry) |
| **Resilience** | Survive external vendor outages via failover + bounded retries + DLQ |

### 2.2 Back-of-the-Envelope Capacity Math
- **Traffic:** `100M / 10^5 = 1,000–1,150 avg RPS`. Peak `50,000 RPS` during a 10-minute bulk broadcast.
- **Kafka Throughput:** `1 KB` event × `50,000/sec` = `50 MB/s` ingress. With `32–64 partitions` per priority topic (`1–2 MB/s` per partition), Kafka 3.8 absorbs the burst effortlessly while downstream workers drain at vendor-safe rates.
- **Storage:** `100M/day * 1 KB` = `100 GB/day` (`~36 TB/year`). Keep only `7–30 days` of hot delivery logs in **PostgreSQL 16 (daily partitions)** or **DynamoDB (TTL enabled)**, and sink older audit logs to **S3** via Kafka Connect.

### 2.3 API Contract & Data Model

```http
POST /v1/notifications
Idempotency-Key: evt_order_9921_confirmed
Content-Type: application/json

{
  "tenantId": "checkout-svc",
  "userId": "usr_1042",
  "priority": "HIGH",              // CRITICAL | HIGH | BULK
  "channels": ["PUSH", "EMAIL"],
  "templateId": "order-confirmed-v3",
  "variables": { "orderNumber": "ORD-8821", "amount": "$149.00" }
}
```

| Table / Store | Key Columns & Purpose |
|---------------|-----------------------|
| `notification_requests` (Postgres / DynamoDB) | `PK request_id`, `UK idempotency_key`, `user_id`, `priority`, `status`, `created_at` |
| `delivery_attempts` (Partitioned by day) | `PK attempt_id`, `request_id`, `channel`, `vendor`, `vendor_msg_id`, `status (SENT/RETRY/DLQ)`, `error_code` |
| `user_preferences` (Postgres + Redis cache) | `PK (user_id, channel, category)`, `opted_in (bool)`, `quiet_hours_tz` *(Note: `CRITICAL` OTP bypasses opt-out)* |
| `templates` (Postgres + Caffeine L1 + Redis L2) | `PK (template_id, locale, version)`, `subject_tpl`, `body_tpl`, immutable versioned content |

### 2.4 C2 Architecture & Priority-Lane Pipeline

```text
  [Producers: Auth / Order / Promo]
                 │  (gRPC/REST or Direct Kafka)
                 ▼
  [Notification Ingestion API (Spring Boot 3.4)]
     ├── 1. Dedup Check (Redis SET NX idempotency_key, TTL 24h)
     └── 2. Produce to Priority-Isolated Kafka Topics:
            ├── notif.critical   (OTP/Security  — dedicated consumer pool, 0 bulk traffic)
            ├── notif.high       (Order/Payment — medium pool)
            └── notif.bulk       (Marketing     — throttled pool)
                 │
                 ▼
  [Channel Router & Enricher Workers]
     ├── Fetch User Preferences & Contacts (Redis Cache-Aside -> Postgres)
     └── Render Template (In-Memory Caffeine L1 -> Redis L2)
                 │
                 ├──▶ [notif.sms]   ──▶ [SMS Worker]   ──▶ Rate Limiter + CB ──▶ [Twilio / Vonage Failover]
                 ├──▶ [notif.email] ──▶ [Email Worker] ──▶ Rate Limiter + CB ──▶ [AWS SES / SendGrid Failover]
                 └──▶ [notif.push]  ──▶ [Push Worker]  ──▶ Rate Limiter + CB ──▶ [FCM / APNs]
                                                                  │
                                                       (Transient Failure)
                                                                  ▼
                                               [Retry Topics: 10s → 1m → 10m] ──exhausted──▶ [DLQ + Alert]
```

### 2.5 Deep Dives, Failure Modes & Trade-offs

1. **Noisy-Neighbor Isolation (Priority Lanes):**
   - **Never** put `OTP` and `Marketing` notifications on the same Kafka topic! A 5M marketing campaign will fill the consumer lag queue and breach the 2-second OTP SLO.
   - **Solution:** Separate topics (`notif.critical`, `notif.high`, `notif.bulk`) with **dedicated Spring Boot consumer deployments (or isolated `@KafkaListener` concurrency/pods)** so `notif.critical` always has spare CPU and vendor quota.
2. **Enforcing Vendor Rate Limits Across 20 Pods:**
   - Twilio or SES limits your account to, say, `500 req/sec`. If 20 worker pods burst independently, you trigger `429 Too Many Requests` storms.
   - **Solution:** Before calling the vendor SDK, workers acquire a permit from a **distributed Redis Lua Token Bucket** keyed by `vendor:sms:twilio` (or allocate static per-pod token budgets if slightly coarser limits are fine). If exhausted, pause/sleep with jitter or route to a delayed retry topic rather than hammering the vendor.
3. **Provider Failover + Circuit Breaker:**
   - Wrap each vendor client with **Resilience4j CircuitBreaker + TimeLimiter**. When Twilio error rate exceeds `50%` over a 20-call sliding window, the circuit opens and the **Strategy Router** automatically fails over to secondary vendor (`Vonage`) for `CRITICAL`/`HIGH` traffic.
4. **Non-Blocking Retries in Kafka:**
   - Never `Thread.sleep(60_000)` inside a Kafka consumer—that blocks partition polling, triggers `max.poll.interval.ms` timeouts, and causes endless consumer group rebalances!
   - Use **Spring Kafka `@RetryableTopic`** (or dedicated retry topics `notif.sms.retry-10s`, `notif.sms.retry-1m` → `notif.sms.dlq`) so healthy messages keep flowing while failed ones wait off-thread.

---

## Case Study 3: Distributed API Rate Limiter

### 3.1 Concept / Mental Model & Requirements
Design a low-latency **Distributed API Rate Limiter** sitting in front of public APIs and backend microservices to protect downstream databases from abuse, DDoS bursts, and noisy tenants—supporting multi-tier rules (e.g., `100 req/min` per IP, `5,000 req/min` per Enterprise API Key).

| Requirement | Concrete Target / Constraint |
|-------------|------------------------------|
| **Functional Scope** | Evaluate `(client_key, route, rule)` on every request; return `Allow` or `429 Too Many Requests` with standard headers (`X-RateLimit-Remaining`, `Retry-After`). |
| **Scale** | `100,000 RPS` steady, `300,000 RPS` peak across 50+ gateway/service instances |
| **Latency SLO** | Added hot-path latency **`p99 < 3ms`** (must never become slower than the backend API itself) |
| **Accuracy vs Availability** | Prefer **High Availability** over 100% mathematical perfection across datacenters; tolerate ~1–5% drift during Redis failovers |

### 3.2 Back-of-the-Envelope Capacity Math
- **Ops/Sec:** `300,000 peak RPS` × `1` atomic Redis Lua call per request = `300,000 Redis ops/sec`.
- **Shard Count:** One Redis 7.4 shard handles `~80k–100k ops/sec`. **Verdict:** A **6-shard Redis Cluster** (with Multi-AZ replicas) comfortably handles `300k ops/sec` with headroom—or reduce Redis load by 80% using an **L1+L2 Hybrid** (local token batching).
- **Memory:** `10M` active client keys × `~100 bytes` (key + Lua state + TTL overhead) = **`~1 GB` total RAM**. Bandwidth is negligible (`~30 MB/s`).

### 3.3 Algorithm Selection & Gateway Contract

| Algorithm | Memory / Key | Burst Handling | Boundary Spike Bug? | Best Use Case |
|-----------|--------------|----------------|---------------------|---------------|
| **Fixed Window Counter** | 1 integer (~64B) | Poor at edges | **Yes** (2x burst across `:59`–`:01`) | Coarse, non-critical limits |
| **Sliding Window Log** | Sorted Set of timestamps (`O(N)`) | Exact | No | Low-limit, high-security endpoints (e.g., `5 login/min`) |
| **Sliding Window Counter** | 2 integers (prev + curr window) | Smooth approx | No (~0.003% error) | Memory-efficient strict-ish per-minute quotas |
| **Token Bucket** *(Default Pick)* | 2 numbers (`tokens`, `last_refill_ts`) | **Controlled bursts allowed** | No | **General API Gateway rate limiting** (matches AWS API Gateway / Stripe) |

#### HTTP Response Contract
- **Allowed:** `200 OK` + headers `X-RateLimit-Limit: 1000`, `X-RateLimit-Remaining: 742`, `X-RateLimit-Reset: 1735689600`.
- **Throttled:** `429 Too Many Requests` + `Retry-After: 12` + `application/problem+json` body.

### 3.4 C2 Architecture & Atomic Redis Lua Execution

```text
  [Clients] ──HTTPS──▶ [API Gateway / Spring Cloud Gateway Pods (50 instances)]
                             │
                             ├── Rule Config (Caffeine L1, pushed via Redis Pub/Sub / Config Map)
                             │
                             ├── (Optional L1 Local Pre-Check / Fallback)
                             │
                             ▼ (Async Non-Blocking Netty / Lettuce Call, timeout = 5ms)
                       [Redis 7.4 Cluster (6 Shards, Multi-AZ)]
                         └── Atomic EVALSHA (Token Bucket Lua Script)
                               ├── Allowed (1, remaining) ──▶ Forward to [Backend Microservices]
                               └── Denied  (0, retryAfter)──▶ Return 429 + Retry-After
```

#### Atomic Token Bucket Lua Script (Zero Race Condition)
Why Lua? Doing `GET` → compute in Java → `SET` creates a classic read-modify-write race condition under concurrency. A Redis Lua script executes **atomically as a single command** on the Redis shard.

```lua
-- KEYS[1] = ratelimit:{tenant_id}:{route}
-- ARGV[1] = capacity (max burst, e.g. 100)
-- ARGV[2] = refill_rate_per_ms (e.g. 100 / 60000)
-- ARGV[3] = now_ms
-- ARGV[4] = requested_tokens (usually 1)

local bucket = redis.call("HMGET", KEYS[1], "tokens", "last_ts")
local tokens = tonumber(bucket[1])
local last_ts = tonumber(bucket[2])

local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

if tokens == nil then
    tokens = capacity
    last_ts = now
else
    local elapsed = math.max(0, now - last_ts)
    tokens = math.min(capacity, tokens + (elapsed * rate))
    last_ts = now
end

local allowed = 0
local retry_after_ms = 0
if tokens >= requested then
    tokens = tokens - requested
    allowed = 1
else
    retry_after_ms = math.ceil((requested - tokens) / rate)
end

redis.call("HMSET", KEYS[1], "tokens", tokens, "last_ts", last_ts)
-- Expire idle buckets automatically to prevent unbounded Redis RAM growth
local ttl_sec = math.ceil((capacity / rate) / 1000) * 2
redis.call("EXPIRE", KEYS[1], math.max(1, ttl_sec))

return { allowed, math.floor(tokens), retry_after_ms }
```

### 3.5 Deep Dives, Failure Modes & Trade-offs

1. **Fail-Open vs. Fail-Closed When Redis Is Down:**
   - **Fail-Open (Default for General APIs):** If Redis latency exceeds `5ms` or the circuit breaker trips, **allow traffic through** (or fall back to an in-memory per-pod **Caffeine** rate limiter at `limit / active_pod_count`). *Reason:* A monitoring/throttling Redis blip must not cause a 100% customer outage.
   - **Fail-Closed (Auth / Payment / Costly LLM Endpoints):** For `/v1/auth/login` or expensive third-party endpoints where unthrottled traffic causes security breach or runaway spend, fail closed (`503`) or enforce strict local-only pod caps.
2. **Hot-Key Mitigation (1 Tenant = 50% of Traffic):**
   - A single viral API key hashes to **one Redis shard** (`100k ops/sec` ceiling).
   - **Fix:** (a) **Local L1 Batching / Token Leasing:** Gateway pods request chunks of `N=50` tokens from Redis once every few milliseconds and decrement locally in memory (`AtomicLong` / Caffeine), cutting Redis calls by `50x` at the cost of slight overshoot; or (b) **Key Sharding:** Split hot key into `key:shard_0..9` with `limit / 10` per shard.
3. **Time Synchronization Trap:**
   - Never mix wall clocks across 50 gateway pods (`System.currentTimeMillis()`)—NTP clock skew causes negative elapsed times or premature refills. Either use Redis's own `TIME` command inside Lua (or pass gateway time cautiously with `math.max(0, ...)` guard as shown above).

---

## 4. Cross-Case-Study Trade-Off Summary

| Case Study | Primary Bottleneck | Key Architectural Pattern | Biggest Production Trap |
|------------|-------------------|---------------------------|-------------------------|
| **Order & Payment** | Financial consistency & external PSP latency | **Transactional Outbox + Saga + Double-Entry Ledger + Idempotency** | Calling PSP inside `@Transactional`, or retrying an ambiguous timeout with a new key |
| **Notification Service** | Burst fan-out & external vendor rate limits | **Priority-Isolated Kafka Topics + Distributed Token Bucket + Retry Topics/DLQ** | Sharing 1 topic for OTP & marketing; `Thread.sleep()` inside Kafka consumers |
| **Distributed Rate Limiter** | Sub-3ms tail latency & Redis hot-key ceiling | **Atomic Redis Lua Token Bucket + L1 Local Fallback + Circuit Breaker** | Non-atomic `GET/SET` race; failing closed on Redis blip and taking down the whole platform |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Using `KEYS *` or Missing `EXPIRE` in Redis Rate Limiters:**  
> Never create rate-limit buckets without a dynamic `EXPIRE`. Millions of one-off scanner IPs will permanently exhaust Redis RAM and trigger `OOM` or eviction of critical session/cache keys.

> **⚠️ Gotcha 2 — Polling `outbox_events` Without `SKIP LOCKED`:**  
> If you run a multi-pod Outbox Poller instead of Debezium CDC, multiple pods polling `SELECT ... FROM outbox_events WHERE status = 'NEW'` will publish duplicate events or lock-contend unless you use `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 100` (PostgreSQL 16).

> **⚠️ Gotcha 3 — Dropping Payloads Silently Into a DLQ Without Metadata or Replay Tooling:**  
> A DLQ without `original_topic`, `exception_stack`, `trace_id`, and an automated/CLI replay mechanism is just a data graveyard. At Staff level, always specify how ops inspects, fixes, and replays DLQ events safely.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Connect Case Studies to Real Operational Ownership:**  
> *"After walking through the happy path of any of these three systems, proactively volunteer how you'd verify it before launch: 'Before flipping 100% traffic on the Payment Saga, I'd run chaos tests injecting 10s PSP timeouts and pod kills mid-outbox, and watch our reconciliation lag + HikariCP pending threads dashboard.'"*

> **🎯 Interview Tip 2 — Show Cost & Simplicity Instincts:**  
> *"In the Notification or Order system, note how partitioning PostgreSQL by date + archiving old rows to S3 keeps RDS storage flat and predictable, and how starting with a single partitioned Postgres primary avoids premature sharding or cross-AZ chatty consensus overhead."*
