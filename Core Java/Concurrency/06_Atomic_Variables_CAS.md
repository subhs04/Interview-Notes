# Atomic Variables and Compare-And-Swap (CAS)

> **Level:** Senior Engineer Reference
> **Topics:** AtomicInteger/Long/Reference, CAS, ABA, LongAdder, lock-free programming

---

## 1. The Atomic Family — Overview

The `java.util.concurrent.atomic` package provides classes that support **lock-free, thread-safe operations on single variables**. They use low-level CPU instructions (CAS) rather than OS-level locks.

| Class | Type | Primary Use |
|-------|------|-------------|
| `AtomicInteger` | `int` | Counters, sequence numbers |
| `AtomicLong` | `long` | Large counters, timestamps |
| `AtomicBoolean` | `boolean` | Flags, one-time switches |
| `AtomicReference<V>` | Object reference | Lock-free linked structures |
| `AtomicStampedReference<V>` | Reference + int stamp | ABA problem solution |
| `AtomicMarkableReference<V>` | Reference + boolean mark | Logical deletion markers |
| `AtomicIntegerArray` | `int[]` | Per-element atomic ops on arrays |
| `AtomicLongArray` | `long[]` | Per-element atomic ops on arrays |
| `AtomicReferenceArray<E>` | `E[]` | Per-element atomic ops on arrays |
| `LongAdder` | `long` | High-contention counters |
| `LongAccumulator` | `long` | High-contention with custom function |

---

## 2. Basic Operations

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.AtomicBoolean;
import java.util.concurrent.atomic.AtomicReference;

/**
 * BASIC ATOMIC OPERATIONS REFERENCE
 *
 * All atomic operations provide:
 *   - Visibility: equivalent to volatile read/write
 *   - Atomicity: the operation itself is indivisible (unlike volatile)
 */
public class AtomicBasicOps {

    public static void main(String[] args) {

        // ----------------------------------------------------------------
        // AtomicInteger
        // ----------------------------------------------------------------
        AtomicInteger counter = new AtomicInteger(0);

        counter.set(10);                         // plain write (volatile write semantics)
        int val = counter.get();                 // plain read  (volatile read semantics)
        int prev = counter.getAndIncrement();    // returns 10, counter becomes 11  (i++)
        int next = counter.incrementAndGet();    // counter becomes 12, returns 12  (++i)
        int old  = counter.getAndAdd(5);         // returns 12, counter becomes 17
        int now  = counter.addAndGet(3);         // counter becomes 20, returns 20
        int was  = counter.getAndSet(0);         // returns 20, counter becomes 0

        System.out.println("prev=" + prev + " next=" + next + " now=" + now + " was=" + was);

        // compareAndSet(expect, update): atomic conditional write
        // Returns true and updates ONLY IF current value == expect
        boolean success = counter.compareAndSet(0, 42); // true — was 0, now 42
        boolean failed  = counter.compareAndSet(0, 99); // false — was 42, not 0
        System.out.println("CAS success=" + success + " failed=" + failed + " val=" + counter.get());

        // ----------------------------------------------------------------
        // AtomicLong — same API, 64-bit
        // ----------------------------------------------------------------
        AtomicLong sequence = new AtomicLong(Long.MAX_VALUE - 1);
        long seq1 = sequence.incrementAndGet(); // Long.MAX_VALUE
        long seq2 = sequence.incrementAndGet(); // wraps to Long.MIN_VALUE (no exception)
        System.out.println("seq1=" + seq1 + " seq2=" + seq2);

        // ----------------------------------------------------------------
        // AtomicBoolean — useful for one-shot flags
        // ----------------------------------------------------------------
        AtomicBoolean initialized = new AtomicBoolean(false);

        // Pattern: only the first thread that wins the CAS does the work
        if (initialized.compareAndSet(false, true)) {
            System.out.println("I am the thread that performs initialization");
        } else {
            System.out.println("Already initialized by another thread");
        }

        // ----------------------------------------------------------------
        // AtomicReference<V>
        // ----------------------------------------------------------------
        AtomicReference<String> ref = new AtomicReference<>("initial");

        String current = ref.get();
        boolean updated = ref.compareAndSet("initial", "updated"); // true
        System.out.println("updated=" + updated + " ref=" + ref.get());

        // updateAndGet — apply a function atomically (uses CAS loop internally)
        // Available since Java 8
        ref.set("hello");
        String result = ref.updateAndGet(s -> s.toUpperCase()); // "HELLO"
        System.out.println("result=" + result);
    }
}
```

---

## 3. Compare-And-Swap (CAS) — How It Works

### At the Hardware Level

CAS is a single atomic CPU instruction: **`CMPXCHG`** (on x86) or **`LDREX/STREX`** (on ARM).

```
CAS(memory_location, expected_value, new_value):
    atomically {
        if (*memory_location == expected_value) {
            *memory_location = new_value;
            return true;   // swap succeeded
        } else {
            return false;  // someone else changed it — retry
        }
    }
