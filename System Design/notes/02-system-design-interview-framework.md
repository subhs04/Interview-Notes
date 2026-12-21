# 02 — System Design Interview Framework (45–60 Min Staff/Principal Playbook)

> **Tracker ID:** `SD-02`  
> **Prerequisites:** [`01-bridging-ea-gap-and-senior-positioning.md`](01-bridging-ea-gap-and-senior-positioning.md)  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE)  
> **Reference Stack:** Java 21 · Spring Boot 3.4 · PostgreSQL 16 · Redis 7.4 · Apache Kafka 3.8 · AWS/Kubernetes

---

## 1. Concept / Mental Model

At **Mid/Senior** level, a system design interview tests whether you can assemble valid boxes and arrows. At **Staff/Principal (14 YoE)** level, it tests **how you navigate ambiguity, quantify bottlenecks before drawing boxes, make explicit trade-offs, and own operational reality (failure modes, observability, security, and FinOps)**.

The biggest trap for a former Enterprise Architect is **staying too high-level** (*"we'll put a message bus and an API gateway here"*) without ever landing on concrete schemas, partitioning keys, pool sizing, or failure recovery. Conversely, the biggest trap for a rusty hands-on engineer is **diving straight into database tables in minute 2** before locking NFRs.

```text
  00–05m │ 1. Requirements & NFRs      ──▶ Lock scope, consistency, latency SLOs, & scale drivers
  05–10m │ 2. Capacity & Bottleneck Math──▶ Derive QPS, storage, bandwidth, & memory (find the bottleneck)
  10–18m │ 3. API & Data Model         ──▶ External contracts, idempotency, storage choice, ER/keys
  18–30m │ 4. High-Level C2 & Flows    ──▶ Containers + happy/failure Sequence diagrams
  30–45m │ 5. Deep Dives & Failure Modes──▶ Partitioning, concurrency, backpressure, observability, FinOps
  45–50m │ 6. Trade-offs & Wrap-up     ──▶ Summarize bottlenecks, accepted risks, & evolution path
```

> **Core Driving Principle:** **Drive the clock proactively.** Say out loud: *"I'll spend 5 minutes aligning on scope and NFRs, 5 minutes on back-of-the-envelope math to locate the real bottleneck, then lock the API and data model before drawing the C2 architecture."* Interviewers love candidates who structure the session and check in at phase boundaries.

---

## 2. How It Works — Phase-by-Phase Execution Playbook

### Phase 1: Functional & Non-Functional Requirements (Minutes 00–05)

Never design for "every user in the world" unless the prompt requires it. Narrow the scope to **3–4 core functional flows** and **4–5 quantified NFRs**.

| Dimension | Questions to Ask & Lock Out Loud | Example Anchor (Order/Payment Platform) |
|-----------|----------------------------------|-----------------------------------------|
| **Functional Core** | What are the top 2–3 user journeys? What is explicitly **out of scope** for today? | Create order, authorize/capture payment, check order status. *Out of scope: catalog search, refunds UI, tax engine.* |
| **Scale & Shape** | DAU/MAU, total requests/day, **read:write ratio**, burst/peak factor? | 10M DAU, 5M orders/day, 10:1 read:write, **5x flash-sale peak** |
| **Latency SLOs** | What is the acceptable **p50 / p99** on the critical path? | Checkout write p99 `< 400ms` (excluding external PSP); Order read p99 `< 50ms` |
| **Consistency & Durability** | Strong ACID vs. eventual consistency? Can we lose or duplicate a record? | **Zero lost/double-charged payments** (ACID + idempotency); order history view can be ~200ms eventually consistent |
| **Availability & RPO/RTO** | 99.9% vs 99.99%? Single-region Multi-AZ vs Multi-region? | `99.99%` (~52 min downtime/yr), Multi-AZ active-active, RPO = 0 for ledger |
| **Security & Compliance** | AuthN/AuthZ, PII/PCI scope, multi-tenancy, data residency? | OAuth2/JWT at Gateway, PCI tokenized via PSP (never store raw PAN), tenant isolation |

