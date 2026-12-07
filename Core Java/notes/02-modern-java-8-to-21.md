# 02 — Modern Java (Java 8 → 17 → 21)

> **Tracker ID:** `J-03`  
> **Prerequisites:** None  
> **Pinned Stack:** Java 21 LTS · OpenJDK HotSpot 21

---

## 1. Concept / Mental Model

Modern Java evolved along two major axes between Java 8 and Java 21:
1. **Functional Composition (Java 8):** Moving from imperative, external iteration and boilerplate callbacks to declarative pipelines via **Lambdas**, **Streams**, and **`Optional`**.
2. **Data-Oriented Programming — DOP (Java 16–21):** Shifting from heavy OOP encapsulation (mutable classes + deep inheritance) toward **immutable data carriers (`record`)**, **closed type hierarchies (`sealed`)**, and **exhaustive behavioral dispatch (`switch` pattern matching)**.

For a senior backend engineer, modern Java is not just syntactic sugar—it directly impacts **bytecode footprint, heap allocation rates, thread-pool safety, and compile-time domain invariants**.

```text
  Traditional OOP (Mutable / Open)          Modern Java 21 DOP (Immutable / Closed)
  ────────────────────────────────          ───────────────────────────────────────
  interface PaymentResult {}                sealed interface PaymentResult
    ├── class ApprovedImpl                    permits Approved, Declined, Pending {}
    └── class DeclinedImpl                    ├── record Approved(txId, settledAt)
  (anyone can subclass; requires              ├── record Declined(reasonCode, retryable)
   visitor pattern or default branch)         └── record Pending(gatewayRef)
                                            + Exhaustive switch (compile-time safety)
```

---

## 2. How It Works (Internals)

### 2.1 Lambdas & Method References: `invokedynamic` vs. Anonymous Inner Classes
A `@FunctionalInterface` defines a Single Abstract Method (SAM)—`default`, `static`, and `java.lang.Object` methods (`equals`, `toString`) do not count toward the SAM limit.

Unlike anonymous inner classes (which force `javac` to emit a separate `Outer$1.class` file loaded at startup and allocate a new object on every invocation), lambdas compile to:
1. A private synthetic method in the enclosing class holding the lambda body.
2. An `invokedynamic` (`indy`) bytecode instruction pointing to `LambdaMetafactory.metafactory()` as its bootstrap method.

```text
  Compile Time (javac)                       Runtime (HotSpot JVM — first call only)
  ────────────────────                       ───────────────────────────────────────
  lambda body ──► private static             invokedynamic ──► LambdaMetafactory
                  lambda$process$0(...)                              │
                                                                     ▼
  call site   ──► invokedynamic [BSM]        Generates Hidden Class in Metaspace
                                             & links CallSite (cached for future calls)
                                                     │
                                     ┌───────────────┴───────────────┐
                                     ▼                               ▼
                            Stateless Lambda                 Capturing Lambda
                      (no external vars captured)      (captures effectively final vars)
                      Singleton cached on CallSite     Allocates new instance per call
                      ► Zero heap allocation/call      ► Holds copies of captured values
```

* **`this` Binding:** Inside a lambda, `this` refers to the **enclosing instance** (unlike an anonymous inner class where `this` is the inner class instance itself).
* **Effectively Final Capture:** Local variables live on the thread's stack frame and vanish when the method returns. A lambda may outlive that stack frame (e.g., passed to an executor), so the JVM **copies** captured local values into the synthetic lambda object. Requiring them to be `final` or *effectively final* prevents silent data divergence and race conditions between the stack variable and the heap copy.
* **Method References** (`Money::add`, `order::total`, `OrderLine::sku`, `ArrayList::new`) compile via the exact same `invokedynamic` mechanism, often skipping the synthetic bridge method when referencing an existing method directly.

### 2.2 Streams API Pipeline Internals
A Stream is **not a data structure**; it is a lazy computation pipeline composed of:
**Source (`Spliterator`) → Intermediate Operations (lazy `Sink` stages) → Terminal Operation (trigger).**

