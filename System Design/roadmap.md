# System Design Walkthroughs & Senior Positioning — Topic Roadmap

> **Folder:** `System Design/`  
> **Tracker IDs:** `SD-01` through `SD-03`  
> **Target Depth:** **Senior / Staff / Principal Backend Engineer (14 YoE)** — explicitly bridging a **2-year Enterprise Architecture (EA) gap** back into hands-on Staff/Principal technical depth, crisp system design execution, and high-signal behavioral leadership.

---

## 1. Pinned Reference Stack & Diagramming Standards

All architecture walkthroughs, capacity calculations, API contracts, data models, and operational trade-offs in this topic standardize on one realistic modern production stack:

| Layer | Pinned Technology / Standard | Why Pinned Here |
|-------|------------------------------|-----------------|
| **Application Runtime** | **Java 21 (LTS)** · **Spring Boot 3.4** | Virtual Threads, Java `record`s, sealed types, RestClient, Resilience4j, Spring Kafka, Micrometer/OTel |
| **Primary Relational DB** | **PostgreSQL 16** | Strict ACID, `SELECT ... FOR UPDATE SKIP LOCKED`, partial/covering B-Tree indexes, partitioning, MVCC tuning |
| **Distributed Cache / State** | **Redis 7.4** | Cache-aside, distributed rate-limiting (Token Bucket / Sliding Window via Lua), idempotency keys, hot-SKU state |
| **Async Messaging / Streaming** | **Apache Kafka 3.8** | Partitioned ordering by key, Consumer Groups, Transactional Outbox + Debezium CDC, Retry topics & DLQ |
| **Cloud & Orchestration** | **AWS** (ALB, EKS/ECS, RDS Multi-AZ, ElastiCache, SQS/SNS, S3) · **Kubernetes** | Realistic deployment topology, multi-AZ resilience, HPA, graceful shutdown, IRSA, FinOps awareness |
| **Modeling & Artifacts** | **C4 (Context/Container)** · **Sequence** · **ER Diagrams** | Clean whiteboard/Markdown visuals aligning directly with [`Architecture/roadmap.md`](../Architecture/roadmap.md) |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **SD-01 — Bridging the 2-Year EA Gap & 14 YoE Senior Positioning:**
  - Turning a 2-year Enterprise Architecture stint from a perceived "hands-off liability" into a **Staff/Principal strategic multiplier** ("zoom out to org/domain/FinOps, zoom in to JVM/SQL/Kafka mechanics").
  - Senior vs. Staff vs. Principal behavioral signals (ambiguity, influence without authority, operational ownership, technical strategy).
  - **STAR-L** (`Situation`, `Task`, `Action`, `Result`, `Learnings / Trade-offs`) story bank templates covering:
    1. Cross-team Architecture Conflict
    2. Production Outage Postmortem (blameless RCA + systemic guardrails)
    3. Legacy Modernization / Strangler Fig
    4. Mentoring & Technical Strategy (RFCs / ADRs / Golden Paths)
  - Concrete verbal scripts for high-risk gap questions (*"Why are you moving back from EA to hands-on engineering?"* and *"When did you last write production code?"*).
- **SD-02 — System Design Interview Framework (45–60 Min Execution Playbook):**
  - Time-boxed execution blueprint: Clarifying Functional & NFR Scope (5 min) → Back-of-the-Envelope Capacity & Bottleneck Math (5 min) → API & Core Data Model / ER Design (8 min) → High-Level C2 Architecture & Sequence Flows (12 min) → Deep Dives & Failure Modes (15 min) → Trade-offs, Observability & Wrap-up (5 min).
  - Reusable Java 21 / Spring Boot 3.4 / PostgreSQL 16 / Redis 7.4 / Kafka 3.8 building-block cheatsheet (when to pick what, exact numbers to remember: latency tiers, throughput limits, connection-pool math).
- **SD-03 — End-to-End Walkthrough Case Studies:**
  - Full 45-minute style design walkthroughs grounded in our pinned stack (C2 topology, Sequence flow, ER schema, capacity math, failure modes, and Staff-level trade-offs):
    1. **Global Order & Payment Platform** (zero double-charges, Outbox + Kafka Saga, idempotency, read/write scaling).
    2. **Multi-Channel Notification Service** (fan-out, priority lanes, rate-limited vendor adapters, retries/DLQ, template rendering).
    3. **Distributed API Rate Limiter** (Gateway/Redis Lua Token Bucket & Sliding Window, fail-open vs fail-closed, hot-key mitigation, multi-AZ consistency).

### 🟡 Good-to-Have (Integrated Where Relevant)
- Multi-region active-active vs. active-passive trade-offs (RPO/RTO, data residency, cross-region replication lag).
- FinOps / Cloud cost-per-transaction framing inside system design trade-offs.

### ⛔ Explicitly Out of Scope
- DSA / LeetCode coding questions (explicitly excluded across the entire repository).
- Frontend UI / CSS / Angular component design details (covered in [`Angular/roadmap.md`](../Angular/roadmap.md)).
- Purely ceremonial Enterprise Architecture frameworks (TOGAF ADM phases, Zachman Matrix) — counterproductive in hands-on Staff/Principal interviews.
- Memorized "magic" trivia numbers without deriving them from workload assumptions.

---

## 3. Shared Case-Study Portfolio (Domain Continuity)

To avoid artificial toy problems ("design Twitter" from scratch with vague boxes), every framework step, diagram, and trade-off in `System Design/notes/` uses **three production-grade backend platforms** built on the same Java 21 / Spring Boot 3.4 / PostgreSQL 16 / Redis 7.4 / Kafka 3.8 / AWS stack:

```text
  Case Study 1: Order & Payment Platform      (Consistency, Idempotency, Saga + Outbox, Zero Double-Charge)
  Case Study 2: Multi-Channel Notification    (High Fan-Out, Priority Queues, Vendor Rate Limits, DLQ)
  Case Study 3: Distributed API Rate Limiter  (Sub-5ms Hot Path, Redis Lua Atomicity, Fail-Open Trade-offs)
```

Each case study connects directly back to the deep mechanics covered earlier in `Databases/`, `Caching/`, `Messaging/`, `Microservices/`, `Architecture/`, `Cloud and DevOps/`, and `Security and Testing/`.

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| 01 | `SD-01` | `notes/01-bridging-ea-gap-and-senior-positioning.md` | Bridging the 2-year EA gap, Staff/Principal leadership signals, STAR-L story bank templates & concrete verbal scripts | None *(Start here for narrative & positioning)* | 🔴 Must-Know | Drafted |
| 02 | `SD-02` | `notes/02-system-design-interview-framework.md` | 45-min System Design execution blueprint, NFR & capacity math, API/ER modeling, C2/Sequence diagramming & deep-dive checklist | `01` | 🔴 Must-Know | Not Started |
| 03 | `SD-03` | `notes/03-walkthrough-case-studies.md` | Full end-to-end walkthroughs: Order & Payment Platform, Multi-Channel Notification Service, Distributed API Rate Limiter | `01`, `02` | 🔴 Must-Know | Not Started |
| 04 | `SD-01`–`SD-03` | `notes/04-patterns-and-interview-qa.md` | System Design cheat sheet, Staff/Principal pushback drills & tough follow-up Q&A | `01`–`03` | 🔴 Must-Know | Not Started |
