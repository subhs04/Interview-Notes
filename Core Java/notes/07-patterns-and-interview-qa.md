# 07 — Core Java & JVM Patterns, Debugging Scenarios & Interview Q&A

> **Tracker ID:** J-02 through J-07
> **Prerequisites:** 01–06 (and references J-01 Concurrency where relevant)
> **Pinned Stack:** Java 21 LTS · OpenJDK HotSpot 21

---

## 1. Concept / Mental Model

At Senior / Staff level, Core Java and JVM interviews are rarely about syntax—they test whether you can **connect a production symptom back to its runtime mechanism** and make defensible architectural trade-offs under latency, memory, and operational constraints.

Think of a Java 21 backend service (`OrderService`) as five interlocking layers. Nearly every production incident—and every Staff-level interview question—sits at a boundary between them:

```text
  HTTP Request
       │
       ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. Proxy & AOP Layer       AuditProxy / CGLIB ──► Trap: self-invocation │
├─────────────────────────────────────────────────────────────────────────┤
│ 2. Execution & Streams     ForkJoinPool / VT  ──► Trap: commonPool I/O  │
├─────────────────────────────────────────────────────────────────────────┤
│ 3. Domain & Collections    OrderCache / ADT   ──► Trap: mutable keys    │
├─────────────────────────────────────────────────────────────────────────┤
│ 4. JVM Heap & Off-Heap     G1/ZGC · NMT · Direct ► Trap: Humongous / 137│
├─────────────────────────────────────────────────────────────────────────┤
│ 5. Diagnostics Layer       jcmd · JFR · MAT   ──► Triage without STW    │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. How It Works (Internals) — 5 Production Debugging Scenarios

### Scenario 1: Kubernetes Pod Killed with Exit Code 137 Despite `-Xmx` Below Container Limit

- **Problem:** Container memory limit is `2 GiB`, `-Xmx1400m` is configured, heap usage hovers at `900 MiB`, yet Kubernetes repeatedly OOMKills the pod (`Exit Code 137`).
- **Diagnostic Steps:**
  1. Confirm cgroup OOM via `kubectl describe pod` (`Reason: OOMKilled`, `Exit Code: 137`).
  2. Enable `-XX:NativeMemoryTracking=summary` and run `jcmd <pid> VM.native_memory baseline`, then `summary.diff` after load.
  3. Inspect `jcmd <pid> GC.heap_info`, `VM.metaspace`, and `jcmd <pid> Thread.print | grep -c "tid="` for thread count and Netty/NIO direct buffers.
- **Root Cause:** JVM Resident Set Size (RSS) is **not** just Heap. Unbounded `ByteBuffer.allocateDirect()` (Netty/gRPC), leaked dynamic classes in Metaspace, excessive platform threads (`~1 MiB` stack each), or glibc `malloc` arena fragmentation pushed total RSS over `2 GiB`:

```text
  Container cgroup memory.max (2048 MiB)
  ┌──────────────────┬───────────┬─────────┬──────────┬──────────┬────────┐
  │   Java Heap      │ Metaspace │ Direct  │ CodeCache│  Thread  │ Native │
  │   (-Xmx1400m)    │ (classes) │ Buffers │ (JIT)    │  Stacks  │ / glibc│
  └──────────────────┴───────────┴─────────┴──────────┴──────────┴────────┘
  ◄────────── Visible in JMX Heap ──────────►◄─── Invisible to Heap Metrics ───►
                                                 Total RSS > 2048 MiB -> SIGKILL (137)
