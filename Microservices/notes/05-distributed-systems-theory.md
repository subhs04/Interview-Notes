# 05 — Distributed Systems Theory (CAP, PACELC, Consistency, Hashing, Locks & Clocks)

> **Tracker ID:** `MS-05`  
> **Prerequisites:** `MS-03` (Distributed Data & Sagas), `MS-04` (Resilience)  
> **Pinned Stack:** Conceptual Foundations · Java 21 · PostgreSQL · Redis · etcd / ZooKeeper · Apache Kafka 3.x

---

## 1. Concept / Mental Model

In a single JVM, memory is shared, calls are reliable, and `System.nanoTime()` orders events cleanly. In a distributed system, **nodes share nothing, packets drop or arrive late, processes pause arbitrarily (GC stop-the-world), and physical clocks drift**.

Every classic distributed failure stems from ignoring the **8 Fallacies of Distributed Computing** (assuming the network is reliable, latency is zero, bandwidth is infinite, topology doesn't change, and there is one global clock).

```text
  Single-Node Reality                    Distributed Reality
  ───────────────────                    ───────────────────
  • Method call = deterministic          • Partial failure (request committed, ACK lost)
  • One authoritative clock              • NTP clock drift & backward jumps
  • Shared lock = mutex                  • STW GC pause invalidates lease -> Split-Brain write!
```

> **Core Mental Model:** In distributed architectures, you never eliminate trade-offs—you **explicitly choose** what to sacrifice (consistency vs. availability vs. latency) and **protect correctness with fencing, idempotency, and quorums** rather than trusting clocks or naive locks.

---

## 2. How It Works (Internals & Mechanics)

### 2.1 CAP & PACELC Theorems
- **CAP Theorem:** Under a **Network Partition (P)**—which *will* happen in any distributed network—a replicated data store must choose between:
  - **CP (Consistency / Linearizability):** Reject writes (or reads from isolated minority) to prevent stale/divergent data (e.g., etcd, ZooKeeper, HBase, single-leader RDBMS with sync replication).
  - **AP (Availability):** Every non-failing node continues answering requests, risking stale reads or write conflicts to reconcile later (e.g., DynamoDB/Cassandra default configs).
  - *Important:* **"CA" doesn't exist across a network**; a single-node Postgres isn't distributed across a partition.
- **PACELC Theorem (Abadi, 2012) — The Practical Extension:**
  - **If Partition (P):** choose **A** or **C**.
  - **Else (E — normal healthy operation!):** choose **Latency (L)** or **Consistency (C)**.
  - *Why PACELC matters in interviews:* Most of the time there is no partition, yet **synchronous quorum replication adds latency (`PC/EC`)** whereas **async replication is fast (`PA/EL`)** at the risk of losing recent writes on primary failover.

### 2.2 Consistency Models Spectrum
Strongest (highest latency/coordination) → Weakest (lowest latency, highest availability):
1. **Linearizability (Strong Consistency):** Once a write completes, *every* subsequent read anywhere sees that value (behaves as a single atomic copy). Expensive—requires leader or consensus quorum (Raft/Paxos).
2. **Sequential Consistency:** All nodes see operations in the same total order, though not necessarily matching real-time wall-clock order.
3. **Causal Consistency:** Operations that are causally related (e.g., comment after post) are seen in order by everyone; concurrent unrelated operations may appear in different orders.
4. **Session Guarantees (Practical Sweet Spot):**
   - **Read-Your-Writes:** A customer who places order #123 immediately sees order #123 (e.g., route that user's reads to the primary DB for 5 seconds, or read from session/token).
   - **Monotonic Reads:** Once a user sees state `SHIPPED`, a subsequent refresh hitting a lagging replica never regresses to `PAID`.
5. **Eventual Consistency:** If writes stop, all replicas eventually converge (e.g., DNS, Kafka-fed CQRS projections).

### 2.3 Consistent Hashing & Virtual Nodes
Naive sharding (`shard = hash(orderId) % N`) breaks when scaling from `N=4` to `N=5` nodes: nearly **80% of keys remap**, causing massive cache misses or data movement.
- **Consistent Hashing Ring:** Hash both **nodes** and **keys** onto a $[0, 2^{32}-1]$ ring; each key belongs to the first node clockwise. Adding/removing 1 node only moves ~$1/N$ of keys!
- **Virtual Nodes (vnodes):** Placing each physical node at 100–200 positions on the ring prevents **data skew** (uneven ring arcs) and spreads re-balancing load smoothly across all surviving nodes when one dies. Used by Cassandra, DynamoDB, Redis Cluster (hash slots), and sticky load balancers.

### 2.4 Distributed Locks, Leases & Fencing Tokens
Using Redis `SET lock:sku123 <uuid> NX PX 10000` is fine for **efficiency** (preventing duplicate background work), **NOT for strict correctness** on its own:

```text
  THE GC PAUSE / ZOMBIE LOCK BUG (Why Fencing Tokens Are Mandatory)
  Client A acquires Lock (token=33, TTL=10s)
  Client A hits 12s Stop-The-World GC pause ──► Lock expires in Redis!
  Client B acquires Lock (token=34) ──► writes Inventory (token=34) to DB
  Client A wakes up (still thinks it holds lock!) ──► writes stale data (token=33)
     ├── Without fencing token: Client A OVERWRITES Client B's state!
     └── With fencing token:    Storage checks (33 < 34) and REJECTS Client A!
```

- **Fencing Token:** A monotonically increasing number issued by the lock service (e.g., ZooKeeper `zxid` or etcd `revision`, or DB sequence) on every lock acquisition. The **storage layer** persists `last_token` and rejects any write with `token <= last_token`.
- **Redlock Caveat (Martin Kleppmann's Critique):** Redis `SET NX` + `Redlock` (multi-master quorum) has no monotonic fencing token and relies on bounded clock drift across nodes. For strict mutual exclusion / leader election, prefer **etcd / ZooKeeper (Raft/Zab consensus)** or **PostgreSQL optimistic locking / advisory locks + fencing** in the same DB you're mutating!

### 2.5 Leader Election & Split-Brain
- **Consensus / Quorum ($Q = \lfloor N/2 \rfloor + 1$):** With $N=3$ nodes, quorum is 2 (tolerates 1 failure); with $N=5$, quorum is 3 (tolerates 2). Always run an **odd number** of consensus nodes (an even number like 4 has the same fault tolerance as 3, with higher coordination cost).
- **Split-Brain:** A network partition isolates the old leader, which keeps serving writes while the majority elects a new leader. Prevented by **quorum leases** (leader steps down if it cannot renew quorum heartbeat) and **fencing tokens** at storage.

### 2.6 Clocks, Ordering & Distributed IDs
- **Physical Wall Clocks (`System.currentTimeMillis()`):** Synchronized via NTP, which can **jump backwards** or drift by tens/hundreds of milliseconds. **Never** use wall-clock timestamps across servers to decide "who won" (Last-Write-Wins drops updates silently) or to measure elapsed durations (`System.nanoTime()` is monotonic).
- **Logical Clocks:**
  - **Lamport Timestamp:** Integer counter incremented on local events and synced via `max(local, msg) + 1`. Guarantees: if $A \to B$ (causally), then $L(A) < L(B)$—though equal/greater timestamps don't prove causality.
  - **Vector Clocks:** Array of counters `[c1, c2, c3]` per node; detects both causality *and* **concurrent conflicts** (used in Dynamo-style stores to surface sibling conflicts).
- **Distributed Unique IDs:**
  - **UUIDv4 (Random):** Zero coordination, 128-bit, **terrible for B-Tree clustered indexes** (random inserts cause constant page splits, write amplification, and buffer-pool thrashing).
  - **UUIDv7 / ULID:** 48-bit millisecond timestamp prefix + random bits. Time-ordered (B-Tree append-friendly!), 128-bit standard, no central coordinator. **Best modern default.**
  - **Snowflake ID (64-bit):** `1 sign + 41-bit timestamp + 10-bit worker/datacenter ID + 12-bit sequence`. Compact `BIGINT`, time-ordered, high throughput (4096 IDs/ms/node), requires worker ID assignment + clock-rollback guard.

---

## 3. Practical Code / Config Example (Order Fulfillment Domain)

### 3.1 Fencing Token Enforcement in `inventory-service` (PostgreSQL + Java 21)

```java
// Storage-level fencing guard: prevents a paused "zombie" worker from corrupting stock
public interface InventoryStockRepository extends JpaRepository<InventoryStock, String> {

    @Modifying
    @Query("""
            UPDATE InventoryStock s
            SET s.availableQty = s.availableQty - :qty,
                s.lastFencingToken = :fencingToken
            WHERE s.sku = :sku
              AND s.availableQty >= :qty
              AND s.lastFencingToken < :fencingToken
            """)
    int deductWithFencingToken(String sku, int qty, long fencingToken);
}
```

### 3.2 Safe Redis Lock Release (Lua Script — Only Owner Can Delete)
Never do `if (redis.get(key).equals(myToken)) redis.del(key)` from Java—a GC pause between `get` and `del` can delete another worker's newly acquired lock! Always make compare-and-delete **atomic** in Redis Lua:

```lua
-- Atomic compare-and-delete for efficiency locks (e.g., preventing duplicate cron runs)
if redis.call("get", KEYS[1]) == ARGV[1] then
    return redis.call("del", KEYS[1])
else
    return 0
end
```

```java
// Generating time-ordered IDs (ULID / UUIDv7 style) vs UUIDv4 for Order primary keys
public final class OrderIds {
    // Wait-free or library-backed UUIDv7 (e.g., com.fasterxml.uuid:java-uuid-generator)
    // keeps PostgreSQL / MySQL B-Tree inserts sequential near the right edge of the index.
    public static UUID nextOrderId() {
        return Generators.timeBasedEpochRandomGenerator().generate(); // RFC 9562 UUIDv7
    }
}
```

---

## 4. Trade-offs & Comparisons

### Distributed Lock Mechanisms

| Approach | Strength | Weakness | Use Case |
|---|---|---|---|
| **DB Optimistic Lock (`@Version`)** | Zero extra infra; transactional with data | Contention retries under high write skew | **Default choice** for entity updates (`Order`, `Inventory`) |
| **Redis `SET NX PX` (+ Lua)** | Ultra-fast, low latency | No fencing token; unsafe across GC pauses / failover | Efficiency locks (deduping scheduled jobs, best-effort) |
| **etcd / ZooKeeper Lease + Token** | Consensus-backed (CP); provides monotonic **fencing token** | Extra operational cluster; higher write latency | Leader election, strict correctness locks with storage fencing |

### Distributed ID Generation

| ID Format | Size | Sortable (B-Tree Friendly) | Coordination Needed | Notes |
|---|---|---|---|---|
| **DB Sequence / Auto-Inc** | 64-bit | Yes | Central DB | Leaks business volume; bottleneck in sharded DBs |
| **UUIDv4 (Random)** | 128-bit | **No** (causes B-Tree fragmentation) | None | Fine for correlation/idempotency keys; avoid as clustered PK |
| **UUIDv7 / ULID** | 128-bit | **Yes** (ms-timestamp prefix) | None | **Recommended default** for microservice entity PKs |
| **Snowflake** | 64-bit | **Yes** | Worker ID assignment (etcd/config) | Compact `long` PK when storage footprint & cache density matter |

---

## 5. ⚠️ Gotchas

> **⚠️ Gotcha — Using `UUID.randomUUID()` (UUIDv4) as Clustered Primary Keys at Scale:**  
> On large tables (>10M rows), random UUIDv4 keys force PostgreSQL/MySQL B-Tree indexes to insert into random pages across disk, evicting working-set pages from memory and causing severe write amplification. Switch to **UUIDv7** or **Snowflake**.

> **⚠️ Gotcha — Measuring Timeouts or Ordering Events with `System.currentTimeMillis()`:**  
> NTP adjustments can step `currentTimeMillis()` **backward**, causing negative elapsed durations or skipped expirations. Always use `System.nanoTime()` (`InstantSource` / monotonic clock) for durations, and use DB sequences / Kafka offsets / Lamport or fencing tokens for event ordering.

> **⚠️ Gotcha — Treating Redis Distributed Locks as ACID Guarantees:**  
> Redis async replication can lose a newly acquired lock if the primary crashes before replicating it, letting a second client acquire the same lock simultaneously. If correctness requires mutual exclusion (e.g., preventing double-deduction), put the invariant inside the **target DB transaction** (optimistic `@Version`, unique constraint, or fencing token check).

> **⚠️ Gotcha — 2-Node Active-Active Clusters:**  
> A 2-node consensus cluster has no tie-breaker: if the link between Node A and Node B drops, neither can reach quorum ($2/2$? no majority without the other) or both think they are leader (split-brain). Always deploy **3 or 5 nodes** (or add a lightweight witness/arbiter).

---

## 6. 🎯 Interview Tips

> **🎯 Interview Tip — Lead with PACELC, Not Just CAP:**  
> *"CAP only describes behavior during a network partition, which is rare. In daily operations, **PACELC** explains the real design choice: DynamoDB/Cassandra favor **PA/EL** (availability during partition, low latency normally), whereas PostgreSQL with synchronous replication or Spanner favors **PC/EC** (consistency over latency)."*

> **🎯 Interview Tip — The GC-Pause + Fencing Token Whiteboard Moment:**  
> When an interviewer asks *"How do you implement a distributed lock?"*, immediately distinguish **efficiency locks** (Redis `SET NX PX` + atomic Lua unlock) from **correctness locks**, draw the 12-second GC pause timeline, and explain how a **monotonic fencing token validated by the storage layer** prevents zombie writers from corrupting state.

> **🎯 Interview Tip — Tie Theory Back to the Business Domain:**  
> Frame consistency per domain boundary rather than globally: *"For `inventory-service` stock deduction and `payment-service` ledger entries, we require **strong local consistency (ACID / optimistic locking)**; for `order-query-service` order history and `notification-service`, **eventual consistency with Read-Your-Writes** at the UI layer gives us far better latency and availability."*
