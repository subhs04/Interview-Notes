# AGENTS.md — Interview-Notes Repository Guide

> **Purpose:** This file provides full context to any AI agent starting a new conversation in this repository so every session stays aligned with the author's background, goals, note structure, and workflow.

---

## 1. Repository Objective

Build a **structured, interview-ready revision repository** for a **Senior / Staff / Principal Backend Engineer (Java & Spring ecosystem)**. The notes are designed for fast, deep revision — bridging hands-on backend engineering with senior-level architectural reasoning.

---

## 2. Author Profile & Context

- **Experience:** 14 years in backend software engineering.
- **Core Tech Stack:**
  - **Languages & Runtime:** Java (Core, Concurrency, JVM internals, Java 17/21 modern features)
  - **Frameworks:** Spring Ecosystem (Core, Boot, Data JPA, MVC, Security, Cloud, Batch)
  - **Data & Persistence:** ORM (Hibernate/JPA), Relational Databases (conceptual & practical: ACID, transactions, isolation, indexing, query tuning), NoSQL fundamentals
  - **Messaging & Distributed Systems:** Kafka, RabbitMQ, Microservices, Distributed Patterns (Saga, Outbox, CQRS, Resilience)
  - **Caching & Performance:** Redis, Caffeine, caching strategies & invalidation pitfalls
  - **Cloud & Delivery:** AWS, Cloud Foundry, Docker/Kubernetes basics, CI/CD, Observability
  - **Architecture:** Architecture diagrams (C0–C4, Sequence, Flow, ER, UML, State), Design Patterns, DDD, NFRs, Trade-off analysis
  - **Frontend (Light):** Basic Angular concepts strictly sufficient for reading code and bug fixing
- **Recent Gap (Important Context):** For the last **2 years**, worked in **Enterprise Architecture** with no hands-on coding and minimal deep technical architecture discussions. As a result:
  - Hands-on syntax, modern framework defaults (Java 17/21, Spring Boot 3.x / Spring Security 6), and low-level internals feel rusty and need crisp, practical refreshers.
  - Notes should respect 14 years of seniority (avoid overly basic textbook fluff) while still making core mechanics, edge cases, and interview phrasing crystal clear.
- **Out of Scope:** DSA / algorithmic problem solving (LeetCode-style coding problems are intentionally excluded).

---

## 3. Repository Organization & Naming Conventions

One folder per technical topic, plus a root index (`00-index.md`):

```text
Interview-Notes/
├── AGENTS.md                 # This file — permanent project context & agent rules
├── 00-index.md               # Root index: master roadmap, priority categorization & revision tracker
├── README.md                 # Quick repo overview
└── <Topic Name>/
    ├── roadmap.md            # Locked scope, pinned versions, shared domain model, planned note list
    └── notes/
        ├── 01-<concept>.md   # Small, concept-focused files ordered by learning dependency
        ├── 02-<concept>.md
        └── ...
```

*(Note: Existing folders `Core Java/` and `Architecture/` from the initial start are tracked in `00-index.md` and will be migrated to this structure only when agreed upon.)*

### Structural Rules
1. **Per-Topic `roadmap.md` First:** Before writing any note in a `<Topic Name>/` folder, create and agree on `<Topic Name>/roadmap.md` containing:
   - **Locked scope** (what is in scope, Must-Know vs. Good-to-Have, and what is explicitly out of scope)
   - **Pinned versions** (e.g., Java 21, Spring Boot 3.4, Spring Security 6, Hibernate 6, Kafka 3.x)
   - **Shared domain model** (a single realistic domain reused across code examples and diagrams in that topic for continuity)
   - **Planned note list** (dependency-ordered list of `notes/01-<concept>.md`, `02-<concept>.md`, etc.)
2. **Small, Concept-Focused Note Files:**
   - Roughly **one concept cluster per file** — split if a file gets long rather than creating one giant file per topic.
   - **Two-digit study-order prefix** (`01-`, `02-`, ...) with kebab-case filenames (`01-<concept>.md`), strictly ordered by **learning dependency (prerequisites first)**.
   - Close each topic with a dedicated interview/patterns note (e.g., `XX-patterns-and-interview-qa.md`).

---

## 4. Note-Writing Style & Quality Standards

Every note inside `<Topic Name>/notes/` must follow this established style:

1. **Self-Contained Flow:** `Concept / Mental Model` → `How It Works (Internals)` → `Practical Code / Config Example` *(using the topic's shared domain model)* → `Trade-offs & Comparisons` → `⚠️ Gotchas` → `🎯 Interview Tips`.
2. **Visuals:** Use clean **ASCII diagrams** or **Mermaid diagrams** to explain architectures, lifecycles, flows, and state transitions.
3. **Comparison Tables:** Use concise Markdown tables for "X vs Y" decisions (e.g., Kafka vs RabbitMQ, Optimistic vs Pessimistic locking).
4. **Code Examples:** Use realistic, modern, compilable code matching the topic's pinned versions, with inline comments highlighting the *why*, not just syntax.
5. **Callouts:**
   - `> **⚠️ Gotcha:**` for common production bugs and interview traps.
   - `> **🎯 Interview Tip:**` for concise verbal phrasing expected from a 14 YoE engineer.
6. **Seniority Calibration:** Always connect concepts to real-world production impact (latency, memory, failure modes, scalability, operational overhead).

---

## 5. Agent Workflow Rules

1. **Always check `00-index.md` first** before starting any new topic to know current priorities, what is already covered, and what is next.
2. **Respect Must-Know vs. Good-to-Have:** Focus on `Must-Know` topics first unless the author explicitly asks for a `Good-to-Have` topic.
3. **Topic Roadmap Before Notes:** When starting a new topic folder, draft `<Topic Name>/roadmap.md` (locked scope, pinned versions, shared domain model, planned note list) and confirm with the author before writing `notes/01-...md`.
4. **One concept/batch at a time:** Do not bulk-generate dozens of unrequested files.
5. **Update `00-index.md` (and `<Topic Name>/roadmap.md`) automatically** whenever a note is created, revised, or refactored — set `Note Status` and link the file.
6. **Preserve author edits:** Never overwrite the author's `Revised`, `Confidence`, or `My Comments` columns in `00-index.md`.