```

- **Fix:** Cap heap at ~60–70% of container memory (`-XX:MaxRAMPercentage=65.0`), explicitly bound off-heap regions (`-XX:MaxMetaspaceSize=256m`, `-XX:MaxDirectMemorySize=256m`), fix direct buffer release (`ReferenceCountUtil.release`), and set `MALLOC_ARENA_MAX=2` if glibc arenas bloat RSS.
- **Interview Phrasing:** *"Exit 137 is a kernel cgroup kill, not a Java `OutOfMemoryError`. I enable NMT (`summary.diff`) to find which off-heap segment—Direct buffers, Metaspace, thread stacks, or native JNI/glibc arenas—pushed RSS past the container limit."*

### Scenario 2: Order Service p99 Latency Spikes to 2 Seconds Every 10 Minutes

- **Problem:** Steady-state p99 is `40 ms`, but every ~10 minutes latency spikes to `~2 s` across all endpoints simultaneously.
- **Diagnostic Steps:**
  1. Check GC logs (`-Xlog:gc*,safepoint:file=gc.log:time,uptime,level,tags`) for `Pause Full (G1 Compaction Pause)`, `To-space exhausted`, or high `TTSP` (Time To SafePoint).
  2. Capture a 15-minute JFR recording (`jcmd <pid> JFR.start settings=profile`) and inspect **GC Configuration / Humongous Allocations** and **Safepoints** in JMC.
- **Root Cause:** Two classic HotSpot culprits:
  1. **G1 Humongous Allocations:** Periodic batch job allocates `byte[]` / `OrderLine[]` > 50% of a G1 region (`-XX:G1HeapRegionSize`), placing objects straight into Old Gen, fragmenting regions, and triggering a fallback STW Full GC.
  2. **Safepoint TTSP Stall:** A C2-compiled counted `int` loop without a safepoint poll delays all other threads from reaching a safepoint (mitigated in Java 10+ via strip mining, but still seen with JNI critical sections like `GetPrimitiveArrayCritical` or memory-mapped file page faults).
- **Fix:** Stream large payloads instead of buffering whole arrays, increase `-XX:G1HeapRegionSize` if large arrays are unavoidable, or switch to **Generational ZGC** (`-XX:+UseZGC -XX:+ZGenerational`) for sub-millisecond pauses. For JNI/mmap TTSP stalls, avoid `MappedByteBuffer` on slow NFS/network volumes.
- **Interview Phrasing:** *"Periodic multi-second spikes across all endpoints scream STW pause—either G1 evacuation failure from humongous allocations or a TTSP safepoint stall. Unified GC + safepoint logs isolate which one in seconds."*

### Scenario 3: `OrderCache` `HashMap` Intermittently Misses Existing Orders & Leaks Memory

- **Problem:** Orders inserted into an in-memory `OrderCache` (`Map<OrderId, Order>`) randomly return `null` on lookup, while Old Gen grows monotonically until `OutOfMemoryError: Java heap space`.
- **Diagnostic Steps:**
  1. Capture heap dump (`jcmd <pid> GC.heap_dump /tmp/heap.hprof`) and open Eclipse MAT Dominator Tree -> `OrderCache` retains millions of `HashMap$Node` entries.
  2. Inspect `OrderId` class: `equals()`/`hashCode()` includes a mutable field (e.g., `status` or `shardTag`) mutated *after* `map.put(id, order)`.
- **Root Cause:** `HashMap` computes `hash(key)` once on `put()` to pick bucket index `(n - 1) & hash`. Mutating a field used by `hashCode()` changes the key's hash, so `get(key)` probes a **different bucket** and misses—while the original bucket still holds a strong reference, causing a silent memory leak.
- **Fix:** Make map keys strictly immutable (`record OrderId(String value)` with `final` fields), never include mutable state in `equals`/`hashCode`, and bound caches using Caffeine (size + TTL eviction) rather than raw `HashMap`.
- **Interview Phrasing:** *"Mutating a `HashMap` key after insertion orphans the entry in its original bucket—breaking lookups and creating an unreachable-by-API, reachable-by-GC memory leak. Keys must be deeply immutable value objects."*

### Scenario 4: `@Audited` / `@Transactional` Silently Stops Executing on an Internal Helper Method

- **Problem:** `orderProcessor.process(order)` logs audit events properly, but when `process()` calls `this.processRetry(order)` (also annotated `@Audited`), no audit record or transaction boundary is created.
- **Diagnostic Steps:**
  1. Check stack trace inside `processRetry()`—the caller frame is `DefaultOrderProcessor.process`, **not** `AuditProxy.invoke` or `CGLIB$$Enhancer`.
  2. Verify proxy type (`orderProcessor.getClass().getName()`).
- **Root Cause:** Both JDK Dynamic Proxies and CGLIB/ByteBuddy proxies wrap the target object externally. A call via `this.processRetry()` invokes the raw target method directly, bypassing the proxy interceptor chain entirely.
- **Fix:** Extract `processRetry()` into a separate collaborating bean (`RetryOrderProcessor`) injected via constructor (preferred—clean design), or use AspectJ compile-time/load-time weaving when self-invocation interception is mandatory.
- **Interview Phrasing:** *"Spring AOP and JDK/ByteBuddy proxies only intercept external calls crossing the proxy boundary. Internal `this.method()` calls bypass the proxy—refactoring the inner method into a collaborator bean is the cleanest fix."*

### Scenario 5: `parallelStream()` in a REST Endpoint Stalls Unrelated Requests

- **Problem:** Adding `.parallelStream()` to enrich `OrderLine` prices via a remote pricing client causes unrelated `CompletableFuture.supplyAsync()` endpoints to time out under moderate traffic.
- **Diagnostic Steps:**
  1. Take 3 thread dumps 5 seconds apart (`jcmd <pid> Thread.print`) and inspect `ForkJoinPool.commonPool-worker-*` threads.
  2. All common-pool workers are `RUNNABLE` or `WAITING` inside `HttpClient.send()` / socket read.
- **Root Cause:** `parallelStream()` and default `CompletableFuture.supplyAsync()` share the JVM-wide `ForkJoinPool.commonPool()` sized to `Runtime.getRuntime().availableProcessors() - 1`. Blocking I/O occupies every worker thread, starving every other caller in the JVM.
- **Fix:** Reserve `parallelStream()` strictly for **pure, CPU-bound, large-N** workloads. For blocking I/O in Java 21, use **Virtual Threads** (`Executors.newVirtualThreadPerTaskExecutor()`) or a bounded dedicated `ExecutorService`.
- **Interview Phrasing:** *"Never run blocking I/O inside `parallelStream()`. It saturates the shared JVM `ForkJoinPool.commonPool()`, causing blast-radius starvation across unrelated features. Use Virtual Threads or an isolated executor instead."*

---

## 3. Practical Code / Config Example

Below is a compilable Java 21 synthesis applying the core defensive patterns across the **Order & Payment Processing** domain:

```java
import java.lang.annotation.*;
import java.lang.reflect.*;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.*;
import java.util.concurrent.*;

