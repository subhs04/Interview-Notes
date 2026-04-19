# 10 — Concurrency Patterns & Interview Q&A

---

## 1. Producer-Consumer Pattern

The most classic concurrency pattern — producers generate data, consumers process it, decoupled via a shared buffer.

```java
import java.util.concurrent.*;

public class ProducerConsumerDemo {

    private static final BlockingQueue<Integer> queue = new LinkedBlockingQueue<>(10);
    private static final int POISON_PILL = -1;

    static class Producer implements Runnable {
        @Override
        public void run() {
            try {
                for (int i = 1; i <= 20; i++) {
                    queue.put(i); // blocks if full
                    System.out.println("Produced: " + i);
                }
                queue.put(POISON_PILL); // signal end
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    static class Consumer implements Runnable {
        @Override
        public void run() {
            try {
                while (true) {
                    int item = queue.take(); // blocks if empty
                    if (item == POISON_PILL) break;
                    System.out.println("Consumed: " + item);
                    Thread.sleep(50); // simulate processing
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        ExecutorService exec = Executors.newFixedThreadPool(2);
        exec.submit(new Producer());
        exec.submit(new Consumer());
        exec.shutdown();
        exec.awaitTermination(30, TimeUnit.SECONDS);
    }
}
```

---

## 2. Thread-Per-Message Pattern (Classic vs Virtual Threads)

### Classic (expensive — limited by OS threads)
```java
void handleRequest(Request req) {
    new Thread(() -> process(req)).start(); // costly — creates OS thread
}
```

### With Virtual Threads (Java 21 — cheap!)
```java
void handleRequest(Request req) {
    Thread.ofVirtual().start(() -> process(req)); // lightweight — millions possible
}

// Or with executor
ExecutorService exec = Executors.newVirtualThreadPerTaskExecutor();
exec.submit(() -> process(req));
```

---

## 3. Worker Pool Pattern

```java
public class WorkerPool {
    private final ExecutorService pool;
    private final BlockingQueue<Runnable> taskQueue;

    public WorkerPool(int workers, int queueCapacity) {
        taskQueue = new ArrayBlockingQueue<>(queueCapacity);
        pool = new ThreadPoolExecutor(
            workers, workers,               // core = max (fixed size)
            0L, TimeUnit.MILLISECONDS,
            taskQueue,
            new ThreadPoolExecutor.CallerRunsPolicy() // backpressure!
        );
    }

    public void submit(Runnable task) {
        pool.execute(task);
    }

    public void shutdown() throws InterruptedException {
        pool.shutdown();
        pool.awaitTermination(60, TimeUnit.SECONDS);
    }
}
```

**`CallerRunsPolicy`** = when queue is full, the **calling thread** executes the task — natural backpressure, slows down producers.

---

## 4. Read-Write Lock Pattern (Cache with Refresh)

```java
public class RefreshableCache<K, V> {
    private Map<K, V> cache = new HashMap<>();
    private final ReadWriteLock lock = new ReentrantReadWriteLock();

    public V get(K key) {
        lock.readLock().lock();
        try {
            return cache.get(key); // concurrent reads
        } finally {
            lock.readLock().unlock();
        }
    }

    public void refresh(Map<K, V> newData) {
        lock.writeLock().lock();
        try {
            cache = new HashMap<>(newData); // exclusive write
        } finally {
            lock.writeLock().unlock();
        }
    }
}
```

---

## 5. Double-Checked Locking Singleton (Correctly Done)

```java
public class Singleton {
    // volatile ensures visibility of the fully-constructed object
    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {
        if (instance == null) {                 // first check — no lock (fast path)
            synchronized (Singleton.class) {
                if (instance == null) {         // second check — with lock
                    instance = new Singleton(); // volatile prevents reordering
                }
            }
        }
        return instance;
    }
}

// Even better: Initialization-on-Demand Holder (no synchronization needed!)
public class BetterSingleton {
    private BetterSingleton() {}

    private static class Holder {
        static final BetterSingleton INSTANCE = new BetterSingleton();
    }

    public static BetterSingleton getInstance() {
        return Holder.INSTANCE; // class loading guarantees thread safety
    }
}
```

---

## 6. Async Pipeline Pattern with CompletableFuture

```java
private static final ExecutorService IO_POOL = Executors.newFixedThreadPool(20);

public CompletableFuture<OrderSummary> getOrderSummary(String userId) {
    return CompletableFuture
        .supplyAsync(() -> userService.findUser(userId), IO_POOL)
        .thenComposeAsync(user ->
            CompletableFuture.supplyAsync(() -> orderService.getOrders(user.id()), IO_POOL),
            IO_POOL
        )
        .thenApplyAsync(orders -> summarize(orders), IO_POOL)
        .exceptionally(ex -> {
            log.error("Failed to get order summary", ex);
            return OrderSummary.empty();
        })
        .orTimeout(5, TimeUnit.SECONDS);
}
```

---

## Top 25 Java Concurrency Interview Questions & Answers

---

### Q1: What is the difference between `synchronized` and `volatile`?

**`volatile`** guarantees **visibility** — all threads see the latest write. It does NOT guarantee atomicity (`count++` is still a race condition with volatile).

