# 05 — Concurrent Collections

> Target audience: Senior Java backend engineers. Assumes solid Java fundamentals.

---

## Table of Contents

1. [Why Concurrent Collections?](#1-why-concurrent-collections)
2. [ConcurrentHashMap Internals](#2-concurrenthashmap-internals)
3. [CopyOnWriteArrayList](#3-copyonwritearraylist)
4. [BlockingQueue Interface & Implementations](#4-blockingqueue-interface--implementations)
5. [ConcurrentLinkedQueue](#5-concurrentlinkedqueue)
6. [ConcurrentSkipListMap / ConcurrentSkipListSet](#6-concurrentskiplistmap--concurrentskiplistset)
7. [Code Examples](#7-code-examples)

---

## 1. Why Concurrent Collections?

### The Problem with Naive Synchronization

The simplest way to make a `HashMap` thread-safe is `Collections.synchronizedMap()`:

```java
Map<String, Integer> map = Collections.synchronizedMap(new HashMap<>());
```

This wraps every method with `synchronized(mutex)` — a single, coarse-grained lock covering the entire map.

**Problems:**

| Problem | Detail |
|---|---|
| Coarse-grained locking | All reads and writes compete for the same lock — massive contention at scale |
| Compound operations are NOT atomic | `check-then-act` requires external synchronization (see below) |
| Iteration requires external lock | `synchronized(map) { for (Entry e : map.entrySet()) {...} }` — holds lock for the duration |
| No scalability | Performance collapses under concurrent access; adding threads makes things worse |

### The check-then-act Problem

```java
// BROKEN — not atomic even with synchronizedMap
Map<String, Integer> map = Collections.synchronizedMap(new HashMap<>());

// Thread A and Thread B can both pass the null check and both call put()
if (!map.containsKey("key")) {
    map.put("key", 1); // race condition!
}

// CORRECT with ConcurrentHashMap — single atomic operation
ConcurrentHashMap<String, Integer> chm = new ConcurrentHashMap<>();
chm.putIfAbsent("key", 1); // atomic
```

The classes in `java.util.concurrent` solve these problems with:
- Fine-grained locking (segment or bin-level)
- Lock-free CAS operations
- Purpose-built atomic compound operations

---

## 2. ConcurrentHashMap Internals

### Java 7: Segment Locking

In Java 7, `ConcurrentHashMap` was divided into 16 **segments** by default (configurable via `concurrencyLevel`). Each segment was an independent `ReentrantLock`-guarded `HashMap`.

```
ConcurrentHashMap (Java 7)
├── Segment[0]  → linked-list hash table (ReentrantLock)
├── Segment[1]  → ...
├── ...
└── Segment[15] → ...
```

- Default concurrency: 16 threads can write simultaneously to different segments.
- `size()` required locking all segments (expensive).

### Java 8+: CAS + Synchronized on Bin Head

Java 8 completely rewrote `ConcurrentHashMap`:

- Backed by an array of **bins** (like `HashMap`), each bin being the head of a linked list or a tree (after threshold of 8 entries).
- **No segment locks** — uses **CAS** (Compare-And-Swap) for insertion into an empty bin.
- Uses `synchronized` on the **bin head node** for collisions (much finer granularity than segment locking).
- `size()` is computed via `baseCount` + `CounterCell[]` array (similar to `LongAdder`) — no global lock.
- Parallelism scales up to the number of bins (~`n` for `n` entries).

```
ConcurrentHashMap (Java 8+)
Node[] table
│
├── bin[0]: null                   → CAS to insert first node
├── bin[1]: Node → Node → Node     → synchronized(bin[1]) for updates
├── bin[2]: TreeNode (red-black)   → when chain > 8
└── ...
```

#### Internal code sketch (conceptual):

```java
// Simplified: what happens during put()
final V putVal(K key, V value, boolean onlyIfAbsent) {
    // ...
    for (Node<K,V>[] tab = table;;) {
        Node<K,V> f; int n, i, fh;
        if (tab == null) {
            tab = initTable(); // lazy initialization with CAS
        } else if ((f = tabAt(tab, i = (n-1) & hash)) == null) {
            // Bin is empty — try CAS insert (no lock needed)
            if (casTabAt(tab, i, null, new Node<>(hash, key, value))) break;
        } else if ((fh = f.hash) == MOVED) {
            tab = helpTransfer(tab, f); // assist with resize
        } else {
            // Bin is occupied — lock just this bin's head node
            synchronized (f) {
                // traverse chain or tree, insert or update
            }
        }
    }
}
```

### Atomic Compound Operations

These are atomic — use them instead of external synchronisation:

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// putIfAbsent: inserts only if key is absent; returns existing value or null
map.putIfAbsent("key", 1);

// computeIfAbsent: compute value only if key absent (useful for nested maps)
map.computeIfAbsent("key", k -> new ArrayList<>()).add("item");

// computeIfPresent: update only if key exists
map.computeIfPresent("key", (k, v) -> v + 1);

// compute: always applies function (insert, update, or remove)
map.compute("key", (k, v) -> (v == null) ? 1 : v + 1);

// merge: combine existing value with new value; null remover removes key
map.merge("key", 1, Integer::sum); // word count idiom
```

🎯 **Interview tip:** `merge` is the cleanest way to do word counting. Know how all four (`putIfAbsent`, `computeIfAbsent`, `computeIfPresent`, `merge`) differ.

⚠️ **Gotcha:** `null` keys and `null` values are **not allowed** in `ConcurrentHashMap` (unlike `HashMap`). Reason: `null` is used as a sentinel value internally, and allowing it would make it impossible to distinguish "key not present" from "key mapped to null" in atomic operations like `putIfAbsent`.

⚠️ **Gotcha:** Iterators on `ConcurrentHashMap` are **weakly consistent** — they reflect the state at some point during or after iterator creation. They do NOT throw `ConcurrentModificationException` but may or may not reflect concurrent puts/removes.

---

## 3. CopyOnWriteArrayList

### Copy-on-Write Semantics

Every mutating operation (`add`, `set`, `remove`) makes a **complete copy** of the underlying array, applies the mutation to the copy, and then atomically replaces the reference.

```java
// Simplified internal structure of CopyOnWriteArrayList
public class CopyOnWriteArrayList<E> {
    private volatile Object[] array; // volatile for visibility of the reference

    public boolean add(E e) {
        synchronized (lock) { // writes are serialized
            Object[] current = array;
            int len = current.length;
            Object[] newArray = Arrays.copyOf(current, len + 1); // full copy
            newArray[len] = e;
            array = newArray; // atomic reference swap (volatile write)
            return true;
        }
    }

    // Reads use the snapshot — no synchronization needed
    public E get(int index) {
        return (E) array[index]; // volatile read guarantees freshness
    }
}
```

### Iteration is a Snapshot

Iterators capture the array reference at creation time and iterate over that snapshot:

```java
CopyOnWriteArrayList<String> list = new CopyOnWriteArrayList<>(List.of("a", "b", "c"));

Iterator<String> it = list.iterator(); // captures snapshot of array

list.add("d"); // creates a new array — iterator is unaffected

while (it.hasNext()) {
    System.out.println(it.next()); // prints: a, b, c (NOT d)
}
// Iterators never throw ConcurrentModificationException
```

### When to Use CopyOnWriteArrayList

**Good fit:**
- Reads vastly outnumber writes (classic: event listener/observer lists).
- Iteration is frequent; mutations are rare.
- You need safe iteration without external synchronisation.

**Bad fit:**
- Frequent writes — every write allocates a new array (GC pressure, O(n) cost per write).
- Large lists — copying a 1M-element array on every `add()` is catastrophically expensive.

```java
// GOOD use case: listener registry
public class EventBus {
    // Reads (notifying listeners) happen far more than writes (register/deregister)
    private final CopyOnWriteArrayList<EventListener> listeners = new CopyOnWriteArrayList<>();

    public void register(EventListener l) { listeners.add(l); }
    public void deregister(EventListener l) { listeners.remove(l); }

    public void publish(Event e) {
        for (EventListener l : listeners) { // safe iteration, no external lock
            l.onEvent(e);
        }
    }
}
```

---

## 4. BlockingQueue Interface & Implementations

`BlockingQueue<E>` extends `Queue<E>` and adds **blocking semantics**:

```java
public interface BlockingQueue<E> extends Queue<E> {
    // Blocking: waits indefinitely
    void put(E e) throws InterruptedException;  // blocks if full
    E take() throws InterruptedException;        // blocks if empty

    // Non-blocking: returns false/null immediately
    boolean offer(E e);
    E poll();

    // Time-bounded: waits up to timeout
    boolean offer(E e, long timeout, TimeUnit unit) throws InterruptedException;
    E poll(long timeout, TimeUnit unit) throws InterruptedException;

    // Throws exception if not possible
    boolean add(E e);   // throws IllegalStateException if full
    E remove();         // throws NoSuchElementException if empty
}
```

### Operations Summary Table

| Method | Full | Empty | Notes |
|---|---|---|---|
| `put(e)` | Blocks | — | Best for producer |
| `take()` | — | Blocks | Best for consumer |
| `offer(e)` | `false` | — | Non-blocking |
| `poll()` | — | `null` | Non-blocking |
| `offer(e, t, u)` | Waits up to t | — | Time-bounded |
| `poll(t, u)` | — | Waits up to t | Time-bounded |
| `add(e)` | Throws | — | Avoid in production |
| `remove()` | — | Throws | Avoid in production |

---

### LinkedBlockingQueue vs ArrayBlockingQueue

| | `LinkedBlockingQueue` | `ArrayBlockingQueue` |
|---|---|---|
| Backing | Linked nodes (dynamically allocated) | Fixed-size array |
| Bounded? | Optionally (`new LinkedBlockingQueue(cap)`) | Always bounded |
| Default capacity | `Integer.MAX_VALUE` (effectively unbounded) | Must specify |
| Producer-consumer lock | **Two separate locks** (head + tail) — higher throughput | **One lock** shared by producer and consumer |
| Memory | Node object per element (GC overhead) | Pre-allocated array (better cache locality) |
| Fairness | Not supported | Optional (`new ArrayBlockingQueue(cap, true)`) |

🎯 **Interview tip:** `LinkedBlockingQueue` uses separate locks for head (consumer) and tail (producer), enabling higher throughput when producers and consumers don't compete. `ArrayBlockingQueue` uses a single `ReentrantLock` for both, which is simpler but has higher contention.

⚠️ **Gotcha:** `new LinkedBlockingQueue()` with no capacity creates an effectively unbounded queue (`Integer.MAX_VALUE`). This is fine for controlled workloads but can cause OOM under spike load — always specify capacity in production.

---

### PriorityBlockingQueue

```java
// Min-heap by default (natural ordering)
PriorityBlockingQueue<Task> queue = new PriorityBlockingQueue<>();

// Custom comparator — higher priority tasks dequeued first
PriorityBlockingQueue<Task> queue2 = new PriorityBlockingQueue<>(
    11, Comparator.comparingInt(Task::getPriority).reversed()
);
```

- **Unbounded** (grows dynamically) — `put()` never blocks.
- `take()` blocks only when empty.
- Ordering is determined by the natural order (`Comparable`) or a `Comparator`.
- Does NOT guarantee FIFO for equal-priority elements.

⚠️ **Gotcha:** Since `PriorityBlockingQueue` is unbounded, `put()` never blocks. It can cause OOM if producers outrun consumers. Pair with bounded producer rate-limiting or a separate admission gate.

---

### SynchronousQueue

```java
SynchronousQueue<String> queue = new SynchronousQueue<>();
```

- **Zero capacity** — no internal storage.
- `put()` blocks until another thread calls `take()`, and vice versa.
- Acts as a **rendezvous point** between producer and consumer.
- This is what `Executors.newCachedThreadPool()` uses internally.

```
Producer.put() ──────────────► Consumer.take()
                (hand-off)
```

🎯 **Interview tip:** `SynchronousQueue` has two modes: unfair (LIFO, default) and fair (FIFO). In fair mode, threads queue up in order. `newCachedThreadPool()` uses unfair mode — a freshly idle thread picks up the next task.

---

### LinkedTransferQueue

```java
LinkedTransferQueue<String> queue = new LinkedTransferQueue<>();

// transfer(): blocks until a consumer takes the element (like SynchronousQueue)
queue.transfer("message"); // blocks

// tryTransfer(): non-blocking attempt to hand off to waiting consumer
boolean handed = queue.tryTransfer("message"); // false if no consumer waiting

// tryTransfer(e, timeout, unit): time-bounded version
queue.tryTransfer("message", 1, TimeUnit.SECONDS);
```

- Combines `LinkedBlockingQueue` (has capacity) with `SynchronousQueue` (`transfer()` semantics).
- `transfer()` bypasses the queue if a consumer is waiting — **direct hand-off** (lower latency).
- If no consumer is waiting, the element is enqueued and `transfer()` blocks until consumed.
- Lock-free implementation (based on CAS).

---

### Quick Comparison: BlockingQueue Implementations

| Implementation | Bounded | Ordering | Lock-free | Special |
|---|---|---|---|---|
| `ArrayBlockingQueue` | Yes | FIFO | No | Optional fairness |
| `LinkedBlockingQueue` | Optional | FIFO | No (2 locks) | High throughput |
| `PriorityBlockingQueue` | No | Priority | No | Custom ordering |
| `SynchronousQueue` | 0 | N/A | No | Rendezvous |
| `LinkedTransferQueue` | No | FIFO | Yes (CAS) | transfer() |
| `DelayQueue` | No | Delay-ordered | No | Scheduled elements |

---

## 5. ConcurrentLinkedQueue

- **Non-blocking, lock-free FIFO** queue.
- Implemented with CAS operations on head/tail pointers.
- Based on the **Michael-Scott queue** algorithm.
- `size()` is **O(n)** — iterates the entire queue. Avoid calling `size()` in hot paths.

```java
ConcurrentLinkedQueue<String> queue = new ConcurrentLinkedQueue<>();

queue.offer("task1"); // never blocks, never throws
queue.offer("task2");

String head = queue.poll(); // returns null if empty (never blocks)
String peek = queue.peek(); // null if empty, doesn't remove
```

**When to use:**
- Unbounded, non-blocking, many producers and consumers.
- You don't need backpressure (producers can always add).
- You need very low latency for enqueue/dequeue.

⚠️ **Gotcha:** Unlike `BlockingQueue`, `ConcurrentLinkedQueue` has no blocking operations. Consumers must poll in a loop (busy-wait or sleep), which burns CPU. Use a `BlockingQueue` when you need consumer threads to sleep while waiting.

---

## 6. ConcurrentSkipListMap / ConcurrentSkipListSet

### What is a Skip List?

A skip list is a probabilistic data structure with **O(log n)** average time for get, put, and remove — like a balanced BST but implemented with layered linked lists.

```
Level 3: head ──────────────────────────── 50 ──────────────────── tail
Level 2: head ────────── 20 ──────────── 50 ────────── 80 ──────── tail
Level 1: head ── 10 ── 20 ── 30 ── 40 ── 50 ── 60 ── 70 ── 80 ── tail
Level 0: head ── 10 ── 20 ── 30 ── 40 ── 50 ── 60 ── 70 ── 80 ── tail
```

Search starts at the top level and drops down — fast path skips large ranges.

### ConcurrentSkipListMap

- Concurrent, sorted alternative to `TreeMap`.
- **All operations** (`get`, `put`, `remove`, `firstKey`, `lastKey`, `headMap`, `tailMap`) are O(log n).
- Lock-free for reads; uses CAS for writes.
- Implements `ConcurrentNavigableMap` — supports `headMap()`, `tailMap()`, `subMap()`, `floorKey()`, `ceilingKey()`, etc.

```java
ConcurrentSkipListMap<String, Integer> map = new ConcurrentSkipListMap<>();
map.put("banana", 2);
map.put("apple", 5);
map.put("cherry", 1);

// Keys are always sorted (natural ordering)
System.out.println(map.firstKey());  // "apple"
System.out.println(map.lastKey());   // "cherry"

// Range views — live views of the map
ConcurrentNavigableMap<String, Integer> sub = map.subMap("apple", "cherry");

// Custom ordering
ConcurrentSkipListMap<String, Integer> reverseMap = new ConcurrentSkipListMap<>(Comparator.reverseOrder());
```

### ConcurrentSkipListSet

- Concurrent, sorted alternative to `TreeSet`.
- Backed by `ConcurrentSkipListMap` internally.

```java
ConcurrentSkipListSet<Integer> set = new ConcurrentSkipListSet<>();
set.add(5); set.add(1); set.add(3);

System.out.println(set.first());  // 1
System.out.println(set.last());   // 5
System.out.println(set.headSet(3)); // [1]
System.out.println(set.tailSet(3)); // [3, 5]
```

🎯 **Interview tip:** If you need a **sorted, concurrent map**, choose `ConcurrentSkipListMap`. `TreeMap` + `Collections.synchronizedMap` holds a global lock even for reads. `ConcurrentSkipListMap` is truly lock-free for reads and uses fine-grained CAS for writes.

⚠️ **Gotcha:** `ConcurrentSkipListMap` operations are O(log n), not O(1). If you don't need ordering, `ConcurrentHashMap` is faster.

---

## 7. Code Examples

### Example 1 — Word Frequency Counter with ConcurrentHashMap.merge

```java
import java.util.*;
import java.util.concurrent.*;

/**
 * Parallel word frequency counter using ConcurrentHashMap.merge().
 *
 * merge(key, value, remappingFunction):
 *   - If key absent: inserts value
 *   - If key present: applies remappingFunction(existingValue, value)
 *   - If remappingFunction returns null: removes the key
 *
 * This is the cleanest concurrent word-count idiom.
 */
public class WordFrequencyCounter {

    public static Map<String, Integer> count(List<String> documents, int nThreads)
            throws InterruptedException, ExecutionException {

        ConcurrentHashMap<String, Integer> freq = new ConcurrentHashMap<>();
        ExecutorService pool = Executors.newFixedThreadPool(nThreads);
        List<Future<?>> futures = new ArrayList<>();

        for (String doc : documents) {
            futures.add(pool.submit(() -> {
                for (String word : doc.toLowerCase().split("\\W+")) {
                    if (!word.isEmpty()) {
                        // merge is atomic: no external synchronization needed
                        freq.merge(word, 1, Integer::sum);
                        // Equivalent to:
                        //   freq.compute(word, (k, v) -> v == null ? 1 : v + 1);
                    }
                }
            }));
        }

        // Wait for all tasks
        for (Future<?> f : futures) f.get();
        pool.shutdown();

        return freq;
    }

    public static void main(String[] args) throws Exception {
        List<String> docs = List.of(
            "the quick brown fox jumps over the lazy dog",
            "the dog barked at the fox",
            "quick brown foxes are quick"
        );

        Map<String, Integer> result = count(docs, 4);

        // Sort by frequency descending
        result.entrySet().stream()
            .sorted(Map.Entry.<String, Integer>comparingByValue().reversed())
            .limit(10)
            .forEach(e -> System.out.printf("%-15s %d%n", e.getKey(), e.getValue()));
        // Output includes: "the" -> 4, "quick" -> 3, "fox/foxes" -> 2, etc.
    }
}
```

### Example 2 — Producer-Consumer with BlockingQueue

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

/**
 * Classic producer-consumer pattern using ArrayBlockingQueue.
 *
 * - Producers call put() — blocks if queue is full (backpressure)
 * - Consumers call take() — blocks if queue is empty
 * - Sentinel value signals consumers to stop
 */
public class ProducerConsumerExample {

    // Bounded queue — provides natural backpressure
    private static final int QUEUE_CAPACITY = 50;
    private static final BlockingQueue<Integer> queue = new ArrayBlockingQueue<>(QUEUE_CAPACITY);

    // Sentinel value signals "no more work"
    private static final Integer POISON_PILL = Integer.MIN_VALUE;

    static class Producer implements Runnable {
        private final int id;
        private final int itemCount;

        Producer(int id, int itemCount) {
            this.id = id;
            this.itemCount = itemCount;
        }

        @Override
        public void run() {
            try {
                for (int i = 0; i < itemCount; i++) {
                    int item = id * 1000 + i;
                    queue.put(item); // blocks if queue is full
                    System.out.printf("[Producer-%d] Produced: %d (queue size: %d)%n",
                        id, item, queue.size());
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt(); // restore interrupt status
                System.out.printf("[Producer-%d] Interrupted%n", id);
            }
        }
    }

    static class Consumer implements Runnable {
        private final int id;
        private final AtomicInteger processedCount;

        Consumer(int id, AtomicInteger processedCount) {
            this.id = id;
            this.processedCount = processedCount;
        }

        @Override
        public void run() {
            try {
                while (true) {
                    Integer item = queue.take(); // blocks if queue is empty
                    if (item == POISON_PILL) {
                        // Re-enqueue so other consumers also see the pill
                        queue.put(POISON_PILL);
                        break;
                    }
                    // Simulate processing
                    Thread.sleep(10);
                    processedCount.incrementAndGet();
                    System.out.printf("[Consumer-%d] Consumed: %d%n", id, item);
                }
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                System.out.printf("[Consumer-%d] Interrupted%n", id);
            }
        }
    }

    public static void main(String[] args) throws InterruptedException {
        int producerCount = 3;
        int consumerCount = 2;
        int itemsPerProducer = 10;
        AtomicInteger totalProcessed = new AtomicInteger(0);

        ExecutorService pool = Executors.newFixedThreadPool(producerCount + consumerCount);

        // Start consumers first (they block on empty queue)
        for (int i = 0; i < consumerCount; i++) {
            pool.execute(new Consumer(i, totalProcessed));
        }

        // Start producers
        List<Future<?>> producerFutures = new ArrayList<>();
        for (int i = 0; i < producerCount; i++) {
            producerFutures.add(pool.submit(new Producer(i, itemsPerProducer)));
        }

        // Wait for all producers to finish
        for (Future<?> f : producerFutures) {
            try { f.get(); } catch (ExecutionException e) {
                System.err.println("Producer failed: " + e.getCause());
            }
        }

        // Signal consumers to stop
        queue.put(POISON_PILL);
        System.out.println("Poison pill enqueued. Waiting for consumers...");

        pool.shutdown();
        pool.awaitTermination(30, TimeUnit.SECONDS);

        System.out.printf("Total items processed: %d (expected: %d)%n",
            totalProcessed.get(), producerCount * itemsPerProducer);
    }
}
```

### Example 3 — ConcurrentHashMap computeIfAbsent for Nested Grouping

```java
import java.util.*;
import java.util.concurrent.*;

/**
 * Group log entries by (level, thread) using ConcurrentHashMap.
 * computeIfAbsent is atomic — safe for concurrent use.
 */
public class ConcurrentGroupBy {

    record LogEntry(String level, String thread, String message) {}

    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, CopyOnWriteArrayList<String>> grouped =
            new ConcurrentHashMap<>();

        List<LogEntry> entries = List.of(
            new LogEntry("ERROR", "main", "NPE in service"),
            new LogEntry("INFO",  "main", "Starting up"),
            new LogEntry("ERROR", "pool-1", "Connection refused"),
            new LogEntry("WARN",  "main", "Retry attempt 1"),
            new LogEntry("ERROR", "main", "Timeout")
        );

        ExecutorService pool = Executors.newFixedThreadPool(4);

        for (LogEntry entry : entries) {
            pool.execute(() -> {
                String key = entry.level() + ":" + entry.thread();
                // computeIfAbsent: creates the list only once, atomically
                // CopyOnWriteArrayList for safe concurrent adds
                grouped.computeIfAbsent(key, k -> new CopyOnWriteArrayList<>())
                       .add(entry.message());
            });
        }

        pool.shutdown();
        pool.awaitTermination(10, TimeUnit.SECONDS);

        grouped.forEach((key, messages) ->
            System.out.printf("[%s] -> %s%n", key, messages));
    }
}
```

### Example 4 — ConcurrentSkipListMap for Leaderboard

```java
import java.util.concurrent.ConcurrentSkipListMap;
import java.util.Map;

/**
 * Concurrent leaderboard using ConcurrentSkipListMap.
 * Sorted by score descending. Multiple threads can update safely.
 */
public class ConcurrentLeaderboard {

    // Score -> PlayerName, sorted descending by score
    private final ConcurrentSkipListMap<Integer, String> board =
        new ConcurrentSkipListMap<>(java.util.Comparator.reverseOrder());

    public void update(String player, int score) {
        board.put(score, player); // O(log n), thread-safe
    }

    public void printTop(int n) {
        System.out.println("=== Top " + n + " ===");
        board.entrySet().stream()
            .limit(n)
            .forEach(e -> System.out.printf("Score: %d -> %s%n", e.getKey(), e.getValue()));
    }

    public static void main(String[] args) throws InterruptedException {
        ConcurrentLeaderboard lb = new ConcurrentLeaderboard();

        // Simulate concurrent score updates
        Thread[] threads = new Thread[10];
        for (int i = 0; i < 10; i++) {
            final int score = (i + 1) * 100;
            threads[i] = new Thread(() -> lb.update("Player-" + score, score));
            threads[i].start();
        }
        for (Thread t : threads) t.join();

        lb.printTop(5);
    }
}
```

---

## Interview Tips Summary

🎯 **`Collections.synchronizedMap` vs `ConcurrentHashMap`:** Know that synchronizedMap uses a single lock (coarse), CHM uses CAS + bin-level locks (fine). Iterating synchronizedMap requires manual external lock on the map object.

🎯 **Java 7 vs Java 8 CHM:** Segment locking → CAS + bin-level sync. Also know that `size()` in Java 8 uses `CounterCell[]` (similar to `LongAdder`) to avoid contention.

🎯 **`null` in CHM:** Not allowed. Contrast with `HashMap` which allows one `null` key and `null` values.

🎯 **`CopyOnWriteArrayList`:** Reads are completely lock-free; writes copy the entire array. Ideal for read-heavy, rarely-mutated collections (listener lists).

🎯 **`put/take` vs `offer/poll`:** `put/take` are blocking (good for producer-consumer), `offer/poll` are non-blocking (good for try-and-fallback patterns).

🎯 **`SynchronousQueue` in `newCachedThreadPool`:** The pool uses `SynchronousQueue` so that task hand-off goes directly to a waiting thread. If no idle thread exists, a new one is created — explaining the cache pool's "thread-per-task under load" behaviour.

🎯 **`LinkedTransferQueue.transfer()`:** Directly hands off to a waiting consumer, bypassing the queue. If no consumer is waiting, it enqueues and blocks. Lower latency than regular `LinkedBlockingQueue` when consumers are available.

🎯 **`ConcurrentSkipListMap` O(log n):** Know that sorted + concurrent = skip list. `TreeMap` is not thread-safe at all; `synchronizedMap(new TreeMap())` is thread-safe but holds a global lock on all reads and writes.

⚠️ **`ConcurrentLinkedQueue.size()` is O(n):** Never use it in a hot path. It traverses the entire queue. If you need size tracking, maintain a separate `AtomicInteger`.

⚠️ **Weakly consistent iterators:** All `java.util.concurrent` collections provide iterators that are weakly consistent. They never throw `ConcurrentModificationException`, but may not reflect all concurrent mutations. This is intentional and documented.