```text
  Source: List<Order>  ──►  filter(active)  ──►  map(Order::total)  ──►  findFirst()
                              [Stateless]          [Stateless]           [Short-Circuit]

  Execution (Loop Fusion — Vertical Traversal, NO intermediate Lists allocated):
    Order #1 ──► filter (false) ──► dropped immediately
    Order #2 ──► filter (true)  ──► map (Money) ──► findFirst() ──► DONE!
    Order #3..N ──► NEVER TOUCHED (Sink.cancellationRequested() == true)
```

* **Loop Fusion:** Stateless intermediate ops (`filter`, `map`, `flatMap`, `peek`) are fused into a single pass over the elements via chained `Sink` callbacks. No intermediate collections are materialized.
* **Stateful Barriers:** Stateful ops (`sorted`, `distinct`, `limit`/`skip` on parallel streams) act as **pipeline barriers**—`sorted()` must buffer all upstream elements into an array/buffer before forwarding the first element downstream.
* **Short-Circuiting:** Terminal ops (`findFirst`, `findAny`, `anyMatch`, `allMatch`, `noneMatch`) and `limit` signal upstream `Sink.cancellationRequested()`, terminating traversal early.
* **`Collectors` Highlights:**
  * `groupingBy(classifier, downstream)`: groups into `Map<K, List<V>>` (or custom downstream collector like `summingInt`, `mapping`).
  * `partitioningBy(predicate)`: specialized `Map<Boolean, List<V>>` that **always** initializes both `true` and `false` keys (even if empty).
  * `toMap(keyMapper, valueMapper, mergeFn)`: always supply the 3rd `mergeFn` arg if keys can collide; the 2-arg overload throws `IllegalStateException` on duplicate keys.
  * `teeing(collector1, collector2, merger)` (Java 12): feeds every element to **two** downstream collectors in a **single pass**, then combines both results (e.g., computing `min` + `max`, or `count` + `sum` without iterating twice).
* **`parallelStream()` Internals:** Uses `Spliterator.trySplit()` to divide work and submits tasks to the global **`ForkJoinPool.commonPool()`** (default size = `Runtime.getRuntime().availableProcessors() - 1`).

### 2.3 Data-Oriented Programming (Records, Sealed Types, Pattern Matching)
* **`record` (Java 16):** Implicitly `final` and implicitly extends `java.lang.Record` (hence cannot extend any class and cannot declare mutable instance fields—only `static` fields are permitted). `equals`, `hashCode`, and `toString` are synthesized via `invokedynamic` (`ObjectMethods.bootstrap`), keeping bytecode tiny. A **compact constructor** (`public Order { ... }`) runs validation/normalization *before* the compiler assigns component fields.
* **`sealed` Types (Java 17):** Restricts inheritance via `permits`. Every permitted direct subtype must live in the same module (or same package if unnamed module) and explicitly declare one of:
  * `final` (terminates hierarchy — records are implicitly `final`),
  * `sealed` (continues controlled hierarchy), or
  * `non-sealed` (re-opens that specific branch for arbitrary extension).
* **Pattern Matching for `switch` (Java 21):**
  * **Exhaustiveness:** Switching over a `sealed` hierarchy (or `enum`) without a `default` branch makes the compiler enforce full coverage. Adding a new permitted subtype breaks compilation everywhere it isn't handled.
  * **Record Deconstruction & Guards (`when`):** Destructures record components inline (`case Declined(var code, var retryable) when retryable -> ...`). Dominance rules require guarded patterns to precede unguarded patterns of the same type.
  * **`null` Handling:** `switch` now supports an explicit `case null -> ...` (or `case null, default -> ...`). Without `case null`, passing `null` still throws `NullPointerException` for backward compatibility.

