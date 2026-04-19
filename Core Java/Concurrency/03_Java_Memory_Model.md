# Java Memory Model (JMM)

> **Level:** Senior Engineer Reference
> **Topics:** JMM, visibility, volatile, happens-before, reordering, safe publication

---

## 1. What Is the Java Memory Model?

The Java Memory Model (JMM) is the specification (JSR-133, part of Java 5+) that defines:

1. How threads interact through memory
2. When writes by one thread become visible to another thread
3. What reorderings the JVM/CPU are allowed to perform

Without the JMM, Java programs would behave non-deterministically across different CPU architectures (x86, ARM, SPARC) because each has its own memory consistency model.

### Main Memory vs Working Memory (CPU Cache)

```
┌─────────────────────────────────────────────────────┐
│                    MAIN MEMORY                       │
│   (heap: objects, static fields, array elements)     │
└────────────────────┬────────────────────────────────┘
                     │  read/write (slow — goes to RAM)
          ┌──────────┴──────────┐
          │                     │
  ┌───────▼──────┐      ┌───────▼──────┐
  │   Thread 1   │      │   Thread 2   │
  │ Working Mem  │      │ Working Mem  │
  │ (CPU Cache / │      │ (CPU Cache / │
  │  Registers)  │      │  Registers)  │
  └──────────────┘      └──────────────┘
```

- Each thread works on a **local copy** of variables (in CPU registers/L1/L2 cache).
- Writes to working memory are **not immediately flushed** to main memory.
- Reads from working memory may **not reflect** the latest value in main memory.
- The JMM defines the rules under which these caches are synchronized.

> **Key insight:** The JMM does not describe caches literally — it is an abstract model. The JVM maps JMM rules to the actual CPU memory barrier instructions needed for correctness.

---

## 2. The Visibility Problem

Without synchronization, one thread's write may never be seen by another thread.

```java
package concurrency.jmm;

/**
 * VISIBILITY BUG DEMO
 *
 * This program may loop forever on some JVMs / CPUs because:
 *   - Thread 1 caches 'running' in a register.
 *   - The write by the main thread is never flushed to main memory
 *     (or Thread 1 never re-reads from main memory).
 *
 * On x86 this bug is harder to trigger because x86 has a strong
 * memory model — but the JIT compiler itself may still hoist the
 * read out of the loop (loop-invariant code motion).
 */
public class VisibilityBug {

    // BROKEN: no visibility guarantee
    private static boolean running = true;

    public static void main(String[] args) throws InterruptedException {

        Thread worker = new Thread(() -> {
            int count = 0;
            // JIT may optimize this to: if (running) while(true) count++;
            // because it never sees 'running' change from this thread's view
            while (running) {
                count++;
            }
            System.out.println("Stopped. Count = " + count);
        });

        worker.start();
        Thread.sleep(100); // let JIT warm up

        running = false;   // WRITE — may never be visible to worker thread
        System.out.println("Main set running=false");

        worker.join(2000);
        if (worker.isAlive()) {
            System.out.println("THREAD IS STILL RUNNING — visibility bug confirmed!");
            worker.interrupt();
        }
    }
}
```

> **GOTCHA:** On a modern x86 JVM running in interpreted mode you may not see this bug. Run with `-server` flag to let the JIT optimize aggressively and expose the problem.

---

## 3. The `volatile` Keyword

`volatile` provides two guarantees:

| Guarantee | Description |
|-----------|-------------|
| **Visibility** | A write to a volatile variable is immediately flushed to main memory. A read always fetches from main memory. |
| **Ordering (no reordering)** | Reads/writes to volatile variables cannot be reordered with surrounding reads/writes (memory barrier). |
| **NOT atomicity** | `volatile int x; x++` is still a non-atomic read-modify-write. |

```java
package concurrency.jmm;

/**
 * VOLATILE FIX
 *
 * Adding 'volatile' ensures:
 *   1. main thread's write is flushed to main memory immediately.
 *   2. worker thread always reads 'running' from main memory (no caching).
 *   3. JIT cannot hoist the read out of the loop.
 */
public class VolatileFix {

    // FIXED: volatile ensures visibility across threads
    private static volatile boolean running = true;

    public static void main(String[] args) throws InterruptedException {

        Thread worker = new Thread(() -> {
            int count = 0;
            while (running) {  // now re-reads from main memory each iteration
                count++;
            }
            System.out.println("Stopped cleanly. Count = " + count);
        });

        worker.start();
        Thread.sleep(100);

        running = false;  // volatile write — immediately visible to all threads
        System.out.println("Main set running=false");

        worker.join(2000);
        System.out.println("Worker finished: " + !worker.isAlive());
    }
}
```

