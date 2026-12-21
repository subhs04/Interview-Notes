# 04 — ER Diagrams & Data Modeling

> **Tracker ID:** `AD-04`  
> **Prerequisites:** `01-c4-model-diagrams.md` (`AD-01`)  
> **Pinned Standards & Stack:** Crow's Foot ER Notation · Mermaid `erDiagram` · PostgreSQL 16 · Java 21 · Spring Data JPA / Hibernate 6

---

## 1. Concept / Mental Model

In system design interviews, drawing microservices and Kafka arrows is only half the story. The moment an interviewer asks: *"Walk me through your database schema, primary keys, and how you prevent overselling or double-charging,"* you need **Entity-Relationship (ER) modeling**.

Data modeling happens at three progressive levels of rigor—confusing them wastes interview time:

```text
  Level             Target Audience          Contains                           Omit at This Level
  ───────────────────────────────────────────────────────────────────────────────────────────────────
  1. Conceptual     Product + Architects     Core domain entities &             Column types, FKs,
     ER Model       (Minutes 10–15)          high-level relationships (M:N)     indexes, join tables
        │
        ▼ Resolve M:N into join entities, assign attributes & PK/FKs
  2. Logical        Backend Engineers        Normalized attributes, PK/FKs,     Engine-specific types
     ER Model       (Minutes 15–25)          exact Crow's Foot cardinalities    (JSONB, TIMESTAMPTZ,
        │                                    & domain constraints               GIN indexes, partitions)
        ▼ Map to PostgreSQL 16 / DB-per-Service physical tables
  3. Physical       DBAs + Spring/JPA Devs   Exact DDL types, UUIDv7/BIGINT,    —
     ER Model       (Deep Dive)              UNIQUE constraints, indexes,
                                             soft-delete & outbox columns
```

> **Core Mental Model:** In a **microservices** architecture, **never draw cross-database Foreign Keys**. `PaymentIntent.order_id` references an `Order` in another bounded context by **value (logical reference / correlation ID)**, not by a PostgreSQL `FOREIGN KEY` constraint. Draw separate bounded ERD islands per service (`orders_db`, `pay_db`, `inv_db`).

---

## 2. How It Works (Notation & Modeling Mechanics)

### 2.1 Crow's Foot Cardinality Notation (Standard in Industry & Mermaid)

Every relationship line has **two symbols** on each end: **inner = minimum optionality** (`0` or `1`), **outer = maximum cardinality** (`1` or `many`).

| Notation (Left/Right) | Mermaid Syntax | Meaning | Checkout Domain Example |
|-----------------------|----------------|---------|-------------------------|
| `──||` (One and only one) | `||` | Mandatory single (`1..1`) | An `ORDER_ITEM` belongs to **exactly one** `ORDER` |
| `──o|` (Zero or one) | `o|` | Optional single (`0..1`) | An `ORDER` has **zero or one** `SHIPMENT` (until dispatched) |
| `──|<` (One or many) | `|{` | Mandatory many (`1..*`) | An `ORDER` must contain **at least one** `ORDER_ITEM` |
| `──o<` (Zero or many) | `o{` | Optional many (`0..*`) | A `CUSTOMER` places **zero or many** `ORDER`s |
| **Identifying vs. Non-Identifying** | Solid `--` vs. Dashed `..` | **Solid (`--`):** Child's PK depends on Parent's PK (Weak entity). **Dashed (`..`):** Child has its own independent PK. | `ORDER --|{ ORDER_ITEM` (Weak) vs. `SKU ..o{ STOCK_RESERVATION` |

### 2.2 Strong vs. Weak Entities

- **Strong Entity:** Exists independently with its own natural or surrogate primary key (e.g., `ORDER`, `SKU`, `PAYMENT_INTENT`).
- **Weak Entity:** Cannot exist meaningfully without its parent/owner entity and often derives identity or lifecycle strictly from the parent (e.g., `ORDER_ITEM` without `ORDER`, or `PAYMENT_ATTEMPT` without `PAYMENT_INTENT`). In PostgreSQL, weak entities always enforce `ON DELETE CASCADE` (if hard-deleted) or belong to the same **DDD Aggregate** (`AC-03`).

### 2.3 Key Strategy: Natural vs. Surrogate (`BIGINT` vs. `UUIDv4` vs. `UUIDv7`)