// 1. Immutable Map Key (Record) — safe for HashMap/ConcurrentHashMap (fixes Scenario 3)
public record OrderId(String value) {
    public OrderId {
        Objects.requireNonNull(value, "OrderId must not be null");
        if (value.isBlank()) throw new IllegalArgumentException("OrderId cannot be blank");
    }
}

// 2. Value Object — normalize scale so equals/hashCode align with numeric value
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount);
        Objects.requireNonNull(currency);
        // Strip trailing zeros so Money(10.0) equals Money(10.00) in Sets/Maps
        amount = amount.stripTrailingZeros();
    }
}

public record OrderLine(String sku, int qty, Money unitPrice) {}

// 3. True Immutability — defensive copy breaks external mutable List references
public record Order(OrderId id, List<OrderLine> lines, Money total) {
    public Order {
        Objects.requireNonNull(id);
        Objects.requireNonNull(total);
        lines = List.copyOf(lines); // Unmodifiable snapshot; rejects nulls
    }
}

// 4. Sealed ADT + Exhaustive Java 21 Pattern Matching Switch (no default needed)
public sealed interface PaymentResult {
    record Approved(String txId, Instant settledAt) implements PaymentResult {}
    record Declined(String reasonCode, boolean retryable) implements PaymentResult {}
    record Pending(String gatewayRef) implements PaymentResult {}
}

@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
@interface Audited {}

interface OrderProcessor {
    PaymentResult process(Order order);
}

// 5. Collaborator + Virtual Threads — avoids self-invocation & commonPool starvation
class DefaultOrderProcessor implements OrderProcessor {
    private final ExecutorService ioExecutor = Executors.newVirtualThreadPerTaskExecutor();
    private final Map<OrderId, Order> orderCache = new ConcurrentHashMap<>();

