# 01 — JVM Architecture, Memory Areas & Garbage Collection

> **Tracker ID:** J-02  
> **Prerequisites:** None (Foundation for J-03–J-07)  
> **Pinned Stack:** Java 21 LTS · OpenJDK HotSpot 21

---

## 1. Concept / Mental Model

Think of the HotSpot JVM as a **managed virtual operating system** inside a container process. It translates platform-independent bytecode into adaptive, profile-guided native machine code while managing both **on-heap managed memory** (governed by GC) and **off-heap native memory** (governed by the OS and cgroup limits).

For a production backend service, JVM engineering boils down to three invariants:
1. **Throughput vs. Latency vs. Footprint:** You can optimize two; the third pays the tax.
2. **Allocation is cheap; retention is expensive:** Bump-pointer TLAB allocation is ~5–10 CPU cycles; surviving into Old Gen triggers marking, barriers, and compaction.
3. **Heap is not RSS:** In Kubernetes, `Xmx` is only one slice of the container's Resident Set Size (RSS). Ignoring native memory causes silent `SIGKILL` (Exit Code 137) crashes.

---

## 2. How It Works (Internals)

### 2.1 ClassLoader Subsystem & Parent Delegation

Classes are loaded lazily on first active use through three phases:
1. **Loading:** Locates `.class` bytecode and creates a `java.lang.Class` mirror in Heap + class metadata (`InstanceKlass`) in Metaspace.
2. **Linking:**
   - *Verify:* Checks bytecode structural integrity, stack frame types, and access rules.
   - *Prepare:* Allocates static fields with zero/default values (`0`, `null`, `false`).
   - *Resolve:* Replaces symbolic references in the runtime constant pool with direct pointers (often deferred until first execution).
3. **Initialization:** Executes `<clinit>` (static initializers and static field assignments) under an internal class initialization lock.

**Parent Delegation Model:** A loader delegates upward before attempting to load a class itself, preventing core JDK spoofing (`java.lang.String`):
- **Bootstrap ClassLoader** (native C++, `null` in Java): `java.base`, core JDK modules.
- **Platform ClassLoader** (`PlatformClassLoader`, replaced `ExtClassLoader` in Java 9): non-core JDK modules (`java.sql`, `java.xml`).
- **Application ClassLoader** (`AppClassLoader`): application classpath / module path.
- *Intentional breaks:* Servlet containers (Tomcat loads app classes first), OSGi, and `ServiceLoader` (SPI) using `Thread.currentThread().getContextClassLoader()` (TCCL) so `java.sql.DriverManager` (Bootstrap) can load vendor JDBC drivers (App).

### 2.2 HotSpot Execution Engine & Tiered JIT

HotSpot executes bytecode via **Tiered Compilation** (default since Java 8):
- **Tier 0 (Interpreter):** Executes immediately, collects minimal profiling.
- **Tiers 1–3 (C1 / Client Compiler):** Fast native compilation with light-to-full profiling (branch frequencies, receiver types).
- **Tier 4 (C2 / Server Compiler):** Aggressive speculative optimization once method invocation or loop back-edge counters cross thresholds (`-XX:CompileThreshold`).

