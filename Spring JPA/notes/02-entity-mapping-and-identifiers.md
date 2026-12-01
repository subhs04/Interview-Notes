# 02 — Entity Mapping & Identifiers

> **Prerequisites:** [01 — JPA, Hibernate & Spring Data Architecture](01-jpa-hibernate-spring-data-architecture.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

A JPA `@Entity` is **not** a plain data transfer object—it is a **mutable, identity-bearing domain object** managed by Hibernate's Persistence Context. Two design choices made on day one dictate your database throughput, index fragmentation, and collection correctness for the life of the service:

1. **Primary Key Generation Strategy:** Determines whether Hibernate can **JDBC-batch inserts**, how many DB round-trips an `INSERT` takes, and how fragmented your B-Tree index becomes.
2. **`equals()` and `hashCode()` Contract:** Determines whether entities behave correctly inside `Set`s, `Map`s, and detached/re-attached object graphs.

---

## 2. How It Works (Internals)

### ID Generation Strategies Compared

| Strategy | How It Works | JDBC Insert Batching? | Round-Trips per 100 Inserts | Index Locality | Production Verdict |
|---|---|---|---|---|---|
| **`SEQUENCE`** *(with `allocationSize = 50`)* | Calls `nextval('seq')` once per 50 entities; assigns IDs in memory before `INSERT` | **Yes** | ~2 `nextval` + batched `INSERT`s | Sequential (append-only B-Tree) | **Default choice for PostgreSQL / Oracle** |
| **`IDENTITY`** | Relies on DB `SERIAL` / `GENERATED ALWAYS AS IDENTITY`; DB assigns ID *during* `INSERT` | **No (Disabled!)** | 100 immediate `INSERT`s | Sequential | Avoid for high-write JPA services; kills batching |
| **`UUID` (`@UuidGenerator`)** | Generates 128-bit UUID in Java before `INSERT` | **Yes** | Batched `INSERT`s only | **Random (v4)** causes B-Tree page splits; **Time-ordered (v7)** is sequential | Use **UUIDv7** (`Style.TIME`) if distributed/client-generated IDs are required |
| **`AUTO`** | Lets Hibernate pick (in Hibernate 6 + Postgres, picks `SEQUENCE` by default) | Depends | Depends | Depends | Be explicit (`SEQUENCE` or `UUID`) rather than relying on `AUTO` |

#### Why `IDENTITY` Disables JDBC Batching
Hibernate's Persistence Context (`Map<EntityKey, Object>`) **must know an entity's ID at `persist()` time** to track it. With `IDENTITY`, the ID does not exist until PostgreSQL executes the `INSERT`. Therefore, Hibernate is forced to execute `INSERT` immediately upon `persist()` instead of queuing it in the write-behind action queue—**silently disabling `hibernate.jdbc.batch_size`**.

#### How `SEQUENCE` + `allocationSize = 50` (Pooled Optimizer) Works
```text
App calls persist(order1..order50):
  1. order1: Hibernate calls `SELECT nextval('orders_seq')` -> DB returns 1 (seq is now 51).
  2. Hibernate uses pooled optimizer: assigns IDs 1..50 in memory with ZERO DB calls.
  3. On flush(), Hibernate sends a single batched JDBC INSERT for all 50 orders.
```

> **⚠️ Gotcha:** In Hibernate 6, `@SequenceGenerator` defaults `allocationSize = 50`. Your Flyway migration **must** create the sequence with `INCREMENT BY 50` (`CREATE SEQUENCE orders_seq START WITH 1 INCREMENT BY 50;`). If the DB sequence increments by `1` while Hibernate thinks `allocationSize = 50`, Hibernate will generate **duplicate primary keys** and crash with `ConstraintViolationException`!

---

### The `equals()` and `hashCode()` Contract for JPA Entities

A standard IDE-generated `equals`/`hashCode` (or Lombok `@Data` / `@EqualsAndHashCode`) **breaks JPA entities** in three ways:

1. **ID-based `equals`/`hashCode` breaks `HashSet`s:** Before `persist()`, `id` is `null`. After `persist()`, `id` becomes `42L`. If `hashCode()` uses `id`, the hash bucket changes after `persist()`, and `set.contains(entity)` returns `false`!
2. **All-fields `equals`/`hashCode` triggers `LazyInitializationException` & N+1:** Accessing `@OneToMany` or `@ManyToOne(LAZY)` fields inside `equals()`/`hashCode()` forces Hibernate to initialize lazy proxies—or crashes outside a transaction.
3. **Proxy class mismatch:** `this.getClass() != o.getClass()` returns `false` when comparing a `Order` instance with a Hibernate proxy (`Order$HibernateProxy$...`).

**The Two Safe Patterns:**
1. **Natural / Business Key** *(Best when an immutable unique key exists, e.g., `orderNumber` or `sku`)*: Use `Objects.equals(orderNumber, other.orderNumber)` and `Objects.hashCode(orderNumber)`. Works before and after `persist()`.
2. **Constant `hashCode()` + Non-null ID check** *(Best when no immutable natural key exists)*:
   - `hashCode()` returns `getClass().hashCode()` (a constant per entity class—never changes across state transitions).
   - `equals()` uses `Hibernate.getClass(this) == Hibernate.getClass(o)` (or `o instanceof Order other`) and `id != null && Objects.equals(id, other.id)`.

---

## 3. Practical Code / Config Example

```java
// Order.java — Modern Hibernate 6.6 + Java 21 entity using SEQUENCE & safe equals/hashCode
package com.example.orders.domain;

import jakarta.persistence.*;
import org.hibernate.proxy.HibernateProxy;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.Objects;

@Entity
@Table(name = "orders", indexes = {
    @Index(name = "idx_orders_customer_id", columnList = "customer_id")
})
public class Order {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "orders_seq_gen")
    @SequenceGenerator(
        name = "orders_seq_gen",
        sequenceName = "orders_seq",
        allocationSize = 50 // MUST match Flyway: CREATE SEQUENCE orders_seq INCREMENT BY 50
    )
    private Long id;

    @Column(name = "order_number", nullable = false, unique = true, updatable = false, length = 36)
    private String orderNumber; // Immutable business key

    @Enumerated(EnumType.STRING) // NEVER use EnumType.ORDINAL — reordering enum values corrupts DB
    @Column(nullable = false, length = 20)
    private OrderStatus status;

    @Column(name = "total_amount", nullable = false, precision = 12, scale = 2)
    private BigDecimal totalAmount;

    @Version // Optimistic locking (covered in Note 08)
    private Long version;

    @Embedded // Value object: flattens columns into the 'orders' table (zero extra join)
    private ShippingAddress shippingAddress;

    @Column(name = "created_at", nullable = false, updatable = false)
    private Instant createdAt;

    protected Order() {
        // Required by JPA spec (public or protected no-arg constructor for proxy creation)
    }

    // --- Safe equals & hashCode for JPA entities (proxy-safe, state-transition-safe) ---
    @Override
    public final boolean equals(Object o) {
        if (this == o) return true;
        if (o == null) return false;
        Class<?> oEffectiveClass = o instanceof HibernateProxy proxy
            ? proxy.getHibernateLazyInitializer().getPersistentClass()
            : o.getClass();
        Class<?> thisEffectiveClass = this instanceof HibernateProxy proxy
            ? proxy.getHibernateLazyInitializer().getPersistentClass()
            : this.getClass();
        if (thisEffectiveClass != oEffectiveClass) return false;
        Order other = (Order) o;
        return getId() != null && Objects.equals(getId(), other.getId());
    }

    @Override
    public final int hashCode() {
        return this instanceof HibernateProxy proxy
            ? proxy.getHibernateLazyInitializer().getPersistentClass().hashCode()
            : getClass().hashCode();
    }

    public Long getId() { return id; }
    // ... remaining getters/domain methods (avoid blind setters on id/version)
}
```

```java
// ShippingAddress.java — @Embeddable Value Object
package com.example.orders.domain;

import jakarta.persistence.Column;
import jakarta.persistence.Embeddable;

@Embeddable
public class ShippingAddress {
    @Column(name = "ship_street", length = 200)
    private String street;

    @Column(name = "ship_city", length = 100)
    private String city;

    @Column(name = "ship_postal_code", length = 20)
    private String postalCode;

    protected ShippingAddress() {}
}
```

### UUIDv7 in Hibernate 6.6 (When Distributed IDs Are Needed)

```java
@Id
@GeneratedValue
@UuidGenerator(style = UuidGenerator.Style.TIME) // Time-ordered UUIDv7: avoids B-Tree fragmentation!
private UUID id;
```

### Auditing: Spring Data Auditing vs Hibernate Envers

- **Spring Data Auditing** (`@CreatedDate`, `@LastModifiedDate`, `@CreatedBy`, `@LastModifiedBy` with `@EntityListeners(AuditingEntityListener.class)` and `@EnableJpaAuditing`): Tracks *who/when* on the current row. Lightweight, zero extra tables.
- **Hibernate Envers** (`@Audited`): Maintains full historical revisions in `*_AUD` tables. High write/storage overhead; use only for compliance/audit-trail requirements.

---

## 4. Trade-offs & Comparisons

### `Long` (`SEQUENCE`) vs `UUIDv7` (`@UuidGenerator`)

| Dimension | `Long` (`SEQUENCE`) | `UUIDv7` (`Style.TIME`) |
|---|---|---|
| **Storage Size** | 8 bytes (`BIGINT`) | 16 bytes (`UUID`) — doubles PK & every FK/secondary index size |
| **Index Locality** | Strictly sequential | Time-ordered (mostly sequential) |
| **Multi-Region / Client Gen** | Requires DB sequence round-trip | Can be generated anywhere without coordination |
| **External Exposure** | Enumeration risk if exposed in URLs (`/orders/1001`) | Non-guessable (or keep `Long` internal PK + `UUID` public `orderNumber`) |

> **Best Practice:** Use `BIGINT` (`SEQUENCE`) as the internal PK for compact joins/indexes, and expose a `UUID` or `orderNumber` as the public API identifier.

---

## 5. Gotchas

> **⚠️ Gotcha: `@Data` or `@EqualsAndHashCode` from Lombok on `@Entity`.**  
> Lombok's `@Data` generates `equals`, `hashCode`, and `toString` touching **all fields**—including lazy `@OneToMany` / `@ManyToOne` associations. Calling `log.info("Order: {}", order)` or putting `order` in a `HashSet` will trigger unexpected SQL queries or `LazyInitializationException`. Never use `@Data` on JPA entities; use `@Getter`/`@Setter` selectively and write explicit `equals`/`hashCode`.

> **⚠️ Gotcha: `@Enumerated(EnumType.ORDINAL)` (the JPA default!).**  
> If you omit `@Enumerated(EnumType.STRING)`, JPA stores `0, 1, 2`. Inserting a new enum constant anywhere except the end silently corrupts existing database rows. Always use `EnumType.STRING`.

> **⚠️ Gotcha: `final` class or `final` methods on `@Entity`.**  
> Hibernate generates runtime subclasses (`HibernateProxy`) for lazy loading. If the entity class or its persistent methods are `final`, Hibernate **cannot create a proxy** and silently falls back to **eager** fetching.

---

## 6. Interview Tips

> **🎯 Interview Tip (ID Generation):**  
> *"On PostgreSQL, I default to `GenerationType.SEQUENCE` with `allocationSize = 50` matching `INCREMENT BY 50` in Flyway. `GenerationType.IDENTITY` forces Hibernate to execute the `INSERT` immediately at `persist()` time to obtain the DB-generated key, which silently disables JDBC insert batching."*

> **🎯 Interview Tip (`equals`/`hashCode`):**  
> *"For JPA entities without an immutable natural key, I use a constant `hashCode()` based on the persistent class and an `equals()` that compares `HibernateProxy`-unwrapped classes plus a non-null `id`. That keeps `HashSet` behavior stable across transient-to-persistent transitions without triggering lazy-loading."*