    @Override
    @Audited
    public PaymentResult process(Order order) {
        orderCache.putIfAbsent(order.id(), order);
        // Blocking I/O offloaded to Virtual Threads, NOT ForkJoinPool.commonPool()
        PaymentResult result = CompletableFuture
                .supplyAsync(() -> callPaymentGateway(order), ioExecutor)
                .join();

        // Exhaustive switch with guarded pattern (Java 21)
        return switch (result) {
            case PaymentResult.Approved a -> a;
            case PaymentResult.Declined d when d.retryable() -> new PaymentResult.Pending("RETRY-" + d.reasonCode());
            case PaymentResult.Declined d -> d;
            case PaymentResult.Pending p -> p;
        };
    }

    private PaymentResult callPaymentGateway(Order order) {
        return new PaymentResult.Approved("TX-" + order.id().value(), Instant.now());
    }
}

// 6. JDK Dynamic Proxy — intercepts interface calls annotated with @Audited
class AuditProxy implements InvocationHandler {
    private final OrderProcessor target;
    AuditProxy(OrderProcessor target) { this.target = target; }

    static OrderProcessor wrap(OrderProcessor target) {
        return (OrderProcessor) Proxy.newProxyInstance(
                OrderProcessor.class.getClassLoader(),
                new Class<?>[]{OrderProcessor.class},
                new AuditProxy(target));
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        Method impl = target.getClass().getMethod(method.getName(), method.getParameterTypes());
        if (impl.isAnnotationPresent(Audited.class)) {
            System.out.println("[AUDIT] Invoking " + method.getName());
        }
        try {
            return method.invoke(target, args);
        } catch (InvocationTargetException e) {
            throw e.getCause(); // Unwrap so callers see real domain exceptions
        }
    }
}
```

**Production Container JVM Flags (Java 21, 2 GiB Kubernetes Pod):**

```bash
java \
  -XX:MaxRAMPercentage=65.0 \
  -XX:MaxMetaspaceSize=256m \
  -XX:MaxDirectMemorySize=256m \
  -XX:+UseZGC -XX:+ZGenerational \
  -XX:NativeMemoryTracking=summary \
  -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/var/dumps/ \
  -Xlog:gc*,safepoint:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=20M \
  -jar order-service.jar
