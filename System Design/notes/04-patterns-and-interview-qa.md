# 04 — System Design Patterns Cheatsheet & Staff/Principal Interview Q&A

> **Tracker ID:** `SD-01`–`SD-03`  
> **Prerequisites:** [`01-bridging-ea-gap-and-senior-positioning.md`](01-bridging-ea-gap-and-senior-positioning.md), [`02-system-design-interview-framework.md`](02-system-design-interview-framework.md), [`03-walkthrough-case-studies.md`](03-walkthrough-case-studies.md)  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE)  
> **Reference Stack:** Java 21 · Spring Boot 3.4 · PostgreSQL 16 · Redis 7.4 · Apache Kafka 3.8 · AWS/Kubernetes

---

## 1. Concept / Mental Model

This closing reference consolidates the **numbers, pattern triggers, Staff+ behavioral/design calibration, and high-pressure interviewer pushbacks** across `SD-01`–`SD-03`. Use it for **rapid 15-minute pre-interview warmups** so both your architectural math and your hands-on Java/Spring/Postgres/Kafka vocabulary are razor-sharp.

```text
  Staff/Principal Interview Success =
      [Clear Scoping & Math]  ×  [Exact Failure-Mode Mechanics]  ×  [Pragmatic Cost/Org Trade-offs]
```

---

## 2. Quick-Reference Cheatsheets

### 2.1 Capacity Math & Latency Numbers Every Staff Engineer Knows

| Metric / Constant | Value to Memorize | Practical Use in Interviews |
|-------------------|-------------------|-----------------------------|
| **Seconds per day** | `86,400` (`≈ 10^5` for mental math) | `10M req/day ≈ 100 avg RPS` |
| **1M requests/day** | `≈ 11.6 avg RPS` (use `12 RPS`) | Quick baseline for daily-to-RPS conversion |
| **Peak multiplier** | `3x–5x` (normal diurnal); `10x+` (flash sales) | Always size compute, pools, and partitions for **peak**, not average |
| **L1 / L2 / RAM access** | `1 ns` / `4 ns` / `100 ns` | In-process Caffeine L1 cache is ~`10,000x` faster than network round-trip |
| **Same-AZ Redis / App hop** | `0.3–1 ms` | Why Redis Lua rate limiting hits `< 3ms` p99 |
| **Cross-AZ network hop (AWS)** | `1–2 ms` *(+ `$0.01/GB` each way!)* | Chatty cross-AZ microservices/Kafka replication adds latency **and** cloud bill |
| **NVMe SSD random read / fsync** | `~100 µs` / `~1–2 ms` | Why ACID WAL commits cap unbatched single-row write latency around `2–5ms` |
| **Cross-Region RTT (US-East ↔ EU)** | `70–100 ms` | Why synchronous multi-region consensus (`Raft`/`2PC`) destroys write latency |
| **PostgreSQL 16 (8 vCPU RDS)** | `~5k–10k` indexed reads/s · `~1.5k–4k` ACID writes/s | Avoids premature sharding up to ~100M+ writes/day |
| **Redis 7.4 (Single Shard)** | `~80k–100k` `O(1)` ops/sec | Bottleneck is **single-threaded CPU** on hot keys, not RAM |
| **Kafka 3.8 (Single Partition)** | `~10–30 MB/s` or `10k–50k` msgs/sec | Scale consumer parallelism by matching `partitions >= max_pods` |
| **HikariCP Pool Sizing Formula** | `(CPU_cores * 2) + effective_spindles` (`10–25/pod`) | Total DB connections across *all* pods should stay `< 200–300` without PgBouncer/RDS Proxy |

---

### 2.2 Pattern Trigger Matrix ("When You Hear X → Reach For Y")

| When the Prompt / Probe Mentions… | Reach For This Pattern / Mechanism | Avoid This Common Trap |
|-------------------------------------|------------------------------------|------------------------|
| *"Must never double-charge / duplicate"* | **`Idempotency-Key` + DB `UNIQUE` constraint + Double-Entry Ledger** | Relying only on frontend button disable or non-atomic `SELECT` then `INSERT` |
| *"Update DB AND publish Kafka event"* | **Transactional Outbox (Debezium CDC or `SKIP LOCKED` poller)** | Dual-writing DB then `kafkaTemplate.send()` outside ACID boundary |
| *"Multi-service transaction with rollback"* | **Saga (Choreography for ≤4 steps; Orchestration for complex flows)** | Distributed 2PC / XA transactions across microservices |
| *"One viral tenant/SKU slows everyone"* | **Priority Topics + Key Salting/Sharding + Bulkhead + Rate Limiter** | Shared single queue or unbounded shared thread/connection pools |
| *"Read-heavy, 80/20 hot data, stale OK for 30s"* | **Redis Cache-Aside + Jittered TTL + Single-Flight / Stampede Lock** | Caching without TTL jitter (thundering herd) or caching unbounded misses (penetration) |
| *"Deep pagination over millions of rows"* | **Keyset / Cursor Pagination (`WHERE (created_at, id) < (...)`)** | `OFFSET 1000000` (scans and discards 1M rows on every page) |
| *"External vendor is slow or flaky"* | **Timeouts outside `@Transactional` + Resilience4j CB + Retry w/ Jitter + Fallback/DLQ** | Retrying blindly without jitter (retry storm) or `Thread.sleep()` on Kafka consumers |
| *"Audit trail / strict money tracking"* | **Append-Only Double-Entry Ledger (`DEBIT`/`CREDIT`)** | Mutable `UPDATE account SET balance = ...` overwriting history |
| *"Zero-downtime DB column rename/split"* | **Expand-and-Contract (4-phase Flyway migration)** | Altering or dropping live columns in a single deployment |

