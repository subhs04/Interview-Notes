# 02 — Synchronization & Locks

---

## 1. The Problem: Race Conditions

When multiple threads read/write shared data without coordination, you get **race conditions** — non-deterministic, hard-to-reproduce bugs.

```java
// BAD — race condition
public class Counter {
    private int count = 0;

    public void increment() {
        count++; // NOT atomic! — read, increment, write (3 ops)
    }

    public int get() { return count; }
}

// Two threads calling increment() 1000 times each — result is NOT 2000!
```

The solution: **mutual exclusion** — only one thread can execute a critical section at a time.

---

## 2. `synchronized` Keyword — Intrinsic Locks

Every Java object has a built-in **monitor lock** (intrinsic lock). `synchronized` acquires it.

### Synchronized Instance Method — locks on `this`
```java
public class SafeCounter {
    private int count = 0;

    public synchronized void increment() {
        count++; // only one thread at a time
    }

    public synchronized int get() {
        return count;
    }
}
```

### Synchronized Static Method — locks on `Class` object
```java
public class StaticCounter {
    private static int count = 0;

    public static synchronized void increment() {
        count++; // locks on StaticCounter.class
    }
}
```

### Synchronized Block — finer granularity (preferred for performance)
```java
public class BankAccount {
    private double balance;
    private final Object lock = new Object(); // explicit lock object

    public void deposit(double amount) {
        synchronized (lock) {        // only lock what's needed
            balance += amount;
        }
        // other non-critical operations run concurrently
    }
}
```

> **⚠️ Gotcha:** `synchronized` on different objects provides NO mutual exclusion between threads. All threads must synchronize on the **same** object.

---

## 3. Reentrant Nature of `synchronized`

Java's intrinsic locks are **reentrant** — a thread can re-acquire a lock it already holds.

```java
public class ReentrantDemo {
    public synchronized void outer() {
        System.out.println("Outer");
        inner(); // same thread re-enters — no deadlock
    }

    public synchronized void inner() {
        System.out.println("Inner"); // works because lock is reentrant
    }
}
```

---

## 4. `ReentrantLock` — Explicit Lock (java.util.concurrent.locks)

More powerful than `synchronized`. Always use `try-finally` to guarantee unlock.

```java
import java.util.concurrent.locks.*;

public class SafeCounterWithLock {
    private int count = 0;
    private final ReentrantLock lock = new ReentrantLock();

    public void increment() {
        lock.lock();
        try {
            count++;
        } finally {
            lock.unlock(); // ALWAYS unlock in finally
        }
    }

    // Trylock — non-blocking attempt
    public boolean tryIncrement() {
        if (lock.tryLock()) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false; // could not acquire lock
    }

    // Timed trylock
    public boolean timedIncrement() throws InterruptedException {
        if (lock.tryLock(500, TimeUnit.MILLISECONDS)) {
            try {
                count++;
                return true;
            } finally {
                lock.unlock();
            }
        }
        return false;
    }
}
```

### `ReentrantLock` vs `synchronized`

| Feature | `synchronized` | `ReentrantLock` |
|---------|---------------|-----------------|
| Reentrant | ✅ Yes | ✅ Yes |
| Interruptible wait | ❌ No | ✅ `lockInterruptibly()` |
| Try-lock (non-blocking) | ❌ No | ✅ `tryLock()` |
| Timed lock | ❌ No | ✅ `tryLock(time, unit)` |
| Fairness policy | ❌ No | ✅ `new ReentrantLock(true)` |
| Multiple conditions | ❌ (one per object) | ✅ `newCondition()` |
| Performance (low contention) | Similar | Similar |
| Ease of use | Simpler | More verbose |

> **🎯 Interview Tip:** Use `synchronized` for simple cases. Use `ReentrantLock` when you need try-lock, interruptible locking, or multiple condition variables.

---

## 5. `ReadWriteLock` — Concurrent Reads, Exclusive Writes

Allows **multiple readers** OR **one writer** — great for read-heavy workloads.

```java
import java.util.concurrent.locks.*;

public class Cache<K, V> {
    private final Map<K, V> map = new HashMap<>();
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public V get(K key) {
        readLock.lock();
        try {
            return map.get(key); // multiple readers allowed simultaneously
        } finally {
            readLock.unlock();
        }
    }

    public void put(K key, V value) {
        writeLock.lock();
        try {
            map.put(key, value); // exclusive — no readers or other writers
        } finally {
            writeLock.unlock();
        }
    }
}
```

> **⚠️ Gotcha:** Read lock → Write lock upgrade is NOT supported by `ReentrantReadWriteLock`. You must release the read lock first, then acquire the write lock (and re-check conditions).

---

## 6. `StampedLock` (Java 8+) — Optimistic Reads

Even faster for read-heavy scenarios via **optimistic read** — no lock acquisition at all!

