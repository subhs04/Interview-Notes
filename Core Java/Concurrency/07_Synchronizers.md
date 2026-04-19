# 07 — Synchronizers: CountDownLatch, CyclicBarrier, Semaphore, Exchanger, Phaser

> **Audience:** Senior Java engineers. Focus is on internals, edge cases, and interview depth.

---

## Table of Contents
1. [CountDownLatch](#1-countdownlatch)
2. [CyclicBarrier](#2-cyclicbarrier)
3. [Semaphore](#3-semaphore)
4. [Exchanger](#4-exchanger)
5. [Phaser (Java 7)](#5-phaser-java-7)
6. [Full Code Examples](#6-full-code-examples)
7. [Comparison Table](#7-comparison-table)
8. [Interview Tips](#8-interview-tips)

---

## 1. CountDownLatch

### Concept
A one-shot synchronization barrier. One or more threads **wait** until a set of operations being performed by other threads completes. The count starts at `N` and is decremented with `countDown()`; threads blocked on `await()` are released when the count reaches zero.

**Cannot be reset** — once the count hits zero it stays there.

### Internals
`CountDownLatch` is backed by an `AbstractQueuedSynchronizer` (AQS) subclass where the state is the initial count.

- `countDown()` → calls `AQS.releaseShared(1)` which decrements state via a CAS loop; when state reaches 0 it unparks all waiting threads.
- `await()` → calls `AQS.acquireSharedInterruptibly(1)` which parks the calling thread if state > 0.
- All waiting threads are stored in AQS's CLH-variant queue as shared nodes — they are **all** released simultaneously when count hits zero.

### API
```java
CountDownLatch latch = new CountDownLatch(N);
latch.countDown();                       // decrement count
latch.await();                           // block until count == 0
boolean reached = latch.await(5, SECONDS); // timed wait; returns false on timeout
long remaining  = latch.getCount();      // diagnostic only — do not use for logic
```

### Use Cases
| Use Case | Pattern |
|----------|---------|
| Wait for N services to become ready | Main thread awaits; each service calls countDown() when ready |
| Test coordination — start all threads simultaneously | Set count=1; all threads await; test calls countDown() |
| Wait for N parallel tasks to finish | Each task calls countDown() when done; aggregator awaits |

---

## 2. CyclicBarrier

### Concept
A **reusable** barrier: a fixed number of threads must all arrive at the barrier before any of them proceed. Optionally, a `Runnable` **barrier action** runs (in the last arriving thread's context) before the waiting threads are released.

Unlike `CountDownLatch`, the barrier **resets automatically** after each cycle.

### Internals
Uses a `ReentrantLock` + `Condition` (not AQS directly).

- Each arriving thread calls `lock()`, decrements the internal count, then either:
  - Is **not** the last to arrive → calls `trip.await()` (waits on the Condition), releasing the lock.
  - **Is** the last to arrive → runs the barrier action (if any), then calls `trip.signalAll()` to wake everyone, increments the generation counter (enabling reuse), resets the count.
- A **broken barrier** (`BrokenBarrierException`) propagates to all waiting threads if one thread times out or is interrupted.

### API
```java
CyclicBarrier barrier = new CyclicBarrier(N, barrierAction); // barrierAction optional
barrier.await();                          // wait; may throw BrokenBarrierException
barrier.await(timeout, unit);             // timed wait
barrier.reset();                          // forcibly reset — wakes waiting threads with BrokenBarrierException
int waiting = barrier.getNumberWaiting(); // how many threads have arrived so far
boolean broken = barrier.isBroken();      // true if barrier is in broken state
```

### vs CountDownLatch
| Feature | CountDownLatch | CyclicBarrier |
|---------|---------------|---------------|
| Reusable | No | Yes |
| Who decrements | Any thread (often workers) | Only the participating threads |
| Barrier action | No | Yes (Runnable) |
| Broken state | N/A | Yes — one timeout breaks all |
| Backed by | AQS | ReentrantLock + Condition |

---

## 3. Semaphore

### Concept
Controls access to a shared resource by maintaining a set of **permits**. A thread must `acquire()` a permit before accessing the resource and `release()` it afterward. Models the classical computer science semaphore.

### Internals
Also AQS-based. State = number of available permits.

- `acquire()` → `AQS.acquireSharedInterruptibly(1)`: if permits > 0, CAS-decrements and returns; otherwise parks on AQS queue.
- `release()` → `AQS.releaseShared(1)`: CAS-increments permits, unparks head of queue.
- **Fair mode** (`new Semaphore(N, true)`) uses a FIFO queue — threads acquire in the order they requested. Higher overhead.
- **Unfair mode** (default) allows barging — a newly arriving thread can steal a permit from the head of the queue. Higher throughput but potential starvation.
- `release()` can be called without a prior `acquire()` — permits can exceed the initial count. This is intentional (enables the "release more than you acquire" pattern) but also a common bug.

### API
```java
Semaphore sem = new Semaphore(permits, fair);
sem.acquire();              // blocking acquire of 1 permit
sem.acquire(n);             // acquire n permits atomically
sem.acquireUninterruptibly(); // blocking, ignores interrupt
boolean got = sem.tryAcquire();            // non-blocking
boolean got = sem.tryAcquire(n, t, unit); // timed
sem.release();              // release 1 permit
sem.release(n);             // release n permits
int avail = sem.availablePermits();
```

### Use Cases
- **Connection pool** — limit DB connections to pool size
- **Rate limiter** — limit N concurrent requests
- **Bounded buffer** without `BlockingQueue`
- **Mutual exclusion** — `new Semaphore(1)` is a binary semaphore (but prefer `ReentrantLock` — it has ownership semantics)

⚠️ **GOTCHA — Semaphore has no ownership:** unlike `ReentrantLock`, any thread can call `release()`, even one that never called `acquire()`. This allows intentional patterns (like producer/consumer) but also subtle bugs where error paths release without checking.

⚠️ **GOTCHA — Permits can go negative… wait, no:** Permits can go above the initial count if `release()` is called more times than `acquire()`. But they cannot go below zero — excess `acquire()` calls block.

---

## 4. Exchanger

### Concept
Allows exactly **two threads** to exchange objects at a synchronization point. The first thread to arrive blocks until the second arrives; then both receive each other's objects atomically.

### Internals
Uses a slot-based mechanism. In single-slot mode: the first thread CAS-installs its item into a slot and parks. The second thread CAS-swaps its item into the slot, picks up the first thread's item, and unparks the first thread. Java 7+ added a multi-slot arena for high-contention scenarios.

### API
```java
Exchanger<DataBuffer> exchanger = new Exchanger<>();
// Thread A:
DataBuffer filled = exchanger.exchange(myFilledBuffer);     // blocking
// Thread B:
DataBuffer empty  = exchanger.exchange(myEmptyBuffer);      // blocking
// After exchange: A has myEmptyBuffer, B has myFilledBuffer
DataBuffer result = exchanger.exchange(data, 2, SECONDS);   // timed
```

### Use Cases
- **Double-buffering** pipelines: producer fills one buffer while consumer drains the other, then they swap.
- **Genetic algorithm crossover** between two threads.

⚠️ **GOTCHA:** `Exchanger` is strictly two-thread. For N > 2, use a `CyclicBarrier` or channels pattern instead.

---

## 5. Phaser (Java 7)

### Concept
The most flexible synchronizer. Dynamically register/deregister parties. Supports multiple phases (like a reusable `CyclicBarrier`). Each party calls `arrive()` or `arriveAndAwaitAdvance()` to signal phase completion. The phase number advances when all registered parties have arrived.

Think of it as: **CountDownLatch + CyclicBarrier + dynamic registration**.

### Internals
State is a single `long` encoding: `unarrived count | arrived count | phase | termination flag`. Uses CAS on this combined long for lock-free phase transitions. Threads waiting on a phase are parked in a tiered structure: a root `Phaser` + optional tree of sub-phasers for high-party-count scenarios.

### Key API
```java
Phaser phaser = new Phaser(N);           // N initial parties
phaser.register();                       // dynamically add a party
phaser.bulkRegister(k);                  // add k parties at once
phaser.arriveAndDeregister();            // arrive and remove self from future phases
phaser.arriveAndAwaitAdvance();          // arrive and wait for all others (like CyclicBarrier.await)
int phase = phaser.arrive();             // arrive without waiting (async signal)
phaser.awaitAdvance(phase);              // wait for phase to advance past given phase number
phaser.forceTermination();               // terminate all phases
boolean done = phaser.isTerminated();
```

### Termination
Override `onAdvance(phase, registeredParties)`: return `true` to terminate the phaser. Default behavior terminates when parties drops to zero (all deregistered).

### Use Cases
- Multi-phase algorithms where the number of participants changes between phases
- Iterative parallel computations (simulate phases of a simulation)
- Replacing `CyclicBarrier` when you need dynamic party count

⚠️ **GOTCHA — Phase wrap-around:** The phase counter is an `int` internally (stored in the long state). It wraps at `Integer.MAX_VALUE`. In practice this is never an issue, but worth knowing.

⚠️ **GOTCHA — arrive() without awaitAdvance():** `arrive()` returns the phase number but does not wait. If you want all parties to meet, use `arriveAndAwaitAdvance()`. Using bare `arrive()` and relying on a later barrier is a common logic bug.

---

## 6. Full Code Examples

### Example 1 — CountDownLatch: Service Startup Readiness

```java
import java.util.List;
import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.TimeUnit;

/**
 * Simulates an application server waiting for N dependent services
 * (DB, cache, messaging) to become ready before accepting traffic.
 *
 * Compiles with: javac ServiceStartupExample.java
 * Runs with: java ServiceStartupExample
 */
public class ServiceStartupExample {

    // Each service runs in its own thread and signals readiness via the latch.
    static class DependentService implements Runnable {
        private final String name;
        private final long startupMillis;     // simulated startup delay
        private final CountDownLatch readyLatch;

        DependentService(String name, long startupMillis, CountDownLatch readyLatch) {
            this.name = name;
            this.startupMillis = startupMillis;
            this.readyLatch = readyLatch;
        }

        @Override
        public void run() {
            try {
                System.out.println("[" + name + "] Starting up...");
                Thread.sleep(startupMillis);          // simulate initialization work
                System.out.println("[" + name + "] Ready.");
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.err.println("[" + name + "] Interrupted during startup.");
                // NOTE: we still call countDown() so the main thread is not stuck forever.
                // In real code, you'd signal a startup failure through a separate mechanism.
            } finally {
                readyLatch.countDown();               // always decrement, even on failure
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        List<String[]> services = List.of(
            new String[]{"DatabaseService",    "800"},
            new String[]{"CacheService",       "300"},
            new String[]{"MessagingService",   "600"}
        );

        // Latch count = number of services we must wait for
        CountDownLatch startupLatch = new CountDownLatch(services.size());

        ExecutorService executor = Executors.newFixedThreadPool(services.size());
        for (String[] svc : services) {
            executor.submit(new DependentService(svc[0], Long.parseLong(svc[1]), startupLatch));
        }
        executor.shutdown();

        System.out.println("[Main] Waiting for all services to become ready...");

        // Block until all services signal readiness, or timeout after 5 seconds
        boolean allReady = startupLatch.await(5, TimeUnit.SECONDS);

        if (allReady) {
            System.out.println("[Main] All services ready. Application is now accepting traffic.");
        } else {
            // Some service didn't start in time — take corrective action
            System.err.println("[Main] TIMEOUT: Not all services started. Aborting.");
        }
    }
}
```

---

### Example 2 — CyclicBarrier: Parallel Computation with Merge Step

```java
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.atomic.AtomicLong;

/**
 * N worker threads each compute a partial sum over a sub-array.
 * A CyclicBarrier with a barrier action merges the partial results.
 * The barrier is then reused for a second computation phase.
 *
 * Pattern: split → parallel work → barrier (merge) → repeat
 */
public class CyclicBarrierComputationExample {

    static final int NUM_WORKERS = 4;
    static final int ARRAY_SIZE  = 1_000_000;

    // Shared partial results — each worker writes to its own index (no contention)
    static final long[] partialSums = new long[NUM_WORKERS];
    static final AtomicLong totalSum = new AtomicLong(0);

    public static void main(String[] args) throws InterruptedException {
        // Barrier action runs in the LAST arriving thread's context.
        // This is guaranteed to happen BEFORE any thread proceeds past the barrier.
        Runnable mergeAction = () -> {
            long sum = 0;
            for (long partial : partialSums) sum += partial;
            totalSum.set(sum);
            System.out.printf("[BarrierAction] Partial sums merged. Total = %,d%n", sum);
            // Reset partialSums for the next phase
            java.util.Arrays.fill(partialSums, 0L);
        };

        CyclicBarrier barrier = new CyclicBarrier(NUM_WORKERS, mergeAction);

        // Build the shared data array
        int[] data = new int[ARRAY_SIZE];
        for (int i = 0; i < ARRAY_SIZE; i++) data[i] = i + 1;

        // Run 2 phases to demonstrate cyclic reuse
        for (int phase = 1; phase <= 2; phase++) {
            System.out.println("\n=== Phase " + phase + " ===");
            Thread[] workers = new Thread[NUM_WORKERS];
            final int currentPhase = phase;

            for (int w = 0; w < NUM_WORKERS; w++) {
                final int workerId = w;
                workers[w] = new Thread(() -> {
                    // Divide data evenly among workers
                    int chunkSize = ARRAY_SIZE / NUM_WORKERS;
                    int start = workerId * chunkSize;
                    int end   = (workerId == NUM_WORKERS - 1) ? ARRAY_SIZE : start + chunkSize;

                    long localSum = 0;
                    for (int i = start; i < end; i++) {
                        // In phase 2, multiply each element by 2 as an example of different work
                        localSum += (currentPhase == 1) ? data[i] : data[i] * 2L;
                    }
                    partialSums[workerId] = localSum;
                    System.out.printf("  Worker-%d computed partial sum = %,d%n", workerId, localSum);

                    try {
                        // All workers arrive here; last one runs mergeAction; then all proceed
                        barrier.await();
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    } catch (BrokenBarrierException e) {
                        // Another thread timed out or was interrupted — handle gracefully
                        System.err.println("Worker-" + workerId + ": barrier broken!");
                    }
                }, "Worker-" + w);
            }

            for (Thread t : workers) t.start();
            for (Thread t : workers) t.join();

            System.out.printf("Phase %d result: totalSum = %,d%n", phase, totalSum.get());
        }
    }
}
```

---

### Example 3 — Semaphore: Bounded Connection Pool

```java
import java.util.concurrent.Semaphore;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * Demonstrates a thread-safe, bounded connection pool backed by a Semaphore.
 * The semaphore limits the number of concurrent connections to MAX_CONNECTIONS.
 *
 * Key insight: Semaphore does NOT track which connection belongs to which thread.
 * The pool must pair each acquired permit with an actual Connection object.
 */
public class SemaphoreConnectionPoolExample {

    static final int MAX_CONNECTIONS = 3;

    // Simulate a database connection
    static class Connection {
        private final int id;
        Connection(int id) { this.id = id; }
        String query(String sql) {
            try { Thread.sleep(100); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
            return "Result from conn-" + id + " for: " + sql;
        }
        @Override public String toString() { return "Connection-" + id; }
    }

    static class ConnectionPool {
        private final Semaphore semaphore;
        // Simple circular pool — in production use a proper queue
        private final Connection[] connections;
        private final AtomicInteger idx = new AtomicInteger(0);

        ConnectionPool(int size) {
            // true = fair mode: prevents starvation under high contention.
            // Use unfair (false/default) when throughput matters more than fairness.
            this.semaphore   = new Semaphore(size, true);
            this.connections = new Connection[size];
            for (int i = 0; i < size; i++) connections[i] = new Connection(i + 1);
        }

        /**
         * Acquire a connection from the pool. Blocks if no connection is available.
         * MUST be paired with release() in a finally block.
         */
        Connection acquire() throws InterruptedException {
            semaphore.acquire();  // blocks until a permit is available
            int slot = idx.getAndIncrement() % connections.length;
            return connections[slot];
        }

        /**
         * Return a connection to the pool.
         * NOTE: Semaphore has no ownership — any thread can call release().
         * Discipline in code (try/finally) is the only enforcement mechanism.
         */
        void release() {
            semaphore.release();
        }

        int availableConnections() { return semaphore.availablePermits(); }
    }

    public static void main(String[] args) throws InterruptedException {
        ConnectionPool pool = new ConnectionPool(MAX_CONNECTIONS);

        // 8 threads competing for 3 connections
        Thread[] clients = new Thread[8];
        for (int i = 0; i < clients.length; i++) {
            final int clientId = i;
            clients[i] = new Thread(() -> {
                Connection conn = null;
                try {
                    System.out.printf("Client-%d: waiting for connection (available: %d)%n",
                        clientId, pool.availableConnections());
                    conn = pool.acquire();
                    System.out.printf("Client-%d: acquired %s%n", clientId, conn);
                    String result = conn.query("SELECT * FROM orders WHERE client=" + clientId);
                    System.out.printf("Client-%d: %s%n", clientId, result);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    if (conn != null) {
                        // ALWAYS release in finally — never rely on GC or implicit cleanup
                        pool.release();
                        System.out.printf("Client-%d: released connection%n", clientId);
                    }
                }
            }, "Client-" + i);
        }

        for (Thread t : clients) t.start();
        for (Thread t : clients) t.join();

        System.out.println("All clients done. Available connections: " + pool.availableConnections());
    }
}
```

---

### Example 4 — Phaser: Multi-Phase Simulation

```java
import java.util.concurrent.Phaser;

/**
 * Demonstrates Phaser for a multi-phase iterative simulation.
 * Participants dynamically deregister after completing their assigned phases.
 *
 * Phase 0: Initialize
 * Phase 1: Simulate
 * Phase 2: Finalize (only 2 of the 4 workers participate)
 */
public class PhaserSimulationExample {

    static class SimulationWorker implements Runnable {
        private final int id;
        private final Phaser phaser;
        private final int lastPhase; // this worker deregisters after this phase

        SimulationWorker(int id, Phaser phaser, int lastPhase) {
            this.id = id;
            this.phaser = phaser;
            this.lastPhase = lastPhase;
            phaser.register(); // dynamically register when worker is created
        }

        @Override
        public void run() {
            while (!phaser.isTerminated()) {
                int phase = phaser.getPhase();
                System.out.printf("  Worker-%d executing phase %d%n", id, phase);
                try { Thread.sleep(50 * id); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }

                if (phase >= lastPhase) {
                    // This worker is done — deregister and stop participating
                    System.out.printf("  Worker-%d: deregistering after phase %d%n", id, phase);
                    phaser.arriveAndDeregister();
                    return;
                }
                // Signal completion of this phase and wait for all others
                phaser.arriveAndAwaitAdvance();
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        // onAdvance: terminate after phase 2 (phase numbering is 0-based; phase==2 means 3rd phase done)
        Phaser phaser = new Phaser() {
            @Override
            protected boolean onAdvance(int phase, int registeredParties) {
                System.out.printf("[Phaser] Phase %d complete. Registered parties remaining: %d%n",
                    phase, registeredParties);
                // Terminate phaser when phase 2 is done OR no parties remain
                return phase >= 2 || registeredParties == 0;
            }
        };

        // Workers 0,1 participate in all 3 phases (0,1,2)
        // Workers 2,3 only participate in phases 0 and 1 — deregister after phase 1
        Thread[] threads = {
            new Thread(new SimulationWorker(0, phaser, 2)),
            new Thread(new SimulationWorker(1, phaser, 2)),
            new Thread(new SimulationWorker(2, phaser, 1)),
            new Thread(new SimulationWorker(3, phaser, 1))
        };

        System.out.println("Starting simulation with " + phaser.getRegisteredParties() + " workers");
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();

        System.out.println("Simulation complete. Phaser terminated: " + phaser.isTerminated());
    }
}
```

---

## 7. Comparison Table

| Synchronizer | Reusable | Party Count | Main Block Method | Typical Use Case |
|--------------|----------|-------------|-------------------|------------------|
| `CountDownLatch` | No | Fixed | `await()` | One-time service-ready gate |
| `CyclicBarrier` | Yes (auto) | Fixed | `await()` | Iterative parallel computation |
| `Semaphore` | Yes | N permits | `acquire()` | Resource pool, rate limiting |
| `Exchanger` | Yes | Always 2 | `exchange()` | Double-buffer swap |
| `Phaser` | Yes (multi-phase) | Dynamic | `arriveAndAwaitAdvance()` | Dynamic multi-phase algorithms |

---

## 8. Interview Tips

🎯 **"CountDownLatch vs CyclicBarrier"** — The single most common question. Key points:
- CountDownLatch is one-shot; CyclicBarrier is reusable.
- CyclicBarrier has a barrier action; CountDownLatch does not.
- CyclicBarrier can be broken (BrokenBarrierException); CountDownLatch cannot.
- CountDownLatch decrement can come from **any** thread; CyclicBarrier requires the exact N participating threads to arrive.

🎯 **"How does CountDownLatch work internally?"** — AQS, shared acquisition, state = count, all waiting threads parked in CLH queue, released simultaneously on transition to 0.

🎯 **"Fair vs unfair Semaphore"** — Fair prevents starvation (FIFO), unfair allows barging for higher throughput. Default is unfair.

🎯 **"When would you use Phaser over CyclicBarrier?"** — When the number of participants changes between phases, or when you need phase-specific termination logic via `onAdvance()`.

🎯 **"Why is release() in finally so important for Semaphore?"** — Semaphore has no ownership model. If `release()` is skipped due to an exception, the permit is permanently lost and the pool starves.

⚠️ **GOTCHA — CountDownLatch.getCount() for logic:** `getCount()` is not atomic with respect to other state — using it for control flow leads to races. It is for diagnostics only.

⚠️ **GOTCHA — CyclicBarrier barrier action thread:** The action runs in the **last** thread to arrive, not a dedicated thread. Long-running barrier actions stall all waiting threads.

⚠️ **GOTCHA — Semaphore permits can go above initial count:** Calling `release()` without a prior `acquire()` increments permits beyond the initial value. Always pair them.

⚠️ **GOTCHA — Exchanger with odd threads:** If a third thread calls `exchange()` while two are already exchanging, it will block until one of the first pair's partners finishes, which is never. This causes a deadlock. Use Exchanger strictly in two-thread contexts.

⚠️ **GOTCHA — Phaser.arrive() vs arriveAndAwaitAdvance():** `arrive()` is non-blocking (fire-and-forget phase signal). `arriveAndAwaitAdvance()` blocks until all arrive. Mixing them without understanding can lead to missed synchronization.
