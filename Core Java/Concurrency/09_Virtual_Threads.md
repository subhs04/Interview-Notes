# 09 — Virtual Threads (Project Loom, Java 21 GA)

> **Audience:** Senior Java engineers. Covers JVM scheduler internals, pinning, structured concurrency, migration trade-offs, and ScopedValue.

---

## Table of Contents
1. [What Are Virtual Threads?](#1-what-are-virtual-threads)
2. [Platform Threads vs Virtual Threads — Internals](#2-platform-threads-vs-virtual-threads--internals)
3. [The C10k Problem and Why Blocking I/O Was Costly](#3-the-c10k-problem-and-why-blocking-io-was-costly)
4. [Creating Virtual Threads](#4-creating-virtual-threads)
5. [Structured Concurrency (Java 21)](#5-structured-concurrency-java-21)
6. [What Virtual Threads Do NOT Fix](#6-what-virtual-threads-do-not-fix)
7. [Thread-Local Variables and ScopedValue](#7-thread-local-variables-and-scopedvalue)
8. [Migration Guide](#8-migration-guide)
9. [Full Code Examples](#9-full-code-examples)
10. [Interview Tips](#10-interview-tips)

---

## 1. What Are Virtual Threads?

Virtual threads are **lightweight threads managed by the JVM**, not the OS. They are cheap to create (hundreds of bytes of stack vs ~1 MB for platform threads), cheap to block, and can number in the **millions** without exhausting OS resources.

### Key Characteristics
- They are instances of `java.lang.Thread` — the full familiar API.
- They are **not pooled** — create one per task; the overhead is negligible (~few KB heap).
- They achieve concurrency for **I/O-bound** workloads using cooperative multiplexing on a small set of OS threads (carrier threads).
- Introduced as preview in Java 19/20; **GA in Java 21** (JEP 444).

---

## 2. Platform Threads vs Virtual Threads — Internals

### Platform Threads
- 1:1 mapping to OS kernel threads.
- Default stack size: ~512 KB–1 MB (configurable with `-Xss`).
- Context switch: ~1–10 µs (involves OS kernel, register save/restore).
- Typical JVM limit in production: ~thousands (limited by OS).
- Blocking a platform thread blocks the underlying OS thread — CPU resource is held but idle.

### Virtual Threads
- M:N mapping: M virtual threads multiplexed on N carrier (platform) threads.
- N = `Runtime.getRuntime().availableProcessors()` by default (the ForkJoinPool scheduler).
- Stack is stored on the **Java heap** as a stack chunk object — grows dynamically from ~few hundred bytes.
- When a virtual thread **blocks** (e.g., on I/O, `LockSupport.park`, `Thread.sleep`):
  1. The JVM **unmounts** it from its carrier thread — saves its stack to heap.
  2. The carrier thread is freed to run another virtual thread (**mounting** it).
  3. When the blocking operation completes (e.g., I/O data arrives), the virtual thread is **remounted** on a carrier (possibly a different one) and resumes.
- This unmount/mount cycle has negligible overhead compared to OS context switches.

### Scheduler
The virtual thread scheduler is a `ForkJoinPool` in **FIFO mode** (not work-stealing mode), separate from `ForkJoinPool.commonPool`. The number of carrier threads is tunable via: `-Djdk.virtualThreadScheduler.parallelism=N`

```
JVM Virtual Thread Scheduler
          │
    ┌─────▼─────────────────┐
    │   ForkJoinPool (FIFO) │  ← N carrier threads (OS threads)
    │   Carrier-1 Carrier-2 │
    └──────────┬────────────┘
               │  mount/unmount
    ┌──────────▼────────────────────────────────┐
    │  Virtual Thread 1  VT-2  VT-3  ... VT-1M  │  ← millions, heap-resident stacks
    └───────────────────────────────────────────┘
```

---

## 3. The C10k Problem and Why Blocking I/O Was Costly

The C10k problem (10,000 concurrent connections) was the inflection point that drove async/reactive frameworks like Netty, RxJava, and WebFlux.

The traditional **thread-per-request** model limits throughput because:
- Each blocked platform thread holds an OS thread and ~1 MB of stack.
- At 10,000 concurrent requests, that is 10 GB of stack memory and 10,000 OS threads — beyond typical system limits.
- The workaround was **non-blocking async code** (callbacks, Futures, reactive streams) — which is correct but makes code harder to reason about, debug, and profile.

Virtual threads restore the **thread-per-request model** without the resource cost. A virtual thread blocked on I/O consumes only heap (a few KB) and no OS thread. 10,000 concurrent requests need only as many carrier threads as CPUs.

---

## 4. Creating Virtual Threads

```java
import java.util.concurrent.*;

// --- Method 1: Thread.ofVirtual() builder ---
Thread vt = Thread.ofVirtual()
    .name("vt-worker-", 0)  // auto-incrementing names: vt-worker-0, vt-worker-1, ...
    .start(() -> System.out.println("Hello from " + Thread.currentThread()));

vt.join();

// --- Method 2: Thread.startVirtualThread() convenience method ---
Thread.startVirtualThread(() -> System.out.println("Quick virtual thread"));

// --- Method 3: Executors.newVirtualThreadPerTaskExecutor() ---
// Creates a NEW virtual thread for each submitted task — no pooling.
// This is the idiomatic replacement for thread pool executors in I/O-heavy services.
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        final int taskId = i;
        executor.submit(() -> {
            Thread.sleep(100); // simulated blocking I/O — does NOT block a carrier thread
            return "Result-" + taskId;
        });
    }
} // try-with-resources calls shutdown() + awaitTermination() automatically

// --- Method 4: ThreadFactory ---
ThreadFactory vtFactory = Thread.ofVirtual().name("handler-", 0).factory();
Thread t = vtFactory.newThread(() -> handleRequest());
t.start();

// --- Checking if current thread is virtual ---
boolean isVirtual = Thread.currentThread().isVirtual(); // true
```

⚠️ **GOTCHA — Do not pool virtual threads:** A `ThreadPoolExecutor` wrapping virtual threads defeats the purpose. Virtual threads are cheap to create — create one per task and let the scheduler manage them. Pooling adds overhead with no benefit.

---

## 5. Structured Concurrency (Java 21)

### Problem with Unstructured Concurrency
In classic async code, spawned tasks outlive their logical scope. If a parent task cancels, child tasks may keep running. If a child fails, the parent might not notice. This is **unstructured concurrency** — difficult to reason about, debug, and test.

### StructuredTaskScope
`StructuredTaskScope` (in `java.util.concurrent`) enforces that **all forked tasks complete before the scope exits**. The scope acts as a structured block — like a method call but concurrent.

```java
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

// ShutdownOnFailure: if ANY subtask fails, all others are cancelled
// and the scope's join() re-throws the failure.
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {

    Subtask<User>        userTask    = scope.fork(() -> fetchUser(userId));
    Subtask<List<Order>> ordersTask  = scope.fork(() -> fetchOrders(userId));
    Subtask<Double>      discountTask = scope.fork(() -> fetchDiscount(userId));

    scope.join()           // wait for all, or until one fails or timeout
         .throwIfFailed(); // re-throw the first failure as is

    // All subtasks completed successfully — safe to call .get()
    User        user     = userTask.get();
    List<Order> orders   = ordersTask.get();
    double      discount = discountTask.get();

    return new UserSummary(user, orders, computeTotal(orders, discount));
}
// Scope exits: all forked threads guaranteed to have terminated
```

### ShutdownOnSuccess — Return First Result

```java
// ShutdownOnSuccess: return the FIRST successful result; cancel all others.
// Use for: hedged requests, redundant parallel lookups.
try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {

    scope.fork(() -> fetchFromPrimary());
    scope.fork(() -> fetchFromReplica());
    scope.fork(() -> fetchFromCache());

    scope.join();
    String fastest = scope.result(); // result of whichever finished first

    return fastest;
}
```

### With Timeout

```java
try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
    Subtask<User> userTask = scope.fork(() -> fetchUser(userId));

    // All forked tasks must complete within 3 seconds
    scope.joinUntil(Instant.now().plusSeconds(3))
         .throwIfFailed();

    return userTask.get();
} catch (TimeoutException e) {
    return User.UNKNOWN; // fallback
}
```

### Why Structured Concurrency Matters
- **Observability:** A virtual thread in a scope shows the scope in its stack trace — you can see the full causal chain in a profiler or debugger.
- **Lifecycle:** Tasks cannot escape their scope — no dangling threads.
- **Cancellation propagation:** Cancelling the scope cancels all children — no orphaned work.

⚠️ **GOTCHA — Structured Concurrency was preview in Java 21, finalized in Java 24 (JEP 505):** In Java 21/22/23 it is `@PreviewFeature` — compile with `--enable-preview`. In Java 24 it is stable. Verify your JDK version before relying on it in production.

---

## 6. What Virtual Threads Do NOT Fix

### CPU-Bound Work
Virtual threads unmount only on blocking operations. A CPU-bound loop runs without yielding and holds the carrier thread for its entire duration. Having 1,000,000 CPU-bound virtual threads gives you no more actual parallelism than the number of CPUs.

For CPU-bound tasks, continue using `ForkJoinPool.commonPool` or a dedicated `ExecutorService` sized to `availableProcessors`.

```java
// WRONG for CPU-bound: no benefit over platform threads
executorService.submit(() -> {
    for (long i = 0; i < 1_000_000_000L; i++) { /* CPU work */ }
});

// CORRECT for CPU-bound: ForkJoinPool is designed for this
ForkJoinPool.commonPool().submit(() -> heavyComputation());
```

### Pinning — The Critical Pitfall

A virtual thread is **pinned** to its carrier thread when it blocks inside:
1. A `synchronized` block or method.
2. A native method.
3. A foreign function (JNI).

When pinned, the carrier thread cannot unmount the virtual thread — the carrier is blocked for the duration of the blocking operation inside the synchronized block. This eliminates the scalability benefit.

```java
// PINNING BUG: synchronized + blocking I/O pins the carrier thread
public synchronized String fetchData(String url) throws IOException {
    return httpClient.send(url); // blocks AND pins the carrier — BAD
}

// FIX: replace synchronized with ReentrantLock
private final ReentrantLock lock = new ReentrantLock();

public String fetchData(String url) throws Exception {
    lock.lock();
    try {
        return httpClient.send(url); // virtual thread can unmount here — GOOD
    } finally {
        lock.unlock();
    }
}
```

### Detecting Pinning
JVM flags to detect pinning at runtime:
```
-Djdk.tracePinnedThreads=short   # log pinning events with stack traces (short form)
-Djdk.tracePinnedThreads=full    # full stack trace on pin
```

Third-party libraries (JDBC drivers, legacy synchronized code) are a major source of pinning. Java 24 began addressing this by allowing virtual threads to unmount even from synchronized blocks in some cases (JEP 491 — synchronized methods no longer pin, GA in Java 24).

⚠️ **GOTCHA — synchronized in Java 21 still pins:** In Java 21 GA, ALL synchronized usage pins. Audit your dependencies with `-Djdk.tracePinnedThreads=short`. Major offenders: JDBC drivers (use connection pool with `ReentrantLock`-based drivers or HikariCP which mitigates this), some logging appenders, legacy `StringBuffer`.

---

## 7. Thread-Local Variables and ScopedValue

### ThreadLocal in Virtual Threads
`ThreadLocal` works with virtual threads — each virtual thread has its own `ThreadLocal` map. However, with millions of virtual threads, millions of `ThreadLocal` entries are created. This causes:
- High memory pressure (each `ThreadLocal` value is referenced by the thread's local map).
- Increased GC pressure when threads terminate (entries must be cleaned up).
- Values set in a carrier thread before mounting are NOT visible to the virtual thread.

```java
// ThreadLocal WORKS but has scale problem with millions of threads
ThreadLocal<UserContext> userCtx = ThreadLocal.withInitial(UserContext::empty);
// In practice, with 100k+ concurrent virtual threads, this can cause GC pressure
```

### ScopedValue (Java 21 Preview → Java 24 GA)
`ScopedValue` is the **immutable, inheritable** alternative to `ThreadLocal` designed for virtual threads.

```java
import java.lang.ScopedValue;

static final ScopedValue<UserContext> USER_CONTEXT = ScopedValue.newInstance();

// Bind a value for the duration of a scope — immutable, no set() after binding
ScopedValue.runWhere(USER_CONTEXT, new UserContext("alice", "admin"), () -> {
    // Within this scope (including called methods and child virtual threads),
    // USER_CONTEXT.get() returns the bound value
    processRequest();         // can call USER_CONTEXT.get() here
    logAuditEvent();          // and here
    Thread.startVirtualThread(() -> {
        // Child virtual thread INHERITS the bound value automatically
        USER_CONTEXT.get(); // returns UserContext("alice", "admin")
    });
});
// Outside scope: USER_CONTEXT.get() throws NoSuchElementException (not accessible)
```

### ThreadLocal vs ScopedValue

| Feature | ThreadLocal | ScopedValue |
|---------|-------------|-------------|
| Mutability | Mutable (set/get/remove) | Immutable within scope |
| Scope | Thread lifetime | Lexical scope (runWhere block) |
| Inheritance | Opt-in (`InheritableThreadLocal`) | Automatic in child threads |
| Memory (millions of VTs) | One map entry per thread — high pressure | One binding per scope — GC-friendly |
| Risk | Values can leak across requests if not cleaned | Impossible to leak — scope is bounded |

⚠️ **GOTCHA — InheritableThreadLocal is dangerous with thread pools:** When a thread is reused from a pool, inherited values from the previous task's thread remain. This is a well-known security/data-isolation bug. `ScopedValue` has no such issue since binding is scope-bounded.

---

## 8. Migration Guide

### What Changes

| Area | Before (Platform Threads) | After (Virtual Threads) |
|------|--------------------------|------------------------|
| Executor | `Executors.newFixedThreadPool(N)` | `Executors.newVirtualThreadPerTaskExecutor()` |
| Thread creation | `new Thread(r)` or thread factory | `Thread.ofVirtual().start(r)` |
| Task size | Thread pool sized to concurrency | One VT per task — no sizing needed |
| `synchronized` on I/O path | Usually fine | Causes pinning — replace with `ReentrantLock` |
| `ThreadLocal` for request context | Common pattern | Consider `ScopedValue` for new code |
| Reactive/async code | `CompletableFuture`, WebFlux pipelines | Can often simplify back to sync code |

### What Stays the Same
- `Thread.sleep()`, `Object.wait()`, `LockSupport.park()` — all unmount virtual threads correctly.
- `ReentrantLock`, `Semaphore`, `CountDownLatch`, `CompletableFuture` — all work and are virtual-thread friendly.
- Exception handling, stack traces, debugger support — largely unchanged (stack traces now show mount/unmount in JDK diagnostic tools).
- `ExecutorService` API — `newVirtualThreadPerTaskExecutor()` returns a standard `ExecutorService`.
- JMX, thread dumps — virtual threads appear in thread dumps (with JDK 21+ `jcmd <pid> Thread.dump_to_file`).

### Migration Steps
1. Enable virtual threads: swap `Executors.newFixedThreadPool(N)` with `Executors.newVirtualThreadPerTaskExecutor()` for I/O-bound services.
2. Run with `-Djdk.tracePinnedThreads=short` and fix pinning in hot paths.
3. Profile memory — if `ThreadLocal` usage is high, migrate to `ScopedValue`.
4. Remove artificial thread-pool sizing for I/O executors (no longer needed).
5. Optionally simplify reactive pipelines back to sequential blocking code (now scalable).

⚠️ **GOTCHA — Do not put virtual threads in a thread pool:** `Executors.newFixedThreadPool(N, Thread.ofVirtual().factory())` creates a bounded pool of virtual threads. This is worse than useless — it adds pooling overhead while eliminating the unlimited-concurrency benefit. Use `newVirtualThreadPerTaskExecutor()`.

---

## 9. Full Code Examples

### Example 1 — 10,000 Concurrent Virtual Threads (I/O Simulation)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * Demonstrates 10,000 concurrent virtual threads, each simulating a
 * blocking I/O call (HTTP request or DB query).
 *
 * Compare platform thread version (commented out) vs virtual threads.
 * Compile: javac VirtualThreadIOExample.java
 * Run: java VirtualThreadIOExample
 */
public class VirtualThreadIOExample {

    static final int TASK_COUNT = 10_000;
    static final AtomicInteger successCount = new AtomicInteger(0);

    // Simulates a blocking network or DB call
    static String simulateIO(int taskId) throws InterruptedException {
        Thread.sleep(200); // 200ms blocking I/O — virtual thread UNMOUNTS here
        return "response-" + taskId;
    }

    public static void main(String[] args) throws Exception {
        long start = System.currentTimeMillis();

        // --- Virtual Thread Version ---
        // newVirtualThreadPerTaskExecutor creates ONE new virtual thread per submitted task.
        // All 10,000 tasks run concurrently on a handful of carrier threads.
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            List<Future<String>> futures = new ArrayList<>(TASK_COUNT);

            for (int i = 0; i < TASK_COUNT; i++) {
                final int taskId = i;
                futures.add(executor.submit(() -> {
                    String result = simulateIO(taskId);
                    successCount.incrementAndGet();
                    return result;
                }));
            }

            // Collect all results — futures are already complete by now
            for (Future<String> f : futures) {
                f.get(); // non-blocking at this point since all completed
            }
        }
        // try-with-resources: shutdown + awaitTermination called automatically

        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("Virtual Threads: %,d tasks in %,d ms (expected ~200ms)%n",
            successCount.get(), elapsed);
        // Expected: ~200-300ms total (all tasks run concurrently)
        // With platform threads (fixed pool of, say, 100): ~20,000ms (200 * 100 batches)

        /*
         * --- Platform Thread Version (for comparison) ---
         * Uncomment to compare; expect ~20 seconds for 10,000 tasks on 100 threads.
         *
         * try (ExecutorService platformExec = Executors.newFixedThreadPool(100)) {
         *     // 10,000 tasks / 100 threads = 100 batches * 200ms = ~20,000ms
         * }
         */

        System.out.println("Carrier thread count (approx): "
            + Runtime.getRuntime().availableProcessors());
    }
}
```

---

### Example 2 — StructuredTaskScope: Parallel Fetch with Failure Handling

```java
import java.util.concurrent.*;
import java.util.concurrent.StructuredTaskScope.*;

/**
 * Demonstrates StructuredTaskScope.ShutdownOnFailure for a parallel
 * multi-service fetch pattern (user + orders + discount).
 *
 * Requires Java 21+ with --enable-preview (Java 21/22/23) or Java 24+ (stable).
 * Compile: javac --enable-preview --release 21 StructuredConcurrencyExample.java
 * Run:     java --enable-preview StructuredConcurrencyExample
 */
public class StructuredConcurrencyExample {

    record User(long id, String name) {}
    record Order(long id, double amount) {}
    record PageData(User user, java.util.List<Order> orders, double discount) {}

    // --- Simulated services ---

    static User fetchUser(long id) throws InterruptedException {
        Thread.sleep(100); // blocks — virtual thread unmounts
        if (id == 999L) throw new RuntimeException("User not found: " + id);
        return new User(id, "Alice");
    }

    static java.util.List<Order> fetchOrders(long userId) throws InterruptedException {
        Thread.sleep(150);
        return java.util.List.of(new Order(1L, 99.99), new Order(2L, 49.00));
    }

    static double fetchDiscount(long userId) throws InterruptedException {
        Thread.sleep(80);
        return 0.15; // 15%
    }

    // --- Structured concurrency: all three run in parallel; any failure cancels all ---

    static PageData loadPageData(long userId) throws Exception {
        try (var scope = new ShutdownOnFailure()) {

            // fork() submits each task as a virtual thread within the scope
            Subtask<User>                userTask     = scope.fork(() -> fetchUser(userId));
            Subtask<java.util.List<Order>> ordersTask = scope.fork(() -> fetchOrders(userId));
            Subtask<Double>              discountTask = scope.fork(() -> fetchDiscount(userId));

            // join() blocks until ALL complete or the scope is shut down due to failure
            scope.join()           // waits for all subtasks (or failure)
                 .throwIfFailed(); // re-throws the cause of any failure, unwrapped

            // All succeeded — collect results safely
            return new PageData(userTask.get(), ordersTask.get(), discountTask.get());

        }
        // Scope boundary: all virtual threads guaranteed terminated here
        // No dangling threads — structural guarantee, not a convention
    }

    // --- ShutdownOnSuccess: return first successful result from hedged requests ---

    static String fetchWithHedging() throws Exception {
        try (var scope = new ShutdownOnSuccess<String>()) {

            scope.fork(() -> { Thread.sleep(300); return "primary-result"; });
            scope.fork(() -> { Thread.sleep(100); return "replica-result"; });  // faster
            scope.fork(() -> { Thread.sleep(200); return "cache-result"; });

            scope.join();
            // Returns whichever completed first; others are cancelled
            return scope.result();
        }
    }

    public static void main(String[] args) throws Exception {
        // Success case
        System.out.println("=== Success case ===");
        PageData page = loadPageData(42L);
        System.out.printf("User: %s, Orders: %d, Discount: %.0f%%%n",
            page.user().name(), page.orders().size(), page.discount() * 100);

        // Failure case — user 999 throws, causing orders+discount subtasks to be cancelled
        System.out.println("\n=== Failure case (user not found) ===");
        try {
            PageData failPage = loadPageData(999L);
        } catch (RuntimeException e) {
            System.out.println("Caught expected error: " + e.getMessage());
        }

        // Hedging case
        System.out.println("\n=== Hedging case (first to succeed wins) ===");
        long start = System.currentTimeMillis();
        String result = fetchWithHedging();
        long elapsed = System.currentTimeMillis() - start;
        System.out.printf("Fastest result: '%s' in %dms (expected ~100ms)%n", result, elapsed);
    }
}
```

---

### Example 3 — Detecting and Fixing Pinning

```java
import java.util.concurrent.locks.ReentrantLock;

/**
 * Demonstrates the pinning problem and its fix.
 * Run with: -Djdk.tracePinnedThreads=short to see pinning events in logs.
 */
public class PinningFixExample {

    // --- PROBLEMATIC: synchronized + blocking I/O pins the carrier thread ---
    static class PinnedCache {
        private final java.util.Map<String, String> cache = new java.util.HashMap<>();

        // synchronized + Thread.sleep() = PINNING
        // While sleeping, the carrier thread cannot run other virtual threads
        public synchronized String get(String key) throws InterruptedException {
            if (!cache.containsKey(key)) {
                Thread.sleep(100); // simulates a slow DB call — PINS carrier thread
                cache.put(key, "value-for-" + key);
            }
            return cache.get(key);
        }
    }

    // --- FIXED: ReentrantLock allows virtual thread to unmount during blocking ---
    static class NonPinningCache {
        private final java.util.Map<String, String> cache = new java.util.HashMap<>();
        private final ReentrantLock lock = new ReentrantLock(); // NOT synchronized

        public String get(String key) throws InterruptedException {
            lock.lock();
            try {
                if (!cache.containsKey(key)) {
                    // Virtual thread UNMOUNTS here — carrier thread is freed
                    Thread.sleep(100); // simulates slow DB call — no pinning
                    cache.put(key, "value-for-" + key);
                }
                return cache.get(key);
            } finally {
                lock.unlock(); // ALWAYS in finally
            }
        }
    }

    public static void main(String[] args) throws Exception {
        NonPinningCache cache = new NonPinningCache();

        // 100 virtual threads all trying to get values — they yield during sleep
        try (var executor = java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor()) {
            java.util.List<java.util.concurrent.Future<String>> futures = new java.util.ArrayList<>();
            for (int i = 0; i < 100; i++) {
                final String key = "key-" + (i % 10); // 10 unique keys, 10 threads each
                futures.add(executor.submit(() -> cache.get(key)));
            }
            for (var f : futures) f.get();
        }

        System.out.println("Done — no carrier thread pinning occurred");
    }
}
```

---

## 10. Interview Tips

🎯 **"What are virtual threads?"** — JVM-managed threads (M:N multiplexed on N carrier OS threads). Cheap heap-allocated stacks. Unmount on blocking operations, freeing carrier threads. GA in Java 21.

🎯 **"How does a virtual thread block without blocking an OS thread?"** — When a virtual thread hits a blocking syscall (I/O, sleep, park), the JVM unmounts it (saves stack to heap) and mounts another virtual thread on the carrier. When the blocking completes, the virtual thread is rescheduled.

🎯 **"What is pinning? How do you fix it?"** — A virtual thread inside a `synchronized` block or native method cannot unmount. The carrier thread is held for the duration of the blocking operation. Fix: replace `synchronized` with `ReentrantLock` on I/O paths.

🎯 **"Virtual threads vs reactive programming (WebFlux)?"** — Both solve the same throughput problem (non-blocking I/O). Virtual threads allow you to write sequential blocking code and achieve the same scalability as reactive, without the cognitive overhead of callbacks and flatMap chains. Spring Boot 3.2+ supports virtual threads transparently.

🎯 **"ThreadLocal vs ScopedValue?"** — `ThreadLocal` is mutable, survives thread lifetime, and scales poorly with millions of virtual threads. `ScopedValue` is immutable within a lexical scope, automatically inherited by child virtual threads, and GC-friendly. Prefer `ScopedValue` for new code in Java 21+.

🎯 **"When should you NOT use virtual threads?"** — CPU-bound workloads (no I/O to yield on), anything inside a `synchronized` block (pinning until Java 24), and code that relies on thread identity for correctness (e.g., CPU-affinity, NUMA-aware code).

🎯 **"What is StructuredTaskScope?"** — A structured concurrency primitive that ensures all forked virtual threads complete before the scope exits. Provides `ShutdownOnFailure` (cancel all on first failure) and `ShutdownOnSuccess` (cancel all on first success). Improves observability, cancellation propagation, and lifecycle management.

⚠️ **GOTCHA — Virtual threads are not faster than platform threads for CPU work:** Virtual threads are about **scalability under I/O blocking**, not raw speed. A single CPU-bound virtual thread runs at the same speed as a platform thread.

⚠️ **GOTCHA — Do not pool virtual threads:** `Executors.newFixedThreadPool(N, Thread.ofVirtual().factory())` is an anti-pattern. Use `newVirtualThreadPerTaskExecutor()`.

⚠️ **GOTCHA — Thread.sleep() and virtual threads:** `Thread.sleep()` on a virtual thread unmounts it correctly (it does NOT block the carrier). This is different from platform threads where `sleep()` holds the OS thread. This makes virtual threads suitable for retry loops with `sleep()` — something you'd never do with a thread pool.

⚠️ **GOTCHA — Stack traces span carrier threads:** A virtual thread may resume on a different carrier after unmounting. Stack traces in JVM diagnostic tools may show partial stacks. Use JDK 21's enhanced thread dump (`jcmd <pid> Thread.dump_to_file`) for full virtual thread stacks.

⚠️ **GOTCHA — synchronized pinning is being fixed gradually:** Java 24 (JEP 491) makes synchronized methods no longer pin in many cases. If you are on Java 21–23, audit all synchronized + I/O combinations.