---

### Phase 2: Back-of-the-Envelope Capacity Math (Minutes 05–10)

Capacity math is **not** a trivia quiz; it exists to answer one question: **"Where does a single machine break?"** (CPU, RAM, disk IOPS, DB connections, or network bandwidth).

#### Cheatsheet Constants (Keep Mental Math Clean)
- **Seconds/day:** `86,400 ≈ 10^5` *(using `10^5` makes division instant; remember `1M req/day ≈ 11.6 RPS ≈ 12 RPS`)*.
- **Peak Multiplier:** Always calculate **Average RPS** first, then multiply by **3x–10x** for **Peak RPS** *(e.g., diurnal spike or flash sale)*.
- **Storage Conversions:** `1 KB = 10^3 B`, `1 MB = 10^6 B`, `1 GB = 10^9 B`, `1 TB = 10^12 B`.
- **Realistic Single-Node Ceilings (Modern AWS Hardware, Pinned Stack):**
  - **Spring Boot 3.4 + Java 21 (Virtual Threads, 4–8 vCPU pod):** ~`2,000–5,000 RPS` for lightweight JSON/Redis APIs; bounded primarily by downstream DB/IO latency.
  - **PostgreSQL 16 (RDS `r6g.2xlarge`, 8 vCPU, 64 GB RAM, GP3 SSD):** ~`5,000–10,000 simple indexed reads/sec`; ~`1,500–4,000 ACID writes/sec` (depends heavily on index count, WAL fsync, and row contention).
  - **Redis 7.4 (Single Shard):** ~`80,000–100,000 ops/sec` (single-threaded command loop; `O(1)` commands, sub-millisecond).
  - **Kafka 3.8 (Single Partition):** ~`10–30 MB/s` or `10k–50k small msgs/sec` per partition; scale horizontally via partitions.

#### Worked Capacity Math Example (5M Orders/Day)
```text
  1. Write QPS:
     5,000,000 orders/day / 100,000 sec/day = 50 avg RPS
     Peak (10x flash sale)                  = 500 peak write RPS
     Read QPS (10:1 ratio)                  = 500 avg / 5,000 peak read RPS

  2. Storage (5-Year Retention):
     ~2 KB per order + payment + ledger + outbox metadata
     5M/day * 2 KB = 10 GB/day
     10 GB/day * 365 * 5 ≈ 18.25 TB (plus ~30–50% B-tree index overhead ≈ 25 TB)
     ──▶ Verdict: Fits PostgreSQL 16 with time-based table partitioning + S3 archival after 1 year!

  3. Cache Memory (Hot Read Working Set — 80/20 Rule):
     Active 24h orders = 10 GB raw; hot 20% in Redis ≈ 2–4 GB RAM
     ──▶ Verdict: Easily fits a single replicated Redis 7.4 node (e.g., 16 GB).

  4. DB Connection Pool Math (HikariCP Trap Check):
     Suppose 20 Spring Boot pods, each with HikariCP maximumPoolSize = 20
     20 pods * 20 connections = 400 concurrent DB connections!
     ──▶ Verdict: Too high for an 8-vCPU Postgres primary (context-switch/lock thrashing).
         Keep pool size = 10/pod (200 total) or route through RDS Proxy / PgBouncer.
```

> **🎯 Interview Tip:** State the **architectural conclusion** right after the math: *"At 500 peak write RPS and 25 TB over 5 years, we do NOT need Cassandra or horizontal DB sharding on day one—PostgreSQL 16 with monthly range partitioning + read replicas handles this cleanly with strict ACID."*

---

### Phase 3: API Contract, Idempotency & Data Model (Minutes 10–18)

Staff engineers define **boundaries and invariants** before drawing microservices.