### 2.4 Ergonomics & Java 21 Additions
* **`var` (Java 10):** Compile-time local variable type inference only (the bytecode retains the exact static type). Cannot be used for fields, method parameters, return types, or uninitialized/null locals.
* **Text Blocks (`"""`, Java 15):** Multi-line string literals that automatically strip *incidental* leading whitespace based on the leftmost position of the closing `"""` delimiter. Supports `\` (suppress newline) and `\s` (preserve trailing space).
* **Sequenced Collections (Java 21 — JEP 431):** Introduces `SequencedCollection`, `SequencedSet`, and `SequencedMap` directly into the existing Collections hierarchy (`List`, `Deque`, `LinkedHashSet`, `LinkedHashMap`, `SortedSet`, `SortedMap`), standardizing `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, `removeFirst()`, `removeLast()`, and `reversed()` (returns a **live reverse-ordered view** backed by the original collection—O(1), no copy).

---

## 3. Practical Code / Config Example

```java
import java.math.BigDecimal;
import java.time.Instant;
import java.util.*;
import java.util.stream.Collectors;

// 1. Records: Immutable Value Objects + Compact Constructor Defensive Copying
public record OrderId(UUID value) {
    public OrderId { Objects.requireNonNull(value, "orderId required"); }
}

public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount required");
        Objects.requireNonNull(currency, "currency required");
        if (amount.signum() < 0) throw new IllegalArgumentException("Negative money: " + amount);
    }
    public Money add(Money other) {
        if (!currency.equals(other.currency)) throw new IllegalArgumentException("Currency mismatch");
        return new Money(amount.add(other.amount), currency);
    }
    public static Money zero(Currency c) { return new Money(BigDecimal.ZERO, c); }
}

public record OrderLine(String sku, int qty, Money unitPrice) {
    public OrderLine {
        if (qty <= 0) throw new IllegalArgumentException("qty must be > 0");
    }
    public Money lineTotal() {
        return new Money(unitPrice.amount().multiply(BigDecimal.valueOf(qty)), unitPrice.currency());
    }
}

public record Order(OrderId id, List<OrderLine> lines, PaymentResult paymentResult) {
    // Compact constructor: List.copyOf prevents caller from mutating internal list later
    public Order {
        Objects.requireNonNull(id, "id required");
        lines = List.copyOf(Objects.requireNonNull(lines, "lines required"));
    }
    public Money total(Currency currency) {
        return lines.stream().map(OrderLine::lineTotal)
                    .reduce(Money.zero(currency), Money::add);
    }
}

// 2. Sealed Interface ADT (Closed Hierarchy — no external subclasses allowed)
public sealed interface PaymentResult
        permits PaymentResult.Approved, PaymentResult.Declined, PaymentResult.Pending {
    record Approved(String txId, Instant settledAt) implements PaymentResult {}
    record Declined(String reasonCode, boolean retryable) implements PaymentResult {}
    record Pending(String gatewayRef) implements PaymentResult {}
}

public class OrderReportingService {

    // 3. Java 21 Exhaustive Switch + Record Deconstruction + Guarded `when` + `case null`
    public String classifyAction(PaymentResult result) {
        return switch (result) {
            case null -> "MISSING_PAYMENT_STATE";
            case PaymentResult.Approved(var txId, var settledAt) ->
                    "FULFILL:" + txId + "@" + settledAt;
            case PaymentResult.Declined(var code, var retryable) when retryable ->
                    "RETRY_BACKOFF:" + code;
            case PaymentResult.Declined(var code, var retryable) ->
                    "FAIL_PERMANENT:" + code;
            case PaymentResult.Pending(var ref) -> "POLL_GATEWAY:" + ref;
            // No `default` needed! Adding a 4th permitted subtype breaks compilation here.
        };
    }

    // 4. Streams + Collectors.teeing (single-pass dual aggregation) + SequencedCollection
    public record BatchSummary(long approvedCount, BigDecimal approvedVolume, OrderId latestOrderId) {}

    public BatchSummary summarizeBatch(SequencedCollection<Order> orders, Currency currency) {
        // SequencedCollection (Java 21): uniform O(1) getLast() without size()-1 boilerplate
        Optional<OrderId> latestId = orders.isEmpty() ? Optional.empty() : Optional.of(orders.getLast().id());

        return orders.stream()
                .filter(o -> o.paymentResult() instanceof PaymentResult.Approved)
                .collect(Collectors.teeing(
                        Collectors.counting(),
                        Collectors.mapping(o -> o.total(currency).amount(),
                                Collectors.reducing(BigDecimal.ZERO, BigDecimal::add)),
                        (count, volume) -> new BatchSummary(
                                count,
                                volume,
                                // Lazy fallback: supplier runs ONLY if Optional is empty
                                latestId.orElseGet(() -> new OrderId(UUID.randomUUID()))
                        )
                ));
    }

    // 5. Grouping + Duplicate-safe toMap + Text Block SQL
    public Map<String, Integer> totalQtyBySku(List<Order> orders) {
        return orders.stream()
                .flatMap(o -> o.lines().stream())
                .collect(Collectors.toMap(
                        OrderLine::sku,
                        OrderLine::qty,
                        Integer::sum // Merge function prevents IllegalStateException on duplicate SKUs
                ));
    }

    public static final String AUDIT_SQL = """
            SELECT order_id, status, settled_at
            FROM payment_audit
            WHERE settled_at >= :cutoff
            ORDER BY settled_at DESC
            """;
}
```