```

The atomicity is enforced by the **memory bus** (bus lock or cache coherency protocol MESI). No OS scheduling or kernel transition is needed — making CAS much cheaper than a mutex.

### CAS Loop (Optimistic Concurrency)

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicInteger;

/**
 * CAS LOOP PATTERN — the building block of all lock-free algorithms
 *
 * The pattern is: read -> compute -> CAS -> retry if CAS failed
 *
 * This is called OPTIMISTIC CONCURRENCY: we optimistically assume no
 * contention, and only retry if we were wrong.
 */
public class CASLoopDemo {

    private final AtomicInteger value = new AtomicInteger(0);

    /**
     * Multiply the current value by a factor — atomically.
     * There is no built-in multiplyAndGet(), so we implement it via CAS loop.
     */
    public int multiplyAndGet(int factor) {
        int current;
        int updated;
        do {
            current = value.get();          // (1) read current value
            updated = current * factor;     // (2) compute new value
            // (3) CAS: only write if value hasn't changed since step (1)
            //          if another thread changed it, loop and retry
        } while (!value.compareAndSet(current, updated));

        return updated;
    }

    /**
     * The Java 8 equivalent using updateAndGet (same CAS loop internally):
     *
     *   value.updateAndGet(v -> v * factor);
     *
     * Prefer updateAndGet / accumulateAndGet for custom operations.
     * The lambda is called again on CAS failure — ensure it has no side effects.
     */
    public int multiplyAndGetJava8(int factor) {
        return value.updateAndGet(v -> v * factor);
    }

    public static void main(String[] args) {
        CASLoopDemo demo = new CASLoopDemo();
        demo.value.set(5);
        System.out.println(demo.multiplyAndGet(3));       // 15
        System.out.println(demo.multiplyAndGetJava8(2));  // 30
    }
}
```

### CAS vs synchronized (Pessimistic vs Optimistic)

| Aspect | `synchronized` (Pessimistic) | CAS / Atomic (Optimistic) |
|--------|------------------------------|---------------------------|
| **Contention model** | Assumes contention — always acquires lock | Assumes NO contention — retries only on failure |
| **Kernel involvement** | Yes (uncontended lock may avoid kernel, but biased/inflated locks use OS) | No — user-space instruction |
| **Thread blocking** | Waiting threads are descheduled (OS sleep) | Waiting threads spin (CPU busy) |
| **Overhead (low contention)** | Moderate — lock acquire/release | Very low — single `CMPXCHG` |
| **Overhead (high contention)** | Threads sleep, less CPU waste | Threads spin — high CPU, livelock risk |
| **Use case** | Long critical sections, high contention, complex state | Short operations (increment, swap), low-medium contention |

> **INTERVIEW TIP:** CAS is NOT always faster than `synchronized`. Under high contention, CAS can thrash the CPU with spin loops while `synchronized` threads sleep and yield the CPU to useful work. This is exactly why `LongAdder` was introduced.

---

## 4. Thread-Safe Counter with Atomic

