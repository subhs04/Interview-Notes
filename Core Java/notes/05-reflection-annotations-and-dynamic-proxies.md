# 05 — Reflection, Annotations & Dynamic Proxies

> **Tracker ID:** `J-06`  
> **Prerequisites:** [`01-jvm-architecture-memory-and-gc.md`](01-jvm-architecture-memory-and-gc.md), [`04-exceptions-immutability-generics-strings-serialization.md`](04-exceptions-immutability-generics-strings-serialization.md)  
> **Pinned Stack:** Java 21 LTS · OpenJDK HotSpot 21

---

## 1. Concept / Mental Model

Reflection, Annotations, and Dynamic Proxies form the **three-layer metaprogramming engine** behind the modern Java backend stack (Spring DI/AOP/`@Transactional`, Hibernate lazy proxies, Jackson, JUnit):

1. **Annotations** are **passive metadata** attached to classes, methods, fields, or record components. By themselves, an annotation like `@Transactional` or `@Audited` executes zero code.
2. **Metadata Readers** turn annotations into action at one of three phases:
   - **Compile time (APT / AOT):** `javac` annotation processors (MapStruct, Dagger) or Spring AOT generate plain Java bytecode ahead of time — zero runtime overhead.
   - **Startup time (Bytecode Scanning):** Frameworks scan `.class` files via **ASM** without loading classes into the JVM.
   - **Runtime (Reflection / `MethodHandles`):** Inspect `Class<T>` metadata and invoke members dynamically.
3. **Dynamic Proxies** intercept method calls at runtime, wrapping a target bean so cross-cutting concerns (transactions, auditing, retries, lazy loading) execute transparently around business logic.

> **Modern Java 17/21 Shift:** The ecosystem is actively migrating *away* from unrestricted runtime reflection (blocked by JPMS strong encapsulation and hostile to GraalVM Native Image) toward `MethodHandles`/`VarHandles`, compile-time APT, and build-time AOT code generation.

---

## 2. How It Works (Internals)

### 2.1 Reflection API Internals, JEP 416 & `MethodHandles`

Every loaded type has a single `Class<T>` mirror object on the Heap pointing to HotSpot's internal `InstanceKlass` metadata in Metaspace.

- **Member lookup semantics:**
  - `getDeclaredFields()` / `getDeclaredMethods()` — returns **all** visibility levels (`public`, `protected`, package-private, `private`) declared **directly on this class only** (no inherited members).
  - `getFields()` / `getMethods()` — returns **`public` members only**, including inherited members from superclasses and interfaces.
- **Why classic Reflection is slower than direct calls:**
  1. **Access checks:** JVM verifies caller visibility on every reflective call (unless bypassed via `setAccessible(true)`).
  2. **Boxing & varargs allocation:** `Method.invoke(Object target, Object... args)` boxes primitives and allocates an `Object[]` per call, adding GC pressure in hot paths.
  3. **Inhibits JIT inlining:** HotSpot's C2 compiler cannot statically devirtualize and inline a dynamic `Method.invoke()` call site unless the `Method` is a `static final` constant.
- **JEP 416 (Java 18+, default in Java 21):** Historically, HotSpot used `NativeMethodAccessorImpl` for the first 15 calls and then "inflated" it by generating a `GeneratedMethodAccessorN` bytecode class per method (consuming Metaspace). JEP 416 **reimplemented core reflection on top of `MethodHandles`**, eliminating legacy inflation bytecode, shrinking Metaspace footprint, and improving JIT optimization for `static final` reflective handles.
- **`MethodHandles` & `VarHandles` (High-Performance Alternatives):**
  - `MethodHandles.Lookup` performs access/visibility checks **once at lookup time**, not on every invocation. Calling `invokeExact(...)` avoids varargs array allocation and primitive boxing, and C2 can inline `static final MethodHandle` calls at near-native speed.
  - `VarHandles` (Java 9+) provide strongly typed, lock-free access to fields and array elements with explicit JMM memory-ordering semantics (`getOpaque`, `getAcquire`, `setRelease`, `compareAndSet`), officially replacing `sun.misc.Unsafe`.
