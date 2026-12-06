# 04 — Relationships & Fetching Strategies

> **Prerequisites:** [02 — Entity Mapping & Identifiers](02-entity-mapping-and-identifiers.md), [03 — Entity Lifecycle & Persistence Context](03-entity-lifecycle-and-persistence-context.md)  
> **Pinned Stack:** Java 21 · Spring Boot 3.4.x · Hibernate ORM 6.6.x · PostgreSQL 16

---

## 1. Concept / Mental Model

Object references in Java are **unidirectional pointers**; relational tables use **foreign keys**. Bridging the two requires understanding three rules:

1. **Owning Side vs Inverse Side:** In a bidirectional relationship, **only the side that owns the foreign key column** (`@JoinColumn`) controls database writes. The `mappedBy` side is read-only from Hibernate's perspective.
2. **FetchType Defaults Are Dangerous:**
   - `@ManyToOne` / `@OneToOne` → **`EAGER`** by default (JPA spec trap!).
   - `@OneToMany` / `@ManyToMany` → **`LAZY`** by default.
   **Rule:** Set **every** association to `FetchType.LAZY`, and fetch associations explicitly per use case (`JOIN FETCH`, `@EntityGraph`, DTO projection).
3. **Hibernate Proxies:** Lazy associations are implemented via runtime subclasses (`HibernateProxy` for to-one, `PersistentBag`/`PersistentSet` for to-many) that intercept method calls and initialize on first access.

---

## 2. How It Works (Internals)

### Bidirectional `@OneToMany` / `@ManyToOne` (`Order` ↔ `OrderItem`)

```text
Order (Inverse Side: mappedBy = "order")          OrderItem (Owning Side: @JoinColumn("order_id"))
┌──────────────────────────────────────┐          ┌──────────────────────────────────────────────┐
│ @OneToMany(mappedBy = "order",       │ 1      N │ @ManyToOne(fetch = FetchType.LAZY)           │
│   cascade = CascadeType.ALL,         │◄────────►│ @JoinColumn(name = "order_id", nullable=false)│
│   orphanRemoval = true)              │          │ private Order order;                         │
│ private List<OrderItem> items;       │          └──────────────────────────────────────────────┘
└──────────────────────────────────────┘
```

- If you do `order.getItems().add(item)` **without** `item.setOrder(order)`, Hibernate inserts `OrderItem` with `order_id = NULL` (or fails `NOT NULL` constraint) because `Order.items` has `mappedBy` and is ignored during FK persistence.
- **Always write helper methods** (`order.addItem(item)` / `order.removeItem(item)`) that synchronize **both** sides in memory.

### The `@OneToOne` Lazy-Loading Trap (`Order` ↔ `Payment`)

Why does `@OneToOne(fetch = FetchType.LAZY)` on the **parent (inverse)** side (`Order.payment`) **still trigger an eager `SELECT`**?

Because Hibernate must decide whether to set `order.payment = null` or `order.payment = PaymentProxy`. Since the `order_id` FK lives in the `payments` table (not `orders`), Hibernate **cannot know if a `Payment` row exists without querying `payments`**!

**The Fix: `@MapsId` (Shared Primary Key)**
Make `Payment` share `Order`'s primary key (`payment.id == order.id`), and query from the owning side or make the association unidirectional from `Payment` → `Order`:

```java
@Entity
@Table(name = "payments")
public class Payment {
    @Id
    private Long id; // Same value as order.id — no separate sequence needed!

    @OneToOne(fetch = FetchType.LAZY, optional = false)
    @MapsId // Shares PK with Order; FK is also PK
    @JoinColumn(name = "id")
    private Order order;
}
```
With `@MapsId`, you don't even need a bidirectional `@OneToOne` on `Order`—you can simply call `paymentRepository.findById(orderId)` when needed, eliminating the extra `SELECT` completely.

### Cascade Types & `orphanRemoval`

