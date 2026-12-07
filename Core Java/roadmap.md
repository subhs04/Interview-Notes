# Core Java & JVM Internals — Topic Roadmap

> **Folder:** `Core Java/`  
> **Tracker IDs:** `J-02` through `J-07` *(plus existing `J-01` Concurrency 10-part series in [`Core Java/Concurrency/README.md`](Concurrency/README.md))*  
> **Target Depth:** Senior / Staff / Principal Backend Engineer (14 YoE) — crisp, hands-on Java 21 LTS & JVM internals refresher bridging low-level runtime mechanics with production failure modes, memory tuning, and senior interview phrasing.

---

## 1. Pinned Versions & Runtime Stack

| Component | Pinned Version | Notes |
|-----------|---------------|-------|
| **Java / JDK** | Java 21 (LTS) | Records, sealed types, pattern matching for `switch`, Sequenced Collections, Generational ZGC (`-XX:+ZGenerational`), Virtual Threads |
| **JVM** | OpenJDK HotSpot 21 | Tiered JIT (C1 + C2), G1GC (default), Generational ZGC, Unified GC Logging (`-Xlog:gc*`), Container-aware ergonomics (`-XX:MaxRAMPercentage`) |
| **Diagnostics** | JDK 21 CLI + JFR/JMC | `jcmd`, `jstack`, `jmap`, `jstat`, Java Flight Recorder (JFR), JDK Mission Control (JMC), Eclipse MAT |
| **Proxy / Bytecode** | JDK `Proxy` & ByteBuddy / Spring CGLIB | Explains how Spring AOP, `@Transactional`, and Hibernate lazy proxies operate at runtime |

---

## 2. Locked Scope

### 🔴 Must-Know (In Scope — Core)
- **J-02 — JVM Architecture, Memory Areas & Garbage Collection:** ClassLoader hierarchy & delegation (Bootstrap, Platform, Application) + `ClassNotFoundException` vs `NoClassDefFoundError`; HotSpot execution engine (Interpreter, Tiered JIT C1/C2, OSR, escape analysis, inlining); Runtime Data Areas (Heap generations, Metaspace, Thread Stacks, Code Cache, Direct/Off-Heap memory); GC mechanics (Mark-Sweep-Compact, Tri-color marking, Remembered Sets/Card Tables, Safepoints & Time-to-Safepoint); Collectors (G1GC, Generational ZGC, Shenandoah, Serial/Parallel) & selection matrix; Container memory ergonomics & OOM flavors (`Java heap space`, `GC overhead limit`, `Metaspace`, `Direct buffer memory`, `unable to create native thread`, Linux OOMKiller).
- **J-03 — Modern Java (Java 8 → 17 → 21):** Functional interfaces, Lambdas & Method References (`invokedynamic` vs anonymous inner classes); Streams API internals (lazy pipeline, stateless vs stateful ops, short-circuiting, `Collectors` grouping/partitioning/teeing, parallel stream `ForkJoinPool.commonPool()` traps); `Optional` idiomatic usage & anti-patterns; `var` local type inference; `record` (compact constructors, immutability limits); `sealed` classes/interfaces for Algebraic Data Types (ADTs); Pattern Matching (`instanceof`, `switch` exhaustiveness, guarded `when` clauses, record deconstruction); Text Blocks & Sequenced Collections (Java 21).
- **J-04 — Collections Internals:** `HashMap` internals (hash perturbation, power-of-2 table, bitmask indexing, resize/rehash, Java 8 red-black treeification thresholds `8`/`6`/`64`); `LinkedHashMap` (insertion vs access order, LRU cache); `TreeMap` (Red-Black Tree, `Comparable` vs `Comparator`); `equals()` & `hashCode()` contract, mutable key corruption; `ArrayList` vs `LinkedList` vs `ArrayDeque` (CPU cache locality); Fail-Fast (`modCount`, `ConcurrentModificationException`) vs Fail-Safe iterators; Unmodifiable/Immutable collections (`List.of`, `Map.copyOf` vs `Collections.unmodifiableList`).
- **J-05 — Exceptions, Immutability, Generics, String Pool & Serialization:** Checked vs Unchecked exceptions & wrapping best practices; `try-with-resources`, `AutoCloseable`, and suppressed exceptions; True Immutability (final class/fields, deep/defensive copies, `record` shallow trap); Generics internals (Type Erasure, bridge methods, PECS — Producer Extends / Consumer Super, reifiable types, heap pollution); String internals (String Constant Pool, Java 9 Compact Strings `byte[]` + coder, `intern()` risks, `StringBuilder` vs `invokedynamic` `StringConcatFactory`); Java Serialization pitfalls (security RCE gadgets, `serialVersionUID`, proxy pattern) & why JSON/Protobuf/Avro replaced it.