| Key Type | Pros | Cons | Verdict for Checkout Platform |
|----------|------|------|-------------------------------|
| **Natural Key** (e.g., `email`, `sku_code`) | Human-readable; avoids extra surrogate lookup | Mutable (emails change!), wide composite FKs, leaks PII in URLs | **Use as `UNIQUE` business constraint**, rarely as PK (except immutable codes like `currency_code`) |
| **Surrogate `BIGINT` (`IDENTITY` / Sequence)** | Tiny (`8 bytes`), monotonically increasing = zero B-Tree page splits, fastest joins | Leaks business volume (`/orders/10423`), requires DB roundtrip before ID exists, hard to merge shards | Great for **high-churn internal append tables** (`outbox_events`, `payment_ledger_entries`) |
| **Surrogate `UUIDv4` (Random)** | Globally unique, generated client/app-side, safe in public APIs | **16 bytes + random insertion causes severe PostgreSQL B-Tree fragmentation & buffer-pool cache thrashing** at scale | **Avoid for high-write transactional PKs** |
| **Surrogate `UUIDv7` (Time-ordered, RFC 9562)** | Globally unique, safe for distributed services/sharding, **time-sorted prefix preserves B-Tree locality** | Slightly wider (`16 bytes` vs `8 bytes`) | **Recommended PK for `orders`, `payment_intents`, `stock_reservations`** |

### 2.4 Financial Auditability, Optimistic Locking & Soft Deletes

- **Optimistic Locking (`version BIGINT`):** Prevents lost updates when concurrent webhook + user cancellation hit the same `Order` or `PaymentIntent` (`WHERE id = ? AND version = ?`).
- **Audit Columns:** Every mutable business table includes `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ` (and `created_by` / `correlation_id` for compliance).
- **Soft Deletes (`deleted_at TIMESTAMPTZ NULL`) vs. Status Lifecycle:**
  - **Financial/Order entities (`orders`, `payment_intents`):** **NEVER soft-delete or hard-delete**; model cancellation/refund as explicit immutable state transitions (`CANCELLED`, `REFUNDED`) plus an append-only ledger.
  - **Catalog/Config entities (`skus`, `shipping_addresses`):** Soft delete via `deleted_at` works, **but breaks naive `UNIQUE` constraints** unless you use a PostgreSQL partial unique index: `CREATE UNIQUE INDEX uq_sku_active ON skus(sku_code) WHERE deleted_at IS NULL;`.

---

## 3. Practical ER Diagrams & Schema Design (Checkout Platform)

### 3.1 Logical & Physical ERD Across Microservice Boundaries (Mermaid `erDiagram`)

Notice two crucial senior-level design decisions below:
1. **DB-per-Service Isolation:** `orders_db`, `pay_db`, and `inv_db` are separate schemas/databases. Cross-service IDs (`order_id`, `sku`) are **logical references**, never cross-DB foreign keys.
2. **Intentional Denormalization:** `ORDER_ITEM` snapshots `unit_price_minor` and `product_title` at checkout time—so future catalog price changes never retroactively alter historical orders!

