# 04 — Executor Framework

> Target audience: Senior Java backend engineers. Assumes solid Java fundamentals.

---

## Table of Contents

1. [Why Executor Framework?](#1-why-executor-framework)
2. [Interface Hierarchy](#2-interface-hierarchy)
3. [Factory Methods — Executors.*](#3-factory-methods)
4. [ThreadPoolExecutor Internals](#4-threadpoolexecutor-internals)
5. [submit() vs execute()](#5-submit-vs-execute)
6. [Future\<T\>](#6-futuret)
7. [shutdown() vs shutdownNow()](#7-shutdown-vs-shutdownnow)
8. [ForkJoinPool & Work-Stealing](#8-forkjoinpool--work-stealing)
9. [ScheduledExecutorService](#9-scheduledexecutorservice)
10. [Code Examples](#10-code-examples)

---

## 1. Why Executor Framework?

### Problems with Manual Thread Creation

Before the Executor Framework (pre-Java 5), spawning threads looked like:

```java
// BAD — never do this in production
for (Request req : requests) {
    new Thread(() -> process(req)).start(); // unbounded thread creation!
}
```

**Problems this causes:**

| Problem | Detail |
|---|---|
| Unbounded threads | Each `new Thread()` consumes ~1 MB of stack; 10k requests = OOM |
| No lifecycle management | No clean way to wait for completion, cancel, or get a return value |
| No backpressure | System thrashes under load; more threads = more context switching |
| Thread per task overhead | Thread creation is expensive (~100 µs); objects should be pooled |
| No error propagation | Exceptions in `Runnable.run()` are silently swallowed unless you set an UncaughtExceptionHandler |

The Executor Framework (introduced in `java.util.concurrent`, Java 5) decouples **task submission** from **task execution policy**.

---

## 2. Interface Hierarchy

```
Executor                          (java.util.concurrent)
  └── ExecutorService
        ├── AbstractExecutorService
        │     └── ThreadPoolExecutor
        │           └── ScheduledThreadPoolExecutor
        └── ForkJoinPool
  └── ScheduledExecutorService (extends ExecutorService)
        └── ScheduledThreadPoolExecutor
```

### Executor

```java
@FunctionalInterface
public interface Executor {
    void execute(Runnable command); // fire-and-forget
}
```

Minimal contract: "run this task somehow, somewhere."

### ExecutorService

Adds lifecycle management and `Future`-based task submission:

```java
public interface ExecutorService extends Executor {
    void shutdown();
    List<Runnable> shutdownNow();
    boolean isShutdown();
    boolean isTerminated();
    boolean awaitTermination(long timeout, TimeUnit unit) throws InterruptedException;

    <T> Future<T> submit(Callable<T> task);
    <T> Future<T> submit(Runnable task, T result);
    Future<?> submit(Runnable task);

    <T> List<Future<T>> invokeAll(Collection<? extends Callable<T>> tasks) throws InterruptedException;
    <T> T invokeAny(Collection<? extends Callable<T>> tasks) throws InterruptedException, ExecutionException;
}
```

### ScheduledExecutorService

Adds time-based execution on top of `ExecutorService`:

```java
public interface ScheduledExecutorService extends ExecutorService {
    ScheduledFuture<?> schedule(Runnable command, long delay, TimeUnit unit);
    <V> ScheduledFuture<V> schedule(Callable<V> callable, long delay, TimeUnit unit);
    ScheduledFuture<?> scheduleAtFixedRate(Runnable command, long initialDelay, long period, TimeUnit unit);
    ScheduledFuture<?> scheduleWithFixedDelay(Runnable command, long initialDelay, long delay, TimeUnit unit);
}
```

---

## 3. Factory Methods

All factory methods are in `java.util.concurrent.Executors`.

### newFixedThreadPool(int nThreads)

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
```

- Creates a pool with exactly `nThreads` threads.
- Uses an **unbounded** `LinkedBlockingQueue` as the work queue.
- Threads are never killed (keepAliveTime = 0 for non-core threads, but all threads are core threads here).
- **Use when:** CPU-bound tasks where you want to cap parallelism to available processors (`Runtime.getRuntime().availableProcessors()`).

⚠️ **Gotcha:** The unbounded queue means you can queue millions of tasks and silently eat memory. Always use a bounded queue in real production code (use `ThreadPoolExecutor` directly).

### newCachedThreadPool()

```java
ExecutorService pool = Executors.newCachedThreadPool();
```

- corePoolSize = 0, maxPoolSize = `Integer.MAX_VALUE`.
- keepAliveTime = 60 seconds — idle threads die after 60s.
- Uses a `SynchronousQueue` (zero capacity — a hand-off queue).
- **Use when:** Many short-lived, I/O-bound tasks where you want threads to be recycled quickly.

⚠️ **Gotcha:** Under a sudden spike, this pool creates as many threads as there are tasks. It can exhaust OS thread limits (typically 10k–100k) and cause OOM errors.

### newSingleThreadExecutor()

```java
ExecutorService pool = Executors.newSingleThreadExecutor();
```

- Exactly 1 thread, unbounded `LinkedBlockingQueue`.
- Tasks are guaranteed to execute **sequentially** in FIFO order.
- If the thread dies, a new one is spawned.
- **Use when:** Serializing access to a non-thread-safe resource (e.g., a file writer, a single DB connection).

🎯 **Interview tip:** Note the difference from `newFixedThreadPool(1)` — the single-thread version wraps the executor in a finalizer guard that prevents reconfiguration via casting.

### newScheduledThreadPool(int corePoolSize)

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);
```

- Backed by `ScheduledThreadPoolExecutor`, uses a `DelayedWorkQueue`.
- **Use when:** Repeating tasks (polling, heartbeats, cache eviction).

---

## 4. ThreadPoolExecutor Internals

`ThreadPoolExecutor` is the workhorse behind most `Executors` factory methods. Constructing one directly gives you full control.

```java
public ThreadPoolExecutor(
    int corePoolSize,          // minimum threads always kept alive
    int maximumPoolSize,       // upper bound on threads
    long keepAliveTime,        // idle time before non-core threads die
    TimeUnit unit,
    BlockingQueue<Runnable> workQueue,            // task buffer
    ThreadFactory threadFactory,                  // how threads are named/configured
    RejectedExecutionHandler handler              // what to do when queue is full + max threads reached
)
```

### Thread Lifecycle — How Threads Are Created/Reused

```
Task submitted
      │
      ▼
Is threadCount < corePoolSize?
  YES → Create new thread (even if idle threads exist)
      │
      ▼
Is workQueue full?
  NO  → Enqueue task
      │
      ▼
Is threadCount < maximumPoolSize?
  YES → Create new (non-core) thread to run task immediately
      │
      ▼
RejectedExecutionHandler fires
```

**Key insight:** Core threads are preferred over queuing; queuing is preferred over creating non-core threads. This matters for bounded queue strategies.

### RejectedExecutionHandler Policies

| Policy | Class | Behaviour |
|---|---|---|
| Abort (default) | `AbortPolicy` | Throws `RejectedExecutionException` |
| Caller Runs | `CallerRunsPolicy` | The calling thread runs the task (natural backpressure) |
| Discard | `DiscardPolicy` | Silently drops the task |
| Discard Oldest | `DiscardOldestPolicy` | Drops the oldest queued task, retries submit |

🎯 **Interview tip:** `CallerRunsPolicy` is often the best choice in practice — it provides automatic backpressure and never loses tasks.

### State Machine

`ThreadPoolExecutor` maintains state as an `AtomicInteger` (top 3 bits = state, bottom 29 bits = worker count):

```
RUNNING → SHUTDOWN → STOP → TIDYING → TERMINATED
```

- `RUNNING`: Accepts new tasks and processes queued tasks.
- `SHUTDOWN`: No new tasks; processes queued tasks (`shutdown()` called).
- `STOP`: No new tasks, drains queue, interrupts workers (`shutdownNow()` called).
- `TIDYING`: All workers have terminated; runs `terminated()` hook.
- `TERMINATED`: Done.

---

## 5. submit() vs execute()

| | `execute(Runnable)` | `submit(Callable<T>)` / `submit(Runnable)` |
|---|---|---|
| Return type | `void` | `Future<T>` / `Future<?>` |
| Exception handling | Uncaught exceptions go to `UncaughtExceptionHandler` | Exceptions are captured in the `Future`; rethrown on `future.get()` as `ExecutionException` |
| Task type | `Runnable` only | `Runnable` or `Callable` |
| Result | None | Can retrieve via `Future.get()` |

⚠️ **Gotcha:** If you use `execute()` and the task throws a `RuntimeException`, the thread dies silently (or goes to UncaughtExceptionHandler). With `submit()`, the exception is wrapped and stored — but only surfaces when you call `future.get()`. If you never call `get()`, the exception is **silently swallowed**.

```java
ExecutorService pool = Executors.newFixedThreadPool(2);

// execute() — exception goes to UncaughtExceptionHandler (or is lost)
pool.execute(() -> { throw new RuntimeException("oops"); });

// submit() — exception stored in Future
Future<?> f = pool.submit(() -> { throw new RuntimeException("oops"); });
try {
    f.get(); // throws ExecutionException wrapping RuntimeException
} catch (ExecutionException e) {
    Throwable cause = e.getCause(); // the original RuntimeException
}
```

---

## 6. Future\<T\>

`Future<T>` represents the result of an asynchronous computation.

```java
public interface Future<V> {
    boolean cancel(boolean mayInterruptIfRunning);
    boolean isCancelled();
    boolean isDone();
    V get() throws InterruptedException, ExecutionException;
    V get(long timeout, TimeUnit unit) throws InterruptedException, ExecutionException, TimeoutException;
}
```

### Key Methods

| Method | Description |
|---|---|
| `get()` | Blocks indefinitely until result is available |
| `get(timeout, unit)` | Blocks up to `timeout`; throws `TimeoutException` if exceeded |
| `isDone()` | Returns `true` if completed (normally, via cancellation, or via exception) |
| `cancel(true)` | Attempts to cancel; if task is running, sends interrupt to the thread |
| `cancel(false)` | Cancels only if task hasn't started yet |

⚠️ **Gotcha:** `isDone()` returns `true` even if the task threw an exception or was cancelled. Always check `isCancelled()` and catch `ExecutionException` in your `get()` call.

⚠️ **Gotcha:** `cancel(true)` only works if your task **checks the interrupt flag** (e.g., calls `Thread.sleep()`, `BlockingQueue.take()`, or explicitly checks `Thread.currentThread().isInterrupted()`). CPU-bound tasks that ignore interrupts will not be cancelled.

🎯 **Interview tip:** For Java 8+, prefer `CompletableFuture` over raw `Future` — it supports non-blocking composition (`thenApply`, `thenCompose`, `handle`, etc.). But know the `Future` API cold because it underpins everything.

---

## 7. shutdown() vs shutdownNow()

```java
ExecutorService pool = Executors.newFixedThreadPool(4);

// --- Graceful shutdown ---
pool.shutdown();
// Stops accepting new tasks; waits for submitted tasks to complete.
// Returns immediately (non-blocking).

try {
    if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
        pool.shutdownNow(); // force stop if tasks take too long
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
            System.err.println("Pool did not terminate");
        }
    }
} catch (InterruptedException e) {
    pool.shutdownNow();
    Thread.currentThread().interrupt(); // restore interrupt status
}
```

| | `shutdown()` | `shutdownNow()` |
|---|---|---|
| New tasks | Rejected | Rejected |
| Queued tasks | Completed | Returned as `List<Runnable>` (not run) |
| Running tasks | Allowed to finish | Interrupted |
| Returns | void | `List<Runnable>` of unrun tasks |

🎯 **Interview tip:** The canonical pattern above (shutdown + awaitTermination + shutdownNow) is the **correct way** to drain a pool. Know it by heart. Missing the interrupt restore (`Thread.currentThread().interrupt()`) is a common bug.

⚠️ **Gotcha:** `shutdown()` alone in a JVM shutdown hook is not enough — if tasks are long-running, the JVM may exit before they finish. Always pair with `awaitTermination`.

---

## 8. ForkJoinPool & Work-Stealing

### Concept

`ForkJoinPool` is designed for **divide-and-conquer** parallelism. It uses a **work-stealing** algorithm:

- Each worker thread has its own **deque** (double-ended queue) of tasks.
- A thread pushes/pops from the **head** of its own deque (LIFO — cache-friendly).
- An idle thread **steals** from the **tail** of another thread's deque (FIFO — avoids contention at the hot end).
- This minimises synchronisation overhead compared to a shared global queue.

### RecursiveTask vs RecursiveAction

| | `RecursiveTask<V>` | `RecursiveAction` |
|---|---|---|
| Returns value | Yes | No (void) |
| Use for | Computations that return results | Side-effecting computations |

### ForkJoinPool Merge Sort Example

```java
import java.util.Arrays;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveAction;

/**
 * Parallel merge sort using ForkJoinPool.
 * Below the THRESHOLD, falls back to Arrays.sort (sequential).
 */
public class ParallelMergeSort extends RecursiveAction {

    private static final int THRESHOLD = 512; // tune based on workload

    private final int[] array;
    private final int lo;   // inclusive
    private final int hi;   // exclusive

    public ParallelMergeSort(int[] array, int lo, int hi) {
        this.array = array;
        this.lo = lo;
        this.hi = hi;
    }

    @Override
    protected void compute() {
        if (hi - lo <= THRESHOLD) {
            // Base case: sort small sub-array sequentially
            Arrays.sort(array, lo, hi);
            return;
        }

        int mid = lo + (hi - lo) / 2;

        // Fork: schedule left half as a sub-task (pushed to local deque)
        ParallelMergeSort leftTask = new ParallelMergeSort(array, lo, mid);
        leftTask.fork(); // asynchronous

        // Compute right half directly on current thread (avoids extra task overhead)
        ParallelMergeSort rightTask = new ParallelMergeSort(array, mid, hi);
        rightTask.compute(); // synchronous

        // Join: wait for left half to complete
        leftTask.join();

        // Merge the two sorted halves
        merge(array, lo, mid, hi);
    }

    /**
     * In-place merge using a temporary array.
     */
    private void merge(int[] arr, int lo, int mid, int hi) {
        int[] temp = Arrays.copyOfRange(arr, lo, hi);
        int left = 0;
        int right = mid - lo;
        int k = lo;

        while (left < mid - lo && right < hi - lo) {
            if (temp[left] <= temp[right]) {
                arr[k++] = temp[left++];
            } else {
                arr[k++] = temp[right++];
            }
        }
        while (left < mid - lo)  arr[k++] = temp[left++];
        while (right < hi - lo)  arr[k++] = temp[right++];
    }

    public static void main(String[] args) {
        int[] data = new int[1_000_000];
        // populate with random ints...
        java.util.Random rng = new java.util.Random(42);
        for (int i = 0; i < data.length; i++) data[i] = rng.nextInt();

        // Use the common pool (parallelism = nCPUs - 1)
        ForkJoinPool pool = ForkJoinPool.commonPool();
        pool.invoke(new ParallelMergeSort(data, 0, data.length));

        System.out.println("Sorted: " + data[0] + " ... " + data[data.length - 1]);
    }
}
```

### ForkJoinPool Configuration

```java
// Custom pool — useful when you want to isolate parallelism
ForkJoinPool customPool = new ForkJoinPool(
    Runtime.getRuntime().availableProcessors(), // parallelism
    ForkJoinPool.defaultForkJoinWorkerThreadFactory,
    null,    // UncaughtExceptionHandler
    false    // asyncMode: false = LIFO (recursive tasks), true = FIFO (event-driven)
);

// Submit a RecursiveTask that returns a value
ForkJoinPool fjp = new ForkJoinPool(4);
Integer result = fjp.invoke(new MyRecursiveTask(data, 0, data.length));
```

⚠️ **Gotcha:** Don't use `ForkJoinPool.commonPool()` for blocking I/O tasks. The common pool has parallelism = `nCPUs - 1` and is shared across the JVM (including `Stream.parallel()`). Blocking tasks in it starve CPU-bound tasks. Use a custom `ForkJoinPool` or a regular `ThreadPoolExecutor` for I/O.

🎯 **Interview tip:** The "fork right, compute left" pattern (fork the left subtask, then compute the right directly) is a well-known optimisation — it avoids creating a task object for the right side and keeps work local to the current thread.

---

## 9. ScheduledExecutorService

### scheduleAtFixedRate vs scheduleWithFixedDelay

This is one of the most commonly asked interview distinctions.

```
scheduleAtFixedRate(task, initialDelay, period, unit)
```

- Period is measured from **start** of one execution to **start** of the next.
- If execution takes longer than the period, the next execution starts **immediately** after the previous one ends (no overlap — the pool manages this).
- Think: "I want this task every 5 seconds regardless of how long it takes."

```
scheduleWithFixedDelay(task, initialDelay, delay, unit)
```

- Delay is measured from **end** of one execution to **start** of the next.
- Think: "I want a 5-second gap between the end of one run and the start of the next."

```
Timeline for AtFixedRate (period=5s, task takes 2s):
|---2s---|   3s gap   |---2s---|   3s gap   |---2s---|
^                     ^                     ^
t=0                  t=5                  t=10

Timeline for WithFixedDelay (delay=5s, task takes 2s):
|---2s---|     5s gap      |---2s---|     5s gap      |
^                          ^
t=0                        t=7
```

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(2);

// Runs every 5 seconds measured from start time
scheduler.scheduleAtFixedRate(
    () -> System.out.println("Fixed rate: " + System.currentTimeMillis()),
    0,   // initialDelay
    5,   // period
    TimeUnit.SECONDS
);

// Runs 5 seconds after each execution completes
scheduler.scheduleWithFixedDelay(
    () -> System.out.println("Fixed delay: " + System.currentTimeMillis()),
    0,   // initialDelay
    5,   // delay
    TimeUnit.SECONDS
);
```

⚠️ **Gotcha:** If a `scheduleAtFixedRate` task throws an unchecked exception, the **scheduler silently stops future executions** for that task. Always wrap the task body in a try-catch.

```java
scheduler.scheduleAtFixedRate(() -> {
    try {
        doWork();
    } catch (Exception e) {
        log.error("Task failed, will retry at next period", e);
        // Do NOT rethrow — that would kill the schedule
    }
}, 0, 5, TimeUnit.SECONDS);
```

---

## 10. Code Examples

### Example 1 — Fixed Thread Pool (Basic)

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;

public class FixedPoolExample {

    public static void main(String[] args) throws InterruptedException, ExecutionException {
        // Pool sized to available processors — good for CPU-bound tasks
        int nThreads = Runtime.getRuntime().availableProcessors();
        ExecutorService pool = Executors.newFixedThreadPool(nThreads);

        List<Future<Integer>> futures = new ArrayList<>();

        // Submit 10 Callable tasks
        for (int i = 0; i < 10; i++) {
            final int taskId = i;
            futures.add(pool.submit(() -> {
                // Simulate work
                Thread.sleep(100);
                return taskId * taskId; // returns square of taskId
            }));
        }

        // Collect results — blocks on each future in order
        for (Future<Integer> f : futures) {
            System.out.println("Result: " + f.get());
        }

        // Graceful shutdown
        pool.shutdown();
        pool.awaitTermination(30, TimeUnit.SECONDS);
    }
}
```

### Example 2 — ThreadPoolExecutor with Custom Config

```java
import java.util.concurrent.*;

public class CustomThreadPoolExample {

    public static void main(String[] args) throws InterruptedException {

        // Bounded queue — tasks are rejected when full (provides backpressure)
        BlockingQueue<Runnable> workQueue = new ArrayBlockingQueue<>(100);

        // Named thread factory for better observability in thread dumps
        ThreadFactory namedFactory = r -> {
            Thread t = new Thread(r, "worker-pool-" + System.nanoTime());
            t.setDaemon(false); // non-daemon: JVM waits for these to finish
            return t;
        };

        ThreadPoolExecutor pool = new ThreadPoolExecutor(
            4,                          // corePoolSize
            8,                          // maximumPoolSize
            60L, TimeUnit.SECONDS,      // keepAliveTime for non-core threads
            workQueue,
            namedFactory,
            new ThreadPoolExecutor.CallerRunsPolicy() // backpressure: caller runs task
        );

        // Allow core threads to time out as well (useful for bursty workloads)
        pool.allowCoreThreadTimeOut(true);

        // Submit tasks
        for (int i = 0; i < 200; i++) {
            final int id = i;
            pool.execute(() -> {
                System.out.printf("[%s] Processing task %d%n",
                    Thread.currentThread().getName(), id);
                try { Thread.sleep(50); } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
        }

        // Shutdown and wait
        pool.shutdown();
        if (!pool.awaitTermination(60, TimeUnit.SECONDS)) {
            System.err.println("Tasks did not complete in time");
            pool.shutdownNow();
        }

        // Pool stats
        System.out.printf("Completed tasks: %d, Pool size: %d%n",
            pool.getCompletedTaskCount(), pool.getPoolSize());
    }
}
```

### Example 3 — ForkJoinPool with RecursiveTask (Sum)

```java
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.RecursiveTask;

/**
 * Parallel sum using ForkJoinPool's RecursiveTask.
 * Demonstrates divide-and-conquer with a value return.
 */
public class ParallelSum extends RecursiveTask<Long> {

    private static final int THRESHOLD = 10_000;

    private final long[] data;
    private final int lo;
    private final int hi;

    public ParallelSum(long[] data, int lo, int hi) {
        this.data = data;
        this.lo = lo;
        this.hi = hi;
    }

    @Override
    protected Long compute() {
        int length = hi - lo;

        if (length <= THRESHOLD) {
            // Sequential base case
            long sum = 0;
            for (int i = lo; i < hi; i++) sum += data[i];
            return sum;
        }

        int mid = lo + length / 2;

        // Fork left half asynchronously
        ParallelSum leftTask = new ParallelSum(data, lo, mid);
        leftTask.fork();

        // Compute right half on current thread
        long rightSum = new ParallelSum(data, mid, hi).compute();

        // Join and combine
        long leftSum = leftTask.join();
        return leftSum + rightSum;
    }

    public static void main(String[] args) {
        long[] data = new long[1_000_000];
        for (int i = 0; i < data.length; i++) data[i] = i + 1;

        ForkJoinPool pool = new ForkJoinPool(); // uses availableProcessors() parallelism
        long total = pool.invoke(new ParallelSum(data, 0, data.length));

        System.out.println("Sum: " + total); // 500000500000
        pool.shutdown();
    }
}
```

---

## Interview Tips Summary

🎯 Know the **thread creation order** in `ThreadPoolExecutor`: core threads first, then queue, then non-core threads, then reject. Many candidates get this wrong.

🎯 Know the **difference between `shutdown()` and `shutdownNow()`** and be able to write the canonical drain pattern from memory.

🎯 `scheduleAtFixedRate` vs `scheduleWithFixedDelay` — draw a timeline diagram in your head.

🎯 For `ForkJoinPool`, understand **why work-stealing is efficient**: each thread has its own deque, reducing contention compared to a shared global queue.

🎯 `Future.cancel(true)` does not magically stop a task — the task must cooperate by checking the interrupt flag.

🎯 When asked "what's wrong with `Executors.newFixedThreadPool`?" — the answer is **unbounded queue** (memory leak under load).