- **JPMS Strong Encapsulation (Java 17/21):** Calling `setAccessible(true)` on non-exported/non-open JDK internals (e.g., `java.base/java.lang`, `java.time`) throws an unchecked `InaccessibleObjectException`. Modern apps should avoid deep reflection on JDK classes; legacy frameworks (older Hibernate/Jackson/Mockito) require explicit JVM startup flags such as `--add-opens java.base/java.lang=ALL-UNNAMED`.

### 2.2 Custom Annotations & Framework Scanning

| Meta-Annotation | Behavior & Production Nuance |
|-----------------|------------------------------|
| `@Retention(SOURCE)` | Discarded by `javac`; never in `.class` files (e.g., `@Override`, Lombok). |
| `@Retention(CLASS)` | **Default if omitted!** Retained in `.class` bytecode, ignored by JVM at runtime. Used by static analysis / bytecode weavers (SpotBugs, AspectJ CTW). |
| `@Retention(RUNTIME)` | Stored in the `.class` `RuntimeVisibleAnnotations` attribute and readable via Reflection (`@Audited`, `@Transactional`, `@Entity`). |
| `@Target(...)` | Restricts placement (`TYPE`, `METHOD`, `FIELD`, `PARAMETER`, `RECORD_COMPONENT`, `TYPE_USE`). |
| `@Inherited` | Propagates a **class-level** annotation to subclasses **only**. Does **not** propagate from interfaces or onto overridden methods. |
| `@Repeatable` | Allows repeating an annotation on the same element via a backing container annotation. |

**How Spring scans annotations at startup without blowing up Metaspace:**  
During `@ComponentScan`, Spring does **not** call `Class.forName()` on every `.class` file on the classpath (which would load thousands of unused classes and run their `static {}` blocks). Instead, Spring uses **ASM** (`SimpleMetadataReader`) to stream raw `.class` bytes directly from JARs and read the `RuntimeVisibleAnnotations` constant-pool entries **without loading the class into the JVM**. Only matched beans are actually class-loaded.

### 2.3 Dynamic Proxies: JDK Proxy vs CGLIB / ByteBuddy

```text
  [1] JDK Dynamic Proxy (Interface-based)          [2] CGLIB / ByteBuddy Proxy (Subclass-based)

  Caller                                           Caller
    │  orderProcessor.process(order)                 │  orderProcessor.process(order)
    ▼                                                ▼
  ┌─────────────────────────────────────────┐      ┌──────────────────────────────────────────────┐
  │ jdk.proxy2.$Proxy14                     │      │ DefaultOrderProcessor$$SpringCGLIB$$0        │
  │   extends java.lang.reflect.Proxy       │      │   extends DefaultOrderProcessor              │
  │   implements OrderProcessor             │      │   overrides process(Order)  [non-final]      │
  └───────────────────┬─────────────────────┘      └──────────────────────┬───────────────────────┘
                      │ delegates to                                      │ delegates to
                      ▼                                                   ▼
  ┌─────────────────────────────────────────┐      ┌──────────────────────────────────────────────┐
  │ AuditInvocationHandler.invoke(...)      │      │ MethodInterceptor.intercept(...)             │
  │  1. Check @Audited (before advice)      │      │  1. Before advice (e.g. open Tx / timer)     │
  │  2. method.invoke(target, args) ────┐   │      │  2. proxy.invokeSuper(obj, args) ───────┐    │
  │  3. Log latency (after advice)      │   │      │  3. After advice (commit/rollback Tx)   │    │
  └─────────────────────────────────────┼───┘      └─────────────────────────────────────────┼────┘
                                        ▼                                                    ▼
                      ┌───────────────────────────┐                        ┌───────────────────────────┐
                      │ DefaultOrderProcessor     │                        │ super.process(order)      │
                      │ (raw target instance)     │                        │ (inherited target logic)  │
                      └───────────────────────────┘                        └───────────────────────────┘
```