---

## 3. Red Flags vs. Staff+ Signals Calibration

| Dimension | 🚩 Red Flag (Down-Level / No-Hire) | ✅ Staff / Principal Signal |
|-----------|------------------------------------|----------------------------|
| **EA-Gap Framing** | Hand-waves code details; uses TOGAF buzzwords; hides 2-year hands-off gap | Owns the 2-year EA stint cleanly, highlights cross-org/FinOps leverage, & drops exact SQL/JVM/Kafka mechanics |
| **Scale Instinct** | Immediately puts 12 microservices + Cassandra + multi-region for 100 RPS | Computes math first; justifies **Modular Monolith + Partitioned Postgres** and defines the split trigger |
| **Failure Mindset** | Designs only the happy path; assumes network & vendors always return `200` | Proactively identifies ambiguous timeouts (`UNKNOWN` state), partial failures, poison pills, & rebalance storms |
| **Data & Locking** | Uses `SERIALIZABLE` everywhere or ignores race conditions on balance/stock | Selects `READ COMMITTED` + optimistic `@Version` or `FOR UPDATE SKIP LOCKED` purposefully |
| **FinOps & Ops** | Treats cloud resources as free; skips metrics, tracing, and shutdown | Calls out cross-AZ egress costs, S3 tiering, OTel `traceparent`, consumer lag alerts, & graceful drain |

---

## 4. High-Impact Staff/Principal Q&A & Pushback Drills

### Q1: *"Why shouldn't we just use Distributed 2PC (XA) instead of Outbox + Saga for Order & Payment?"*
> **Model Answer:**
> *"Two-phase commit holds row locks across multiple services while waiting for network round-trips to a coordinator—meaning availability drops multiplicatively with every participant and external PSPs don't speak XA anyway. Instead, we use **local ACID + Transactional Outbox** inside each service boundary, and **Saga** (choreography for simple flows, orchestration for complex ones) across services, pairing forward progress with idempotency and compensating actions."*

### Q2: *"For the Transactional Outbox, would you choose a Polling Publisher or Debezium CDC?"*
> **Model Answer:**
> *"For moderate throughput (`< 1,000–2,000 events/sec`), a Spring Boot scheduled poller using PostgreSQL's `SELECT ... FOR UPDATE SKIP LOCKED LIMIT 100` is dead simple—zero new infrastructure to operate and easy for on-call teams to debug. Once we need sub-50ms publish latency, high throughput, or multiple teams capturing changes without adding polling load to the primary DB, **Debezium CDC** reading the PostgreSQL WAL (`pgoutput`) is cleaner because it decouples publishing from OLTP queries. The trade-off is operating Kafka Connect and managing replication slot disk growth if a connector stalls."*

### Q3: *"In your Payment walkthrough, the PSP times out after 3 seconds. Do you retry immediately?"*
> **Model Answer:**
> *"Never blindly retry a charge timeout without idempotency—or worse, generate a new payment ID. A timeout is an **ambiguous state**: the PSP may have already captured the funds before the response dropped. I immediately transition the payment row to `UNKNOWN` inside a short DB transaction, schedule an asynchronous **reconciliation check** using the exact same `psp_idempotency_key` (or wait for the PSP webhook), and only retry or fail after querying the authoritative status."*

### Q4: *"How do you avoid Kafka consumer rebalances and lag spikes when a downstream vendor slows down?"*
> **Model Answer:**
> *"Two defenses: First, never sleep inside the Kafka listener thread (`Thread.sleep`), because exceeding `max.poll.interval.ms` kicks the consumer out of the group and triggers a stop-the-world rebalance storm. Use **non-blocking retry topics** (`@RetryableTopic`) with exponential backoff (`10s → 1m → 10m`) plus a DLQ. Second, isolate critical traffic (OTPs) onto separate topics and consumer deployments from bulk traffic so slow bulk vendors can't starve high-priority SLAs."*

### Q5: *"Your Redis Cluster loses a primary shard during peak traffic. What happens to your Distributed Rate Limiter?"*
> **Model Answer:**
> *"During the brief Redis Sentinel/Cluster failover window (`5–30s`), gateway calls hit a short `3–5ms` timeout and trip a Resilience4j **Circuit Breaker**. For general APIs, we **fail-open** into a local in-memory **Caffeine** fallback (`limit / active_pods`) so customer traffic isn't blackholed by a rate-limiter outage. For high-risk endpoints like `/auth/login` or expensive billing APIs, we either **fail-closed** (`503`) or enforce a strict conservative local cap."*