### What volatile does NOT do

```java
package concurrency.jmm;

import java.util.concurrent.CountDownLatch;

/**
 * VOLATILE DOES NOT PROVIDE ATOMICITY
 *
 * Even though 'counter' is volatile, the increment (counter++) is:
 *   1. READ counter from main memory
 *   2. INCREMENT locally
 *   3. WRITE back to main memory
 *
 * These 3 steps are not atomic — two threads can interleave.
 */
public class VolatileNotAtomic {

    private static volatile int counter = 0;

    public static void main(String[] args) throws InterruptedException {
        int threadCount = 10;
        int incrementsPerThread = 10_000;
        CountDownLatch latch = new CountDownLatch(threadCount);

        for (int i = 0; i < threadCount; i++) {
            new Thread(() -> {
                for (int j = 0; j < incrementsPerThread; j++) {
                    counter++;  // NOT ATOMIC — race condition!
                }
                latch.countDown();
            }).start();
        }

        latch.await();
        // Expected: 100,000  Actual: less due to lost updates
        System.out.println("Expected: " + (threadCount * incrementsPerThread));
        System.out.println("Actual:   " + counter);
        // Use AtomicInteger or synchronized for atomicity
    }
}
```

> **INTERVIEW TIP:** A common interview question is "does volatile make operations atomic?" The answer is NO — volatile only guarantees visibility and ordering. For atomicity you need `synchronized`, `AtomicInteger`, or `java.util.concurrent.locks`.

---

## 4. Happens-Before Relationship

The JMM defines correctness through **happens-before** (HB) ordering. If action A happens-before action B, then:
- All effects of A (and all actions HB-before A) are visible to B.
- A's writes are guaranteed to be visible when B reads.

### Happens-Before Rules

| Rule | Description |
|------|-------------|
| **Program Order** | Each action in a thread HB the next action in that thread |
| **Monitor Lock** | An `unlock` on a monitor HB every subsequent `lock` on the same monitor |
| **Volatile Write/Read** | A `volatile` write HB every subsequent `volatile` read of the same variable |
| **Thread Start** | `Thread.start()` HB any action in the started thread |
| **Thread Join** | All actions in a thread HB the return from `Thread.join()` on that thread |
| **Transitivity** | If A HB B and B HB C, then A HB C |

```java
package concurrency.jmm;

/**
 * HAPPENS-BEFORE ILLUSTRATION
 *
 * Demonstrates how volatile creates a happens-before chain:
 *
 *   write(data)  HB  write(ready=true)   [program order in main]
 *   write(ready=true)  HB  read(ready)    [volatile write/read rule]
 *   read(ready)  HB  read(data)           [program order in worker]
 *
 *   Therefore: write(data) HB read(data)  [transitivity]
 *
 * This is why volatile on the FLAG is sufficient to safely publish 'data'.
 */
public class HappensBeforeDemo {

    private static int data = 0;           // NOT volatile — but safely published
    private static volatile boolean ready = false;  // volatile acts as the "fence"

    public static void main(String[] args) throws InterruptedException {

        Thread writer = new Thread(() -> {
            data = 42;         // (1) program order: happens before (2)
            ready = true;      // (2) volatile write — establishes HB with (3)
        });

        Thread reader = new Thread(() -> {
            while (!ready) {   // (3) volatile read — HB before (4) by program order
                Thread.yield();
            }
            // (4) guaranteed to see data = 42 due to HB chain
            System.out.println("data = " + data); // always prints 42
        });

        reader.start();
        writer.start();

        writer.join();
        reader.join();
    }
}
```

> **GOTCHA:** The happens-before guarantee only holds if the **same** volatile variable is used as the synchronization point. Using different variables breaks the chain.

---

## 5. Instruction Reordering

Modern CPUs and JIT compilers reorder instructions for performance when they believe it is safe (within a single-threaded view). This is called the **as-if-serial** semantics — the result must appear correct from a single thread's perspective, but other threads may observe an inconsistent ordering.

### Why Reordering Happens

1. **CPU Out-of-Order Execution:** CPUs execute instructions out of order to fill pipeline stalls.
2. **Write Buffers / Store Buffers:** Writes are buffered and may be committed to cache in a different order.
3. **JIT Compiler Optimizations:** Loop hoisting, dead code elimination, constant folding.

### How `volatile` Prevents Reordering

`volatile` inserts **memory barriers** (fences):