---

## 4. Trade-offs & Comparisons

### Lambda vs. Anonymous Inner Class
| Dimension | Lambda (`invokedynamic`) | Anonymous Inner Class |
|---|---|---|
| **Bytecode / Disk** | No extra `.class` file; synthetic method in enclosing class | Emits `Enclosing$1.class` per usage |
| **Allocation** | Stateless lambda = cached singleton (0 alloc/call); capturing = 1 alloc/call | Always allocates a new instance per call |
| **`this` Reference** | Refers to enclosing class instance | Refers to the anonymous class instance |
| **Capabilities** | `@FunctionalInterface` (1 SAM) only; no mutable instance fields | Can implement multi-method interfaces, extend abstract classes, hold state |

### `Optional.orElse()` vs. `Optional.orElseGet()`
| Dimension | `opt.orElse(computeDefault())` | `opt.orElseGet(() -> computeDefault())` |
|---|---|---|
| **Evaluation** | **Eager** — argument is ALWAYS evaluated, even if `Optional` is present | **Lazy** — `Supplier` runs ONLY when `Optional` is empty |
| **When to Use** | Pre-computed constants / literals (`"UNKNOWN"`, `Money.zero(USD)`) | DB/HTTP calls, object allocation, logging, or any side-effecting logic |

### `record` vs. Traditional `class` (or Lombok `@Value`)
| Dimension | Java `record` | Traditional `class` / Lombok `@Value` |
|---|---|---|
| **Inheritance** | Implicitly `final`, extends `java.lang.Record` (cannot extend classes) | Can extend classes, be subclassed/proxied (e.g., JPA entities) |
| **Immutability** | Shallowly immutable by default (must defensively copy mutable fields) | Flexible (mutable or immutable) |
| **JPA / Hibernate** | **Not valid as `@Entity`** (JPA requires no-arg ctor + mutable proxies); ideal for **DTOs & Projections** | Required for `@Entity` classes |
| **Pattern Matching** | Supports native record deconstruction patterns in `switch`/`instanceof` | No native deconstruction |

---

## 5. ⚠️ Common Gotchas & Production Traps

> **⚠️ Gotcha: `parallelStream()` Starves `ForkJoinPool.commonPool()` in Web Apps**  
> `parallelStream()` executes on the JVM-wide `ForkJoinPool.commonPool()` (shared with `CompletableFuture.supplyAsync()`). Running blocking I/O (HTTP, JDBC) inside a `parallelStream()` blocks all worker threads across the entire microservice, causing cascading latency spikes and deadlocks. Even for CPU-bound work, `parallelStream()` is slower than a sequential loop for small collections (< ~10,000 elements) or poorly splittable sources (`LinkedList`, `Stream.iterate`).