**`synchronized`** guarantees both **visibility** AND **atomicity** — only one thread executes at a time, and changes are flushed to main memory on exit.

Use `volatile` for simple flags (`boolean running = true`). Use `synchronized` or `AtomicInteger` when you need compound operations.

---

### Q2: What is the Java Memory Model (JMM)?

JMM defines rules about how threads interact through memory. It specifies:
- **Visibility** — when a write by one thread becomes visible to others
- **Ordering** — what reorderings the JVM/CPU is allowed to make
- **Happens-Before** — if A happens-before B, A's effects are visible to B

Key happens-before rules: `synchronized` unlock HB lock, `volatile` write HB volatile read, `Thread.start()` HB any action in the new thread.

---

### Q3: What is a race condition? Give an example.

A race condition occurs when the correctness of a program depends on the relative timing of multiple threads. Classic example: `count++` is read-modify-write — two threads can both read the same value, increment independently, and one update is lost.

---

### Q4: What is deadlock? How do you prevent it?

Deadlock = circular wait for locks. Four conditions (OHNO): mutual exclusion, hold-and-wait, no preemption, circular wait.

Prevention: (1) consistent lock ordering, (2) `tryLock()` with timeout, (3) use `java.util.concurrent` instead of low-level locks.

---

### Q5: What is the difference between `wait()` and `sleep()`?

| | `wait()` | `sleep()` |
|--|----------|-----------|
| Class | `Object` | `Thread` |
| Releases monitor lock | Yes | No |
| Needs `synchronized` | Yes | No |
| Woken by | `notify()`/`notifyAll()` | Timer |

---

### Q6: What is `ThreadLocal` and when would you use it?

`ThreadLocal` provides per-thread storage — each thread has its own independent copy. Use for: request context (user ID, transaction ID), SimpleDateFormat (not thread-safe), database connections.

**Critical:** always call `remove()` in thread pools — threads are reused, stale values persist.

---

### Q7: What is `ConcurrentHashMap` and how does it differ from `Hashtable`?

`Hashtable` uses a single lock on the whole map — all operations serialize. `ConcurrentHashMap` in Java 8+ uses CAS + node-level locking — concurrent reads are lock-free, writes only lock the specific hash bucket. Much higher throughput.

Key difference: `ConcurrentHashMap` doesn't allow null keys/values (unlike `HashMap`).

---

### Q8: Explain the Executor framework and why it's better than creating threads manually.

Creating threads manually: (1) expensive OS resource, (2) no control over count, (3) no result retrieval, (4) exceptions swallowed.

`ExecutorService` provides: thread pooling (reuse), bounded concurrency, `Future` for results, graceful shutdown, `RejectedExecutionHandler` for backpressure.

---

### Q9: What is `CompletableFuture`? How does it improve on `Future`?

`Future.get()` blocks the calling thread. `CompletableFuture` enables non-blocking pipelines:
- `thenApply` — transform result
- `thenCompose` — chain async operations (flatMap)
- `thenCombine` — combine two independent futures
- `exceptionally` / `handle` — error handling without try-catch
- `allOf` / `anyOf` — combine multiple futures

---

### Q10: What are virtual threads (Project Loom)?

Virtual threads are JVM-managed lightweight threads (not 1:1 with OS threads). Thousands of virtual threads are multiplexed onto a small pool of carrier (OS) threads. When a virtual thread blocks on I/O, the carrier is freed for other virtual threads.

Key benefit: you can write simple blocking code and get async performance.

**Key gotcha:** Synchronized blocks can **pin** the carrier thread — use `ReentrantLock` instead in hot paths.

---

### Q11: What is the difference between `CountDownLatch` and `CyclicBarrier`?

| | `CountDownLatch` | `CyclicBarrier` |
|--|-----------------|----------------|
| Reusable | No (one-shot) | Yes |
| Who counts down | Any thread | Participating threads |
| Who waits | Usually one waiter | All participants |
| Optional action | No | Yes (barrier action) |
| Use case | Wait for N events | Sync N threads at a point |

---

### Q12: What is `ForkJoinPool` and when should you use it?

`ForkJoinPool` uses **work-stealing** — idle threads steal tasks from busy threads' queues. Ideal for **recursive divide-and-conquer** tasks (e.g., merge sort, tree traversal). Uses `RecursiveTask<V>` (returns value) or `RecursiveAction` (void).

`ForkJoinPool.commonPool()` is used by parallel streams and `CompletableFuture` by default — be careful with blocking tasks!

---

### Q13: What is CAS (Compare-And-Swap)?

CAS is an atomic CPU instruction: "set value to new only if current value equals expected." Used by `AtomicInteger.compareAndSet(expected, update)`. It's **lock-free** (optimistic) — no thread blocking, but may spin (retry loop). Great for low-to-medium contention. Under high contention, `LongAdder` is better.

---

### Q14: What is the ABA problem?

Thread reads value A. Before CAS, another thread changes A → B → A. The first thread's CAS succeeds (value is A), but the state has actually changed. Fix: use `AtomicStampedReference` to track version + value.