Key JIT mechanics every senior engineer should know:
- **OSR (On-Stack Replacement):** Compiles a hot loop *while it is still running* and swaps the interpreter stack frame to compiled code mid-execution.
- **Method Inlining:** The gateway optimization (`-XX:MaxInlineSize=35` bytes, `-XX:FreqInlineSize=325` bytes). Monomorphic (1 implementation) and bimorphic (2 implementations) call sites inline cleanly; megamorphic (3+) fall back to virtual dispatch (vtable/itable lookup).
- **Escape Analysis (C2):** Proves an object never escapes a method/thread, enabling:
  - *Scalar Replacement:* Eliminates heap allocation entirely by exploding fields (e.g., `Money`'s `amount` and `currency`) into CPU registers/stack slots.
  - *Lock Elision:* Removes `synchronized` monitors on thread-local objects (e.g., `StringBuffer` inside a method).
- **Deoptimization:** If a C2 speculation fails (e.g., a second `OrderProcessor` implementation loads at runtime, breaking monomorphic assumption), HotSpot triggers an **uncommon trap**, discards the compiled code, and falls back to the interpreter to re-profile.

### 2.3 Runtime Data Areas & Container Memory Budget

```text
+=============================================================================+
|                 CONTAINER CGROUP MEMORY LIMIT (e.g., 2 GiB)                 |
|  +-----------------------------------------------------------------------+  |
|  |                    JVM PROCESS RSS (~1.85 GiB)                        |  |
|  |                                                                       |  |
|  |  +-----------------------------+  +--------------------------------+  |  |
|  |  |      JAVA HEAP (-Xmx)       |  |     OFF-HEAP / NATIVE AREA     |  |  |
|  |  |  [Generational / Regions]   |  |  - Metaspace (Klass metadata)  |  |  |
|  |  |  +----------+------------+  |  |  - Code Cache (C1/C2 native)   |  |  |
|  |  |  | Young    | Old Gen    |  |  |  - Direct Buffers (NIO/Netty)  |  |  |
|  |  |  | Eden(TLAB| + Humongous|  |  |  - Thread Stacks (-Xss * N)    |  |  |
|  |  |  | S0 | S1  | Regions    |  |  |  - GC Structs (CardTable/RSet) |  |  |
|  |  |  +----------+------------+  |  |  - Native libs (glibc, zlib)   |  |  |
|  |  +-----------------------------+  +--------------------------------+  |  |
|  |                                                                       |  |
|  |  Per-Thread (Private): [PC Register] [JVM Stack: Frames -> Locals,    |  |
|  |                         Operand Stack, Constant Pool Ref] [Native Stk]|  |
|  +-----------------------------------------------------------------------+  |
|  OS Page Cache / Headroom (~150 MiB) — prevents cgroup OOMKiller (Exit 137) |
+=============================================================================+
```

- **Heap:** Shared across all threads. Threads allocate lock-free in private **TLABs (Thread-Local Allocation Buffers)** carved out of Eden using a bump-the-pointer increment.
- **Metaspace:** Native memory holding class metadata, constant pools, and method bytecode (replaced fixed-size PermGen in Java 8). Unbounded by default unless `-XX:MaxMetaspaceSize` is set.
- **Code Cache:** Native memory storing JIT-compiled machine code (segmented into non-nmethods, profiled nmethods, and non-profiled nmethods; default 240 MB with tiered compilation).
- **Direct / Off-Heap Memory:** Allocated via `ByteBuffer.allocateDirect` or Netty `PooledByteBufAllocator` to avoid double-copying across JNI/OS sockets. Capped by `-XX:MaxDirectMemorySize` (defaults to `-Xmx`).

### 2.4 GC Mechanics, Barriers & Safepoints

- **Reachability & GC Roots:** Live objects are traced from **GC Roots**: active thread stack locals/parameters, static fields, active `Thread` objects, JNI global references, and monitor locks. Unreachable cycles are collected trivially (no reference counting).
- **Algorithms:** Young Gen uses **Copying** (fast bump-pointer evacuation of few survivors; work scales with *live* data, not dead garbage). Old Gen uses **Mark-Sweep-Compact** (or concurrent evacuation) to eliminate fragmentation.
- **Tri-Color Marking:** Concurrent collectors classify objects as **White** (unvisited), **Grey** (visited, children pending), or **Black** (visited, children scanned). Because application mutator threads mutate object graphs during concurrent marking, collectors use **barriers** to preserve the tri-color invariant:
  - **Write Barriers (G1):** *Pre-write* SATB (Snapshot-At-The-Beginning) barrier logs overwritten references so live objects aren't missed; *post-write* barrier marks dirty 512-byte slices in the **Card Table**, updating per-region **Remembered Sets (RSets)** so Young GC doesn't scan the entire Old Gen for Old→Young pointers.
  - **Load Barriers (Generational ZGC):** Intercepts reference reads using **colored pointers** (metadata bits embedded in 64-bit pointers) to self-heal stale pointers after concurrent relocation without Stop-The-World (STW) compaction.
- **Safepoints & TTSP:** Many JVM operations (STW GC phases, heap dumps, deoptimization) require mutator threads to pause at a **Safepoint**. Since Java 10 (JEP 312), **Thread-Local Handshakes** allow stopping individual threads instead of a global STW when possible. However, **Time-To-Safepoint (TTSP)** spikes if one thread is stuck in a long counted `int` loop (HotSpot omits safepoint polls inside counted `int` loops unless strip-mined) or blocked on a memory-mapped file page fault.

```text
GC Root Scan (STW) --> Concurrent Mark (Tri-Color) --> Remark (STW) --> Evacuation/Relocation
     [TTSP]               Mutators run + Barriers         [TTSP]       G1: STW | ZGC: Concurrent
```

### 2.5 Modern Collectors in Java 21

- **G1GC (Default):** Splits heap into 1–32 MB uniform regions (Eden, Survivor, Old, Humongous). Tracks region liveness and collects the highest-garbage regions first ("Garbage-First") during **Mixed GCs** to meet `-XX:MaxGCPauseMillis` (default 200ms). Objects > 50% of a region size are **Humongous**, allocated directly in contiguous Old Gen regions.
- **Generational ZGC (`-XX:+UseZGC -XX:+ZGenerational`, JEP 439):** Separates Young and Old generations with colored pointers and load barriers. Achieves **sub-millisecond pauses (< 1ms)** regardless of heap size (from 1 GB to 16 TB), at the cost of ~5–10% throughput and slightly higher memory headroom.
- **Shenandoah (`-XX:+UseShenandoahGC`):** Concurrent evacuation using load-reference barriers (available in OpenJDK, not Oracle JDK). Low pause times; generational mode was still experimental in Java 21.
- **Parallel / Serial:** Throughput-maximizing STW collectors (Parallel for batch jobs; Serial for tiny single-vCPU containers).

### 2.6 Container Sizing & OOM Taxonomy

Java 21 is container-aware (reads cgroup v1/v2 CPU shares and memory limits). Never set `-Xmx` equal to the Kubernetes memory limit; use `-XX:MaxRAMPercentage=70.0` (or explicit `-Xms`/`-Xmx` leaving 25–35% for native memory) and verify native footprint with **Native Memory Tracking**:
```bash
# Enable at startup (low ~5% overhead for summary) and inspect live RSS breakdown
java -XX:NativeMemoryTracking=summary ...
jcmd <pid> VM.native_memory summary scale=MB
```

---

## 3. Practical Code / Config Example

### 3.1 Production Container Flags (Order Processing Microservice, 4 GiB K8s Pod)

```bash
# Profile A: Balanced Throughput & Latency (G1GC — Default for most Spring Boot APIs)
java \
  -XX:+UseG1GC \
  -XX:MaxRAMPercentage=70.0 \          # ~2.8 GiB heap; leaves ~1.2 GiB for Metaspace/Stacks/Direct/OS
  -XX:InitialRAMPercentage=70.0 \      # Matches max to avoid heap resize pauses
  -XX:+AlwaysPreTouch \                # Zeroes heap pages at startup -> avoids minor page faults under load
  -XX:MaxGCPauseMillis=100 \           # Target STW budget (G1 adapts Young Gen size to meet this)
  -XX:MaxMetaspaceSize=384m \          # Caps classloader leaks before kernel OOMKiller fires
  -XX:MaxDirectMemorySize=512m \       # Caps Netty/NIO off-heap buffers explicitly
  -XX:+ExitOnOutOfMemoryError \        # Fail fast so K8s restarts a corrupted/wedged pod
  -XX:+HeapDumpOnOutOfMemoryError \
  -XX:HeapDumpPath=/var/log/dumps/ \
  -Xlog:gc*,safepoint:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
  -jar order-processor.jar

# Profile B: Ultra-Low Tail Latency p99.9 < 10ms (Generational ZGC on Java 21)
java \
  -XX:+UseZGC \
  -XX:+ZGenerational \                 # JEP 439: Generational mode cuts CPU & allocation-stall risk vs single-gen ZGC
  -XX:MaxRAMPercentage=65.0 \          # Extra headroom for concurrent relocation & multi-mapped/colored metadata
  -XX:+AlwaysPreTouch \
  -XX:SoftMaxHeapSize=2048m \          # Soft target; ZGC can burst to MaxRAMPercentage during traffic spikes
  -XX:+ExitOnOutOfMemoryError \
  -jar order-processor.jar
```

### 3.2 Memory Traps in the Order & Payment Domain (Java 21)

```java
import java.math.BigDecimal;
import java.nio.ByteBuffer;
import java.time.Instant;
import java.util.Currency;
import java.util.List;

// Shared Domain Model
public record OrderId(String value) {}
public record Money(BigDecimal amount, Currency currency) {}
public record OrderLine(String sku, int qty, Money unitPrice) {}
public record Order(OrderId id, List<OrderLine> lines) {}

public sealed interface PaymentResult
    permits PaymentResult.Approved, PaymentResult.Declined, PaymentResult.Pending {
  record Approved(String txId, Instant settledAt) implements PaymentResult {}
  record Declined(String reasonCode, boolean retryable) implements PaymentResult {}
  record Pending(String gatewayRef) implements PaymentResult {}
}

public interface OrderProcessor {
  PaymentResult process(Order order);
}

public final class DefaultOrderProcessor implements OrderProcessor {

  // TRAP 1: Humongous Allocation in G1GC.
  // With a 2 GiB heap, G1 region size is 1 MB -> any array > 512 KB is Humongous,
  // allocated directly in Old Gen contiguous regions, causing fragmentation & Full GC risk.
  public byte[] exportBatchUnsafe(List<Order> orders) {
    return new byte[2 * 1024 * 1024]; // 2 MB contiguous array -> 2 Humongous regions!
  }

  // TRAP 2: Unbounded Direct Memory allocation in a hot path.
  // DirectByteBuffer is tiny on-heap (few bytes), so Heap GC may not run frequently enough
  // to trigger its Cleaner/PhantomReference -> throws OutOfMemoryError: Direct buffer memory.
  public void sendToPaymentGatewayUnsafe(Order order, int payloadBytes) {
    ByteBuffer direct = ByteBuffer.allocateDirect(payloadBytes); // Never allocate per-request; pool via Netty/ByteBuffer pool!
    direct.put(order.id().value().getBytes());
  }

  // GOOD: Short-lived value objects like Money/OrderLine benefit from TLAB bump-pointer
  // allocation and C2 Escape Analysis (scalar replacement) when they do not escape the call.
  @Override
  public PaymentResult process(Order order) {
    BigDecimal total = BigDecimal.ZERO;
    for (OrderLine line : order.lines()) {
      total = total.add(line.unitPrice().amount().multiply(BigDecimal.valueOf(line.qty())));
    }
    if (total.signum() <= 0) {
      return new PaymentResult.Declined("INVALID_AMOUNT", false);
    }
    return new PaymentResult.Approved("TX-" + order.id().value(), Instant.now());
  }
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Java 21 Garbage Collectors

| Collector | Flag (Java 21) | Pause Target | Throughput | Footprint | Best Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **G1GC** *(Default)* | `-XX:+UseG1GC` | 10–200 ms (tunable) | High | Moderate (RSets) | General-purpose Spring Boot microservices (2–32 GB heap) |
| **Generational ZGC** | `-XX:+UseZGC -XX:+ZGenerational` | **< 1 ms** (O(1) w.r.t. heap) | Medium-High (~5–10% barrier tax) | Higher headroom | Latency-sensitive APIs, trading, large heaps (4 GB–16 TB) |
| **Shenandoah** | `-XX:+UseShenandoahGC` | 1–10 ms | Medium-High | Moderate | Low-latency on OpenJDK where ZGC isn't preferred |
| **Parallel GC** | `-XX:+UseParallelGC` | 100 ms–seconds (STW) | **Highest** | Lowest | Offline batch jobs (Spring Batch), ETL pipelines |
| **Serial GC** | `-XX:+UseSerialGC` | High (single-threaded) | Low | **Lowest** | Tiny containers (< 1 vCPU, < 256 MB heap), CLI tools |

### 4.2 ClassLoading Errors & OOM Taxonomy

| Failure / Error | Root Cause | First Diagnostic Action |
| :--- | :--- | :--- |
| `ClassNotFoundException` *(checked)* | Dynamic lookup (`Class.forName`, `loadClass`) failed at runtime. | Check classpath, module exports, or TCCL. |
| `NoClassDefFoundError` *(Error)* | Class existed at compile time, missing at runtime OR static initializer `<clinit>` threw an exception earlier. | Check logs for the *first* `ExceptionInInitializerError` or conflicting dependency versions. |
| `OOM: Java heap space` | Live set exceeds `-Xmx` (memory leak or undersized heap). | Analyze heap dump (MAT/VisualVM) Dominator Tree. |
| `OOM: GC overhead limit exceeded` | > 98% time in GC recovering < 2% heap (thrashing). | Check allocation rate & Old Gen promotion spikes. |
| `OOM: Metaspace` | Dynamic proxy/class generation leak (CGLIB/ByteBuddy/Groovy) without classloader unloading. | Set `-XX:MaxMetaspaceSize`, inspect `jcmd VM.classloader_stats`. |
| `OOM: Direct buffer memory` | Off-heap NIO/Netty `ByteBuf` not released (`ReferenceCountUtil.release`) or `-XX:MaxDirectMemorySize` too small. | Enable Netty leak detector (`-Dio.netty.leakDetection.level=PARANOID`). |
| `OOM: unable to create native thread` | OS `ulimit -u`, `pid_max`, or container memory exhausted by thread stacks (`N * -Xss`). | Inspect thread dump for unbounded `Executors.newCachedThreadPool()`; adopt Virtual Threads (Java 21). |
| **Exit Code 137 (SIGKILL)** | Linux cgroup OOMKiller killed JVM because total **RSS > pod limit** (no Java OOM, no heap dump). | Lower `-XX:MaxRAMPercentage`, run NMT (`VM.native_memory`) to find native/glibc leak. |

---

## 5. ⚠️ Common Gotchas & Production Traps

> **⚠️ Gotcha:** **Setting `-XX:MaxRAMPercentage=90` in Kubernetes guarantees Exit Code 137.**  
> Heap is only one component of RSS. Metaspace, Code Cache (240 MB), Thread Stacks (`500 threads × 1 MB = 500 MB`), Direct Buffers, and glibc arenas sit *outside* `-Xmx`. Keep heap at 65–75% of the container limit and always cap `MaxMetaspaceSize` and `MaxDirectMemorySize`.

> **⚠️ Gotcha:** **`-XX:+DisableExplicitGC` can cause `Direct buffer memory` OOMs.**  
> When `ByteBuffer.allocateDirect` hits `MaxDirectMemorySize`, `java.nio.Bits` invokes `System.gc()` as a last resort to process `Cleaner`/`PhantomReference` entries and free off-heap memory. Disabling explicit GC breaks this safety valve; use `-XX:+ExplicitGCInvokesConcurrent` instead.

> **⚠️ Gotcha:** **Humongous Object Fragmentation in G1GC.**  
> Allocating arrays > 50% of the G1 region size bypasses Eden and allocates contiguous Old Gen regions. High churn of 1–4 MB `byte[]` buffers (e.g., uncompressed JSON/PDF payloads) causes premature Mixed GCs or **Evacuation Failures (To-Space Exhausted)** triggering a multi-second Full GC. Fix by streaming/chunking or tuning `-XX:G1HeapRegionSize`.

> **⚠️ Gotcha:** **Code Cache Exhaustion silently kills throughput.**  
> If JIT Code Cache fills up (common with heavy dynamic proxies or reflection-generated accessors), HotSpot logs `CodeCache is full. Compiler has been disabled` and runs new hot paths in the **Interpreter** forever—causing a sudden 5–10× CPU spike with zero exceptions thrown.

> **⚠️ Gotcha:** **High TTSP (Time-To-Safepoint) disguised as "GC Pause".**  
> GC logs may show a 2ms GC pause, yet application latency spikes by 800ms. Enable `-Xlog:safepoint`—if `Reaching safepoint` is high, a thread is either stuck in a non-strip-mined counted loop or stalled on disk I/O via `MappedByteBuffer` / GC log writes on a congested volume.

---

## 6. 🎯 Interview Tips & Senior Phrasing

> **🎯 Interview Tip (Framing GC Tuning):**  
> *"I never start by tweaking 15 GC flags. First, I check GC logs (`-Xlog:gc*,safepoint`) to separate **allocation-rate pressure** from **live-set retention** and **TTSP stalls**. On Java 21, G1GC with proper container headroom (`MaxRAMPercentage=70%`, `AlwaysPreTouch`) handles 90% of microservices; I switch to **Generational ZGC** (`-XX:+UseZGC -XX:+ZGenerational`) when p99.9 tail latency must stay sub-millisecond and we can afford ~5–10% extra CPU/memory headroom."*

> **🎯 Interview Tip (Diagnosing Pod OOMKill / Exit 137):**  
> *"If Kubernetes reports `OOMKilled` (Exit 137) without a Java `OutOfMemoryError` or heap dump, the leak or over-allocation is **off-heap**—usually Direct Buffers (Netty `ByteBuf` leaks), unbounded thread stacks, Metaspace from dynamic proxies, or glibc malloc arena fragmentation. I diagnose it with Native Memory Tracking (`jcmd <pid> VM.native_memory baseline/diff`) rather than chasing a heap dump."*

> **🎯 Interview Tip (Explaining JIT & Escape Analysis):**  
> *"Modern HotSpot C2 makes clean, immutable value objects like Java 21 `record`s (`Money`, `OrderId`) nearly free on hot paths. Through **method inlining** and **Escape Analysis**, C2 performs **scalar replacement**—allocating fields directly in CPU registers—so we don't need to write ugly mutable object pools unless profiling proves high Old Gen promotion."*