```java
package concurrency.atomic;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicLong;

/**
 * THREAD-SAFE COUNTER — comparing synchronized vs AtomicLong
 *
 * AtomicLong is appropriate here because:
 *   - The operation (increment) is a single CAS — no multi-step critical section
 *   - Contention is moderate (threads contend on the same variable but briefly)
 */
public class AtomicCounter {

    // Lock-free: uses CAS internally
    private final AtomicLong atomicCount = new AtomicLong(0);

    // Pessimistic: full mutual exclusion
    private long synchronizedCount = 0;

    public void atomicIncrement() {
        atomicCount.incrementAndGet(); // single atomic instruction
    }

    public synchronized void synchronizedIncrement() {
        synchronizedCount++; // lock + read + increment + write + unlock
    }

    public static void main(String[] args) throws InterruptedException {
        int threads = 20;
        int ops = 100_000;
        AtomicCounter counter = new AtomicCounter();
        CountDownLatch latch = new CountDownLatch(threads);
        ExecutorService pool = Executors.newFixedThreadPool(threads);

        for (int i = 0; i < threads; i++) {
            pool.submit(() -> {
                for (int j = 0; j < ops; j++) {
                    counter.atomicIncrement();
                }
                latch.countDown();
            });
        }

        latch.await();
        pool.shutdown();

        long expected = (long) threads * ops;
        System.out.println("Expected:  " + expected);
        System.out.println("AtomicLong: " + counter.atomicCount.get()); // always correct
    }
}
```

---

## 5. The ABA Problem

### What Is It?

CAS checks that a value is **still `A`** before writing. But it cannot detect if the value changed from `A` -> `B` -> `A` between the read and the CAS. The CAS succeeds even though the data structure's logical state may have changed.

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicReference;
import java.util.concurrent.atomic.AtomicStampedReference;

/**
 * ABA PROBLEM DEMONSTRATION
 *
 * Scenario: lock-free stack
 *
 *   Initial stack: A -> B -> C
 *
 *   Thread 1: reads head=A, prepares to pop A
 *             (gets suspended)
 *
 *   Thread 2: pops A (stack: B -> C)
 *             pops B (stack: C)
 *             pushes A back (stack: A -> C)   <-- A is reused!
 *
 *   Thread 1 resumes: CAS(head, A, B) succeeds — head was still A!
 *             BUT B is no longer in the stack.
 *             Thread 1 sets head to B (dangling node).
 *             Result: CORRUPTED stack, C is lost.
 */
public class ABAProblemDemo {

    // -------------------------------------------------------------------
    // Broken lock-free stack (ABA vulnerable)
    // -------------------------------------------------------------------
    static class Node {
        final int value;
        Node next;
        Node(int value) { this.value = value; }
    }

    static class BrokenStack {
        private final AtomicReference<Node> top = new AtomicReference<>();

        public void push(Node n) {
            Node current;
            do {
                current = top.get();
                n.next = current;
            } while (!top.compareAndSet(current, n)); // ABA: current may be "same" but stale
        }

        public Node pop() {
            Node current;
            do {
                current = top.get();
                if (current == null) return null;
            } while (!top.compareAndSet(current, current.next)); // ABA vulnerability here
            return current;
        }
    }

    // -------------------------------------------------------------------
    // Fixed lock-free stack using AtomicStampedReference
    // -------------------------------------------------------------------
    static class SafeStack {
        // Each update increments the stamp — ABA becomes A(stamp=1), B(stamp=2), A(stamp=3)
        // CAS on stamp=1 will FAIL when it sees stamp=3 even though value is the same node A
        private final AtomicStampedReference<Node> top =
            new AtomicStampedReference<>(null, 0);

        public void push(Node n) {
            int[] stampHolder = new int[1]; // out-parameter for current stamp
            Node current;
            do {
                current = top.get(stampHolder); // reads reference AND stamp atomically
                n.next = current;
            } while (!top.compareAndSet(
                current,                // expected reference
                n,                      // new reference
                stampHolder[0],         // expected stamp
                stampHolder[0] + 1      // new stamp (always increments)
            ));
        }