```java
import java.util.concurrent.locks.*;

public class Point {
    private double x, y;
    private final StampedLock lock = new StampedLock();

    // Optimistic read — no locking, just validate after
    public double distanceFromOrigin() {
        long stamp = lock.tryOptimisticRead(); // get a "stamp" without locking
        double cx = x, cy = y;
        if (!lock.validate(stamp)) { // was data modified during our read?
            stamp = lock.readLock(); // fall back to actual read lock
            try {
                cx = x; cy = y;
            } finally {
                lock.unlockRead(stamp);
            }
        }
        return Math.sqrt(cx * cx + cy * cy);
    }

    public void move(double deltaX, double deltaY) {
        long stamp = lock.writeLock();
        try {
            x += deltaX;
            y += deltaY;
        } finally {
            lock.unlockWrite(stamp);
        }
    }
}
```

---

## 7. Deadlock — Definition, Detection & Prevention

**Deadlock** = two or more threads are permanently blocked, each waiting for a lock held by the other.

### Deadlock Example
```java
Object lock1 = new Object();
Object lock2 = new Object();

Thread t1 = new Thread(() -> {
    synchronized (lock1) {
        System.out.println("T1: holding lock1, waiting for lock2");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized (lock2) { // WAITS — T2 holds lock2
            System.out.println("T1: acquired both locks");
        }
    }
});

Thread t2 = new Thread(() -> {
    synchronized (lock2) {
        System.out.println("T2: holding lock2, waiting for lock1");
        try { Thread.sleep(100); } catch (InterruptedException e) {}
        synchronized (lock1) { // WAITS — T1 holds lock1
            System.out.println("T2: acquired both locks");
        }
    }
});

t1.start(); t2.start(); // DEADLOCK!
```

### Four Conditions for Deadlock (OHNO mnemonic)
1. **O**nly one — Mutual exclusion (resource held exclusively)
2. **H**old and wait — Thread holds resource while waiting for another
3. **N**o preemption — Resource cannot be forcibly taken
4. **O**rdering — Circular wait (T1 → lock2, T2 → lock1)

### Prevention Strategies

**Strategy 1: Consistent lock ordering** (break circular wait)
```java
// ALWAYS acquire lock1 before lock2 in every thread
synchronized (lock1) {
    synchronized (lock2) {
        // safe — consistent ordering eliminates circular wait
    }
}
```

**Strategy 2: Try-lock with timeout** (break hold and wait)
```java
boolean gotLock1 = lock1.tryLock(1, TimeUnit.SECONDS);
boolean gotLock2 = lock2.tryLock(1, TimeUnit.SECONDS);

if (gotLock1 && gotLock2) {
    try { /* do work */ }
    finally {
        lock1.unlock();
        lock2.unlock();
    }
} else {
    // release whatever we have and back off
    if (gotLock1) lock1.unlock();
    if (gotLock2) lock2.unlock();
}
```

**Strategy 3: Single lock** — simplest, but reduces concurrency

### Detecting Deadlocks at Runtime
```bash
# Take thread dump with jstack
jstack <pid>
# Look for "Found one Java-level deadlock" in output

# Or programmatically
ThreadMXBean bean = ManagementFactory.getThreadMXBean();
long[] deadlockedIds = bean.findDeadlockedThreads();
```

---

## 8. Livelock & Starvation

**Livelock** — threads are not blocked but keep reacting to each other and making no progress (like two people in a corridor both stepping the same way).

**Starvation** — a thread never gets CPU time because higher-priority threads always preempt it. `ReentrantLock(true)` (fair mode) helps — threads acquire lock in FIFO order.

```java
// Fair lock — prevents starvation
ReentrantLock fairLock = new ReentrantLock(true); // true = fair
```

> **⚠️ Gotcha:** Fair locks have lower throughput than unfair locks because the JVM can't reorder acquisitions for cache efficiency.

---

## 9. `Condition` Variables — Fine-grained wait/notify with explicit locks

```java
import java.util.concurrent.locks.*;

public class BoundedBuffer<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;
    private final ReentrantLock lock = new ReentrantLock();
    private final Condition notFull = lock.newCondition();
    private final Condition notEmpty = lock.newCondition();

    public BoundedBuffer(int capacity) { this.capacity = capacity; }

    public void put(T item) throws InterruptedException {
        lock.lock();
        try {
            while (queue.size() == capacity) {
                notFull.await(); // more targeted than notifyAll
            }
            queue.add(item);
            notEmpty.signal(); // wake only one consumer
        } finally {
            lock.unlock();
        }
    }

    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (queue.isEmpty()) {
                notEmpty.await();
            }
            T item = queue.poll();
            notFull.signal(); // wake only one producer
            return item;
        } finally {
            lock.unlock();
        }
    }
}
```

Using two `Condition` objects (`notFull`, `notEmpty`) is more efficient than `notifyAll()` — we only wake up threads that can actually proceed.

---

## 🎯 Interview Tips

- **Start with `synchronized`** — explain it's sufficient for most cases, then escalate to `ReentrantLock` when asked about advanced scenarios
- **Deadlock = always mention the 4 conditions** and at least 2 prevention strategies
- **ReadWriteLock** — mention it's ideal for caches or configuration stores (read-heavy, write-rare)
- **`tryLock()`** is a key differentiator of `ReentrantLock` — it enables timeout-based deadlock avoidance
- **Emphasize `finally` block** for `unlock()` — shows production discipline