```mermaid
erDiagram
    %% ========================
    %% BOUNDED CONTEXT: ORDERS (orders_db)
    %% ========================
    ORDERS {
        uuid id PK "UUIDv7"
        uuid customer_id "Logical ref to Customer/IdP"
        varchar idempotency_key UK "Unique client retry key"
        varchar status "PENDING|CONFIRMED|CANCELLED|FAILED"
        bigint total_minor "Amount in cents (no float!)"
        char_3 currency "ISO-4217 e.g. USD"
        jsonb shipping_address_snapshot "Point-in-time address"
        bigint version "Optimistic lock"
        timestamptz created_at
        timestamptz updated_at
    }

    ORDER_ITEMS {
        uuid id PK "UUIDv7"
        uuid order_id FK "References ORDERS.id"
        varchar sku "Logical ref to Inventory"
        varchar title_snapshot "Denormalized at checkout"
        int quantity "CHECK > 0"
        bigint unit_price_minor "Snapshotted price in cents"
    }

    ORDER_OUTBOX {
        bigint id PK "Monotonic sequence"
        uuid aggregate_id "orders.id"
        varchar event_type "OrderConfirmed, OrderCancelled"
        jsonb payload
        varchar status "PENDING|PUBLISHED"
        timestamptz created_at
    }

    ORDERS ||--|{ ORDER_ITEMS : "contains (1..*)"
    ORDERS ||--o{ ORDER_OUTBOX : "emits atomically (0..*)"

    %% ========================
    %% BOUNDED CONTEXT: PAYMENTS (pay_db)
    %% ========================
    PAYMENT_INTENTS {
        uuid id PK "UUIDv7"
        uuid order_id UK "Logical ref (no cross-DB FK)"
        varchar idempotency_key UK "Matches checkout attempt"
        varchar psp_reference UK "Stripe pi_xxx (nullable pre-call)"
        bigint amount_minor
        char_3 currency
        varchar status "PENDING|AUTHORIZED|CAPTURED|FAILED|REFUNDED"
        bigint version
        timestamptz created_at
        timestamptz updated_at
    }

    PAYMENT_LEDGER_ENTRIES {
        bigint id PK "Append-only immutable audit"
        uuid payment_intent_id FK
        varchar entry_type "AUTH|CAPTURE|REFUND|CHARGEBACK"
        bigint delta_minor "Signed cents"
        varchar psp_event_id UK "Webhook deduplication key"
        timestamptz occurred_at
    }

    PAYMENT_INTENTS ||--o{ PAYMENT_LEDGER_ENTRIES : "records immutable events (0..*)"

    %% ========================
    %% BOUNDED CONTEXT: INVENTORY (inv_db)
    %% ========================
    SKUS {
        varchar sku PK "Natural immutable SKU code"
        int available_qty "CHECK >= 0"
        int reserved_qty "CHECK >= 0"
        bigint version "Optimistic lock"
        timestamptz deleted_at "Soft delete (nullable)"
    }

    STOCK_RESERVATIONS {
        uuid id PK "UUIDv7"
        varchar sku FK
        uuid order_id "Logical ref to ORDERS.id"
        int qty "CHECK > 0"
        varchar status "ACTIVE|COMMITTED|RELEASED|EXPIRED"
        timestamptz expires_at "TTL safety net (5m)"
        timestamptz created_at
    }

    SKUS ||--o{ STOCK_RESERVATIONS : "allocates (0..*)"
```

### 3.2 Physical PostgreSQL 16 DDL Highlights & Java 21 Mapping

Notice how physical modeling enforces invariants **in the database**, not just in Java service code (defense in depth):

```sql
-- orders_db physical table (PostgreSQL 16)
CREATE TABLE orders (
    id                        UUID PRIMARY KEY,           -- Generated in Java via UUIDv7
    customer_id               UUID         NOT NULL,
    idempotency_key           VARCHAR(128) NOT NULL,
    status                    VARCHAR(32)  NOT NULL,
    total_minor               BIGINT       NOT NULL CHECK (total_minor >= 0),
    currency                  CHAR(3)      NOT NULL,
    shipping_address_snapshot JSONB        NOT NULL,      -- Intentional snapshot denormalization
    version                   BIGINT       NOT NULL DEFAULT 0,
    created_at                TIMESTAMPTZ  NOT NULL DEFAULT now(),
    updated_at                TIMESTAMPTZ  NOT NULL DEFAULT now(),
    CONSTRAINT uq_orders_customer_idemp UNIQUE (customer_id, idempotency_key)
);

-- Covering partial index for background reconciliation of stuck orders
CREATE INDEX idx_orders_pending_verification
    ON orders (updated_at)
    WHERE status = 'PAYMENT_PENDING_VERIFICATION';
```

And the matching **Java 21 / Spring Data JPA (Hibernate 6)** entity skeleton:

```java
@Entity
@Table(name = "orders")
public class OrderEntity {

    @Id
    private UUID id; // App-assigned UUIDv7 (avoids extra DB sequence roundtrip & B-Tree fragmentation)

    @Column(name = "customer_id", nullable = false, updatable = false)
    private UUID customerId;

    @Column(name = "idempotency_key", nullable = false, updatable = false)
    private String idempotencyKey;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private OrderStatus status;

    @Column(name = "total_minor", nullable = false)
    private long totalMinor; // Store money as minor integer units + ISO currency, never double/float

    @Version
    private long version;    // Maps directly to optimistic lock column

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItemEntity> items = new ArrayList<>();
}
```

---

## 4. Trade-offs & Comparisons

### 4.1 Normalization (3NF) vs. Intentional Denormalization