> **⚠️ Gotcha: `Optional.orElse(dbLookup())` Fires Unnecessary DB Calls on Cache Hits**  
> Because Java evaluates method arguments eagerly before invoking `orElse()`, writing `cache.find(id).orElse(repo.loadFromDb(id))` hits the database on **100% of cache hits**. Always use `orElseGet(() -> repo.loadFromDb(id))` for anything non-trivial.

> **⚠️ Gotcha: `Optional` Anti-Patterns (Entities, Parameters, DTOs)**  
> `Optional` was designed **exclusively as a method return type** to signal "no result". Never use `Optional` as: (1) a JPA entity field (`Optional` is not `Serializable` and breaks Hibernate dirty-checking/memory layout), (2) a method parameter (callers can still pass `null`, creating a tri-state bug), or (3) a wrapper around collections (`Optional<List<Order>>` — return `List.of()` instead).

> **⚠️ Gotcha: Records Are Only *Shallowly* Immutable**  
> A `record Order(OrderId id, List<OrderLine> lines)` only makes the `lines` *reference* `final`. If a caller passes a mutable `ArrayList` and later calls `list.add(...)`, your `Order` silently mutates. Always defensively copy mutable components in the compact constructor via `List.copyOf(lines)` / `Map.copyOf(...)`.

> **⚠️ Gotcha: Adding `default:` to a Sealed `switch` Kills Exhaustiveness Safety**  
> If you add `default -> ...` to a `switch` over a `sealed` interface, adding a new permitted subtype (`PaymentResult.Reversed`) later will **silently fall into `default`** at runtime instead of failing at compile time. Omit `default` so the compiler forces every call site to handle new states.

> **⚠️ Gotcha: `var` with Diamond Operator (`<>`) Infers `Object`**  
> `var orders = new ArrayList<>();` compiles without error as `ArrayList<Object>`, defeating type safety. Either specify the type argument on the RHS (`new ArrayList<Order>()`) or declare the explicit interface type on the LHS. Also avoid `var` when the RHS is an opaque method call (`var res = service.process(req);`) where readers lose type visibility in PR reviews.

---

## 6. 🎯 Interview Tips & Senior Phrasing

> **🎯 Interview Tip: Explaining Why Lambdas Beat Anonymous Inner Classes**  
> *"Lambdas aren't just syntactic sugar for anonymous inner classes—they compile to `invokedynamic` backed by `LambdaMetafactory`. That eliminates thousands of generated `.class` files on disk, defers class linkage until first use, and caches non-capturing lambdas as singletons on the `CallSite`, giving zero per-call heap allocation."*

> **🎯 Interview Tip: Answering "When Would You Use `parallelStream()`?"**  
> *"Almost never in a Spring Boot / microservice request path. `parallelStream()` shares the global `ForkJoinPool.commonPool()`, so any blocking I/O or slow task starves unrelated `CompletableFuture`s and other requests. I only consider parallel streams for pure, CPU-intensive batch workloads over large, cheaply splittable structures like arrays or `ArrayList`s—and even then, I isolate them inside a dedicated `ForkJoinPool` or use Virtual Threads for I/O concurrency."*

> **🎯 Interview Tip: Pitching Java 21 DOP (`record` + `sealed` + `switch`)**  
> *"Combining `sealed` interfaces with `record`s gives Java true Algebraic Data Types. In domain modeling—like modeling `PaymentResult` as `Approved | Declined | Pending`—we eliminate illegal states and replace fragile `if-else` chains with exhaustive `switch` expressions. Without a `default` branch, adding a new payment state becomes a compile-time checklist rather than a production incident."*

> **🎯 Interview Tip: Streams vs. Classic Loops in Hot Paths**  
> *"Streams excel at readability and declarative data transformations, and loop fusion avoids intermediate collection allocations. However, in ultra-low-latency hot paths (sub-millisecond trading/gateway loops), Streams add `Spliterator`/`Sink` object overhead and hinder some JIT optimizations—there I'll benchmark with JMH and fall back to an indexed `for` loop if allocation profiling shows pressure."*