        public Node pop() {
            int[] stampHolder = new int[1];
            Node current;
            do {
                current = top.get(stampHolder);
                if (current == null) return null;
            } while (!top.compareAndSet(
                current,
                current.next,
                stampHolder[0],
                stampHolder[0] + 1
            ));
            return current;
        }
    }

    public static void main(String[] args) {
        SafeStack stack = new SafeStack();
        Node a = new Node(1);
        Node b = new Node(2);
        Node c = new Node(3);

        stack.push(c);
        stack.push(b);
        stack.push(a); // stack: a -> b -> c

        System.out.println("Popped: " + stack.pop().value); // 1
        System.out.println("Popped: " + stack.pop().value); // 2
        System.out.println("Popped: " + stack.pop().value); // 3
    }
}
```

> **GOTCHA:** In Java, objects are garbage collected, so the "same memory address reused" form of ABA (common in C/C++) is less common. But ABA can still occur logically — e.g., a node is removed and re-inserted — making `AtomicStampedReference` necessary for correct lock-free data structures.

> **INTERVIEW TIP:** When asked about CAS, always bring up ABA proactively. It signals deep understanding. Follow up with `AtomicStampedReference` as the solution, and mention that in practice, garbage-collected languages have fewer ABA issues but are not immune.

---

## 6. compareAndSet-Based Lock-Free Stack (Full Example)

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicReference;

/**
 * LOCK-FREE TREIBER STACK
 *
 * The Treiber Stack (1986) is the classic lock-free stack algorithm.
 * It uses a single AtomicReference<Node> for the top of the stack.
 *
 * Push: create node, CAS(top, current, newNode) — retry on failure
 * Pop:  read top, CAS(top, current, current.next) — retry on failure
 *
 * Correctness guarantee: if CAS fails, it means another thread modified
 * the top — we re-read and retry. Progress is guaranteed (some thread
 * always makes progress — this is lock-freedom, not wait-freedom).
 *
 * NOTE: Vulnerable to ABA — use AtomicStampedReference for production use.
 */
public class LockFreeStack<T> {

    private static final class Node<T> {
        final T value;
        Node<T> next;

        Node(T value) { this.value = value; }
    }

    private final AtomicReference<Node<T>> top = new AtomicReference<>();

    public void push(T value) {
        Node<T> newNode = new Node<>(value);
        Node<T> current;
        do {
            current = top.get();    // read current top
            newNode.next = current; // link new node to current top
            // attempt to swing top to newNode
            // if another thread changed top since we read it, retry
        } while (!top.compareAndSet(current, newNode));
    }

    public T pop() {
        Node<T> current;
        do {
            current = top.get();
            if (current == null) return null; // stack is empty
            // attempt to swing top to current.next
            // if another thread popped (or pushed) since we read, retry
        } while (!top.compareAndSet(current, current.next));
        return current.value;
    }

    public T peek() {
        Node<T> head = top.get();
        return head == null ? null : head.value;
    }

    public boolean isEmpty() {
        return top.get() == null;
    }

    public static void main(String[] args) throws InterruptedException {
        LockFreeStack<Integer> stack = new LockFreeStack<>();

        // Single-threaded correctness check
        stack.push(1);
        stack.push(2);
        stack.push(3);

        System.out.println(stack.pop()); // 3
        System.out.println(stack.pop()); // 2
        System.out.println(stack.pop()); // 1
        System.out.println(stack.pop()); // null

        // Multi-threaded correctness check
        int threadCount = 10;
        int pushCount = 1000;
        java.util.concurrent.CountDownLatch latch =
            new java.util.concurrent.CountDownLatch(threadCount);

        for (int i = 0; i < threadCount; i++) {
            final int threadId = i;
            new Thread(() -> {
                for (int j = 0; j < pushCount; j++) {
                    stack.push(threadId * pushCount + j);
                }
                latch.countDown();
            }).start();
        }

        latch.await();
        int popped = 0;
        while (stack.pop() != null) popped++;
        System.out.println("Total elements: " + popped); // should be threadCount * pushCount
    }
}
```