- **JDK Dynamic Proxy (`java.lang.reflect.Proxy`):** Built into the JDK; requires at least one interface. Generates a `$ProxyN` class at runtime in memory. Every interface method call routes through `InvocationHandler.invoke(proxy, method, args)`.
- **CGLIB / ByteBuddy Subclass Proxy:** Generates a runtime subclass of the concrete target class, overriding all non-`final`, non-`private`, non-`static` methods. Spring Boot defaults to CGLIB (`spring.aop.proxy-target-class=true`) so beans can be injected by concrete class as well as interface; Hibernate 6 uses **ByteBuddy** to generate lazy-loading entity proxies. Spring uses **Objenesis** to allocate CGLIB proxy instances without invoking constructors.

### 2.4 Critical Proxy Traps (Self-Invocation Bypass)

Because proxies wrap a target object from the **outside**, any internal call using `this.someMethod()` executes directly on the raw target instance and **completely bypasses the proxy interceptor chain**:

```text
  External Caller
        │
        │  1. proxy.processBatch(orders)
        ▼
  ┌────────────────────────────────────────────┐
  │ Dynamic Proxy ($ProxyN or CGLIB Subclass)  │
  │  [Advice fires for processBatch()]         │
  └─────────────────────┬──────────────────────┘
                        │  2. delegates to target.processBatch(orders)
                        ▼
  ┌────────────────────────────────────────────┐
  │ DefaultOrderProcessor (raw `this`)         │
  │                                            │
  │   for (Order o : orders) {                 │
  │       this.process(o);  ◄─── 3. DIRECT CALL│
  │   }                             BYPASSES   │
  │                                 PROXY!     │
  │   @Audited / @Transactional on process()   │
  │   NEVER EXECUTES!                          │
  └────────────────────────────────────────────┘
```

Other hard proxy boundaries:
- **`final` classes / `final` methods:** Cannot be subclassed or overridden by CGLIB/ByteBuddy (fails at startup or silently skips interception).
- **`private` / `static` methods:** Never overridden or part of an interface — never intercepted by proxies (only compile-time/load-time AspectJ weaving can intercept them).
- **Concrete-type injection with JDK Proxy:** `$ProxyN` implements `OrderProcessor` but does **not** extend `DefaultOrderProcessor` (`proxy instanceof DefaultOrderProcessor` is `false`), causing `BeanNotOfRequiredTypeException` if a caller injects the concrete class.

### 2.5 Compile-Time Annotation Processing (APT) & AOT

- **APT (`javax.annotation.processing.AbstractProcessor`):** Plugs into `javac` compilation rounds to inspect source elements and emit plain `.java` implementation files (e.g., **MapStruct** generates direct getter/setter mapping code instead of reflection-based BeanUtils; **Dagger** generates DI factories). Result: **zero runtime reflection, zero proxy overhead, full JIT inlining, compile-time errors**.
- **Lombok caveat:** Lombok uses non-standard internal `javac` AST mutation to modify existing classes in place rather than generating new files, which makes it tightly coupled to JDK compiler internals.
- **Spring AOT & GraalVM Native Image:** Native Image runs closed-world static analysis at build time. Unregistered dynamic reflection (`Class.forName`, `getDeclaredMethods`) and runtime-generated proxies fail at runtime unless explicitly declared via `RuntimeHints` (`reflect-config.json` / `proxy-config.json`). Spring Boot 3 AOT moves bean graph wiring and proxy metadata resolution to build time to cut startup latency and memory footprint.

---

## 3. Practical Code / Config Example

A self-contained Java 21 example using the **Order & Payment Processing** domain model: defines `@Audited`, builds a production-safe JDK Dynamic Proxy (`AuditInvocationHandler`), demonstrates the **self-invocation trap**, and shows a `MethodHandle` lookup.