### 🟡 Good-to-Have (Focused, High-Signal Coverage)
- **J-06 — Reflection, Annotations & Dynamic Proxies:** Reflection internals (`Class`, `Method`, `Field`), performance overhead & `MethodHandles`/`VarHandles`, JPMS strong encapsulation (`--add-opens`); Custom annotations (`@Retention`, `@Target`, `@Inherited`, repeatable); JDK Dynamic Proxy (`InvocationHandler`, interface-only) vs CGLIB/ByteBuddy (subclassing, `final` trap, self-invocation) — directly bridging to Spring AOP & Hibernate; Compile-time Annotation Processing (APT — MapStruct, Lombok).
- **J-07 — Profiling & JVM Diagnostics:** Production diagnostic workflow with `jcmd` (unified tool); JFR (Java Flight Recorder) continuous always-on profiling & JMC flame graphs; Heap Dump capture (`-XX:+HeapDumpOnOutOfMemoryError`, `jcmd GC.heap_dump`) and Eclipse MAT analysis (Shallow vs Retained Heap, Dominator Tree, GC Roots); Thread Dump analysis (deadlocks, lock contention, runnable CPU spins, virtual thread JSON dumps); Unified GC logging (`-Xlog:gc*`) & reading pause/allocation metrics.

### ⛔ Explicitly Out of Scope
- Deep Concurrency & Multithreading (`synchronized`, JMM, `ExecutorService`, `ConcurrentHashMap`, CAS, `CompletableFuture`, Virtual Threads) *(already covered in `J-01` — [`Core Java/Concurrency/README.md`](Concurrency/README.md))*
- DSA / LeetCode algorithmic coding problems
- Legacy GUI/Desktop APIs (Swing, AWT, JavaFX, Applets) and obsolete APIs (RMI, CORBA, `java.util.Date`/`Calendar` deep dives)
- Spring Framework container / AOP configuration details *(covered in `Spring/Spring Core/` — `S-01`)*

---

## 3. Shared Domain Model

Reuses the **Order & Payment Processing** domain from `Spring/` and `Microservices/` for seamless cross-topic continuity:

```text
  Order (record / immutable entity)
   ├── OrderId (value object / Map key — equals/hashCode)
   ├── Money (immutable BigDecimal + Currency)
   ├── List<OrderLine> (sku, quantity, unitPrice)
   └── OrderStatus / PaymentResult (sealed interface ADT)
         ├── PaymentResult.Approved(txId, settledAt)
         ├── PaymentResult.Declined(reasonCode, retryable)
         └── PaymentResult.Pending(gatewayRef)

  OrderProcessor (interface) ◄── DefaultOrderProcessor (proxied by AuditProxy)
   ├── OrderCache (LinkedHashMap LRU / HashMap lookup by OrderId)
   └── @Audited (custom annotation inspected via Reflection / Dynamic Proxy)
```

---

## 4. Planned Note List (Ordered by Learning Dependency)

| # | Tracker ID | File | Concept Cluster | Prerequisites | Priority | Status |
|---|------------|------|----------------|---------------|----------|--------|
| — | `J-01` | [`Concurrency/README.md`](Concurrency/README.md) | Concurrency & Multithreading (10-part existing series) | None | 🔴 Must-Know | Needs Revision |
| 01 | `J-02` | [`notes/01-jvm-architecture-memory-and-gc.md`](notes/01-jvm-architecture-memory-and-gc.md) | JVM Architecture, ClassLoading, JIT, Runtime Memory Areas, G1/ZGC, Safepoints, Container Sizing & OOMs | None | 🔴 Must-Know | Drafted |
| 02 | `J-03` | [`notes/02-modern-java-8-to-21.md`](notes/02-modern-java-8-to-21.md) | Lambdas, Streams, Optional, Records, Sealed Types, Pattern Matching (`switch`/`instanceof`), Sequenced Collections | None | 🔴 Must-Know | Drafted |
| 03 | `J-04` | [`notes/03-collections-internals.md`](notes/03-collections-internals.md) | `HashMap` (hashing, resize, treeification), `LinkedHashMap`, `TreeMap`, `equals`/`hashCode`, Fail-Fast vs Fail-Safe, Immutable Collections | `02` | 🔴 Must-Know | Drafted |
| 04 | `J-05` | [`notes/04-exceptions-immutability-generics-strings-serialization.md`](notes/04-exceptions-immutability-generics-strings-serialization.md) | Exceptions & try-with-resources, True Immutability, Generics (Erasure & PECS), String Pool & Compact Strings, Serialization Gotchas | `02`, `03` | 🔴 Must-Know | Drafted |
| 05 | `J-06` | [`notes/05-reflection-annotations-and-dynamic-proxies.md`](notes/05-reflection-annotations-and-dynamic-proxies.md) | Reflection, `MethodHandles`, Custom Annotations, JDK Dynamic Proxy vs CGLIB/ByteBuddy, APT | `01`, `04` | 🟡 Good-to-Have | Drafted |
| 06 | `J-07` | [`notes/06-profiling-and-jvm-diagnostics.md`](notes/06-profiling-and-jvm-diagnostics.md) | `jcmd`, JFR & JMC, Heap Dump (MAT/Dominator Tree), Thread Dump Analysis, Unified GC Logging (`-Xlog:gc*`) | `01` | 🟡 Good-to-Have | Drafted |
| 07 | `J-02`–`J-07` | [`notes/07-patterns-and-interview-qa.md`](notes/07-patterns-and-interview-qa.md) | Senior/Staff Core Java & JVM debugging scenarios, GC/Collection decision cheatsheets, top interview Q&A | `01`–`06` | 🔴 Must-Know | Drafted |
