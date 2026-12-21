# 03 — Spring WebFlux & Reactive vs Java 21 Virtual Threads

> **Tracker ID:** `S-08` | **Prerequisites:** `J-01` (Concurrency), `S-02` (Spring Boot 3.x), `S-03` (Spring MVC)  
> **Pinned Stack:** Java 21 (LTS) · Spring Boot 3.4.x · Spring WebFlux 6.2.x · Project Reactor 3.6.x · Netty · Tomcat + Virtual Threads

---

## 1. Concept / Mental Model

Both **Spring WebFlux (Reactive)** and **Java 21 Virtual Threads (Project Loom)** solve the same fundamental scalability problem: **preventing OS platform threads from sitting idle while waiting on network/DB I/O** (Little's Law: $L = \lambda W$, high concurrency under slow downstream latency).

They solve it in two completely different ways:
- **Spring WebFlux (Event-Loop Asynchronous Model):** Uses a tiny fixed pool of non-blocking **Netty event-loop threads** (typically 1 per CPU core). Nothing ever blocks an event-loop thread; your code builds an asynchronous pipeline (`Mono`/`Flux`) of callbacks driven by OS I/O readiness (`epoll`/`kqueue`) and **Reactive Streams backpressure**.
- **Spring MVC + Java 21 Virtual Threads (Imperative M:N Fiber Model):** Keeps the classic **thread-per-request** imperative programming model on **Tomcat**, except each request runs on a lightweight JVM-managed **Virtual Thread** (heap-allocated continuation, ~KBs of memory) scheduled `M:N` onto a small pool of OS **carrier threads**. When a Virtual Thread hits blocking I/O (JDBC, `RestClient`, socket read), the JVM **unmounts** its stack from the carrier thread so the carrier immediately serves another Virtual Thread.

```text
1. Classic Tomcat (Platform Threads):
   1,000 concurrent requests ──▶ 200 OS threads (~1 MB stack each) ──▶ 800 queued; threads sit idle on JDBC

2. Spring WebFlux (Netty Event Loop):
   1,000 concurrent requests ──▶ 8 Netty EventLoop threads ──▶ async callbacks + Reactor Mono/Flux + R2DBC

3. Spring MVC + Virtual Threads (spring.threads.virtual.enabled=true):
   1,000 concurrent requests ──▶ 1,000 Virtual Threads ──▶ mounted on ~8 OS Carrier Threads (unmount on JDBC/HTTP)
```

---

## 2. How It Works (Internals)

### A. Reactive Streams Specification & Project Reactor (`Mono` / `Flux`)
Spring WebFlux implements the **Reactive Streams** specification (standardized in `java.util.concurrent.Flow`) via **Project Reactor**:
- **4 Core Interfaces:** `Publisher<T>`, `Subscriber<T>`, `Subscription`, `Processor<T, R>`.
- **Push-Pull Hybrid Backpressure:** Data is pushed downstream (`onNext`), **but only up to the demand requested upstream** via `Subscription.request(n)`. A slow consumer protects itself from `OutOfMemoryError` by signaling `request(32)` instead of letting a fast producer flood its buffers.
- **`Mono<T>` (0..1 item)** and **`Flux<T>` (0..N items):**
  - **Nothing happens until `.subscribe()`:** Operator chains (`map`, `flatMap`, `filter`) only construct a cold blueprint at **assembly time**; execution starts at **subscription time** (when Netty subscribes to the controller's returned `Mono`/`Flux`).
  - **Schedulers:** Reactor runs non-blocking Netty I/O on `parallel` / event-loop threads. If you must wrap unavoidable legacy blocking code inside WebFlux, you must explicitly offload it onto `Schedulers.boundedElastic()`.

### B. Netty Event Loop & Non-Blocking Pipeline
```text
Client Socket ──▶ OS epoll/kqueue ──▶ Netty EventLoop Thread (e.g., 8 threads)
                                            │
                       ┌────────────────────┴────────────────────┐
                       ▼                                         ▼
               Reactive Controller                       Non-blocking WebClient / R2DBC
               returns Mono/Flux                         registers callback & returns immediately
                       │                                         │
                       └────────── EventLoop stays free ◀────────┘
                                  to serve thousands of
                                  other sockets/events
```
- **The Golden Rule of Event Loops:** An event-loop thread must **never block** (no `Thread.sleep`, no JDBC, no `RestTemplate`, no `.block()`, no `synchronized` heavy I/O). Blocking 8 event-loop threads stalls the entire microservice for *every* user.

### C. Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`)
- Enabling `spring.threads.virtual.enabled=true` in Spring Boot 3.4 configures:
  - Tomcat/Jetty to spawn a **new Virtual Thread per HTTP request** (instead of a bounded 200-thread `ThreadPoolTaskExecutor`).
  - Spring's `AsyncTaskExecutor` / `@Async` / `ApplicationEventMulticaster` to use `VirtualThreadTaskExecutor`.
- **How Unmounting Works:** Blocking JDK APIs (`Socket`, `ReentrantLock`, `LockSupport.park`, `HttpClient`, modern JDBC drivers) have been rewritten in JDK 21 to call `Continuation.yield()`, copying the virtual thread's stack frames to the Java heap and freeing the carrier thread in microseconds.
- **Pinning Hazard (Java 21):** In Java 21, a Virtual Thread **cannot unmount** (it "pins" the OS carrier thread) if it blocks inside:
  1. A **`synchronized` block or method** *(fixed in Java 24 via JEP 491, but still a real constraint on our pinned Java 21 LTS!)*.
  2. A **native JNI frame** on the stack.

### D. JDBC vs R2DBC Reality Check
- **JDBC (Blocking):** Standard JDBC + HikariCP + Spring Data JPA / Hibernate 6 is **blocking socket I/O**. It **breaks WebFlux** (must be offloaded to `boundedElastic`, defeating reactive scaling), whereas it **works naturally with Java 21 Virtual Threads** (provided the JDBC driver avoids `synchronized` around socket reads — PostgreSQL `pgjdbc` 42.6+ and MySQL Connector/J 8.1+ fixed major pinning hotspots).
- **R2DBC (Non-Blocking):** Reactive Relational Database Connectivity gives end-to-end non-blocking SQL for WebFlux, **but** lacks JPA/Hibernate features (dirty checking, lazy loading, L1 cache, complex entity graphs) and has a smaller ecosystem.

### E. Stack Traces, Context Propagation & Observability

| Aspect | Spring MVC + Virtual Threads | Spring WebFlux (Reactor) |
|--------|-----------------------------|--------------------------|
| **Stack Traces** | Clean, linear Java stack traces showing exact controller → service → repo call path | Deep, fragmented async operator frames (`MonoFlatMap`, `FluxMap`) unless costly `Hooks.onOperatorDebug()` or Reactor Debug Agent is enabled |
| **`ThreadLocal` / `MDC` / SecurityContext** | Works out-of-the-box (`ThreadLocal` per virtual thread; watch memory if caching huge objects in `ThreadLocal` across 50k virtual threads!) | **Broken by default** because execution hops across event-loop threads; requires Reactor `Context` + `Hooks.enableAutomaticContextPropagation()` (Micrometer Context Propagation) |
| **Profiling** | JFR events (`jdk.VirtualThreadPinned`, `jdk.VirtualThreadStart/End`) work cleanly | Requires Micrometer Reactor instrumentation + Netty buffer/loop metrics |

---

## 3. Practical Code / Config Example

Using our shared domain: **`order-service`** (Spring Boot 3.4 MVC + Virtual Threads) vs **`catalog-stream-service`** (Spring WebFlux + Reactor `Flux` SSE streaming).

### 1. `order-service`: Imperative Boot 3.4 MVC + Virtual Threads (90% Enterprise Choice)
```yaml
# order-service / application.yml
spring:
  threads:
    virtual:
      enabled: true   # Enables Virtual Threads on Tomcat, @Async, and task executors (Boot 3.2+)
  datasource:
    hikari:
      maximum-pool-size: 30  # CRITICAL: Virtual threads scale concurrency, NOT DB connection limits!
```

```java
@Service
public class OrderCheckoutService {

    private final OrderRepository orderRepository; // Standard Spring Data JPA + JDBC
    private final RestClient paymentRestClient;    // Boot 3.2+ fluent synchronous HTTP client
    private final ReentrantLock inventoryLock = new ReentrantLock(); // Prefer over synchronized on Java 21!

    public OrderCheckoutService(OrderRepository orderRepository, RestClient.Builder restClientBuilder) {
        this.orderRepository = orderRepository;
        this.paymentRestClient = restClientBuilder.baseUrl("http://payment-service:8080").build();
    }

    @Transactional
    public OrderReceipt placeOrder(PlaceOrderCommand cmd) {
        // Runs on a Virtual Thread: unmounts carrier cleanly during both HTTP call and PostgreSQL JDBC I/O
        PaymentAuth auth = paymentRestClient.post()
            .uri("/v1/payments/authorize")
            .body(cmd.payment())
            .retrieve()
            .body(PaymentAuth.class);

        // Avoid `synchronized` around any I/O or lock contention in Java 21 to prevent carrier pinning
        inventoryLock.lock();
        try {
            OrderEntity saved = orderRepository.save(OrderEntity.from(cmd, auth));
            return OrderReceipt.from(saved);
        } finally {
            inventoryLock.unlock();
        }
    }
}
```

### 2. `catalog-stream-service`: Spring WebFlux + SSE Backpressure (Where Reactive Still Wins)
```java
@RestController
@RequestMapping("/api/v1/catalog")
public class CatalogStreamController {

    private final Sinks.Many<InventoryTick> inventorySink =
        Sinks.many().multicast().onBackpressureBuffer(1024, false);
    private final WebClient warehouseWebClient;

    public CatalogStreamController(WebClient.Builder builder) {
        this.warehouseWebClient = builder.baseUrl("http://warehouse-service:8080").build();
    }

    // 1. Long-lived Server-Sent Events (SSE) fan-out to 50,000+ browser/app clients
    @GetMapping(value = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<InventoryTick>> streamInventory(@RequestParam String category) {
        return inventorySink.asFlux()
            .filter(tick -> tick.category().equals(category))
            // Protect Netty memory if a slow mobile client stops reading TCP packets
            .onBackpressureLatest()
            .map(tick -> ServerSentEvent.builder(tick)
                .id(tick.eventId())
                .event("inventory-update")
                .build());
    }

    // 2. Concurrent scatter-gather aggregation with explicit concurrency cap & timeout
    @GetMapping("/{sku}/availability")
    public Mono<SkuAvailability> getAvailability(@PathVariable String sku,
                                                 @RequestParam List<String> warehouseIds) {
        return Flux.fromIterable(warehouseIds)
            .flatMap(id -> warehouseWebClient.get()
                .uri("/warehouses/{id}/stock/{sku}", id, sku)
                .retrieve()
                .bodyToMono(WarehouseStock.class)
                .timeout(Duration.ofMillis(400))
                .onErrorReturn(WarehouseStock.unavailable(id)),
                8) // Bounded concurrency = 8 in-flight calls max (backpressure!)
            .collectList()
            .map(stocks -> SkuAvailability.aggregate(sku, stocks));
    }
}
```

---

## 4. Trade-offs & Comparisons

### A. Spring MVC (Platform Threads) vs Spring MVC + Virtual Threads vs Spring WebFlux

| Dimension | MVC + Platform Threads | MVC + Java 21 Virtual Threads | Spring WebFlux (Reactor + Netty) |
|-----------|-----------------------|-------------------------------|----------------------------------|
| **Programming Model** | Imperative (simple) | Imperative (simple) | Functional / Reactive (`Mono`/`Flux`) |
| **Concurrency Scaling** | Bounded by ~200 OS threads | Tens of thousands of concurrent I/O calls | Tens of thousands+ concurrent connections/streams |
| **Backpressure Control** | TCP flow control only | TCP flow control + explicit `Semaphore` | **First-class Reactive Streams `request(n)`** |
| **ORM / DB Support** | Full JPA / Hibernate / JDBC | Full JPA / Hibernate / JDBC | R2DBC (no JPA) or offloaded JDBC |
| **Debugging & Observability** | Easy stack traces & `MDC` | Easy stack traces & `MDC` (watch `ThreadLocal` bloat & pinning) | Harder async stack traces; requires Context Propagation |
| **Latency / CPU Efficiency** | High context-switch cost under heavy thread counts | Very low overhead for I/O-bound workloads | Lowest memory & context switching for extreme fan-out / streaming |

### B. 14 YoE Decision Framework: Which One Should You Pick?

```text
Start Here: Building a Spring Boot 3.4 Service
  │
  ├── Does it use JPA/Hibernate, JDBC, Spring Batch, or standard CRUD REST APIs?
  │     └── YES ──▶ Spring MVC + Java 21 Virtual Threads (Wins ~90% of enterprise apps)
  │
  ├── Is it an Edge API Gateway / Reverse Proxy handling massive concurrent idle sockets?
  │     ├── Needs Netty WebSockets/SSE or built-in Redis RateLimiter ──▶ WebFlux / SCG WebFlux
  │     └── Standard HTTP routing + Servlet Security ────────────────▶ SCG MVC + Virtual Threads
  │
  └── Does it stream unbounded real-time data (SSE, WebSocket, Kafka-to-HTTP) with explicit backpressure?
        └── YES ──▶ Spring WebFlux (Project Reactor)
```

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Blocking Inside a Netty Event-Loop Thread (`BlockHound`):**  
> Calling `.block()`, `Thread.sleep()`, `RestTemplate`, or JDBC inside a WebFlux controller stalls one of your ~8 Netty event-loop threads. Always run **BlockHound** in integration tests (`BlockHound.install()`) if your team writes WebFlux—it immediately throws `BlockingOperationError` whenever blocking code touches an event-loop thread.

> **⚠️ Gotcha 2 — Virtual Threads Do NOT Scale Downstream Databases:**  
> Turning on `spring.threads.virtual.enabled=true` lets Tomcat accept 20,000 concurrent requests instead of 200—which will **immediately exhaust HikariCP (`maximum-pool-size: 10–30`) or crush PostgreSQL** if you don't bound concurrency with a **`Semaphore`** or **Resilience4j Bulkhead** (`maxConcurrentCalls`). Virtual threads remove the *Tomcat thread pool bottleneck*, shifting the bottleneck straight to HikariCP and downstream services!

> **⚠️ Gotcha 3 — `synchronized` Pinning & `ThreadLocal` Memory Bloat on Virtual Threads:**  
> On Java 21, holding a `synchronized` monitor during HTTP/DB I/O pins the OS carrier thread (`-Djdk.tracePinnedThreads=full` or JFR `jdk.VirtualThreadPinned` catches this). Replace `synchronized` around I/O with **`ReentrantLock`**. Also, **never pool heavy buffers/formatters in `ThreadLocal`** across Virtual Threads—10,000 Virtual Threads means 10,000 copies of that `ThreadLocal` object (use Java 21 `ScopedValue` preview or shared stateless beans).

> **⚠️ Gotcha 4 — Forgetting Backpressure / `Schedulers.boundedElastic()` Limits in WebFlux:**  
> Wrapping a slow blocking call in `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())` does not magically scale infinitely—`boundedElastic` caps at `10 * CPU cores` threads and queues up to 100,000 tasks before failing. Likewise, unbounded `Flux.flatMap(...)` without the `concurrency` parameter defaults to 256 concurrent subscriptions—always pass an explicit cap!

> **⚠️ Gotcha 5 — Mixing WebFlux & Spring MVC on the Same Classpath:**  
> If `spring-boot-starter-web` (Tomcat) and `spring-boot-starter-webflux` (Netty) are both on the classpath, **Spring Boot defaults to Servlet/MVC** (it only brings in `WebClient` from WebFlux). Teams often think they deployed a reactive Netty service when they are actually running blocking Tomcat!

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Lead With Why Virtual Threads Killed "WebFlux-for-CRUD":**  
> *"Between 2018 and 2023, teams adopted WebFlux just to scale I/O-bound microservices beyond Tomcat's 200-thread ceiling—and paid a steep tax in R2DBC limitations, Reactor cognitive load, and async stack trace debugging. With **Java 21 Virtual Threads (`spring.threads.virtual.enabled=true`)**, Spring MVC + `RestClient` + JPA/JDBC gets comparable I/O concurrency with clean imperative code and linear stack traces—making MVC + Loom the right default for ~90% of enterprise services."*

> **🎯 Interview Tip 2 — Explain Where WebFlux Still Earns Its Keep:**  
> *"Virtual threads solve **concurrency**, not **Reactive Streams backpressure** or **zero-allocation event streaming**. I still choose WebFlux for **high-fan-out API Gateways**, **SSE/WebSocket push services** holding 50k+ idle/streaming sockets, and **push-pull backpressure pipelines** where slow consumers must throttle fast producers without buffering unbounded payloads on the heap."*

> **🎯 Interview Tip 3 — Show Senior Production Wisdom on Bottleneck Shifting:**  
> *"The first production outage teams hit after enabling Virtual Threads is **database connection pool starvation**. Previously, Tomcat's 200-thread pool acted as an accidental bulkhead protecting downstream services. With Virtual Threads accepting 10,000 concurrent requests, you must explicitly protect HikariCP and external APIs using **semaphores or Resilience4j bulkheads**."*