| Setting | Behavior | When to Use |
|---|---|---|
| `CascadeType.PERSIST` / `MERGE` | Propagates `persist`/`merge` to children | Parent-child aggregates (`Order` → `OrderItem`) |
| `CascadeType.REMOVE` | Deleting `Order` deletes all `OrderItem`s | Strict ownership; **NEVER** put on `@ManyToOne` or `@ManyToMany`! |
| `CascadeType.ALL` | `PERSIST + MERGE + REMOVE + REFRESH + DETACH` | Aggregate root → owned value entities (`Order` → `OrderItem`) |
| `orphanRemoval = true` | Removing an `OrderItem` from `order.getItems()` **deletes** its DB row on flush | When child cannot exist outside parent aggregate |

### `@ManyToMany` — Why You Should Model the Join Entity Instead

Using `@ManyToMany` with `List<T>` has two severe drawbacks:
1. **Inefficient SQL:** Removing 1 element from a `@ManyToMany` `List` causes Hibernate to **`DELETE` ALL rows** for that parent in the join table and re-`INSERT` the remaining N-1 rows! (Using `Set` avoids this, but still has limitation #2.)
2. **No Extra Columns:** You cannot add `addedAt`, `quantity`, or `discount` to an implicit join table.

**Best Practice:** Replace `@ManyToMany` with an explicit join entity (e.g., `Order` `1:N` `OrderItem` `N:1` `Product`).

---

## 3. Practical Code / Config Example

```java
// Order.java (Aggregate Root)
@Entity
@Table(name = "orders")
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "orders_seq_gen")
    @SequenceGenerator(name = "orders_seq_gen", sequenceName = "orders_seq", allocationSize = 50)
    private Long id;

    // ALWAYS override @ManyToOne default EAGER -> LAZY
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "customer_id", nullable = false)
    private Customer customer;

    @OneToMany(
        mappedBy = "order",
        cascade = CascadeType.ALL,
        orphanRemoval = true
    )
    private List<OrderItem> items = new ArrayList<>();

    // Bidirectional sync helpers — prevents out-of-sync 1st-level cache & null FKs
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this);
    }

    public void removeItem(OrderItem item) {
        items.remove(item);
        item.setOrder(null);
    }
}
```

```java
// OrderItem.java (Owning Side)
@Entity
@Table(name = "order_items")
public class OrderItem {
    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "order_items_seq_gen")
    @SequenceGenerator(name = "order_items_seq_gen", sequenceName = "order_items_seq", allocationSize = 50)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id", nullable = false)
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "product_id", nullable = false)
    private Product product;

    private int quantity;
    private BigDecimal unitPrice;

    void setOrder(Order order) { this.order = order; }
}
```

---

## 4. Gotchas

> **⚠️ Gotcha: `@ManyToOne` and `@OneToOne` default to `FetchType.EAGER`.**  
> Leaving `@ManyToOne` without `fetch = FetchType.LAZY` causes Hibernate to join or fire extra `SELECT`s for `Customer` on *every* `Order` load—even when you only needed `order.getStatus()`.

> **⚠️ Gotcha: `CascadeType.REMOVE` on `@ManyToOne` or `@ManyToMany`.**  
> Putting `CascadeType.REMOVE` on `OrderItem.order` or `OrderItem.product` means deleting one `OrderItem` deletes the entire `Order` or `Product`! Cascade `REMOVE` should only ever flow **downward** from Aggregate Root to owned children.

> **⚠️ Gotcha: `LazyInitializationException` in Controllers / Async Threads.**  
> Accessing `order.getItems().size()` after the `@Transactional` service method returns (when `open-in-view: false`) throws `LazyInitializationException`. Never fix this by switching to `EAGER` or enabling OSIV—fetch what the endpoint needs in the query (`JOIN FETCH` / `@EntityGraph` / DTO projection).

---

## 5. Interview Tips

> **🎯 Interview Tip:**  
> *"I enforce `FetchType.LAZY` on all `@ManyToOne` and `@OneToOne` associations because JPA defaults them to `EAGER`. For `@OneToOne`, lazy loading on the inverse side still fires an extra `SELECT` unless you use `@MapsId` to share the primary key and keep the association unidirectional from the child. And I avoid `@ManyToMany` in favor of an explicit join entity so we can attach attributes and avoid Hibernate's delete-all/re-insert behavior."*
