# 08 — CompletableFuture: Async Pipelines, Exception Handling, and Composition

> **Audience:** Senior Java engineers. Covers deep internals, composition patterns, exception handling nuances, and Java 9+ additions.

---

## Table of Contents
1. [Why CompletableFuture? Limitations of Future](#1-why-completablefuture-limitations-of-future)
2. [Creation: supplyAsync, runAsync](#2-creation-supplyasync-runasync)
3. [Transformation Stage Methods](#3-transformation-stage-methods)
4. [Chaining: thenCompose vs thenCombine](#4-chaining-thencompose-vs-thencombine)
5. [Combining Multiple Futures: allOf / anyOf](#5-combining-multiple-futures-allof--anyof)
6. [Exception Handling: exceptionally, handle, whenComplete](#6-exception-handling-exceptionally-handle-whencomplete)
7. [Manual Completion: complete() / completeExceptionally()](#7-manual-completion-complete--completeexceptionally)
8. [Java 9 Additions: orTimeout, completeOnTimeout](#8-java-9-additions-ortimeout-completeonTimeout)
9. [Common Pitfalls](#9-common-pitfalls)
10. [Full Code Example: Async Pipeline](#10-full-code-example-async-pipeline)
11. [Interview Tips](#11-interview-tips)

---

## 1. Why CompletableFuture? Limitations of Future

`java.util.concurrent.Future` (Java 5) has three critical limitations:

| Limitation | Detail |
|-----------|--------|
| **Blocking `get()`** | The only way to retrieve a result is to block the calling thread. No callback support. |
| **No composition** | Cannot chain futures: "when A completes, start B" requires a blocking thread. |
| **No exception propagation** | Exceptions are wrapped in `ExecutionException`; no declarative error recovery. |
| **No manual completion** | Cannot complete a `Future` from outside the thread that computes it. |

`CompletableFuture` (Java 8) implements both `Future<T>` and `CompletionStage<T>`. The `CompletionStage` interface defines a pipeline of asynchronous computations where each stage executes when its predecessor completes.

### Internals
Internally, `CompletableFuture` maintains:
- A `volatile Object result` — null until complete, then holds the value or a `AltResult` wrapping an exception.
- A linked-list stack of `Completion` nodes — each registered callback/stage is a `Completion` that is pushed onto the stack.
- When the future completes, it pops and triggers all `Completion` nodes. This is lock-free using CAS on the result field and the stack head.
- Async stages (`thenApplyAsync`, etc.) submit a `Completion` to an `Executor`; sync stages (`thenApply`) execute in the completing thread (the thread that triggered the parent's completion) or the registering thread if already complete.

---

## 2. Creation: supplyAsync, runAsync

```java
import java.util.concurrent.*;

// Uses ForkJoinPool.commonPool() — the DEFAULT if no executor is provided
CompletableFuture<String> cf1 = CompletableFuture.supplyAsync(() -> "hello");

// ALWAYS prefer an explicit executor in production code (see pitfalls section)
ExecutorService appPool = Executors.newFixedThreadPool(10);
CompletableFuture<String> cf2 = CompletableFuture.supplyAsync(() -> fetchFromDB(), appPool);

// runAsync for Runnable (no result — returns CompletableFuture<Void>)
CompletableFuture<Void> cf3 = CompletableFuture.runAsync(() -> sendEmail(), appPool);

// Already-completed future (useful in tests / fallback returns)
CompletableFuture<String> done   = CompletableFuture.completedFuture("cached-result");
CompletableFuture<String> failed = CompletableFuture.failedFuture(new RuntimeException("err")); // Java 9+
```

---

## 3. Transformation Stage Methods

All of these return a new `CompletableFuture`. The original is unaffected.

```java
CompletableFuture<String> base = CompletableFuture.supplyAsync(() -> "  hello world  ", appPool);

// thenApply: sync transformation — runs in the completing thread (or calling thread if already done)
// Use for cheap, non-blocking transformations
CompletableFuture<String> trimmed = base.thenApply(String::trim);

// thenApplyAsync: async transformation — always submits to executor
// Use when the transformation is I/O-bound or expensive
CompletableFuture<String> upper = base.thenApplyAsync(String::toUpperCase, appPool);

// thenAccept: terminal consumer — returns CompletableFuture<Void>, used for side effects
CompletableFuture<Void> printed = base.thenAccept(s -> System.out.println("Result: " + s));

// thenRun: terminal runnable — ignores the result, runs an action
CompletableFuture<Void> cleanup = base.thenRun(() -> System.out.println("Pipeline complete"));
```

### Sync vs Async — Which Thread Runs the Stage?

| Method | Where it runs |
|--------|--------------|
| `thenApply(fn)` | In the completing thread. If parent already done when `thenApply` is called, runs in the calling thread. |
| `thenApplyAsync(fn)` | Always submitted to ForkJoinPool.commonPool |
| `thenApplyAsync(fn, executor)` | Always submitted to the given executor |

⚠️ **GOTCHA — thenApply runs in an unpredictable thread:** The thread that calls `thenApply` might be different from the thread that registered it, depending on whether the future was already complete. Never rely on `thenApply` running in a specific thread (e.g., do not assume it runs in the same thread for thread-local access).

---

## 4. Chaining: thenCompose vs thenCombine

### thenCompose — flatMap (sequential dependency)

Use when the **result of stage A is the input to stage B**, and stage B is itself async (returns a `CompletableFuture`).

```java
// WRONG: thenApply produces CompletableFuture<CompletableFuture<Order>> — nested futures
CompletableFuture<CompletableFuture<Order>> nested =
    fetchUser(userId).thenApply(user -> fetchOrders(user.getId())); // fetchOrders returns CF<Order>

// CORRECT: thenCompose flattens the nesting — produces CompletableFuture<Order>
CompletableFuture<Order> orders =
    fetchUser(userId).thenCompose(user -> fetchOrders(user.getId()));
```

### thenCombine — zip (independent parallel execution)

Use when **two independent futures** both produce values that must be combined.

```java
// Both futures run in PARALLEL — neither depends on the other
CompletableFuture<UserProfile>   profileFuture = fetchProfile(userId, appPool);
CompletableFuture<List<Product>> catalogFuture = fetchCatalog(appPool);

// When BOTH complete, combine their results
CompletableFuture<PageData> page =
    profileFuture.thenCombine(catalogFuture,
        (profile, catalog) -> new PageData(profile, catalog));
```

⚠️ **GOTCHA — thenCompose vs thenApply with async functions:** Always use `thenCompose` when your function returns a `CompletableFuture`. Using `thenApply` with such a function compiles but gives you a `CompletableFuture<CompletableFuture<T>>` — a double-wrapped future that most code fails to unwrap correctly.

---

## 5. Combining Multiple Futures: allOf / anyOf

```java
List<CompletableFuture<String>> futures = List.of(
    CompletableFuture.supplyAsync(() -> fetchService("A"), appPool),
    CompletableFuture.supplyAsync(() -> fetchService("B"), appPool),
    CompletableFuture.supplyAsync(() -> fetchService("C"), appPool)
);

// allOf: returns CompletableFuture<Void> that completes when ALL complete.
// If ANY future completes exceptionally, allOf also completes exceptionally
// (but remaining futures are NOT cancelled — they still run to completion).
CompletableFuture<Void> all = CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]));

// After allOf completes, collect results (join() is safe here — already complete)
CompletableFuture<List<String>> allResults = all.thenApply(v ->
    futures.stream()
           .map(CompletableFuture::join)  // non-blocking since all are done
           .collect(java.util.stream.Collectors.toList())
);

// anyOf: returns CompletableFuture<Object> (erased type!) that completes
// with the result of the FIRST future to complete (successfully or exceptionally).
CompletableFuture<Object> first = CompletableFuture.anyOf(futures.toArray(new CompletableFuture[0]));
String winner = (String) first.join(); // unchecked cast — type information is lost
```

⚠️ **GOTCHA — allOf does not cancel remaining futures:** Even when one future fails and `allOf` completes exceptionally, all other futures continue running. Use `exceptionally()` on each individual future to cancel or short-circuit if needed.

⚠️ **GOTCHA — anyOf returns Object, not T:** The type parameter of `anyOf` is erased. You must cast the result. In heterogeneous scenarios (different types), this is a design limitation. Consider a custom helper method for type safety.

---

## 6. Exception Handling: exceptionally, handle, whenComplete

These three methods are often confused. Here is the definitive breakdown:

```java
CompletableFuture<String> risky = CompletableFuture.supplyAsync(() -> {
    if (Math.random() > 0.5) throw new RuntimeException("Fetch failed");
    return "data";
}, appPool);
```

### exceptionally — recovery only on failure (like catch)

```java
// Called ONLY if the upstream stage completes exceptionally.
// Returns a fallback value; the downstream sees a normal completion.
// If no exception, the function is NOT called and the original value passes through.
CompletableFuture<String> recovered = risky.exceptionally(ex -> {
    System.err.println("Recovering from: " + ex.getMessage()); // ex is the raw cause, not wrapped
    return "default-data";
});
```

### handle — always called (like try-catch-finally combined)

```java
// Called regardless of success or failure.
// Receives both the result (null on failure) and the exception (null on success).
// The return value becomes the result of the new stage — can transform or recover.
CompletableFuture<String> handled = risky.handle((result, ex) -> {
    if (ex != null) {
        System.err.println("Error: " + ex.getMessage());
        return "fallback";       // recovery path
    }
    return result.toUpperCase(); // success path — can transform result
});
```

### whenComplete — observer, cannot change result (like finally)

```java
// Called regardless of success or failure — but CANNOT change the result.
// The returned CompletableFuture propagates the original result or exception unchanged.
// Use for logging, metrics, cleanup — NOT for recovery.
CompletableFuture<String> observed = risky.whenComplete((result, ex) -> {
    if (ex != null) {
        metrics.incrementCounter("fetch.errors");     // side effect only
    } else {
        metrics.recordValue("fetch.result.length", result.length());
    }
    // Return value of this lambda is ignored — result is passed through unchanged
});
```

### Comparison Table

| Method | Called when | Can change result | Can recover from exception | Analog |
|--------|-------------|-------------------|-----------------------------|--------|
| `exceptionally` | Exception only | Yes (provide fallback) | Yes | `catch` |
| `handle` | Always | Yes | Yes | `try-catch` with return |
| `whenComplete` | Always | No | No | `finally` |

⚠️ **GOTCHA — exceptionally unwraps CompletionException:** The `Throwable` passed to `exceptionally` is the **cause** (unwrapped), not a `CompletionException`. The `Throwable` passed to `handle` and `whenComplete` IS the `CompletionException` if the exception originated from `supplyAsync`. Always use `ex.getCause()` defensively if you see a `CompletionException`.

⚠️ **GOTCHA — unhandled exceptions are silently swallowed:** If no exception handler is attached to a `CompletableFuture`, exceptions disappear. Unlike `Thread.UncaughtExceptionHandler`, there is no global default. Always attach a `whenComplete` or `exceptionally` at the end of every pipeline.

---

## 7. Manual Completion: complete() / completeExceptionally()

```java
CompletableFuture<String> promise = new CompletableFuture<>();

// Complete from any thread — e.g., a callback from a non-Java async system
eventBus.onEvent("USER_LOADED", event -> {
    if (event.isSuccess()) {
        promise.complete(event.getPayload());         // triggers downstream stages
    } else {
        promise.completeExceptionally(event.getError()); // triggers exception handlers
    }
});

// complete() returns true if this call actually completed it (first caller wins)
// Returns false if already complete — useful for timeout races:
boolean didComplete = promise.complete("timeout-fallback");

// Java 9+: completeOnTimeout is cleaner for timeout use cases (see section 8)

// obtrudeValue / obtrudeException — forcibly override even a completed future.
// DANGER: use only in testing or very specialized scenarios.
promise.obtrudeValue("forced"); // overrides existing result — dangerous in production
```

---

## 8. Java 9 Additions: orTimeout, completeOnTimeout

```java
// orTimeout: completes exceptionally with TimeoutException if not done within the duration
CompletableFuture<String> withTimeout = fetchData()
    .orTimeout(3, TimeUnit.SECONDS); // throws TimeoutException after 3s

// completeOnTimeout: completes NORMALLY with the fallback value if not done in time
// Useful when a default value is acceptable (e.g., a cache miss fallback)
CompletableFuture<String> withFallback = fetchData()
    .completeOnTimeout("cached-default", 3, TimeUnit.SECONDS);

// Both rely on a ScheduledThreadPoolExecutor in Delayer class (JDK internal).
// The scheduled task races against the actual computation — first to complete wins.
```

⚠️ **GOTCHA — orTimeout does not cancel the underlying task:** The computation continues running even after `TimeoutException` is thrown. The future is completed but the thread doing the work is not interrupted. For true cancellation, you must track the future and call `cancel(true)` separately.

---

## 9. Common Pitfalls

### Pitfall 1 — ForkJoinPool.commonPool Thread Starvation

```java
// DANGEROUS in a web server context:
CompletableFuture.supplyAsync(() -> blockingDbCall()); // uses commonPool

// ForkJoinPool.commonPool has Runtime.getRuntime().availableProcessors() - 1 threads.
// In a Spring/Tomcat app, blocking I/O in commonPool threads starves ALL other
// CompletableFutures and parallel streams in the JVM.

// SAFE: always provide a dedicated executor for blocking I/O
ExecutorService ioPool = Executors.newFixedThreadPool(50, r -> {
    Thread t = new Thread(r, "io-pool-" + counter.incrementAndGet());
    t.setDaemon(true);
    return t;
});
CompletableFuture.supplyAsync(() -> blockingDbCall(), ioPool); // isolated pool
```

### Pitfall 2 — thenApply with async function (double-wrapping)

Already covered in section 4 — use `thenCompose` when the function returns a `CompletableFuture`.

### Pitfall 3 — join() in async context

```java
// DON'T call join() inside a thenApplyAsync callback running on commonPool:
CompletableFuture.supplyAsync(() -> "A")
    .thenApplyAsync(a -> {
        String b = otherFuture.join(); // DEADLOCK if otherFuture also needs commonPool threads
        return a + b;
    });

// USE thenCombine or thenCompose instead to keep it non-blocking
```

### Pitfall 4 — Forgetting to handle exceptions in fire-and-forget pipelines

```java
// BUG: exception is swallowed — nobody notices the failure
CompletableFuture.supplyAsync(() -> sendNotification());

// FIX: always add a terminal exception handler
CompletableFuture.supplyAsync(() -> sendNotification())
    .whenComplete((result, ex) -> {
        if (ex != null) log.error("Notification failed", ex);
    });
```

### Pitfall 5 — allOf and exception semantics

If one of the futures in `allOf` fails, `allOf` completes exceptionally but the other futures keep running. If you then call `join()` on each individual future, some will succeed and some will throw. Handle each individually or wrap the whole allOf in a `handle()`.

---

## 10. Full Code Example: Async Pipeline

```java
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * Full async pipeline: fetchUser → fetchOrders → computeTotal
 * Demonstrates: supplyAsync, thenCompose (chaining), thenCombine (parallel merge),
 * handle (error recovery), orTimeout (Java 9), and explicit executor usage.
 *
 * Requires Java 9+. Compile: javac AsyncPipelineExample.java
 * Run: java AsyncPipelineExample
 */
public class AsyncPipelineExample {

    // --- Domain models ---
    record User(long id, String name, String email) {}
    record Order(long orderId, long userId, double amount) {}
    record UserSummary(User user, List<Order> orders, double total) {}

    // --- Simulated service layer (would be real HTTP/DB calls) ---
    static final AtomicInteger threadCounter = new AtomicInteger();

    // Dedicated I/O thread pool — never use commonPool for blocking calls
    static final ExecutorService IO_POOL = Executors.newFixedThreadPool(
        Runtime.getRuntime().availableProcessors() * 2,
        r -> {
            Thread t = new Thread(r, "io-" + threadCounter.incrementAndGet());
            t.setDaemon(true);
            return t;
        }
    );

    static CompletableFuture<User> fetchUser(long userId) {
        return CompletableFuture.supplyAsync(() -> {
            System.out.println("[fetchUser] running on " + Thread.currentThread().getName());
            sleep(100); // simulate DB query
            if (userId <= 0) throw new IllegalArgumentException("Invalid userId: " + userId);
            return new User(userId, "Alice", "alice@example.com");
        }, IO_POOL);
    }

    static CompletableFuture<List<Order>> fetchOrders(long userId) {
        return CompletableFuture.supplyAsync(() -> {
            System.out.println("[fetchOrders] running on " + Thread.currentThread().getName());
            sleep(150); // simulate REST call
            return List.of(
                new Order(1001L, userId, 49.99),
                new Order(1002L, userId, 129.00),
                new Order(1003L, userId, 9.99)
            );
        }, IO_POOL);
    }

    static CompletableFuture<Double> fetchLoyaltyDiscount(long userId) {
        return CompletableFuture.supplyAsync(() -> {
            System.out.println("[fetchDiscount] running on " + Thread.currentThread().getName());
            sleep(80); // can run in parallel with fetchOrders
            return 0.10; // 10% discount
        }, IO_POOL);
    }

    /**
     * Full pipeline:
     * 1. fetchUser (async)
     * 2. fetchOrders(user.id) + fetchLoyaltyDiscount(user.id) in PARALLEL (thenCombine)
     * 3. Apply discount to orders total (thenApply)
     * 4. Build UserSummary (thenApply)
     * 5. Exception recovery (handle)
     * 6. Timeout (orTimeout)
     */
    static CompletableFuture<UserSummary> buildUserSummary(long userId) {

        CompletableFuture<User> userFuture = fetchUser(userId);

        // Chain: after user is fetched, kick off PARALLEL fetch of orders + discount
        CompletableFuture<UserSummary> pipeline = userFuture
            .thenCompose(user -> {
                // Both of these start immediately — they run in parallel on IO_POOL
                CompletableFuture<List<Order>> ordersFuture   = fetchOrders(user.id());
                CompletableFuture<Double>      discountFuture = fetchLoyaltyDiscount(user.id());

                // thenCombine: wait for BOTH futures to complete, then merge
                return ordersFuture.thenCombine(discountFuture, (orders, discount) -> {
                    double total = orders.stream().mapToDouble(Order::amount).sum();
                    double discountedTotal = total * (1.0 - discount);
                    System.out.printf("[combine] total=%.2f discount=%.0f%% final=%.2f%n",
                        total, discount * 100, discountedTotal);
                    return new UserSummary(user, orders, discountedTotal);
                });
            })
            // handle: runs on both success and failure paths
            .handle((summary, ex) -> {
                if (ex != null) {
                    // Unwrap CompletionException if needed
                    Throwable cause = (ex instanceof CompletionException) ? ex.getCause() : ex;
                    System.err.println("[handle] Pipeline failed: " + cause.getMessage());
                    // Return a degraded fallback instead of failing the whole request
                    return new UserSummary(new User(userId, "Unknown", ""), List.of(), 0.0);
                }
                return summary;
            })
            // Java 9+: complete exceptionally with TimeoutException if not done in 2 seconds
            .orTimeout(2, TimeUnit.SECONDS);

        return pipeline;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("=== Success path ===");
        UserSummary success = buildUserSummary(42L).join();
        System.out.printf("Result: user=%s, orders=%d, total=%.2f%n",
            success.user().name(), success.orders().size(), success.total());

        System.out.println("\n=== Failure path (invalid userId) ===");
        UserSummary fallback = buildUserSummary(-1L).join();
        System.out.printf("Fallback: user=%s, total=%.2f%n",
            fallback.user().name(), fallback.total());

        IO_POOL.shutdown();
        IO_POOL.awaitTermination(5, TimeUnit.SECONDS);
    }

    static void sleep(long ms) {
        try { Thread.sleep(ms); }
        catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}
```

---

## 11. Interview Tips

🎯 **"Why not use Future?"** — Three answers: blocking `get()`, no composition, no exception recovery pipeline. `CompletableFuture` solves all three.

🎯 **"thenApply vs thenCompose"** — `thenApply` is `map` (sync transform, not async); `thenCompose` is `flatMap` (transform that itself returns a future). Use `thenCompose` when your function returns a `CompletableFuture` to avoid double-wrapping.

🎯 **"How does CompletableFuture propagate exceptions?"** — Exception is stored as an `AltResult` wrapping a `CompletionException`. Stages that don't handle it propagate it downstream. Only `exceptionally`, `handle`, and `whenComplete` intercept it.

🎯 **"exceptionally vs handle"** — `exceptionally` is called ONLY on failure (recovery); `handle` is called ALWAYS (can inspect both result and exception). `whenComplete` is ALWAYS called but cannot change the result.

🎯 **"What thread runs thenApply?"** — The completing thread (or the calling thread if already complete). Use `thenApplyAsync` for predictable thread context.

🎯 **"What happens if you call join() on a commonPool thread?"** — Potential deadlock if that join waits on another task that needs a commonPool thread and all threads are blocked waiting. This is thread starvation in the ForkJoinPool.

🎯 **"allOf vs anyOf types"** — `allOf` returns `CompletableFuture<Void>` (must manually collect results). `anyOf` returns `CompletableFuture<Object>` (type-erased, must cast).

⚠️ **GOTCHA — orTimeout does not stop underlying computation:** The thread computing the result is not interrupted. Always track and cancel futures explicitly if you need to free resources.

⚠️ **GOTCHA — thenApply is not always async:** Despite the name implying a pipeline, `thenApply` runs synchronously in the completing thread. This means it can block the I/O thread pool if you do expensive work in it. Prefer `thenApplyAsync` for anything non-trivial.

⚠️ **GOTCHA — CompletedFuture.get() throws checked exceptions; join() throws unchecked:** In reactive pipelines, prefer `join()` (throws `CompletionException` which is unchecked) unless you must catch `InterruptedException`.