---

## 7. AtomicReferenceFieldUpdater — Reducing Object Overhead

`AtomicReferenceFieldUpdater` (and its siblings `AtomicIntegerFieldUpdater`, `AtomicLongFieldUpdater`) allow you to perform atomic operations on a **`volatile` field of an existing object** without wrapping it in an `Atomic*` object.

**Why use it?** Each `AtomicReference` object adds ~16 bytes of object header overhead. For data structures with millions of nodes (e.g., a concurrent tree or skip list), this adds up. The `Updater` classes are singletons — one instance handles all objects of the target class.

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicReferenceFieldUpdater;

/**
 * AtomicReferenceFieldUpdater DEMO
 *
 * Equivalent to AtomicReference<Node> but without the extra object allocation.
 * Used internally by java.util.concurrent.ConcurrentLinkedQueue.
 *
 * Rules:
 *   1. The target field MUST be 'volatile'
 *   2. The target field MUST NOT be 'private' if the updater is created
 *      outside the class (use package or protected, or create inside the class)
 *   3. The updater instance itself is thread-safe and can be static final
 */
public class NodeWithUpdater {

    // The field must be volatile — updater wraps its CAS around this field
    volatile NodeWithUpdater next;
    final int value;

    // Single updater instance shared across ALL NodeWithUpdater objects
    // No per-object overhead — saves ~16 bytes per node
    private static final AtomicReferenceFieldUpdater<NodeWithUpdater, NodeWithUpdater> NEXT_UPDATER =
        AtomicReferenceFieldUpdater.newUpdater(
            NodeWithUpdater.class,  // class containing the field
            NodeWithUpdater.class,  // field's type
            "next"                  // field name (string — checked at construction time)
        );

    NodeWithUpdater(int value) {
        this.value = value;
    }

    /**
     * Atomically set next to 'newNext' if current next == expectedNext.
     */
    public boolean casNext(NodeWithUpdater expectedNext, NodeWithUpdater newNext) {
        return NEXT_UPDATER.compareAndSet(this, expectedNext, newNext);
    }

    public static void main(String[] args) {
        NodeWithUpdater head = new NodeWithUpdater(0);
        NodeWithUpdater node1 = new NodeWithUpdater(1);

        // CAS: set head.next from null to node1
        boolean success = head.casNext(null, node1);
        System.out.println("CAS success: " + success);        // true
        System.out.println("head.next.value: " + head.next.value); // 1

        // CAS fails: head.next is node1, not null
        boolean failed = head.casNext(null, new NodeWithUpdater(2));
        System.out.println("CAS failed: " + !failed);         // true
    }
}
```

> **GOTCHA:** The field name is passed as a `String` — a typo causes a runtime `RuntimeException`, not a compile-time error. Always write a unit test that constructs the updater to catch this early.

---

## 8. LongAdder and LongAccumulator

### The High-Contention Problem with AtomicLong

Under high contention, many threads spin-retrying `compareAndSet` on the same `AtomicLong`. All threads compete for the same cache line — causing **cache line bouncing** between CPU cores. This degrades performance significantly.

### LongAdder — Striped Counters

`LongAdder` (Java 8+) maintains an array of `Cell` objects (one per heavily contended "stripe"). Each thread primarily updates its own cell. The true total is the sum of all cells and a base value.

```
AtomicLong:  all threads -> [single long] <- high contention

LongAdder:   Thread 1 -> [Cell 0]
             Thread 2 -> [Cell 1]
             Thread 3 -> [Cell 2]   <- each cell is on its own cache line
             Thread 4 -> [Cell 3]
             sum() = Cell0 + Cell1 + Cell2 + Cell3 + base
```

```java
package concurrency.atomic;

import java.util.concurrent.CountDownLatch;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.LongAccumulator;
import java.util.concurrent.atomic.LongAdder;