| Dimension | Normalized (3NF) | Intentional Denormalization (Snapshots / Read Models) |
|-----------|------------------|-------------------------------------------------------|
| **Data Integrity** | Single source of truth; no update anomalies | Historical accuracy preserved when upstream mutates (`unit_price_snapshot`, `shipping_address_snapshot`) |
| **Query Cost** | Requires multi-table or cross-service joins | Single-table read (`O(1)` PK lookup); eliminates cross-service runtime coupling |
| **Storage & Sync** | Minimal storage | Slight duplication; requires clear ownership of whether data is **immutable snapshot** vs. **event-synced projection** |
| **Checkout Verdict** | Use 3NF **inside** each service boundary (`ORDER` ↔ `ORDER_ITEMS`) | Always **snapshot** cross-context data (`price`, `address`, `sku_title`) at order creation time |

### 4.2 Conceptual vs. Logical vs. Physical Modeling in Interviews

| Interview Phase | Model to Draw | Time Budget | Key Signal to Show |
|-----------------|---------------|-------------|--------------------|
| **Schema Framing** | Conceptual / Logical | 2–3 mins | Entities, 1:N / M:N resolved, clear DB-per-service ownership |
| **Correctness Deep Dive** | Physical | 3–5 mins | `BIGINT` money (`total_minor`), `UUIDv7`, `UNIQUE(customer_id, idempotency_key)`, `@Version`, partial indexes, `CHECK` constraints |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha 1 — Using Floating-Point (`FLOAT`/`DOUBLE`) for Money:**  
> Never model `amount` or `unit_price` as `DOUBLE` or `FLOAT` in an ER diagram—binary floating-point cannot represent `0.10` or `19.99` accurately. Use `BIGINT` minor units (`total_minor` in cents) + `CHAR(3) currency`, or `NUMERIC(19, 4)` when sub-cent precision (FX/tax) is required.

> **⚠️ Gotcha 2 — Unresolved `M:N` Relationships & Cross-Service Foreign Keys:**  
> Leaving `ORDER o{--o{ PRODUCT` un-resolved in a Logical/Physical ERD hides where `quantity` and `unit_price_snapshot` live—always resolve `M:N` into an associative entity (`ORDER_ITEMS`). Equally bad: drawing a hard SQL `FOREIGN KEY` from `orders_db.order_items.sku` to `inv_db.skus.sku` violates microservice database isolation.

> **⚠️ Gotcha 3 — `UUIDv4` Primary Keys on High-Throughput PostgreSQL Tables:**  
> Random `UUIDv4` keys scatter inserts across every leaf page of the primary B-Tree index, causing massive write amplification, page splits, and WAL bloat at scale. Use **`UUIDv7`** (time-ordered) or `BIGINT GENERATED ALWAYS AS IDENTITY` for append-heavy tables like `order_outbox` and `payment_ledger_entries`.

> **⚠️ Gotcha 4 — Soft Delete Breaking `UNIQUE` Constraints & Cascading Queries:**  
> Adding `deleted_at` without rewriting queries causes "deleted" rows to leak into reports, and breaks unique keys when a user re-creates an entity with the same natural key (`sku_code`). Always pair `deleted_at` with partial unique indexes (`WHERE deleted_at IS NULL`) and Hibernate `@SQLRestriction("deleted_at IS NULL")`, or avoid soft-deletes entirely on transactional ledgers in favor of explicit lifecycle statuses.

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip 1 — Explicitly Call Out Snapshot Denormalization:**  
> When adding `ORDER_ITEMS`, say: *"Notice I'm storing `unit_price_minor` and `title_snapshot` directly on `order_items` rather than looking up the Product catalog dynamically. An order is a legal financial receipt—if the catalog team changes a product's price tomorrow, yesterday's order must never change."*

> **🎯 Interview Tip 2 — Anchor Idempotency & Concurrency in the Schema:**  
> Don't just wave your hands about "we'll check Redis." Point directly to your physical ERD: *"We enforce zero double-orders with `UNIQUE (customer_id, idempotency_key)` on `orders`, prevent lost updates on concurrent webhooks with a `version` optimistic-lock column, and prevent overselling inventory with `CHECK (available_qty >= 0)` directly in PostgreSQL."*

> **🎯 Interview Tip 3 — Distinguish Transactional State from Append-Only Ledgers:**  
> Senior Payment/FinTech interviewers love seeing `PAYMENT_INTENTS` (current mutable state) paired with `PAYMENT_LEDGER_ENTRIES` (immutable append-only audit log with `psp_event_id UNIQUE` for webhook deduplication). It proves you design for reconciliation and financial auditability from day one.
