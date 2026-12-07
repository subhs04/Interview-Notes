# 03 — Collections Internals

> **Tracker ID:** `J-04`  
> **Prerequisites:** `02` (Modern Java 8 → 21)  
> **Pinned Stack:** Java 21 LTS · OpenJDK HotSpot 21

---

## 1. Concept / Mental Model

At senior/staff level, Java Collections are not abstract data types — they are **heap layouts, CPU cache-line access patterns, and worst-case latency bounds**.

- **Cache locality beats Big-O constants:** Modern CPUs fetch memory in **64-byte cache lines**. Contiguous `Object[]` arrays (`ArrayList`, `ArrayDeque`, `HashMap`'s bucket table) let the hardware prefetcher stream elements at L1/L2 speed (~1–4 ns). Pointer-chasing node graphs (`LinkedList`, `TreeMap`) trigger main-memory stalls (~100 ns) and add 24–32 bytes of object header/pointer overhead per element.
- **Map & Set trade-offs reduce to three axes:**
  1. **Hash-indexed `O(1)` amortized** (`HashMap`, `LinkedHashMap`) — relies on hash distribution, power-of-2 masking, and Java 8 treeification to cap worst-case collisions.
  2. **Ordered `O(log n)`** (`TreeMap`, `TreeSet`) — Red-Black Tree for range queries (`subMap`, `floorEntry`) and deterministic sorting.
  3. **Concurrency & Immutability** — Fail-Fast (`modCount`) vs Weakly Consistent (`ConcurrentHashMap`) vs Snapshot (`CopyOnWriteArrayList`) vs compact null-hostile immutable factories (`List.of`, `Map.copyOf`).

---

## 2. How It Works (Internals)

### 2.1 `HashMap` Deep Dive (Java 8–21)

`HashMap` stores entries in a lazily allocated power-of-2 array: `transient Node<K,V>[] table` (default initial capacity `16`, default load factor `0.75`, resize `threshold = capacity * loadFactor`).

1. **Hash Perturbation & Bitmask Indexing:**
   ```java
   static final int hash(Object key) {
       int h;
       return (key == null) ? 0 : (h = key.hashCode()) ^ (h >>> 16);
   }
   // Bucket index:
   int index = (n - 1) & hash; // n is always a power of 2
   ```
   - **Why `^ (h >>> 16)`?** Because `(n - 1) & hash` only inspects the low bits when `table` is small. XORing the upper 16 bits into the lower 16 bits spreads entropy from high bits (e.g., `Float`, sequential prefixes) cheaply with one shift and one XOR.
   - **Why power-of-2 capacity?** `(n - 1) & hash` replaces integer division (`%`) with a single-cycle bitwise AND. Any requested capacity is rounded up via `tableSizeFor(cap)`.
2. **Load Factor `0.75`:** Balances space vs collision probability. Under well-distributed hashes, bucket chain lengths follow a Poisson distribution ($\lambda \approx 0.5$); the probability of a single bucket reaching length 8 is $< 6 \times 10^{-8}$.
3. **Resize & High-Bit Split Rehash (No Hash Recomputation):**
   - When `size > threshold`, `resize()` doubles `table` (`newCap = oldCap << 1`).
   - Because `oldCap` is a power of 2 (e.g., `16 = 0b10000`), every entry's new bucket depends on **exactly one bit** — `(e.hash & oldCap)`:
     - Bit is `0` → stays at `oldIndex` (`loHead`/`loTail` chain).
     - Bit is `1` → moves to `oldIndex + oldCap` (`hiHead`/`hiTail` chain).
   - Java 8+ appends to the tail during resize (preserving bucket order), eliminating the infamous Java 7 infinite-loop linked-list cycle under accidental concurrent writes *(though `HashMap` remains strictly NOT thread-safe)*.
4. **Java 8 Treeification (Hash-Flooding DoS Protection):**
   - `TREEIFY_THRESHOLD = 8`: When a bucket's linked list exceeds 8 nodes (on inserting the 9th), `treeifyBin()` runs.
   - `MIN_TREEIFY_CAPACITY = 64`: If `table.length < 64`, `HashMap` **resizes instead of treeifying** — widening the table is cheaper than building trees.
   - `UNTREEIFY_THRESHOLD = 6`: During resize/removal, a tree shrinks back to a linked list at 6 nodes. The hysteresis gap (`8` vs `6`) prevents thrashing at the boundary.
   - Worst-case lookup drops from `O(n)` to `O(log n)` using a Red-Black Tree (`TreeNode<K,V>`). If colliding keys don't implement `Comparable`, tie-breaking falls back to `System.identityHashCode()`.

```text
  HashMap table[] (n = 64, mask = n - 1 = 0x3F)
  ┌───┐
  │ 0 │──► null
  ├───┤
  │ 1 │──► [Node: k1|v1|h1] ──► [Node: k2|v2|h2] ──► null     (Linked List, len <= 8)
  ├───┤
  │ 2 │──► [TreeNode (Black): k5]                             (Red-Black Tree, len > 8
  │   │       ├── left:  [TreeNode (Red): k3]                  && table.length >= 64)
  │   │       └── right: [TreeNode (Red): k9]
  └───┘

  Resize (oldCap = 16 -> newCap = 32) — High-Bit Split (zero hashCode() calls):
  Bucket i:  [h=0x03] -> [h=0x13] -> [h=0x23] -> [h=0x33]
                │           │           │           │
     (h & 16)==0│           │(h & 16)!=0│(h & 16)==0│(h & 16)!=0
                ▼           │           ▼           │
  new[i]:     [0x03] ───────┴──►      [0x23]        │
  new[i+16]:              [0x13] ───────────────────┴──► [0x33]
```

### 2.2 `LinkedHashMap`: Insertion-Order vs Access-Order (LRU)

`LinkedHashMap` extends `HashMap` by upgrading `Node<K,V>` to `Entry<K,V>` with two extra references (`before`, `after`), threading a **doubly-linked list across all hash buckets**.

- **`accessOrder = false` (default):** Preserves insertion order. Updating an existing key's value does *not* change its position.
- **`accessOrder = true`:** Every `get`, `put`, `compute`, or `merge` invokes `afterNodeAccess()`, unlinking the node and moving it to `tail` (Most Recently Used). `head` is always the **Least Recently Used (LRU)** entry.
- **`removeEldestEntry(Map.Entry<K,V> eldest)`:** Hook called by `afterNodeInsertion()` after every `put`. Returning `size() > maxCapacity` evicts `head` in `O(1)`.

```text
  LinkedHashMap (accessOrder = true) — Hash Table + Doubly-Linked Access Chain
  table[]
  ┌───┐      ┌──────────────────────┐        ┌──────────────────────┐
  │ 1 │─────►│ Entry A (OrderId-101)│        │ Entry C (OrderId-309)│
  ├───┤      │ hash | next=null     │        │ hash | next=null     │
  │ 4 │──────────────────────────────┼───────►│                      │
  ├───┤      │ before=null          │        │ before=B  after=null │◄── tail (MRU)
  │ 7 │──┐   │ after=B              │        └──────────────────────┘
  └───┘  │   └──────────┬───────────┘                   ▲
         │              │ after                         │ after
         │   head (LRU) ▼                               │
         │   ┌──────────────────────┐                   │
         └──►│ Entry B (OrderId-204)│───────────────────┘
             │ before=A   after=C   │  (get(A) relinks A after C -> B becomes head/LRU)
             └──────────────────────┘
```

### 2.3 `TreeMap` & `TreeSet` (Red-Black Tree)

- Backed by a **Red-Black Tree** (self-balancing BST, max height $\le 2\log_2(n+1)$) giving guaranteed `O(log n)` for `get`, `put`, `remove`, plus `NavigableMap` range operations (`floorEntry`, `ceilingEntry`, `subMap`).
- `TreeSet<E>` is a thin wrapper over `TreeMap<E, Object>` using a single static `PRESENT` sentinel value.
- Keys must implement `Comparable<K>` or the map must receive a `Comparator<? super K>`. Natural ordering rejects `null` keys with `NullPointerException`.
- **Consistency with `equals`:** `TreeMap` / `TreeSet` decide equality strictly via `compare(k1, k2) == 0`, ignoring `equals()`. Example: `new BigDecimal("1.0").equals(new BigDecimal("1.00"))` is `false` (scale differs), but `compareTo()` returns `0`. A `HashSet` stores both; a `TreeSet` treats `"1.00"` as a duplicate and drops it.

### 2.4 `equals()` & `hashCode()` Contract & Mutable Key Corruption

- **Contract:** `equals()` must be *reflexive*, *symmetric*, *transitive*, *consistent*, and return `false` for `null`. If `a.equals(b)` is `true`, then `a.hashCode() == b.hashCode()` **must** hold (the converse is not required — hash collisions are legal).
- **Mutable Map Key Bug:** If a field used inside `hashCode()` mutates after `map.put(key, order)`:
  1. The entry remains physically parked in `table[oldHash & (n - 1)]`.
  2. `map.get(key)` computes `newHash`, probes `table[newHash & (n - 1)]`, and returns `null` (**phantom miss**).
  3. `map.remove(key)` also misses, **leaking the entry permanently** until the entire map is garbage-collected (only `entrySet()` iteration still finds it).
  - **Rule:** Map keys must be **deeply immutable** (prefer `record`, `String`, `UUID`, or `final` value objects).

### 2.5 List & Queue Internals (`ArrayList` vs `LinkedList` vs `ArrayDeque`)

- **`ArrayList`:** Contiguous `Object[] elementData`. Grows by `1.5x` (`oldCap + (oldCap >> 1)`) via `Arrays.copyOf` (`System.arraycopy` JVM intrinsic). `O(1)` random access, `O(1)` amortized append, `O(n)` middle insert/delete — yet often beats `LinkedList` even on small-to-medium shifts due to cache-line locality and vectorized `arraycopy`.
- **`LinkedList`:** Doubly-linked `Node<E>` (`item`, `next`, `prev` + object header = 24 bytes on 64-bit CompressedOops, 32+ without). Every `add()` allocates a node (Young Gen churn); traversal chases scattered heap pointers (L1/L2 cache misses). Almost never the right choice in modern Java.
- **`ArrayDeque`:** Resizable power-of-2 **circular ring buffer** (`Object[] elements`, `head`, `tail` indices advanced via `(i - 1) & (len - 1)`). Zero per-element wrapper allocation, `O(1)` amortized at both ends, null-hostile. Always prefer over legacy synchronized `Stack` and `LinkedList` for stacks (LIFO) and queues (FIFO).

### 2.6 Iterators & Immutability

- **Fail-Fast Iterators** (`ArrayList`, `HashMap`, `TreeMap`): Collection tracks structural modifications in `int modCount`. Iterator captures `expectedModCount = modCount` on creation; every `next()`/`remove()` checks `modCount != expectedModCount` and throws `ConcurrentModificationException`. **Best-effort bug detector only** — `modCount` is non-volatile and provides zero thread-safety.
- **Weakly Consistent / Fail-Safe Iterators:**
  - `ConcurrentHashMap`: **Weakly consistent** — never throws `CME`, reflects state at or after iterator creation, tolerates concurrent writes without locking the whole table.
  - `CopyOnWriteArrayList`: **Snapshot** — iterates over the immutable array reference captured at iterator creation. Zero lock contention on reads, but every write copies the entire backing array (`O(n)` write + GC churn — suitable only for tiny, read-mostly listener lists).
- **Unmodifiable Views vs Immutable Collections (Java 9+/10+):**
  - `Collections.unmodifiableList(src)` only wraps `src` in a read-only facade; mutating `src` still mutates the view! Permits `null`.
  - `List.of(...)`, `Set.of(...)`, `Map.of(...)` (Java 9) and `List.copyOf(...)`, `Map.copyOf(...)` (Java 10) return **truly unmodifiable**, **null-hostile** collections using compact field/flat-array classes (`ImmutableCollections.List12`, `MapN` with open addressing — no `HashMap.Node` objects). `List.copyOf(existingImmutable)` is a zero-copy no-op.

---

## 3. Practical Code / Config Example

Reusing the **Order & Payment Processing** domain in Java 21:

```java
import java.math.BigDecimal;
import java.time.Instant;
import java.util.*;

// 1. Immutable Map Key with explicit equals/hashCode + Comparable consistent with equals.
// (In new Java 21 code, a `record OrderId(String tenantId, String value)` auto-generates
//  the exact same final fields, equals, and hashCode — written out here to show the contract.)
public final class OrderId implements Comparable<OrderId> {
    private final String tenantId;
    private final String value;
    private final int cachedHash; // safe to cache ONLY because class & fields are immutable

    public OrderId(String tenantId, String value) {
        this.tenantId = Objects.requireNonNull(tenantId, "tenantId");
        this.value = Objects.requireNonNull(value, "value");
        this.cachedHash = 31 * tenantId.hashCode() + value.hashCode();
    }

    public String tenantId() { return tenantId; }
    public String value()    { return value; }

    @Override
    public boolean equals(Object o) {
        if (this == o) return true;
        // Exact class check (final class) preserves symmetry across hierarchies
        if (!(o instanceof OrderId other)) return false;
        return tenantId.equals(other.tenantId) && value.equals(other.value);
    }

    @Override
    public int hashCode() { return cachedHash; }

    @Override
    public int compareTo(OrderId other) {
        // Consistent with equals: compareTo == 0 iff equals() is true (safe for TreeMap/TreeSet)
        int cmp = this.tenantId.compareTo(other.tenantId);
        return (cmp != 0) ? cmp : this.value.compareTo(other.value);
    }
}

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
    }
}

public record OrderLine(String sku, int qty, Money unitPrice) {}

public sealed interface PaymentResult {
    record Approved(String txId, Instant settledAt) implements PaymentResult {}
    record Declined(String reasonCode, boolean retryable) implements PaymentResult {}
    record Pending(String gatewayRef) implements PaymentResult {}
}

public record Order(OrderId id, List<OrderLine> lines, PaymentResult paymentResult) {
    public Order {
        Objects.requireNonNull(id);
        // List.copyOf creates a truly immutable, null-hostile defensive copy (no-op if already immutable)
        lines = List.copyOf(lines);
    }
}

// 2. O(1) Bounded LRU OrderCache using LinkedHashMap (accessOrder = true)
public final class OrderCache {
    private final Map<OrderId, Order> lruMap;

    public OrderCache(int maxEntries) {
        // Pre-size for maxEntries + 1 at 0.75f load factor to prevent resize churn
        int initialCapacity = (int) Math.ceil((maxEntries + 1) / 0.75f) + 1;
        this.lruMap = new LinkedHashMap<>(initialCapacity, 0.75f, true) {
            @Override
            protected boolean removeEldestEntry(Map.Entry<OrderId, Order> eldest) {
                return size() > maxEntries; // O(1) eviction of LRU head
            }
        };
    }

    // NOTE: Even get() mutates LinkedHashMap pointers when accessOrder=true!
    // Must synchronize both reads and writes (in high-concurrency prod, use Caffeine instead).
    public synchronized Optional<Order> get(OrderId id) {
        return Optional.ofNullable(lruMap.get(id));
    }

    public synchronized void put(Order order) {
        lruMap.put(order.id(), order);
    }

    // 3. Java 19+ presized HashMap + ArrayDeque for retryable declined orders
    public static Map<OrderId, Order> indexById(Collection<Order> orders) {
        // HashMap.newHashMap(n) computes ceil(n / 0.75) internally — avoids surprise resize!
        Map<OrderId, Order> index = HashMap.newHashMap(orders.size());
        Deque<Order> retryQueue = new ArrayDeque<>(); // Ring buffer: faster than LinkedList

        for (Order order : orders) {
            index.put(order.id(), order);
            if (order.paymentResult() instanceof PaymentResult.Declined(var reason, boolean retryable) && retryable) {
                retryQueue.addLast(order);
            }
        }
        return Map.copyOf(index); // Compact, immutable snapshot
    }
}
```

---

## 4. Trade-offs & Comparisons

### Map Implementations

| Implementation | Backing Structure | Lookup / Put | Ordering | Null Keys | Thread Safety | Best Use Case |
|----------------|-------------------|--------------|----------|-----------|---------------|---------------|
| `HashMap` | Array + List / RB-Tree | `O(1)` avg / `O(log n)` worst | None | 1 `null` key | Not safe | Default single-threaded / local lookup |
| `LinkedHashMap` | `HashMap` + Doubly-Linked List | `O(1)` avg | Insertion or Access (LRU) | 1 `null` key | Not safe | Deterministic iteration, small bounded LRU |
| `TreeMap` | Red-Black Tree | `O(log n)` | Sorted (`Comparable`/`Comparator`) | No (natural order) | Not safe | Range queries (`subMap`, `floorEntry`) |
| `ConcurrentHashMap` | CAS + per-bin `synchronized` | `O(1)` avg / `O(log n)` worst | None | **No** (null-hostile) | Thread-safe (weakly consistent iterators) | High-concurrency shared in-memory state |
| `Map.of` / `Map.copyOf` | Flat open-addressed array (`MapN`) | `O(1)` avg | Unspecified (salted per JVM) | **No** (null-hostile) | Safe (immutable) | Config maps, DTO snapshots, read-only caches |

### List & Queue Implementations

| Implementation | Backing Structure | Random Access | Head Insert/Remove | Tail Append | Cache Locality | Best Use Case |
|----------------|-------------------|---------------|--------------------|-------------|----------------|---------------|
| `ArrayList` | Contiguous `Object[]` (1.5x growth) | `O(1)` | `O(n)` | `O(1)` amort. | Excellent | Default list (95%+ of use cases) |
| `ArrayDeque` | Circular `Object[]` (2x growth) | N/A | `O(1)` amort. | `O(1)` amort. | Excellent | Stacks (LIFO) & Queues (FIFO) |
| `LinkedList` | Doubly-linked `Node<E>` | `O(n)` | `O(1)` | `O(1)` | Poor (pointer chasing) | Almost none (only `ListIterator` splicing) |
| `CopyOnWriteArrayList` | Immutable `Object[]` replaced on write | `O(1)` | `O(n)` copy | `O(n)` copy | Excellent | Tiny, read-heavy event/listener registries |

### Unmodifiable Views vs Immutable Factories

| Factory | Backing Mutation Bleeds Through? | Structural Ops (`add`/`remove`) | `set()` Allowed? | `null` Elements |
|---------|----------------------------------|---------------------------------|------------------|-----------------|
| `Arrays.asList(a, b)` | Yes (backed by array) | `UnsupportedOperationException` | **Yes** | Allowed |
| `Collections.unmodifiableList(l)` | **Yes** (thin wrapper) | `UnsupportedOperationException` | No | Allowed |
| `List.of(a, b)` / `List.copyOf(l)` | **No** (truly immutable copy) | `UnsupportedOperationException` | No | **Throws `NPE`** |

---

## 5. ⚠️ Common Gotchas & Production Traps

> **⚠️ Gotcha: Mutable Map Keys Cause Silent Memory Leaks.**
> Mutating any field used in `hashCode()` after inserting a key into a `HashMap`/`HashSet` strands the entry in its original bucket. Lookups (`get`, `containsKey`) and `remove` hash to a different bucket and miss, leaving the entry unremovable until the map itself is GC'd. Always use immutable keys (`record`, `String`, `UUID`).

> **⚠️ Gotcha: `new HashMap<>(1000)` Still Resizes at 750.**
> The capacity constructor takes the raw bucket count, not expected element count (`1000` rounds to `1024`; `1024 * 0.75 = 768` triggers a full rehash before reaching 1000 elements). Use **`HashMap.newHashMap(1000)`** (Java 19+) or `Math.ceil(expected / 0.75)` to avoid allocation spikes and rehash pauses.

> **⚠️ Gotcha: `BigDecimal` in `TreeSet` / `TreeMap` Drops Distinct Scales.**
> `BigDecimal("1.0").equals(BigDecimal("1.00"))` is `false`, but `compareTo` returns `0`. Because `TreeSet`/`TreeMap` rely solely on `compareTo == 0`, `"1.00"` is silently treated as a duplicate — violating the `Set`/`Map` contract defined in terms of `equals()`. Normalize scales (`stripTrailingZeros()`) or wrap in a `Money` value object with explicit scale rules.

> **⚠️ Gotcha: `LinkedHashMap` with `accessOrder = true` Mutates on `get()`.**
> Unlike a regular `HashMap` (which is safe for concurrent reads once safely published), an access-ordered `LinkedHashMap` rewires `before`/`after` pointers on every `get()`. Unsynchronized concurrent reads will corrupt the linked list and can spin CPU cores at 100%. Wrap with explicit locking or use **Caffeine** (W-TinyLFU + striped ring buffers) in production.

> **⚠️ Gotcha: `List.of` / `Map.of` Are Null-Hostile Even on Lookups.**
> Calling `List.of("a", "b").contains(null)` or `Map.of("k", "v").get(null)` throws `NullPointerException` — unlike `ArrayList` or `HashMap`, which return `false`/`null`. Similarly, `Collections.unmodifiableList(list)` does *not* protect against callers mutating the original `list` reference; use `List.copyOf(list)` for true defensive immutability.

> **⚠️ Gotcha: Fail-Fast `ConcurrentModificationException` Is Not Thread-Safety.**
> `modCount` is a plain non-volatile `int`. Under concurrent access, a thread may read stale `modCount`, skip `CME`, and silently observe corrupted state or lost updates. On a single thread, removing elements inside an enhanced `for`-each loop triggers `CME` — use `Iterator.remove()` or `collection.removeIf(...)`.

---

## 6. 🎯 Interview Tips & Senior Phrasing

> **🎯 Interview Tip: Explaining `HashMap` Internals (Java 8+)**
> *"In Java 8+, `HashMap` uses a lazily allocated power-of-2 `Node[]` table, perturbs hashes via `h ^ (h >>> 16)` so high bits influence low-bit masking `(n - 1) & hash`, and resizes at `0.75` load factor using a single high-bit check `(hash & oldCap)` without recomputing `hashCode()`. To mitigate hash-flooding DoS, buckets exceeding 8 nodes convert to a Red-Black Tree — but only once table capacity reaches 64, with hysteresis untreeifying at 6 — bounding worst-case lookups to `O(log n)`."*

> **🎯 Interview Tip: Why `LinkedList` Is Almost Never Used in Production**
> *"Even though `LinkedList` has `O(1)` head/tail operations on paper, every element allocates a 24+ byte `Node` wrapper scattered across the heap, destroying L1/L2 CPU cache locality and adding Young Gen GC pressure. For indexed lists I default to `ArrayList`; for stacks and queues I always use `ArrayDeque`, which gives `O(1)` amortized operations at both ends over a contiguous circular array."*

> **🎯 Interview Tip: LRU Cache Design Follow-Up**
> *"For a single-threaded or low-contention bounded LRU cache, `LinkedHashMap(cap, 0.75f, true)` with `removeEldestEntry` gives `O(1)` get/put/eviction. However, because `get()` mutates internal pointers, wrapping it in `synchronized` bottlenecks under multi-core load. For real production services, I'd use Caffeine — it combines W-TinyLFU eviction (better hit rates than pure LRU under scan workloads) with lock-free read buffers and bounded async maintenance."*

> **🎯 Interview Tip: Unmodifiable Views vs Immutable Collections**
> *"I distinguish between unmodifiable views (`Collections.unmodifiableList`), which still reflect mutations to the underlying list, and true defensive snapshots (`List.copyOf`, `Map.copyOf`). The Java 9+ immutable factories also have a much smaller memory footprint because they store entries in flat arrays instead of `HashMap.Node` objects — you just have to account for their null-hostility on `get`/`contains`."*