```
Before volatile write:   StoreStore barrier — all prior stores complete before this write
After volatile write:    StoreLoad barrier  — this write is visible before subsequent loads
Before volatile read:    LoadLoad barrier   — prior loads complete before this read  
After volatile read:     LoadStore barrier  — this read completes before subsequent stores
```

On x86, a `volatile` write compiles to a `lock` prefix instruction (implicit full fence). On ARM, explicit `dmb` (data memory barrier) instructions are emitted.

```java
package concurrency.jmm;

/**
 * REORDERING EXAMPLE — WITHOUT VOLATILE
 *
 * The JIT/CPU is allowed to reorder the writes in initObject():
 *   - It may write 'object = new Object()' (the reference) BEFORE
 *     fully initializing the object's fields.
 *
 * This means another thread could observe a non-null but partially
 * constructed object.
 */
public class ReorderingDemo {

    static int x = 0;
    static int y = 0;
    static int a = 0;
    static int b = 0;

    /**
     * In theory (though rare on x86), threads can observe:
     *   a == 0 && b == 0  (both threads read stale values)
     * because the CPU can reorder independent stores/loads.
     */
    public static void demonstrateReordering() throws InterruptedException {
        Thread t1 = new Thread(() -> {
            x = 1;   // store x
            a = y;   // load y  — CPU may reorder: load y BEFORE store x
        });

        Thread t2 = new Thread(() -> {
            y = 1;   // store y
            b = x;   // load x  — CPU may reorder: load x BEFORE store y
        });

        t1.start(); t2.start();
        t1.join();  t2.join();

        // On a weakly-ordered CPU, it's possible that a==0 && b==0
        System.out.println("a=" + a + " b=" + b);
        // volatile barriers on x,y would prevent this outcome
    }
}
```

---

## 6. Double-Checked Locking Pattern

Double-checked locking (DCL) is a classic pattern for lazy initialization of singletons. It was **broken prior to Java 5** and is fixed with `volatile`.

### Why DCL Was Broken (Without volatile)

Object construction `new Singleton()` involves:
1. Allocate memory
2. Initialize fields
3. Assign reference to variable

The JIT/CPU can reorder steps 2 and 3 — so another thread may see a non-null but **partially constructed** object.

```java
package concurrency.jmm;

/**
 * DOUBLE-CHECKED LOCKING — BROKEN (pre-Java 5 / without volatile)
 *
 * Thread A:
 *   1. instance == null -> enters synchronized block
 *   2. Allocates memory for Singleton
 *   3. [REORDER] Assigns reference to 'instance' (step 3 before step 2!)
 *   4. Initializes fields
 *
 * Thread B (between A's step 3 and 4):
 *   1. instance != null -> skips synchronized block
 *   2. Returns partially initialized object!  <-- BUG
 */
public class BrokenDCL {

    // BROKEN: missing volatile
    private static BrokenDCL instance;

    private final int value;

    private BrokenDCL() {
        this.value = expensiveComputation(); // imagine this sets state
    }

    private int expensiveComputation() { return 42; }

    public static BrokenDCL getInstance() {
        if (instance == null) {                  // first check (no lock)
            synchronized (BrokenDCL.class) {
                if (instance == null) {          // second check (with lock)
                    instance = new BrokenDCL();  // may be reordered!
                }
            }
        }
        return instance; // may return partially constructed object!
    }
}
```

```java
package concurrency.jmm;

/**
 * DOUBLE-CHECKED LOCKING — FIXED WITH volatile
 *
 * 'volatile' on 'instance' inserts a StoreStore barrier before the
 * assignment and a StoreLoad barrier after. This prevents the JIT/CPU
 * from reordering the reference assignment before the constructor completes.
 *
 * The volatile write (instance = new FixedDCL()) HB the volatile read
 * (if instance == null) in another thread — so any thread that observes
 * a non-null instance is guaranteed to see a fully constructed object.
 */
public class FixedDCLSingleton {

    // FIXED: volatile prevents partial construction visibility
    private static volatile FixedDCLSingleton instance;

    private final int value;

    private FixedDCLSingleton() {
        this.value = 42;
    }

    public static FixedDCLSingleton getInstance() {
        if (instance == null) {                      // first check — no lock, fast path
            synchronized (FixedDCLSingleton.class) {
                if (instance == null) {              // second check — prevents duplicate init
                    instance = new FixedDCLSingleton(); // volatile write — safe publication
                }
            }
        }
        return instance; // volatile read — always sees fully constructed object
    }

    public int getValue() { return value; }
}
```

### Alternative: Initialization-On-Demand Holder (Preferred)

