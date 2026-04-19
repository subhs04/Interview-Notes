# Java Concurrency — Interview Master Notes

> **Target Audience:** Senior Java Backend Engineer (14 years exp) brushing up on concurrency for interviews.
> **Goal:** Deep conceptual + practical understanding with code you can discuss/whiteboard.

---

## 📚 Section Index

| # | Topic | File | Covers |
|---|-------|------|--------|
| 1 | [Threads & Thread Lifecycle](01_Threads_and_Lifecycle.md) | `01_Threads_and_Lifecycle.md` | Thread creation, states, daemon, priority, join/sleep/yield |
| 2 | [Synchronization & Locks](02_Synchronization_and_Locks.md) | `02_Synchronization_and_Locks.md` | synchronized, ReentrantLock, ReadWriteLock, deadlock |
| 3 | [Java Memory Model & Visibility](03_Java_Memory_Model.md) | `03_Java_Memory_Model.md` | volatile, happens-before, reordering, visibility |
| 4 | [Executor Framework & Thread Pools](04_Executor_Framework.md) | `04_Executor_Framework.md` | ExecutorService, ThreadPoolExecutor, ForkJoinPool, Future |
| 5 | [Concurrent Collections](05_Concurrent_Collections.md) | `05_Concurrent_Collections.md` | ConcurrentHashMap, BlockingQueue, CopyOnWriteArrayList |
| 6 | [Atomic Variables & CAS](06_Atomic_Variables_CAS.md) | `06_Atomic_Variables_CAS.md` | AtomicInteger, CAS, ABA problem, LongAdder |
| 7 | [Synchronizers](07_Synchronizers.md) | `07_Synchronizers.md` | CountDownLatch, CyclicBarrier, Semaphore, Phaser |
| 8 | [CompletableFuture & Async](08_CompletableFuture.md) | `08_CompletableFuture.md` | Chaining, composition, exception handling, async patterns |
| 9 | [Virtual Threads — Java 21](09_Virtual_Threads.md) | `09_Virtual_Threads.md` | Project Loom, structured concurrency, migration |
| 10 | [Patterns & Interview Q&A](10_Patterns_and_Interview_QA.md) | `10_Patterns_and_Interview_QA.md` | Producer-Consumer, top interview questions |

---

## 🗺️ How to Use These Notes

- Each file is **self-contained** — concept → internals → code → gotchas → interview tips
- Code examples are **compilable Java** with comments explaining the key idea
- **⚠️ Gotcha** sections highlight common interview traps
- **🎯 Interview Tip** sections give you phrasing to use in verbal answers

---

## 🔑 Key Themes That Cut Across All Sections

1. **Visibility vs. Atomicity** — two distinct problems; `volatile` solves visibility, `synchronized`/`Atomic*` solves atomicity
2. **Lock granularity** — coarse-grained (easy, slow) vs. fine-grained (fast, complex)
3. **Deadlock conditions** — Mutual exclusion, Hold & Wait, No preemption, Circular wait (OHNO)
4. **Performance trade-offs** — Lock contention is the #1 killer; know when to use lock-free structures
5. **Java 21 shift** — Virtual threads change everything about blocking I/O; understand the mental model shift

---

## 🔄 Concurrency Evolution in Java

```
Java 1.0  → Thread, synchronized, wait/notify
Java 5    → java.util.concurrent (Executors, Locks, Atomics, BlockingQueue)
Java 7    → ForkJoinPool, invokeAll
Java 8    → CompletableFuture, parallel streams
Java 9+   → Flow API (reactive)
Java 21   → Virtual Threads (Project Loom) ← BIG DEAL
```