---

### Q15: What is `LongAdder` vs `AtomicLong`?

Both are thread-safe counters. `AtomicLong` uses a single variable — high contention causes cache line bouncing. `LongAdder` uses an array of cells — threads update different cells, reducing contention. `sum()` aggregates them.

Use `AtomicLong` for low contention or when you need `compareAndSet`. Use `LongAdder` for pure increment/add under high contention (e.g., metrics counters).

---

### Q16: What happens to exceptions thrown in a thread pool task?

With `execute()` — exception goes to the thread's `UncaughtExceptionHandler` or is printed to stderr. **The exception is silently swallowed** if not set up.

With `submit()` — exception is captured in the `Future`. `future.get()` throws `ExecutionException` wrapping the original. **Common bug:** calling `submit()` and never calling `get()` — exception is silently lost.

---

### Q17: What is `shutdown()` vs `shutdownNow()`?

`shutdown()` — stops accepting new tasks, waits for submitted tasks to complete (graceful).
`shutdownNow()` — attempts to cancel running tasks via interrupt, returns list of unstarted tasks (forceful). Tasks must cooperate with interruption to actually stop.

**Best practice:**
```java
executor.shutdown();
if (!executor.awaitTermination(60, TimeUnit.SECONDS)) {
    executor.shutdownNow();
}
```

---

### Q18: How does `CopyOnWriteArrayList` work?

Every mutating operation (add, set, remove) creates a **fresh copy** of the underlying array. Reads are lock-free on the old snapshot. Iterators see a snapshot and never throw `ConcurrentModificationException`.

**Use case:** small lists with frequent reads and rare writes (event listeners, config). Bad for large lists with frequent writes — copying is O(n).

---

### Q19: What is `BlockingQueue.put()` vs `offer()` vs `add()`?

| Method | Behavior when full |
|--------|--------------------|
| `put()` | Blocks indefinitely |
| `offer()` | Returns false immediately |
| `offer(time, unit)` | Blocks up to timeout, then false |
| `add()` | Throws `IllegalStateException` |

---

### Q20: Explain structured concurrency (Java 21).

`StructuredTaskScope` ensures that child tasks don't outlive their parent scope — solving the "task leak" problem.

- `ShutdownOnFailure` — cancel all siblings if one fails
- `ShutdownOnSuccess` — cancel siblings once first succeeds (racing)

This makes async code easier to reason about: scope is tied to a block, like try-with-resources.

---

### Q21: What is `Semaphore` and when would you use it?

`Semaphore` controls access to a pool of resources via permits. `acquire()` decrements permits (blocks if 0), `release()` increments. Use cases: database connection pools, rate limiting, bounded access.

Different from `synchronized`: `Semaphore` can allow N concurrent accesses (not just 1). `Semaphore(1)` acts like a mutex but with extra power (can be released by a different thread).

---

### Q22: What is thread starvation?

A thread never gets CPU time because other threads (typically higher priority or holding a contended lock) always run first. Common in unfair lock implementations. Fix: `new ReentrantLock(true)` (fair mode) ensures FIFO ordering.

---

### Q23: What is the difference between `thenCompose` and `thenCombine` in `CompletableFuture`?

`thenCompose` — sequential chaining. Use when second operation depends on first result. Equivalent to `flatMap`.
```java
CF<User> → thenCompose(user → getOrders(user.id)) → CF<Orders>
```

`thenCombine` — parallel combination. Use when two independent operations need to be combined.
```java
CF<User> + CF<Profile> → thenCombine → CF<UserWithProfile>
```

---

### Q24: What is thread pinning in virtual threads and how do you avoid it?

When a virtual thread executes a `synchronized` block, it gets **pinned** to its carrier OS thread — the carrier cannot be reassigned to other virtual threads, defeating the purpose of virtual threads.

Fix: replace `synchronized` with `ReentrantLock` in hot I/O paths. Detect pinning with JVM flag `-Djdk.tracePinnedThreads=full`.

---

### Q25: When would you choose `parallelStream()` vs `CompletableFuture` vs virtual threads?

| | `parallelStream()` | `CompletableFuture` | Virtual Threads |
|--|-------------------|--------------------|----|
| Best for | CPU-bound, data processing | Async I/O pipelines | Blocking I/O, many concurrent tasks |
| Thread pool | ForkJoinPool.commonPool | Custom executor | JVM-managed |
| Blocking I/O | ❌ Bad (starves pool) | ✅ With custom pool | ✅ Excellent |
| Code style | Functional/stream | Callback chaining | Imperative (looks sync) |
| Java version | 8+ | 8+ | 21+ |

---

## 🎯 Final Interview Strategy

1. **Start simple** — mention `synchronized` first, then explain when you'd reach for `ReentrantLock`
2. **Categorize the problem** — is it a visibility issue? atomicity? coordination? ordering?
3. **Know the trade-offs** — every answer should have "but the trade-off is..."
4. **Drop Java 21** — mentioning virtual threads shows you're current
5. **Real war stories** — mention ThreadLocal memory leaks, ForkJoinPool starvation from blocking tasks, and deadlock debugging with jstack — shows production experience