/**
 * LongAdder vs AtomicLong BENCHMARK
 *
 * LongAdder wins at high contention.
 * AtomicLong is simpler and wins for:
 *   - Low contention (single CAS usually succeeds)
 *   - When you need compareAndSet() (LongAdder has no CAS method)
 *   - When you need a consistent snapshot during concurrent updates
 *     (sum() is NOT atomic — it reads cells one by one)
 */
public class LongAdderDemo {

    public static void main(String[] args) throws InterruptedException {
        int threads = Runtime.getRuntime().availableProcessors();
        int ops = 1_000_000;

        // --- AtomicLong ---
        AtomicLong atomicLong = new AtomicLong(0);
        long start = System.currentTimeMillis();
        runConcurrent(threads, ops, () -> atomicLong.incrementAndGet());
        System.out.printf("AtomicLong  result=%d time=%dms%n",
            atomicLong.get(), System.currentTimeMillis() - start);

        // --- LongAdder ---
        LongAdder adder = new LongAdder();
        start = System.currentTimeMillis();
        runConcurrent(threads, ops, () -> adder.increment());
        System.out.printf("LongAdder   result=%d time=%dms%n",
            adder.sum(), System.currentTimeMillis() - start);

        // ----------------------------------------------------------------
        // LongAccumulator — generalization of LongAdder
        // ----------------------------------------------------------------
        // Maintains a running maximum (using Math::max as the accumulate function)
        // identity=Long.MIN_VALUE means "no elements yet"
        LongAccumulator maxTracker = new LongAccumulator(Math::max, Long.MIN_VALUE);

        maxTracker.accumulate(42);
        maxTracker.accumulate(7);
        maxTracker.accumulate(100);
        maxTracker.accumulate(55);

        System.out.println("Max: " + maxTracker.get()); // 100

        // Other uses: sum (same as LongAdder), product, bitwise AND/OR
        LongAccumulator product = new LongAccumulator((a, b) -> a * b, 1L);
        product.accumulate(2);
        product.accumulate(3);
        product.accumulate(4);
        System.out.println("Product: " + product.get()); // 24

        // GOTCHA: LongAccumulator requires the function to be associative and
        // commutative — the order of accumulation is NOT guaranteed.
        // Subtraction (a - b) would give wrong results under concurrency.
    }

    private static void runConcurrent(int threads, int ops, Runnable task)
            throws InterruptedException {
        ExecutorService pool = Executors.newFixedThreadPool(threads);
        CountDownLatch latch = new CountDownLatch(threads);
        for (int i = 0; i < threads; i++) {
            pool.submit(() -> {
                for (int j = 0; j < ops; j++) task.run();
                latch.countDown();
            });
        }
        latch.await();
        pool.shutdown();
    }
}
```

### When to Use What

| Scenario | Recommendation |
|----------|----------------|
| Simple increment counter, low-medium contention | `AtomicLong` |
| High-contention counter (many threads incrementing) | `LongAdder` |
| Need `compareAndSet` / conditional update | `AtomicLong` |
| Need consistent snapshot mid-update | `AtomicLong` (LongAdder's `sum()` is non-atomic) |
| Custom accumulation (max, product, bitwise) | `LongAccumulator` |

> **GOTCHA:** `LongAdder.sum()` returns an approximation under concurrent updates — cells are read one by one. For an exact count when updates have stopped, `sum()` is correct. Never use `sum()` as a condition in a CAS-like check.

---

## 9. AtomicIntegerArray and AtomicLongArray

These provide **per-element** atomic operations on arrays. Without them, you'd need a lock per element or a separate `AtomicInteger` per slot.

```java
package concurrency.atomic;

import java.util.concurrent.atomic.AtomicIntegerArray;
import java.util.concurrent.atomic.AtomicLongArray;

