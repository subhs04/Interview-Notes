# 01 — Threads & Thread Lifecycle

---

## 1. What is a Thread?

A **Thread** is the smallest unit of execution within a process. Java is multi-threaded by nature — every program has at least the `main` thread and JVM housekeeping threads (GC, finalizer, etc.).

- **Process** = program in execution, has its own memory space
- **Thread** = lightweight unit within a process, shares heap memory but has its own **stack**, **PC register**, and **local variables**

---

## 2. Thread Creation — 3 Ways

### Way 1: Extend `Thread`
```java
public class MyThread extends Thread {
    @Override
    public void run() {
        System.out.println("Running in: " + Thread.currentThread().getName());
    }
}

// Usage
MyThread t = new MyThread();
t.start(); // starts new thread — DO NOT call run() directly!
```

### Way 2: Implement `Runnable` ✅ (preferred)
```java
public class MyTask implements Runnable {
    @Override
    public void run() {
        System.out.println("Task running in: " + Thread.currentThread().getName());
    }
}

// Usage
Thread t = new Thread(new MyTask());
t.start();

// With lambda (Java 8+)
Thread t2 = new Thread(() -> System.out.println("Lambda thread"));
t2.start();
```

### Way 3: Implement `Callable<T>` — returns a result + can throw checked exceptions
```java
import java.util.concurrent.*;

Callable<Integer> task = () -> {
    Thread.sleep(1000);
    return 42;
};

ExecutorService executor = Executors.newSingleThreadExecutor();
Future<Integer> future = executor.submit(task);

Integer result = future.get(); // blocks until done — returns 42
System.out.println("Result: " + result);
executor.shutdown();
```

> **⚠️ Gotcha:** `Runnable.run()` cannot throw checked exceptions; `Callable.call()` can. Use `Callable` when you need the result or need to propagate exceptions.

---

## 3. Thread Lifecycle — States

```
         ┌──────────────────────────────────────────────────────────────────┐
         │                      Thread State Machine                        │
         └──────────────────────────────────────────────────────────────────┘

  new Thread()
      │
      ▼
  ┌────────┐   .start()    ┌─────────┐   CPU scheduled   ┌─────────┐
  │  NEW   │ ────────────► │RUNNABLE │ ────────────────► │ RUNNING │
  └────────┘               └─────────┘                   └─────────┘
                                ▲                              │
                                │  lock acquired / sleep ends  │  lock contention /
                                │                              │  sleep / wait / I/O
                           ┌────────────┐              ┌───────────────┐
                           │  BLOCKED / │              │    WAITING /  │
                           │  SLEEPING  │◄─────────────│ TIMED_WAITING │
                           └────────────┘              └───────────────┘
                                                              │
                                                         run() ends
                                                              │
                                                              ▼
                                                        ┌──────────┐
                                                        │TERMINATED│
                                                        └──────────┘
```

### Thread States (java.lang.Thread.State enum)
| State | Cause |
|-------|-------|
| `NEW` | Thread created, `start()` not yet called |
| `RUNNABLE` | Ready to run or actually running (OS schedules) |
| `BLOCKED` | Waiting to acquire a `synchronized` lock |
| `WAITING` | Waiting indefinitely: `wait()`, `join()`, `LockSupport.park()` |
| `TIMED_WAITING` | Waiting with timeout: `sleep(n)`, `wait(n)`, `join(n)` |
| `TERMINATED` | `run()` completed or exception thrown |

```java
// Check thread state programmatically
Thread t = new Thread(() -> {
    try { Thread.sleep(5000); } catch (InterruptedException e) { }
});
System.out.println(t.getState()); // NEW
t.start();
System.out.println(t.getState()); // RUNNABLE or TIMED_WAITING
```

---

## 4. Key Thread Methods

### `start()` vs `run()`
```java
Thread t = new Thread(() -> System.out.println(Thread.currentThread().getName()));

t.run();   // ❌ Runs in CURRENT thread — "main"
t.start(); // ✅ Spawns NEW thread — "Thread-0"
```

### `sleep(millis)` — pauses current thread (does NOT release lock)
```java
try {
    Thread.sleep(2000); // sleep 2 seconds — InterruptedException must be handled
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // best practice: restore interrupt flag
}
```

### `join()` — waits for another thread to finish
```java
Thread worker = new Thread(() -> {
    // simulate work
    for (int i = 0; i < 5; i++) System.out.println("Worker: " + i);
});
worker.start();
worker.join();  // main thread waits here until worker finishes
System.out.println("Worker done, main continues");
```

### `yield()` — hints to scheduler to give up CPU (no guarantee)
```java
Thread.yield(); // rarely used in practice — unreliable
```

### `interrupt()` — signals a thread to stop
```java
Thread t = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        // do work
    }
    System.out.println("Thread interrupted, cleaning up");
});
t.start();
Thread.sleep(1000);
t.interrupt(); // sets interrupt flag — thread must check it
```