```java
package concurrency.jmm;

/**
 * INITIALIZATION-ON-DEMAND HOLDER PATTERN
 *
 * Uses the JVM class loading guarantee: a class is initialized once,
 * under the JVM's internal synchronization, before any thread can use it.
 *
 * The inner class 'Holder' is not loaded until getInstance() is first called.
 * This is lazy, thread-safe, and requires NO synchronization or volatile.
 *
 * This is the PREFERRED pattern for singletons in Java.
 */
public class HolderSingleton {

    private HolderSingleton() {}

    // Inner class is loaded and initialized lazily on first access to getInstance()
    // JVM guarantees class initialization is thread-safe
    private static final class Holder {
        static final HolderSingleton INSTANCE = new HolderSingleton();
    }

    public static HolderSingleton getInstance() {
        return Holder.INSTANCE; // class initialization HB — fully constructed object
    }
}
```

> **INTERVIEW TIP:** When asked about thread-safe singleton patterns, mention three: (1) eager initialization with `static final`, (2) `volatile` DCL, (3) Initialization-on-demand Holder. Explain *why* each is safe in terms of JMM guarantees, not just that "it works."

---

## 7. `final` Fields and Safe Publication

The JMM provides a special guarantee for `final` fields: **once a constructor completes, all threads will see the correctly initialized values of `final` fields**, even without synchronization.

```java
package concurrency.jmm;

/**
 * FINAL FIELDS AND SAFE PUBLICATION
 *
 * JMM guarantees: all writes to final fields in a constructor
 * HB the return of that constructor.
 *
 * This means that any thread that can see the reference to an
 * ImmutablePoint will also see its correctly initialized final fields,
 * provided the reference does not escape the constructor.
 */
public class FinalFieldsDemo {

    /**
     * SAFE: final fields are safely published.
     * Any thread that receives a reference to this object
     * will see x=3, y=4 without any synchronization.
     */
    static final class ImmutablePoint {
        final int x;
        final int y;

        ImmutablePoint(int x, int y) {
            this.x = x; // final write — JMM freeze action
            this.y = y; // final write — JMM freeze action
            // Constructor completes: all final writes become visible
        }
    }

    /**
     * UNSAFE: non-final fields have no such guarantee.
     * Another thread may see x=0, y=0 even after construction.
     */
    static final class MutablePoint {
        int x; // not final
        int y; // not final

        MutablePoint(int x, int y) {
            this.x = x;
            this.y = y;
            // No visibility guarantee for non-final fields!
        }
    }

    /**
     * GOTCHA: this reference escaping the constructor breaks final guarantees.
     * Never let 'this' escape from a constructor.
     */
    static class EscapingThis {
        static EscapingThis lastCreated; // shared mutable state

        final int value;

        EscapingThis(int value) {
            lastCreated = this;   // 'this' escapes BEFORE final field is written!
            this.value = value;   // another thread seeing lastCreated may see value=0
        }
    }
}
```

> **GOTCHA:** The `final` field guarantee only applies if the **`this` reference does not escape the constructor**. If you publish `this` (register event listener, store in static field) before the constructor completes, other threads may see uninitialized `final` fields.

---

## 8. JMM in Practice — Quick Reference

| Mechanism | Visibility | Atomicity | Ordering |
|-----------|-----------|-----------|---------|
| `volatile` | Yes | No (for compound ops) | Yes (full fence) |
| `synchronized` | Yes | Yes | Yes |
| `final` (in constructor) | Yes (after construction) | N/A | Yes |
| `java.util.concurrent.atomic.*` | Yes | Yes | Yes |
| No synchronization | No | No | No |

---

## 9. Interview Tips — JMM

1. **Lead with the abstraction.** JMM is a specification — it does not mandate caches or registers, it mandates observable behavior. This shows you understand it beyond "volatile flushes the cache."

2. **Explain happens-before in your own words.** "If A happens-before B, then B is guaranteed to see all effects of A." Memorize the 6 rules.

3. **The DCL gotcha is a classic.** Walk through *why* it's broken (reordering of reference assignment vs field initialization), not just that it requires `volatile`.

4. **Contrast volatile vs synchronized.** `volatile` is lighter weight but only suitable when: (a) writes don't depend on current value, or (b) the variable is only written by one thread or the write is always unconditional.

5. **Mention JSR-133.** Shows you know the formal specification. JMM was significantly strengthened in Java 5 — the old JMM (pre-5) had no reliable memory model.

6. **Know the `final` field escape-the-constructor trap.** Senior-level interviewers appreciate this nuance.