/**
 * ATOMIC ARRAY DEMO
 *
 * Use case: histogram, per-bucket counters, concurrent scoring array.
 *
 * AtomicIntegerArray stores the ints in a plain int[] internally but
 * applies volatile semantics and CAS per-element using sun.misc.Unsafe
 * with computed offsets.
 *
 * NOTE: The array reference itself is NOT atomic — you can't swap the
 * whole array atomically. Use AtomicReference<int[]> for that.
 */
public class AtomicArrayDemo {

    public static void main(String[] args) throws InterruptedException {
        int buckets = 10;
        AtomicIntegerArray histogram = new AtomicIntegerArray(buckets);

        // Simulate concurrent updates from multiple threads
        int threadCount = 5;
        Thread[] threads = new Thread[threadCount];

        for (int t = 0; t < threadCount; t++) {
            threads[t] = new Thread(() -> {
                for (int i = 0; i < 1000; i++) {
                    int bucket = i % buckets;
                    histogram.incrementAndGet(bucket); // atomic per-element increment
                }
            });
            threads[t].start();
        }

        for (Thread t : threads) t.join();

        // Print histogram — each bucket should be threadCount * (1000 / buckets) = 500
        for (int i = 0; i < buckets; i++) {
            System.out.printf("bucket[%d] = %d%n", i, histogram.get(i));
        }

        // CAS on individual element
        boolean swapped = histogram.compareAndSet(0,
            histogram.get(0),   // expected (current value)
            0                   // reset to 0
        );
        System.out.println("Reset bucket[0]: " + swapped);

        // AtomicLongArray — same API, 64-bit elements
        AtomicLongArray longArray = new AtomicLongArray(4);
        longArray.set(0, 1_000_000_000L);
        longArray.addAndGet(0, 500_000_000L);
        System.out.println("longArray[0] = " + longArray.get(0)); // 1_500_000_000
    }
}
```

---

## 10. Summary — Choosing the Right Tool

```
Need thread-safe single-variable operation?
├── Simple read/write visibility only?
│   └── volatile (not atomic for compound ops)
├── Integer/Long counter or flag?
│   ├── Low-medium contention → AtomicInteger / AtomicLong
│   ├── High contention (many threads, hot counter) → LongAdder
│   └── Custom reduction (max, product) → LongAccumulator
├── Object reference?
│   ├── No ABA concern → AtomicReference
│   └── ABA is a concern → AtomicStampedReference
├── Array elements?
│   └── AtomicIntegerArray / AtomicLongArray / AtomicReferenceArray
├── Reducing object overhead in a data structure?
│   └── AtomicIntegerFieldUpdater / AtomicReferenceFieldUpdater
└── Complex multi-variable state?
    └── synchronized / ReentrantLock (atomics alone won't help)
```

---

## 11. Interview Tips — Atomic Variables and CAS

1. **Explain CAS at the instruction level.** Mention `CMPXCHG` on x86. This differentiates a senior answer from a junior one that just says "it's an atomic operation."

2. **ABA is the killer gotcha.** Bring it up unprompted when discussing CAS. Describe the scenario clearly (A->B->A between read and CAS), explain why CAS falsely succeeds, and give `AtomicStampedReference` as the solution.

3. **LongAdder vs AtomicLong is a nuance question.** The key insight: CAS contention causes cache line thrashing. LongAdder's cell striping eliminates the hot cache line. But `sum()` is non-atomic — know the trade-off.

4. **Lock-free does NOT mean contention-free.** Under extreme contention, spinning CAS threads waste CPU. Know when to prefer a lock (large critical section, complex state).

5. **compareAndSet vs compareAndExchange (Java 9+).** `compareAndExchange` returns the *witness value* (the value that was actually seen) rather than a boolean. This eliminates a second `get()` call in retry loops — mention it to show awareness of recent API evolution.

6. **Mention `VarHandle` (Java 9+).** `java.lang.invoke.VarHandle` is the modern replacement for `sun.misc.Unsafe` and field updaters — provides fine-grained memory ordering modes (plain, opaque, acquire/release, volatile) and is the foundation for `AtomicReference` internals since Java 9.