> **⚠️ Gotcha:** `sleep()` and `wait()` clear the interrupt flag when they throw `InterruptedException`. Always call `Thread.currentThread().interrupt()` in catch blocks to restore the flag!

---

## 5. Daemon Threads

Daemon threads are **background threads** — JVM exits when only daemon threads remain.

```java
Thread daemon = new Thread(() -> {
    while (true) {
        System.out.println("Daemon running...");
        try { Thread.sleep(500); } catch (InterruptedException e) { break; }
    }
});

daemon.setDaemon(true); // MUST be set before start()
daemon.start();

Thread.sleep(2000);
System.out.println("Main done — JVM will exit, daemon dies with it");
// Output: daemon prints ~4 times, then JVM exits
```

**Use cases:** GC threads, log flushing, heartbeat monitors, cleanup tasks.

> **⚠️ Gotcha:** `setDaemon(true)` must be called **before** `start()` — throws `IllegalThreadStateException` otherwise.

---

## 6. Thread Priority

```java
Thread t = new Thread(() -> {});
t.setPriority(Thread.MAX_PRIORITY);  // 10
t.setPriority(Thread.NORM_PRIORITY); // 5 (default)
t.setPriority(Thread.MIN_PRIORITY);  // 1
```

> **⚠️ Gotcha:** Thread priority is a **hint** to the OS scheduler — not a guarantee. Never write correctness-critical code that depends on priority ordering. On Linux, Java thread priorities often have no effect.

---

## 7. ThreadLocal — Per-Thread Storage

```java
public class UserContext {
    // Each thread gets its own copy — no synchronization needed
    private static final ThreadLocal<String> currentUser = new ThreadLocal<>();

    public static void set(String user) { currentUser.set(user); }
    public static String get() { return currentUser.get(); }
    public static void clear() { currentUser.remove(); } // CRITICAL in thread pools!
}

// Usage
Thread t1 = new Thread(() -> {
    UserContext.set("Alice");
    System.out.println(UserContext.get()); // Alice
});
Thread t2 = new Thread(() -> {
    UserContext.set("Bob");
    System.out.println(UserContext.get()); // Bob — isolated from t1
});
t1.start(); t2.start();
```

> **⚠️ Gotcha — Memory Leak in Thread Pools:** In thread pools, threads are reused. If you don't call `ThreadLocal.remove()` after use, the value persists for the lifetime of the thread and leaks memory (and stale data).

---

## 8. wait() / notify() / notifyAll() — Object Monitor Protocol

These are on `Object` class, used for thread coordination inside `synchronized` blocks.

```java
class MessageQueue {
    private final Queue<String> queue = new LinkedList<>();
    private final int capacity = 10;

    public synchronized void produce(String msg) throws InterruptedException {
        while (queue.size() == capacity) {
            wait(); // releases lock and waits
        }
        queue.add(msg);
        notifyAll(); // wake up all waiting consumers
    }

    public synchronized String consume() throws InterruptedException {
        while (queue.isEmpty()) {
            wait(); // releases lock and waits
        }
        String msg = queue.poll();
        notifyAll(); // wake up producers
        return msg;
    }
}
```

> **⚠️ Key Rules:**
> - `wait()`/`notify()` must be inside a `synchronized` block/method — else `IllegalMonitorStateException`
> - Always use `while` loop (not `if`) around `wait()` — guards against **spurious wakeups**
> - `notify()` wakes one random thread; `notifyAll()` wakes all — prefer `notifyAll()` for safety

---

## 9. Common Interview Questions

**Q: What's the difference between `sleep()` and `wait()`?**

| | `sleep()` | `wait()` |
|--|-----------|---------|
| Class | `Thread` (static) | `Object` |
| Releases lock? | ❌ No | ✅ Yes |
| Requires `synchronized`? | No | Yes |
| Woken by | Timer expiry | `notify()`/`notifyAll()` or timeout |

**Q: Can you start a thread twice?**
No — calling `start()` on an already-started thread throws `IllegalThreadStateException`.

**Q: What happens if `run()` throws an unchecked exception?**
The thread terminates. You can handle it via `Thread.setUncaughtExceptionHandler()`:
```java
t.setUncaughtExceptionHandler((thread, ex) -> {
    System.err.println("Thread " + thread.getName() + " crashed: " + ex.getMessage());
});
```

**Q: What is `Thread.currentThread()`?**
Returns reference to the currently executing thread — useful inside `Runnable` implementations that don't extend `Thread`.

---

## 🎯 Interview Tips

- **Always mention** that `Runnable` is preferred over extending `Thread` because Java is single-inheritance and `Runnable` separates task definition from execution mechanism
- **Highlight** that `Callable` + `Future` is the modern way to get results from threads
- **Mention** `ThreadLocal` + its memory leak gotcha in thread pools — this shows production awareness
- **Use the word "happens-before"** when explaining thread visibility (segues nicely into JMM)