#### API Contract Checklist
1. **Protocol choice:** Public/partner edge → **REST/JSON** (versioned `/v1/...`, `application/problem+json` for RFC 9457 errors); internal high-QPS service-to-service → **gRPC** or REST over HTTP/2; async boundary → **Kafka event schema** (Avro/Protobuf/JSON Schema with Schema Registry).
2. **Idempotency on mutations:** Every non-idempotent `POST` that mutates money, inventory, or external notifications **must** accept an `Idempotency-Key` header (UUIDv4/v7) and return `409 Conflict` / `422` on payload mismatch or replay the original `201/200` response.
3. **Pagination:** Always specify **cursor/keyset pagination** (`?cursor=eyJ...&limit=50`) over `OFFSET` for large datasets to avoid `O(N)` scans and duplicate/skipped rows under concurrent writes.

#### Storage Selection Decision Matrix

| Access Pattern & Invariant | Best-Fit Technology (Pinned Stack) | Why Not the Alternative? |
|----------------------------|------------------------------------|--------------------------|
| **ACID transactions, double-entry ledger, complex joins, unique constraints** | **PostgreSQL 16** (RDS Multi-AZ) | NoSQL lacks multi-row ACID & foreign-key invariants without painful app-level compensation |
| **Sub-5ms ephemeral state, rate limits, hot counters, session/idempotency cache** | **Redis 7.4** (Lua scripts + AOF/Cluster) | Relational DB row locks & disk fsync choke above a few thousand hot-key updates/sec |
| **Durable ordered event log, fan-out to independent consumers, replayability** | **Apache Kafka 3.8** | Database polling tables don't scale to high fan-out; Redis Pub/Sub drops messages on disconnect |
| **Full-text search, faceted filtering, log analytics** | **OpenSearch / Elasticsearch** | Postgres `LIKE '%term%'` or heavy `GIN` updates degrade OLTP write latency |
| **Immutable blobs, invoices, media, cold archive** | **Amazon S3** + CloudFront | Storing blobs in Postgres bloats WAL, backups, and buffer pool RAM |

---

### Phase 4: High-Level C2 Architecture & Sequence Diagrams (Minutes 18–30)

Draw **two complementary views**:
1. **Static Topology (C2 Container Diagram):** Shows clients, edge/API Gateway, stateless Spring Boot services, datastores, async brokers, and external providers.
2. **Dynamic Flow (Sequence Diagram):** Traces the exact critical path for the primary write flow—explicitly showing **where the transaction boundary starts/ends** and **where async decoupling begins**.

```text
  [Client] ──HTTPS──▶ [AWS ALB + API Gateway (AuthN + Rate Limit)]
                              │
                              ▼
                     [Order Service (Spring Boot 3.4 / Java 21)]
                       ├── Sync Read  ──▶ [Redis 7.4 (Cache-Aside)] ──miss──▶ [Postgres Read Replica]
                       └── Sync Write ──▶ [Postgres 16 Primary (Order + Outbox Row in 1 ACID Tx)]
                                                 │
                                        (Debezium CDC / Poller)
                                                 ▼
                                          [Apache Kafka 3.8]
                                           ├──▶ [Payment Worker] ──▶ [External PSP]
                                           └──▶ [Notification Worker] ──▶ [SES / Twilio]
```

> **⚠️ Gotcha — Synchronous Downstream Calls Inside DB Transactions:**  
> Never call an external payment provider or REST API inside a `@Transactional` method. If the PSP stalls for 10 seconds, that pod holds a PostgreSQL connection open for 10 seconds—exhausting HikariCP across the entire service. Persist state (`PENDING`), commit the DB transaction, then make the network call (or enqueue via Outbox/Kafka).

---

### Phase 5: Deep Dives & Production Readiness (Minutes 30–45)

Do **not** wait passively for the interviewer to pick a deep dive—propose 2–3 high-risk bottlenecks from your math: *"I see three areas worth zooming into: (1) preventing double-charges via Idempotency + Outbox, (2) scaling hot-partition writes in Kafka/Postgres, or (3) failure recovery when the PSP degrades. Where should we start?"*

Always cover these **5 Staff-level Deep-Dive Lenses**:

| Deep-Dive Lens | Concrete Mechanics to Articulate |
|----------------|----------------------------------|
| **1. Scaling & Bottlenecks** | Partitioning/sharding key choice (avoid hot keys like `merchant_id` if one merchant = 40% volume—add salt/sub-shard); Read Replicas + replication lag handling (*"read-your-writes"* via primary routing for 5s or Redis write-through); Redis Lua atomicity; Kafka partition count (`>= max consumer pods`). |
| **2. Failure Modes & Resilience** | **Timeouts** (connect + read, shorter on caller than callee); **Retries** (only on idempotent operations + exponential backoff + full jitter); **Circuit Breaker** (Resilience4j half-open probing); **Bulkhead** (isolate slow vendor pools from healthy endpoints); **DLQ + Replay** strategy. |
| **3. Data Consistency & Concurrency** | Optimistic locking (`@Version`) for low-contention updates; Pessimistic (`SELECT ... FOR UPDATE SKIP LOCKED`) for queue/worker claim or high-contention inventory; Transactional Outbox + Idempotent Consumer (`processed_events` table or Redis `SET NX`). |
| **4. Observability & Operability** | **Golden Signals** (Latency p50/p95/p99, Traffic, Errors, Saturation—Hikari active/pending, Kafka consumer lag); **OpenTelemetry** W3C `traceparent` propagated across HTTP + Kafka headers; **SLOs & Error Budgets**; **Graceful shutdown** (`server.shutdown=graceful` + K8s `preStop` sleep so ALB drains in-flight requests). |
| **5. Security & FinOps** | JWT validation + mTLS/IRSA service identity; PII encryption/masking in logs & DLQs; **FinOps awareness** (cross-AZ data transfer costs in AWS for chatty Kafka/Redis traffic, S3 lifecycle tiering, right-sizing JVM heap & Virtual Threads vs over-provisioned pods). |

---

### Phase 6: Trade-offs & Wrap-Up (Minutes 45–50)

End cleanly by summarizing **what you consciously deferred** and **how the design evolves at 10x scale**:
- *"Today we kept Order and Payment inside a Modular Monolith or single Postgres DB with separate schemas and an Outbox—zero 2PC complexity. At 10x scale (5,000+ write RPS), the exact seam to split is extracting `ledger` onto partitioned/sharded Postgres by `account_id` and moving `order` reads to an OpenSearch/CQRS projection."*

---

## 3. Practical Code / Config Example (Idempotent Spring Boot 3.4 Write Boundary)

A compact example showing how Staff candidates connect boxes to real Java 21 / Spring Boot 3.4 execution: **idempotency + ACID Outbox write + external boundary isolation**.

```java
// Java 21 + Spring Boot 3.4 — Idempotent Order Intake with Transactional Outbox
@RestController
@RequestMapping("/v1/orders")
public class OrderController {

    private final OrderCommandService orderService;

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(
            @RequestHeader("Idempotency-Key") String idempotencyKey,
            @Valid @RequestBody CreateOrderRequest request) {
        // Service handles idempotency lookup, ACID persistence, and outbox insert
        OrderResult result = orderService.placeOrder(idempotencyKey, request);
        return ResponseEntity
                .status(result.replayed() ? HttpStatus.OK : HttpStatus.CREATED)
                .body(result.response());
    }
}

@Service
public class OrderCommandService {

    private final OrderRepository orderRepo;
    private final OutboxRepository outboxRepo;
    private final ObjectMapper objectMapper;

    @Transactional // Fast local DB tx ONLY — zero external HTTP calls inside!
    public OrderResult placeOrder(String idempotencyKey, CreateOrderRequest req) {
        var existing = orderRepo.findByIdempotencyKey(idempotencyKey);
        if (existing.isPresent()) {
            var order = existing.get();
            if (!order.matchesRequestHash(req.payloadHash())) {
                throw new IdempotencyConflictException("Key reused with different payload");
            }
            return new OrderResult(OrderResponse.from(order), true);
        }

        OrderEntity order = orderRepo.save(OrderEntity.createPending(idempotencyKey, req));

        // Same ACID transaction guarantees order + event never diverge (no dual-write bug)
        outboxRepo.save(OutboxEvent.of(
                "ORDER",
                order.getId().toString(),
                "OrderCreatedEvent",
                serialize(new OrderCreatedEvent(order.getId(), req.userId(), req.totalCents()))
        ));

        return new OrderResult(OrderResponse.from(order), false);
    }

    private String serialize(Object payload) {
        try { return objectMapper.writeValueAsString(payload); }
        catch (JsonProcessingException e) { throw new UncheckedIOException(e); }
    }
}
```