```java
package com.interview.corejava.reflection;

import java.lang.annotation.*;
import java.lang.invoke.MethodHandle;
import java.lang.invoke.MethodHandles;
import java.lang.invoke.MethodType;
import java.lang.reflect.*;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.Currency;
import java.util.List;

public class ReflectionAndProxyDemo {

    // --- Shared Domain Model ---
    public record OrderId(String value) {}
    public record Money(BigDecimal amount, Currency currency) {}
    public record OrderLine(String sku, int qty, Money unitPrice) {}
    public record Order(OrderId id, List<OrderLine> lines) {}

    public sealed interface PaymentResult permits PaymentResult.Approved, PaymentResult.Declined, PaymentResult.Pending {
        record Approved(String txId, Instant settledAt) implements PaymentResult {}
        record Declined(String reasonCode, boolean retryable) implements PaymentResult {}
        record Pending(String gatewayRef) implements PaymentResult {}
    }

    // --- 1. Custom Runtime Annotation ---
    @Retention(RetentionPolicy.RUNTIME) // Must be RUNTIME to be visible to InvocationHandler
    @Target(ElementType.METHOD)
    public @interface Audited {
        String action() default "";
    }

    // --- 2. Service Interface & Implementation ---
    public interface OrderProcessor {
        PaymentResult process(Order order);
        List<PaymentResult> processBatch(List<Order> orders);
    }

    public static class DefaultOrderProcessor implements OrderProcessor {

        @Audited(action = "PROCESS_SINGLE_ORDER") // Annotated on impl, NOT interface!
        @Override
        public PaymentResult process(Order order) {
            return new PaymentResult.Approved("TX-" + order.id().value(), Instant.now());
        }

        @Audited(action = "PROCESS_BATCH")
        @Override
        public List<PaymentResult> processBatch(List<Order> orders) {
            // TRAP: `this.process(o)` calls the raw target directly, bypassing the proxy!
            return orders.stream().map(this::process).toList();
        }
    }

    // --- 3. JDK Dynamic Proxy InvocationHandler ---
    public static class AuditInvocationHandler implements InvocationHandler {
        private final Object target;

        public AuditInvocationHandler(Object target) {
            this.target = target;
        }

        @SuppressWarnings("unchecked")
        public static <T> T wrap(T target, Class<T> iface) {
            return (T) Proxy.newProxyInstance(
                    iface.getClassLoader(),
                    new Class<?>[]{iface},
                    new AuditInvocationHandler(target)
            );
        }

        @Override
        public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
            // Avoid intercepting Object methods (equals, hashCode, toString)
            if (method.getDeclaringClass() == Object.class) {
                return method.invoke(target, args);
            }

            // CRITICAL: `method` is the INTERFACE method. Resolve the concrete target method
            // so annotations placed on DefaultOrderProcessor are not silently missed!
            Method targetMethod = target.getClass()
                    .getMethod(method.getName(), method.getParameterTypes());
            Audited audited = targetMethod.getAnnotation(Audited.class);
            if (audited == null) {
                audited = method.getAnnotation(Audited.class);
            }

            long startNanos = System.nanoTime();
            try {
                // Unwrap InvocationTargetException so callers see the real domain exception,
                // not UndeclaredThrowableException!
                return method.invoke(target, args);
            } catch (InvocationTargetException e) {
                throw e.getTargetException();
            } finally {
                if (audited != null) {
                    long elapsedMicros = (System.nanoTime() - startNanos) / 1_000;
                    System.out.printf("[AUDIT] action=%s method=%s took=%d us%n",
                            audited.action(), method.getName(), elapsedMicros);
                }
            }
        }
    }

    // --- 4. Modern High-Performance Alternative: MethodHandle ---
    private static final MethodHandle PROCESS_HANDLE;
    static {
        try {
            // Access check happens ONCE at class init; C2 can inline static final MethodHandles
            PROCESS_HANDLE = MethodHandles.publicLookup().findVirtual(
                    OrderProcessor.class,
                    "process",
                    MethodType.methodType(PaymentResult.class, Order.class));
        } catch (ReflectiveOperationException e) {
            throw new ExceptionInInitializerError(e);
        }
    }

    public static void main(String[] args) throws Throwable {
        Order order1 = new Order(new OrderId("ORD-101"), List.of());
        Order order2 = new Order(new OrderId("ORD-102"), List.of());

        OrderProcessor raw = new DefaultOrderProcessor();
        OrderProcessor proxy = AuditInvocationHandler.wrap(raw, OrderProcessor.class);

        System.out.println("Proxy class: " + proxy.getClass().getName()); // jdk.proxy2.$Proxy0
        System.out.println("instanceof DefaultOrderProcessor: " + (proxy instanceof DefaultOrderProcessor)); // false!

        // Case A: Direct external call -> proxy intercepts and logs PROCESS_SINGLE_ORDER
        proxy.process(order1);

        // Case B: Batch call -> logs PROCESS_BATCH, but internal this.process() BYPASSES proxy!
        proxy.processBatch(List.of(order1, order2));

        // Case C: Zero-boxing MethodHandle invocation
        PaymentResult result = (PaymentResult) PROCESS_HANDLE.invokeExact(proxy, order1);
        System.out.println("MethodHandle result: " + result);
    }
}
```