### Q6: *"How do you handle a 'Read-Your-Own-Writes' complaint when using PostgreSQL Read Replicas?"*
> **Model Answer:**
> *"Replication lag is typically `10–100ms`, which causes a user who just placed an order to hit a replica on redirect and see `404` or stale status. Three pragmatic fixes: (1) Return the full created DTO in the `POST` response so the UI renders immediately without re-fetching; (2) Route reads for a short **stickiness window (e.g., 5 seconds post-write)**—tracked via a signed cookie or Redis key—to the **primary DB**; or (3) Write-through the newly created status into **Redis** so the immediate `GET` hits cache instead of the lagging replica."*

### Q7: *"At 14 YoE with 2 years in Enterprise Architecture, how would you debug a sudden p99 latency spike in a Spring Boot 3.4 + Postgres service in production?"*
> **Model Answer:**
> *"I follow a top-down Golden Signals triage in the first 5 minutes: First, check **OTel distributed traces and Micrometer metrics** to see *which span* inflated—App CPU/GC, HikariCP `hikaricp.connections.acquire`, SQL execution, or an external HTTP call. If `acquire` time spiked, I check for a slow downstream API inside `@Transactional` or a missing index (`EXPLAIN (ANALYZE, BUFFERS)`) causing lock contention via `pg_stat_activity`. If JVM GC/CPU spiked, I inspect **JFR (Java Flight Recorder)** or a thread dump (`jcmd <pid> Thread.dump_to_file`) to spot Virtual Thread carrier pinning (`synchronized` blocks around I/O in pre-Java-24 runtimes) or allocation storms."*

### Q8: *"How do you make a System Design trade-off around Multi-Region Active-Active vs. Active-Passive?"*
> **Model Answer:**
> *"I push back against active-active relational writes unless strict sub-100ms global write latency or zero-second regional failover is genuinely worth the complexity. Cross-region synchronous replication adds `70–150ms` to every write, and asynchronous multi-master writes introduce split-brain conflict resolution (especially dangerous for double-entry ledgers or inventory). My default for financial/order platforms is **Active-Passive DR** across regions (or **Geo-sharded / Cell-based** active-active where EU users live strictly on EU shards and US users live on US shards—zero cross-region write conflicts)."*

### Q9: *"How does your Enterprise Architecture background improve your FinOps instincts in System Design?"*
> **Model Answer:**
> *"EA trains you to read the AWS bill alongside the architecture diagram. Common hidden multipliers I call out early: (1) **Cross-AZ data transfer** (`$0.02/GB` round-trip) when microservices or Kafka consumers talk noisily across AZs instead of preferring AZ-local routing; (2) **Unpartitioned RDS storage & over-indexed tables** inflating IOPS and backup costs—solved by Postgres partitioning + S3 Parquet archival; and (3) **Over-provisioned JVM pods** where Java 21 Virtual Threads + right-sized heap/Hikari pools cut pod count by 30–50%."*

---

## 5. ⚠️ Gotchas (Final Loop Reminders)

> **⚠️ Gotcha 1 — Confusing At-Least-Once Delivery With Exactly-Once Processing:**  
> Kafka's `enable.idempotence=true` and `acks=all` prevent duplicates *between producer and broker*—they do **not** magically stop your Spring Boot consumer from processing a message twice after a crash before offset commit. Always pair broker guarantees with **idempotent consumers**.

> **⚠️ Gotcha 2 — Forgetting Virtual Thread Pinning & Carrier Starvation (Java 21):**  
> On Java 21, `synchronized` blocks (or JNI) wrapping blocking I/O pin the OS carrier thread (`-Djdk.tracePinnedThreads=short` to detect). Use `ReentrantLock` for critical sections around I/O—or note that Java 24 (JEP 491) resolves `synchronized` pinning, while in Java 21 it remains a real production watch-out.

> **⚠️ Gotcha 3 — Monologue Mode:**  
> Never talk for 10 minutes straight without checking in. Pause every 3–5 minutes: *"Does this data model cover the invariants you had in mind before I trace the failure sequence?"*

---

## 6. 🎯 Final Interview Tips

> **🎯 Interview Tip 1 — The 3-Sentence Architecture Closer:**  
> *"At the end of every design round, close with: (1) **Where the bottleneck is** (e.g., DB write locks / PSP latency), (2) **Which risk we consciously accepted** (e.g., 200ms eventual consistency or fail-open rate limiting), and (3) **The exact trigger metric to evolve it** (e.g., shard Postgres by `tenant_id` if write TPS crosses 5,000)."*

> **🎯 Interview Tip 2 — Own Both Altitude Levels Confidently:**  
> *"Your superpower at 14 YoE is altitude control: frame the business/FinOps/domain boundary like a Principal Architect, then drop seamlessly into a PostgreSQL `SKIP LOCKED` query, a Redis Lua script, or a Spring `@Transactional` boundary without missing a beat."*