---

## 4. Trade-offs & Comparisons

### Senior vs. Staff/Principal System Design Execution

| Phase | Senior Signal | Staff / Principal Signal |
|-------|---------------|--------------------------|
| **Requirements** | Lists generic features & asks "how many users?" | Clarifies consistency boundaries, tail-latency SLOs, peak multipliers, & explicit exclusions |
| **Capacity Math** | Computes storage & QPS mechanically | Uses math to **rule out unnecessary complexity** (e.g., proves sharding isn't needed yet) & spot pool/hot-key limits |
| **Architecture** | Draws standard Load Balancer + App + DB + Cache + Kafka | Justifies **every arrow**, states transaction boundaries, & isolates failure blast radius |
| **Deep Dives** | Explains happy path + basic cache-aside | Drills into partial failures (PSP timeout after debit, consumer rebalance, cache stampede, AZ loss) |
| **Cost & Org** | Ignores infrastructure cost and team ownership | Mentions cross-AZ traffic cost, managed vs self-hosted TCO, and service/schema ownership boundaries |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Solving the Wrong Problem for 20 Minutes:**  
> Never start drawing boxes before confirming *where* strong consistency is required vs. *where* eventual consistency is acceptable. Designing a strongly consistent distributed lock for an analytics counter wastes half the interview.

> **⚠️ Gotcha 2 — The "Dual-Write" Bug:**  
> Writing to PostgreSQL and then calling `kafkaTemplate.send(...)` outside the DB transaction (or inside without Outbox) guarantees lost or phantom events whenever the pod crashes or the broker blips between the two calls. Always mention **Transactional Outbox (or CDC)** when DB + Kafka must stay in sync.

> **⚠️ Gotcha 3 — Ignoring Connection Pool & Thread Math:**  
> Java 21 Virtual Threads scale concurrent waiting I/O cleanly, but they do **not** magically scale your PostgreSQL CPU cores. Unbounded concurrency against a finite HikariCP pool simply shifts the bottleneck into pool acquisition timeouts—pair Virtual Threads with **Semaphores/Bulkheads** and right-sized HikariCP pools (`(cores * 2) + spindles`, typically `10–25` per instance).

> **⚠️ Gotcha 4 — "Let's Just Use Kafka / Sharding / Multi-Region" Reflex:**  
> Every distributed component adds operational tax, latency, and split-brain failure modes. State the **simplest architecture that hits the NFRs** and define the exact trigger metric (`p99`, write QPS, disk size) that justifies the next tier of complexity.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Narrate Your Assumptions When the Interviewer Is Quiet:**  
> *"If the interviewer says 'up to you' on traffic or consistency, state a concrete number cleanly: 'I'll assume 5M orders/day with a 10x flash-sale peak—roughly 500 peak write RPS—and strict ACID on payment state. Let me know if you'd like me to scale that up to 50k RPS.'"*

> **🎯 Interview Tip 2 — Proactively Flag the Failure Mode Before Moving On:**  
> *"Every time you draw a synchronous arrow or an async queue, drop a 1-sentence failure callout right away: 'If this PSP call times out, we don't know if the charge succeeded—so we'll mark the payment `UNKNOWN` and reconcile via idempotency key + webhook/polling rather than blindly retrying.'"*