---

## 4. Trade-offs & Comparisons

### Reflection vs `MethodHandles` vs APT vs ASM Bytecode Scanning

| Mechanism | When It Runs | Runtime Overhead | JIT Inlining | JPMS & Native Image Friendly? | Primary Use Case |
|-----------|--------------|------------------|--------------|-------------------------------|------------------|
| **Classic Reflection** (`Method.invoke`) | Runtime | Medium–High (boxing, varargs, access checks; improved by JEP 416) | Poor (unless `static final`) | Friction (`--add-opens`, `reflect-config.json`) | Dynamic plugins, ad-hoc inspection, legacy frameworks |
| **`MethodHandles` / `VarHandles`** | Lookup once, invoke runtime | Very Low (no boxing with `invokeExact`) | Excellent (for `static final` handles) | High (respects `Lookup` access) | High-throughput frameworks, serialization, lock-free atomics |
| **ASM Bytecode Scanning** | Startup / Build | Zero per-call (startup I/O only) | N/A | High (no class loading needed) | Spring `@ComponentScan`, class-graph indexing |
| **Compile-Time APT / Spring AOT** | Compile / Build | **Zero** (plain bytecode) | Full | **Excellent** (GraalVM ready) | MapStruct mappers, Dagger DI, Spring Boot 3 AOT |

### JDK Dynamic Proxy vs CGLIB / ByteBuddy Subclass Proxy

| Dimension | JDK Dynamic Proxy (`java.lang.reflect.Proxy`) | CGLIB / ByteBuddy Subclass Proxy |
|-----------|-----------------------------------------------|----------------------------------|
| **Mechanism** | Generates `$ProxyN implements Interface` | Generates `Target$$Proxy extends Target` |
| **Interface Required?** | Yes (at least one interface) | No (proxies concrete classes directly) |
| **`final` Class / Method** | Allowed on implementation class | **Broken** (`final` class fails; `final` method silently unproxied) |
| **`private` / `static` Method** | Not in interface (not intercepted) | Cannot be overridden (not intercepted) |
| **Concrete Type Injection** | Fails (`proxy instanceof Target` is `false`) | Succeeds (`proxy instanceof Target` is `true`) |
| **Self-Invocation (`this.m()`)** | **Bypasses proxy** | **Bypasses proxy** |
| **Ecosystem Default** | Core JDK, Retrofit, Feign | Spring Boot AOP default, Hibernate 6 (ByteBuddy) |

---

## 5. ⚠️ Common Gotchas & Production Traps

