# 07 — Transactions & `@Transactional` Internals

> **Prerequisites:** [03 — Entity Lifecycle](03-entity-lifecycle-and-persistence-context.md), [06 — Spring Data Repositories](06-spring-data-repositories-and-querying.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Spring Data JPA 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

`@Transactional` is **declarative AOP**. Spring wraps your `@Service` bean in a proxy (`CglibAopProxy` by default in Spring Boot) that intercepts calls, opens a `PlatformTransactionManager` (`JpaTransactionManager`) transaction, binds the `EntityManager` + JDBC `Connection` to `TransactionSynchronizationManager` (`ThreadLocal`), and commits or rolls back when the method exits.

```text
Caller ─► [Spring AOP Proxy (TransactionInterceptor)] ─► OrderService.placeOrder()
                 │                                              │
                 ├─ 1. Get Connection from HikariCP             │
                 ├─ 2. setAutoCommit(false)                     │
                 ├─ 3. Bind EntityManager + Conn to ThreadLocal │
                 │                                              ▼
                 ├─ 4. Execute business logic ──────────► OrderRepository / PaymentRepository
                 │                                              │
                 └─ 5. Flush & Commit (or Rollback on RuntimeException)
```

---

## 2. How It Works (Internals)

### The Self-Invocation Trap
Because `@Transactional` relies on an **external proxy**, calling `this.otherMethod()` **bypasses the proxy**:

```java
@Service
public class OrderService {
    public void processBatch(List<Long> ids) {
        for (Long id : ids) {
            this.processSingleOrder(id); // ❌ Direct 'this' call — bypasses AOP proxy!
        }                                // @Transactional(REQUIRES_NEW) is IGNORED!
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void processSingleOrder(Long id) { ... }
}
```
**Fixes:** Extract `processSingleOrder` into a separate Spring bean (`OrderProcessor`), or use `TransactionTemplate` for explicit programmatic transaction boundaries.

### Rollback Rules (Classic Interview Trap)
By default, `@Transactional` rolls back **ONLY on unchecked exceptions** (`RuntimeException` and `Error`)—it **commits** on **checked exceptions** (`Exception`, e.g., `IOException`, `PaymentGatewayException`)!
- Always specify `@Transactional(rollbackFor = Exception.class)` when checked exceptions can leave partial DB state.
- **No-rollback trap:** If `innerMethod()` throws a `RuntimeException` inside a `REQUIRED` transaction, Spring marks the shared transaction **`rollbackOnly = true`**. Even if `outerMethod()` catches the exception in a `try/catch`, the outer commit throws **`UnexpectedRollbackException`**!

### Propagation Modes (Must-Know)

| Propagation | Behavior | Typical Use Case |
|---|---|---|
| **`REQUIRED`** *(default)* | Joins existing Tx if present; creates a new one if none | Standard service methods |
| **`REQUIRES_NEW`** | **Suspends** outer Tx, opens a **new independent DB connection & Tx** | Audit logs, payment attempt records that must persist even if outer Tx rolls back |
| **`MANDATORY`** | Throws `IllegalTransactionStateException` if no Tx is active | Internal domain helpers that must never run auto-committed |
| **`SUPPORTS`** | Joins Tx if active; runs non-transactionally if not | Optional read helpers |
| **`NOT_SUPPORTED`** | Suspends outer Tx; runs without a Tx | Calling external REST/gRPC APIs mid-flow (better: don't call external APIs inside `@Transactional`!) |
| **`NESTED`** | Uses JDBC `Savepoint` within the same Tx *(not supported by `JpaTransactionManager` out of the box—only `DataSourceTransactionManager`)* | Partial rollback in JDBC |

> **⚠️ `REQUIRES_NEW` Pool Deadlock Warning:** `REQUIRES_NEW` holds **two** HikariCP connections simultaneously on the same thread (outer suspended + inner active). Under load with a small pool (e.g., 10 connections) and 10 concurrent threads all entering `REQUIRES_NEW`, **all 10 connections are held by outer transactions waiting for an 11th connection** → **guaranteed connection pool deadlock**!

### Isolation Levels

| Level | Dirty Read | Non-Repeatable Read | Phantom Read | PostgreSQL 16 Notes |
|---|---|---|---|---|
| `READ_UNCOMMITTED` | Prevented in PG | Possible | Possible | PG treats as `READ_COMMITTED` |
| **`READ_COMMITTED`** *(PG default)* | Prevented | Possible | Possible | Each statement sees a fresh MVCC snapshot |
| **`REPEATABLE_READ`** | Prevented | Prevented | Prevented in PG (MVCC!) | PG uses Snapshot Isolation; concurrent updates to same row throw `SerializationFailure` (`40001`) |
| `SERIALIZABLE` | Prevented | Prevented | Prevented | SSI (Serializable Snapshot Isolation); requires app-level retry on `40001` |

### `@Transactional(readOnly = true)` — What It Actually Does
On read paths, `readOnly = true` gives **three concrete optimizations**:
1. Sets Hibernate `FlushMode.MANUAL` → **skips dirty-checking** and **skips loading `Object[]` snapshots** (major heap & CPU savings).
2. Calls `connection.setReadOnly(true)` → PostgreSQL skips transaction ID assignment and enables read-replica routing (if using a routing `DataSource`).
3. Signals intent clearly to reviewers and static analyzers.

---

## 3. Practical Code / Config Example

```java
@Service
public class CheckoutService {

    private final OrderRepository orderRepository;
    private final PaymentGatewayClient paymentClient; // External HTTP client
    private final TransactionTemplate txTemplate;

    public CheckoutService(OrderRepository orderRepository,
                           PaymentGatewayClient paymentClient,
                           PlatformTransactionManager txManager) {
        this.orderRepository = orderRepository;
        this.paymentClient = paymentClient;
        this.txTemplate = new TransactionTemplate(txManager);
    }

    // ❌ BAD: @Transactional wrapping an external HTTP call holds DB connection & row locks!
    // ✅ GOOD: Keep DB transactions short; use TransactionTemplate around DB steps only.
    public PaymentReceipt checkout(Long orderId) {
        // Step 1: Short read/validate Tx (releases connection immediately)
        OrderSnapshot snapshot = txTemplate.execute(status -> {
            Order order = orderRepository.findById(orderId)
                .orElseThrow(() -> new EntityNotFoundException("Order not found"));
            order.markPaymentPending();
            return new OrderSnapshot(order.getId(), order.getTotalAmount());
        });

        // Step 2: External HTTP call — NO DB connection held!
        GatewayResponse response = paymentClient.charge(snapshot.orderId(), snapshot.amount());

        // Step 3: Short write Tx to finalize
        return txTemplate.execute(status -> {
            Order order = orderRepository.findById(snapshot.orderId()).orElseThrow();
            order.markPaid(response.transactionId());
            return new PaymentReceipt(order.getId(), response.transactionId());
        });
    }
}
```

---

## 4. Gotchas

> **⚠️ Gotcha: `@Transactional` on `private` or `final` methods.**  
> Spring AOP proxies (CGLIB) subclass the bean at runtime. `private` methods cannot be overridden, so `@Transactional` on a `private` method is **silently ignored** (no error, just no transaction!). Always place `@Transactional` on `public` methods.

> **⚠️ Gotcha: Long-running `@Transactional` wrapping HTTP/Kafka calls.**  
> Holding a DB transaction open during a 2-second REST call to Stripe holds a HikariCP connection and any acquired row locks for 2 full seconds. Under a 50-RPS spike, a 20-connection pool saturates in 400ms. Use `TransactionTemplate` (or split service beans) to keep DB transactions strictly around DB work.

> **⚠️ Gotcha: `@Transactional` + `@Async` on the same method.**  
> `@Async` runs on a different thread; `ThreadLocal` transaction context does **not** propagate across threads. Also, transaction boundaries around `@Async` methods behave unpredictably depending on advisor ordering. Keep `@Async` on the outer caller and `@Transactional` inside the async target method.

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"Spring `@Transactional` is proxy-based, so self-invocation (`this.method()`) and `private` methods silently bypass it. By default it only rolls back on `RuntimeException`, not checked exceptions. In production, my #1 rule is **never** hold a `@Transactional` boundary open across external HTTP/RPC calls—I split the flow with `TransactionTemplate` or the Transactional Outbox pattern so HikariCP connections and row locks are held for milliseconds, not seconds."*