```

---

## 4. Trade-offs & Comparisons — Quick Decision Cheatsheets

### 4.1 GC Collector Selection Matrix (Java 21)

| Collector | Pause Target | Throughput Overhead | Heap Sweet Spot | When to Choose |
| :--- | :--- | :--- | :--- | :--- |
| **G1 GC** *(Default)* | ~50–200 ms (`MaxGCPauseMillis`) | Low–Moderate | 4 GiB – 64 GiB | Balanced default for most Spring Boot microservices. |
| **Generational ZGC** (`-XX:+UseZGC -XX:+ZGenerational`) | **< 1 ms** (sub-ms, heap-size independent) | Moderate (load barriers + higher CPU/RAM headroom) | 8 GiB – multi-TB | Latency-critical APIs (payments, trading, strict p99 SLAs). |
| **Shenandoah** | < 1–10 ms | Moderate (load reference barriers) | 4 GiB – 100+ GiB | Low-pause alternative on OpenJDK distros (not in Oracle JDK). |
| **Parallel GC** | Seconds (STW) | **Lowest** (highest throughput) | Any | Offline batch jobs, ETL, CI builds where pauses don't matter. |

### 4.2 Collection Selection Matrix

| Collection | Underlying Structure | Lookup / Insert | Ordering / Concurrency | Primary Use Case |
| :--- | :--- | :--- | :--- | :--- |
| **`HashMap`** | Array + LinkedList / Red-Black Tree (`≥8`) | $O(1)$ avg / $O(\log n)$ tree | Unordered · Not thread-safe | Single-threaded lookup maps; immutable keys only. |
| **`LinkedHashMap`** | `HashMap` + doubly-linked list | $O(1)$ | Insertion or access order | Bounded LRU caches (`removeEldestEntry`), deterministic JSON. |
| **`TreeMap`** | Red-Black Tree | $O(\log n)$ | Sorted (`Comparable`/`Comparator`) | Range queries (`subMap`, `ceilingKey`), time-window indices. |
| **`ConcurrentHashMap`** | CAS + per-bin `synchronized` | $O(1)$ avg | Thread-safe · Weakly consistent iterator | Shared in-memory caches/registries (`computeIfAbsent`). |
| **`ArrayList`** | Contiguous `Object[]` | $O(1)$ get / $O(1)$ amort. append | Indexed · Cache-friendly | Default list for 95% of use cases (beats `LinkedList` on CPU cache). |
| **`ArrayDeque`** | Circular `Object[]` | $O(1)$ both ends | FIFO Queue / LIFO Stack | Replaces legacy `Stack` and `LinkedList` for queues/deques. |
| **`List.of()` / `List.copyOf()`** | Compact immutable array | $O(1)$ | Unmodifiable · Rejects `null` | DTOs, Records, defensive copies, thread-safe read-only snapshots. |

### 4.3 Proxy & Metaprogramming Matrix

| Mechanism | How It Works | Limitations | Runtime Overhead | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **JDK Dynamic Proxy** | Generates bytecode implementing interfaces at runtime | Interfaces only; misses self-invocation | Low (uses `MethodHandle` internals in JDK 18+) | Clean interface-driven services (`OrderProcessor`), RPC stubs. |
| **CGLIB / ByteBuddy** | Generates subclass bytecode at runtime | Cannot proxy `final` classes/methods; misses self-invocation | Low–Moderate (class generation + Metaspace) | Spring Boot default (`proxyTargetClass=true`), Mockito, Hibernate lazy proxies. |
| **APT / Compile-Time / Spring AOT** | Generates Java source/bytecode at build time | No dynamic runtime rewiring; slower builds | **Zero reflection** (fast startup, GraalVM-ready) | MapStruct, Lombok, Dagger, Spring Boot 3 AOT / Native Image. |

### 4.4 Production Diagnostic Triage Matrix

| Production Symptom | First `jcmd` / JFR Command | Likely Root Cause |
| :--- | :--- | :--- |
| **Pod OOMKilled (Exit 137)** | `jcmd <pid> VM.native_memory summary.diff` | Off-heap leak: Direct buffers, Metaspace, thread stacks, glibc arenas. |
| **Heap Growing / `OOM: Java heap space`** | `jcmd <pid> GC.heap_dump /tmp/heap.hprof` -> MAT | Unbounded cache, static collection, listener leak, mutable map key. |
| **High CPU (90–100%)** | `jcmd <pid> JFR.start duration=60s settings=profile` | Hot loop, regex backtracking, excessive GC thrashing, spin-lock. |
| **Threads Hung / Deadlocked** | `jcmd <pid> Thread.print` (3x, 5s apart) | Lock ordering deadlock, DB pool exhaustion, `commonPool` starvation. |
| **Virtual Thread Stalls (Java 21)** | `jcmd <pid> Thread.dump_to_file -format=json` + `-Djdk.tracePinnedThreads=full` | Carrier thread pinning inside `synchronized` block doing blocking I/O. |
| **Periodic p99 Latency Spikes** | Unified GC log (`-Xlog:gc*,safepoint`) | G1 Humongous allocations -> Full GC, or TTSP safepoint stall. |

---

## 5. ⚠️ Common Gotchas & Production Traps

> **⚠️ Gotcha:** **`BigDecimal.equals()` checks scale, `compareTo()` checks value.** `new BigDecimal("10.0").equals(new BigDecimal("10.00"))` is `false`! If `Money` is used in a `Set` or as a `Map` key without `.stripTrailingZeros()`, logically equal prices will silently diverge.

> **⚠️ Gotcha:** **Records are only shallowly immutable.** `record Order(OrderId id, List<OrderLine> lines)` does **not** copy `lines`. If a caller passes an `ArrayList` and mutates it later, your `Order` mutates silently. Always use `List.copyOf(lines)` in the compact constructor.

> **⚠️ Gotcha:** **`jmap -histo:live` and `GC.heap_dump` trigger a Full STW GC.** Never run a heap dump blindly on a latency-sensitive pod without draining traffic from the load balancer first—a 16 GiB heap dump can freeze the JVM for 10+ seconds and trigger cascading readiness-probe restarts.

> **⚠️ Gotcha:** **`Stream.toList()` vs `Collectors.toList()`.** Java 16+ `stream.toList()` returns an **unmodifiable** list (and allows `null`s, unlike `List.of()`), whereas `Collectors.toList()` currently returns a mutable `ArrayList` (though mutability is not guaranteed by spec). Mutating `stream.toList()` throws `UnsupportedOperationException`.

> **⚠️ Gotcha:** **Virtual Thread pinning in Java 21.** Blocking I/O inside a `synchronized` block pins the carrier platform thread (fixed in Java 24 via JEP 491, but active in Java 21). Replace `synchronized` around I/O or JDBC pools with `ReentrantLock`.

> **⚠️ Gotcha:** **Never deserialize untrusted bytes with `ObjectInputStream`.** Java Serialization bypasses constructors and executes gadget chains (`readObject`) before type casting—leading directly to Remote Code Execution (RCE). Use JSON/Protobuf or enforce `ObjectInputFilter`.

---

## 6. 🎯 Interview Tips & Senior Phrasing — Top 12 High-Frequency Q&A

**1. Why can a JVM container be OOMKilled when heap usage is well below `-Xmx`?**
Heap is only one slice of process RSS. Metaspace, JIT CodeCache, NIO/Netty Direct Buffers, thread stacks, and native glibc arenas live off-heap.
> **🎯 Interview Tip:** *"I size `-XX:MaxRAMPercentage` to ~65–70% of container memory, explicitly cap `MaxMetaspaceSize` and `MaxDirectMemorySize`, and use `jcmd VM.native_memory summary.diff` to pinpoint off-heap growth."*

**2. When would you migrate from G1 GC to Generational ZGC in Java 21?**
G1 targets ~50–200 ms pauses via region evacuation; Generational ZGC uses colored pointers and load barriers to relocate objects concurrently with **< 1 ms pauses** independent of heap size, at the cost of ~5–15% CPU/memory headroom.
> **🎯 Interview Tip:** *"G1 is my default for balanced microservices. I switch to Generational ZGC when p99 latency budgets are under 20 ms or heaps exceed 32 GiB where G1 evacuation pauses become unpredictable."*

**3. How does `HashMap` handle hash collisions in Java 8+, and what breaks it?**
Collisions chain in a linked list until a bucket reaches `TREEIFY_THRESHOLD = 8` **and** table capacity is `≥ MIN_TREEIFY_CAPACITY = 64` (otherwise it resizes first), converting the bin to a Red-Black Tree ($O(\log n)$).
> **🎯 Interview Tip:** *"Treeification protects against hash-flooding DoS, but mutating a key's `hashCode()` after insertion still breaks `HashMap` completely—orphaning the node in its old bucket and leaking memory."*

**4. How does `ConcurrentHashMap` achieve high concurrency in Java 8+?**
It dropped Java 7's `Segment` locks in favor of lock-free CAS for empty-bin insertion and fine-grained `synchronized` locking on the **first node of a single bucket** during collisions, with `volatile` reads and weakly consistent iterators.
> **⚠️ Gotcha:** Never call `map.computeIfAbsent(k, ...)` recursively on the same `ConcurrentHashMap`—it deadlocks or throws `IllegalStateException: Recursive update` if both keys hash to the same bin.

**5. Explain Generics Type Erasure and PECS (`? extends` vs `? super`).**
Generic type parameters are erased at compile time to their bounds (`Object` or upper bound) for backwards compatibility; the compiler inserts synthetic casts and bridge methods. **PECS**: **P**roducer `extends` (safe to read `T`), **C**onsumer `super` (safe to write `T`).
> **🎯 Interview Tip:** *"Because arrays are covariant and reified while generics are invariant and erased, mixing them (`new List<Order>[10]`) causes heap pollution—always prefer `List<List<Order>>`."*

**6. How do you guarantee true immutability in Java 21?**
Use `record` (implicitly `final` class + `final` fields), defensively copy mutable inputs (`List.copyOf()`, `Instant` instead of `Date`), and avoid leaking mutable references from getters.
> **🎯 Interview Tip:** *"Immutability eliminates defensive synchronization, makes objects safe as `Map` keys and across threads, and simplifies caching and event sourcing."*

**7. How do Compact Strings (Java 9+) and the String Pool work?**
Java 9 replaced `char[]` (2 bytes/char) with `byte[]` + a 1-byte `coder` flag (`LATIN1` vs `UTF16`), cutting String heap footprint by up to 50% for ASCII-heavy payloads. String literals live in the String Pool inside the Heap (since Java 7).
> **⚠️ Gotcha:** Calling `String.intern()` on high-cardinality dynamic IDs (like `OrderId` UUIDs) bloats the fixed-size StringTable and degrades lookup latency—intern only low-cardinality enums/constants.

**8. Why prefer Sealed Interfaces + Pattern Matching `switch` over classic OOP polymorphism for `PaymentResult`?**
A `sealed interface` defines a closed Algebraic Data Type (ADT) (`Approved | Declined | Pending`). Java 21 `switch` expressions enforce **compile-time exhaustiveness** without a `default` branch—adding a new subtype breaks compilation everywhere it must be handled.
> **🎯 Interview Tip:** *"Use classic polymorphism when you expect open-ended new types; use sealed ADTs + pattern matching when you have a closed set of states and want the compiler to enforce exhaustive handling."*

**9. How are Lambdas implemented under the hood, and why avoid `parallelStream()` in web apps?**
Unlike anonymous inner classes (which generate separate `.class` files), lambdas compile to `invokedynamic` instructions linked at runtime via `LambdaMetafactory`, avoiding classloading bloat and caching stateless instances.
> **🎯 Interview Tip:** *"Lambdas are cheap, but `parallelStream()` executes on the shared `ForkJoinPool.commonPool()`. Any blocking I/O inside a parallel stream starves unrelated async tasks across the whole JVM."*

**10. JDK Dynamic Proxy vs CGLIB/ByteBuddy—and how does Java 18+ Reflection (JEP 416) differ?**
JDK Dynamic Proxies require interfaces; CGLIB/ByteBuddy subclass concrete classes (so `final` methods/classes fail). Both miss `this.method()` self-invocation. JEP 416 reimplemented `java.lang.reflect` on top of `MethodHandle`s, removing legacy bytecode-generating inflation spin-ups.
> **🎯 Interview Tip:** *"For hot-path frameworks, prefer compile-time codegen (MapStruct, Spring AOT) over runtime reflection; when runtime proxying is needed, watch for self-invocation and unwrap `InvocationTargetException`."*

**11. Why are Exceptions expensive, and how does `try-with-resources` prevent lost exceptions?**
Constructing an exception calls `Throwable.fillInStackTrace()`, which walks the entire thread stack—making exceptions unsuitable for normal control flow. `try-with-resources` guarantees deterministic `AutoCloseable.close()` and attaches close failures as **suppressed exceptions** (`getSuppressed()`) instead of masking the primary exception.
> **⚠️ Gotcha:** In a pre-Java 7 `try/finally`, an exception thrown inside `finally` silently overwrites the original `try` exception.

**12. How do you distinguish Shallow Heap vs Retained Heap in MAT, and why is JFR safer than traditional profilers?**
**Shallow Heap** is the memory of the object itself; **Retained Heap** is the total memory that would be freed if that object were garbage-collected (Dominator Tree). **JFR** runs inside the JVM with <1% overhead and avoids **safepoint bias** (which skews thread-dump samplers toward safepoint locations rather than true hot instructions).
> **🎯 Interview Tip:** *"In production, I leave continuous JFR enabled (`settings=default`) for low-overhead CPU/allocation/lock telemetry, and only take a heap dump for MAT Retained Heap analysis after isolating the instance."*