> **⚠️ Gotcha:** **Self-Invocation Silently Breaks `@Transactional`, `@Cacheable`, and `@Async`.**  
> Calling `this.process(order)` from inside `processBatch()` invokes the raw target object directly, bypassing the Spring proxy. In production, this causes `@Transactional(propagation = REQUIRES_NEW)` to silently share the outer transaction (or run with *no* transaction at all). **Fix:** Extract the inner method into a separate collaborator bean (cleanest architectural design) rather than relying on fragile `AopContext.currentProxy()` hacks.

> **⚠️ Gotcha:** **Swallowing or Mis-wrapping `InvocationTargetException` in `InvocationHandler`.**  
> `Method.invoke()` wraps any exception thrown by the target inside `InvocationTargetException`. If your `InvocationHandler` fails to catch it and rethrow `e.getTargetException()`, the JDK proxy throws `UndeclaredThrowableException` for checked exceptions, breaking caller `catch` blocks and Spring transaction rollback rules.

> **⚠️ Gotcha:** **Annotations on Concrete Classes Disappear in JDK Dynamic Proxies.**  
> Inside `InvocationHandler.invoke(proxy, method, args)`, `method` is the **interface method**, not the concrete implementation method. Calling `method.isAnnotationPresent(Audited.class)` returns `false` if `@Audited` was placed on `DefaultOrderProcessor` — and `@Inherited` does *not* help on interfaces or overridden methods. Always resolve the target class method (or use Spring's `AopUtils` / `AnnotationUtils`).

> **⚠️ Gotcha:** **JPMS `InaccessibleObjectException` on Java 8 → 17/21 Upgrades.**  
> Deep reflection (`setAccessible(true)`) into `java.base` internals (common in older Kryo, Gson, Hibernate, or Mockito versions) fails immediately at runtime in Java 17/21. Audit dependencies first; use `--add-opens <module>/<package>=ALL-UNNAMED` only as a scoped migration bridge.

> **⚠️ Gotcha:** **Metaspace Leak from Uncached Dynamic Proxies.**  
> Dynamically generating proxy classes in a hot loop with new `ClassLoader` instances or uncached ByteBuddy/CGLIB enhancers fills Metaspace until `OutOfMemoryError: Metaspace`. Always cache generated proxy classes or reuse framework-managed singleton proxies.

---

## 6. 🎯 Interview Tips & Senior Phrasing

> **🎯 Interview Tip:** **When asked how `@Transactional` or Spring AOP works under the hood:**  
> *"Annotations are passive metadata. At startup, Spring scans bytecode via ASM without eagerly loading classes, then wraps matching beans in either a JDK Dynamic Proxy (interface-based) or a CGLIB subclass proxy (Spring Boot's default). External calls hit the proxy first, which runs transaction/audit advice before delegating to the target. That's why `this.internalMethod()` bypasses `@Transactional` — it never crosses the proxy boundary — and why `final` or `private` methods can't be subclass-proxied."*

> **🎯 Interview Tip:** **When asked why Reflection is slow and what changed in modern Java:**  
> *"Classic reflection pays three penalties: per-call access checks, primitive boxing plus `Object[]` varargs allocation on `Method.invoke()`, and blocked JIT inlining. Since Java 18 (JEP 416), HotSpot backs core reflection with `MethodHandles` instead of generating inflation bytecode classes, cutting Metaspace overhead. For hot paths, we use `static final MethodHandle` or `VarHandle` so access checks run once at lookup and C2 can inline the call — or eliminate runtime reflection altogether with compile-time APT like MapStruct."*

> **🎯 Interview Tip:** **When asked about Java 17/21 upgrades and Cloud-Native / GraalVM readiness:**  
> *"Two forces are pushing us away from runtime reflection: JPMS strong encapsulation (`InaccessibleObjectException` on JDK internals) and GraalVM Native Image's closed-world model, which breaks unregistered reflection and runtime proxy generation. Modern Java architectures shift that work left — using MapStruct/APT at compile time and Spring Boot 3 AOT at build time so startup is faster and memory is predictable in containers."*
