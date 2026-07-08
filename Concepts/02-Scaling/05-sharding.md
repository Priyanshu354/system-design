# 16 — Sharding

> **Framework:** WWHTT (Design Topic)  
> **Category:** Scalability  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Sharding is horizontal partitioning of a database — splitting data across multiple database instances where each instance (shard) holds a subset of the total data — solving write bottlenecks and storage limits that replication cannot fix."

---

## W — What is it?

Sharding splits your database into multiple smaller databases called **shards**, each owning a portion of the data.

```
WITHOUT Sharding (Single DB):
[All App Servers] ──► [Single DB — 10TB data, 500K writes/sec]
                        CPU maxed 🔥
                        Disk full 🔥
                        Can't scale further ❌

WITH Sharding:
[App Servers]
      |
      ↓
[Shard Router] ── "user_id 1-3M"   ──► [Shard 1 — 3.3TB]
               ── "user_id 3M-6M"  ──► [Shard 2 — 3.3TB]
               ── "user_id 6M-9M"  ──► [Shard 3 — 3.3TB]

Each shard:
- Owns 1/3 of the data
- Handles 1/3 of the writes
- Has its own CPU, RAM, disk
- Can have its own replicas

Scale further? Add more shards. ✅
```

Key difference from replication:
- **Replication** = same data on multiple servers (read scaling)
- **Sharding** = different data on different servers (write scaling + storage)

---

## W — Why does it exist? (Problem it solves)

```
Replication solves read bottleneck.
But what about writes? All writes still go to ONE primary.

Problems Sharding solves:

1. Write bottleneck
   → 500K writes/sec on single primary = impossible
   → 3 shards = 166K writes/sec each = manageable ✅

2. Storage limits
   → Single server maxes out at ~100TB practically
   → 100 shards × 10TB = 1 petabyte of data ✅

3. Memory limits
   → Working set (hot data) must fit in RAM for performance
   → Single server: 1TB RAM max
   → 100 shards: 100TB of RAM across cluster ✅

4. Single point of failure per shard
   → Each shard has its own replicas
   → Better fault isolation — one shard failing doesn't kill all data
```

---

## H — How does it work? (Internals)

### Shard Key — The Most Critical Decision

The shard key determines which shard stores which data.
Choosing the wrong shard key destroys performance.

```
Example: Users table, sharding by user_id

Shard Key = user_id
Shard 1: user_id 1        → 10,000,000
Shard 2: user_id 10000001 → 20,000,000
Shard 3: user_id 20000001 → 30,000,000

Query: SELECT * FROM users WHERE user_id = 5000000
→ Shard Router knows: 5000000 is in Shard 1
→ Query goes directly to Shard 1 ✅ (fast)

Query: SELECT * FROM users WHERE email = 'p@gmail.com'
→ Shard Router doesn't know which shard has this email
→ Must query ALL shards and merge results ❌ (slow — scatter-gather)
```

### Sharding Strategies

#### 1. Range-Based Sharding
```
Split by value ranges of shard key:

Shard 1: user_id 1 — 1,000,000
Shard 2: user_id 1,000,001 — 2,000,000
Shard 3: user_id 2,000,001 — 3,000,000

✅ Simple to understand
✅ Range queries are fast (user_id BETWEEN 1 AND 500000 → Shard 1 only)
❌ Hotspot problem — new users always go to latest shard
   Shard 3 gets all new user writes, Shard 1 is idle
   Uneven load distribution
```

#### 2. Hash-Based Sharding
```
shard_number = hash(shard_key) % number_of_shards

user_id = 12345
hash(12345) = 8765432
8765432 % 3 = 1
→ Goes to Shard 1

user_id = 67890
hash(67890) = 3456789
3456789 % 3 = 2
→ Goes to Shard 2

✅ Even distribution — no hotspots
✅ Writes spread evenly across all shards
❌ Range queries require hitting all shards (scatter-gather)
❌ Adding/removing shards remaps most data — expensive resharding
```

#### 3. Consistent Hashing (Advanced)
```
Servers and data keys placed on a virtual ring (0 to 2^32)

       0
    ┌──────┐
    │      │
S3  │      │  S1
    │      │
    └──────┘
       S2

Key goes to nearest server clockwise on ring.
Adding a server: only remaps ~1/N of data ✅
Removing a server: only remaps that server's data ✅

Used by: DynamoDB, Cassandra, Redis Cluster
Much better than simple hash % N for dynamic scaling.
```

#### 4. Directory-Based Sharding
```
Maintain a lookup table (shard map):

[Shard Directory Service]
user_id 1-1M        → Shard 1
user_id 1M-2M       → Shard 2
user_id 2M-3M       → Shard 3
user_id 3M-3.5M     → Shard 4 (new shard added)
user_id 3.5M-4M     → Shard 4

✅ Flexible — any mapping possible
✅ Easy to move data between shards
❌ Directory service itself becomes bottleneck and SPOF
❌ Extra lookup on every query
```

### The Hotspot Problem
```
Problem: Some shards get way more traffic than others

Example: Instagram sharding posts by user_id
Shard containing Cristiano Ronaldo (600M followers):
→ Every one of his posts gets 600M read requests
→ That shard is on fire 🔥

Other shards: quiet

Solutions:
1. Add replicas specifically to hot shards
2. Cache hot shard data aggressively in Redis
3. Split the hot shard (add sub-shards for celebrity users)
4. Better shard key — maybe shard by post_id not user_id
```

### Cross-Shard Queries — The Biggest Problem
```
Simple query on single shard:
SELECT * FROM users WHERE user_id = 123
→ Hash(123) → Shard 2 → Direct query ✅ Fast

Cross-shard query (scatter-gather):
SELECT COUNT(*) FROM users WHERE country = 'India'
→ Must query ALL shards
→ Aggregate results from all shards
→ Slow, expensive, complex ❌

JOIN across shards:
SELECT u.name, o.total
FROM users u JOIN orders o ON u.id = o.user_id
WHERE u.country = 'India'
→ users on different shards than orders?
→ Cannot do a JOIN — must fetch from multiple shards and join in app ❌

Solutions:
1. Design shard key so related data lands on same shard
   (co-locate user and their orders on same shard)
2. Denormalize — duplicate data to avoid cross-shard joins
3. Move analytics queries to a separate data warehouse
   (Snowflake, BigQuery — designed for cross-shard aggregations)
```

### Resharding — Adding New Shards
```
Problem: Your 3 shards are filling up. Need to add Shard 4.

With simple hash % N:
Old: hash(key) % 3
New: hash(key) % 4
→ Almost ALL data maps to different shards
→ Must move nearly all data ❌ (expensive, causes downtime)

With Consistent Hashing:
→ Only ~25% of data needs to move to new shard ✅
→ Much less data migration

Steps to add a shard without downtime:
1. Create new shard (empty)
2. Gradually migrate subset of data from existing shards
3. Update shard map to point new key ranges to new shard
4. Verify data integrity
5. Delete migrated data from old shards
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Solves write bottleneck | Enormously complex to implement |
| Solves storage limits | Cross-shard queries are slow (scatter-gather) |
| Better fault isolation per shard | JOINs across shards nearly impossible |
| Each shard can be independently scaled | Resharding is painful — huge data migration |
| Linear write scaling | Hotspot problem if shard key poorly chosen |
| Can combine with replication per shard | Distributed transactions across shards very hard |
| | Application code becomes complex |

---

## 🔄 Comparison Table — Sharding Strategies

| Strategy | Distribution | Range Queries | Adding Shards | Best For |
|----------|-------------|---------------|---------------|---------|
| Range-based | Uneven (hotspots) | ✅ Fast | Easy | Time-series data |
| Hash-based | ✅ Even | ❌ Scatter-gather | Hard (rehash) | User data, even load |
| Consistent Hashing | ✅ Even | ❌ Scatter-gather | ✅ Easy | Dynamic clusters, caches |
| Directory-based | Flexible | Depends | ✅ Easy | Complex routing needs |

---

## 🎯 Interview Questions & Answers

### Q1: What is sharding and when should you use it?
**Answer:**  
Sharding is horizontal partitioning — splitting a database into multiple independent instances (shards), each storing a subset of the data. Use it when: write throughput exceeds what a single primary can handle even after vertical scaling, dataset size exceeds single server storage, or working set can't fit in RAM of single server.  
It's a last resort — replication, caching, and vertical scaling should be exhausted first. Sharding adds enormous complexity to queries, transactions, and operations.

---

### Q2: How do you choose a shard key? What makes a good one?
**Answer:**  
Good shard key properties:
- **High cardinality** — many distinct values so data distributes widely (user_id good, country bad — only ~200 values)
- **Even distribution** — no hotspots (avoid keys like celebrity user_id that get all traffic)
- **Query alignment** — most queries include the shard key so they hit one shard (scatter-gather avoided)
- **Stable** — doesn't change over time (email as shard key is bad — users change email)
- **Co-location** — related data (user + orders) should land on same shard

Bad shard key example: sharding by timestamp → all new writes go to latest shard (hotspot).  
Good shard key: user_id with consistent hashing → even distribution, most queries include user_id.

---

### Q3: What is the hotspot problem and how do you solve it?
**Answer:**  
Hotspot occurs when certain shards receive disproportionately more traffic than others. Causes: poor shard key choice (range-based sharding where new data always hits latest shard), or inherent data skew (celebrity users have millions of followers, their shard is always hot).  
Solutions:
- Use hash-based sharding instead of range-based for even distribution
- Add extra replicas to hot shards for read scaling
- Aggressively cache hot shard data in Redis
- Split hot shard — give high-traffic entities their own dedicated shard
- Use a composite shard key to spread hot entity's data (shard by user_id + post_id instead of just user_id)

---

### Q4: What are cross-shard queries and why are they a problem?
**Answer:**  
Cross-shard queries need data from multiple shards — the query must be sent to all relevant shards (scatter), results collected and merged in the application layer (gather). This is called scatter-gather.  
Problems: high latency (must wait for slowest shard), high resource usage (all shards processing simultaneously), aggregations (COUNT, SUM, AVG) require merging partial results, JOINs across shards are nearly impossible at DB level — must be done in application code.  
Solution: design shard key so related data co-locates on the same shard. Move analytical cross-shard queries to a data warehouse.

---

### Q5: How do you handle transactions across shards?
**Answer:**  
Transactions within a single shard work normally — ACID guarantees apply.  
Transactions across shards require distributed transactions — extremely complex.  
Options:
- **2PC (Two-Phase Commit)** — coordinator asks all shards to prepare, then commits if all agree. Strong consistency but slow, coordinator is SPOF.
- **Saga Pattern** — break transaction into local transactions per shard. If one fails, execute compensating transactions to undo. Eventual consistency.
- **Avoid cross-shard transactions** — best option. Design data model so transactions stay within one shard. Co-locate related data.

---

### Q6: What is resharding and how do you do it without downtime?
**Answer:**  
Resharding is adding or removing shards and redistributing data. With simple hash % N, adding a shard remaps almost all data. With consistent hashing, only 1/N data moves.  
Zero-downtime resharding steps:
1. Create new shard (empty, accepting writes)
2. Dual-write: writes go to both old and new shard location
3. Background migration: copy historical data from old to new shard
4. Verify consistency between old and new
5. Switch reads to new shard
6. Stop dual-write, delete data from old shard
Tools: Vitess (YouTube's sharding solution), Citus (PostgreSQL sharding), MongoDB's built-in sharding.

---

### Q7: How does sharding work with replication?
**Answer:**  
They work together. Each shard is itself a primary-replica setup:

```
[Shard 1 Primary] ──replicates──► [Shard 1 Replica 1]
                               ──► [Shard 1 Replica 2]

[Shard 2 Primary] ──replicates──► [Shard 2 Replica 1]
                               ──► [Shard 2 Replica 2]
```

Sharding handles write scaling and storage. Replication within each shard handles read scaling and high availability. This is the pattern used by most large-scale databases (MongoDB, Cassandra, DynamoDB all do this internally).

---

### Q8: Design the database layer for a Twitter-like system with 1 billion users.
**Answer:**  
```
Tweets table: 500B rows, 500K writes/sec → must shard

Shard Key: tweet_id (snowflake ID — timestamp + server ID + sequence)
- Even distribution (hash-based)
- All tweet queries include tweet_id
- Time-ordered within a shard (snowflake has timestamp prefix)

Sharding setup:
[App] → [Vitess / Shard Router]
          |
    ┌─────┼─────┐
    ↓     ↓     ↓
[Shard1][Shard2][Shard N]  ← each with primary + 2 replicas

User timeline (fan-out):
→ Pre-compute timelines in Redis (not from DB)
→ Kafka fan-out worker writes tweet to followers' Redis timelines
→ DB shards only for persistent storage

Cross-shard aggregation:
→ Analytics go to Hadoop/BigQuery — not production DB
→ Search goes to Elasticsearch — separate cluster
```

---

## 🏗️ Real System Example — Pinterest's Sharding

```
Pinterest: 200B pins, growing 1B pins/week

Early days: Single MySQL → ran out of capacity

Sharding approach:
Shard key: user_id (most queries are "get pins for user X")

Shard map example:
user_id 1-100K     → Shard DB 1
user_id 100K-200K  → Shard DB 2
...
user_id 19.9M-20M  → Shard DB 200

Each shard: MySQL with Master + 2 Replicas
Shard Router: custom Python service (ID → shard lookup)

Tables sharded:
- Pins (by user_id who created pin)
- Boards (by user_id who owns board)
- Followers (by user_id)

Result: 
- Each shard handles ~1M users
- 200 shards × 3 nodes = 600 MySQL instances
- Any shard can be scaled independently
- Adding shard = spin up new MySQL + migrate subset of users

Problem they hit:
- "Get all pins for board X" — board might have pins from many users
- Cross-shard query problem
- Solution: denormalize — store copy of pin data with board data
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You sharded by user_id — what happens when a celebrity user's shard gets too hot?"*  
   → Add extra read replicas to that shard. Cache celebrity's data in Redis. If still overwhelmed, split their data to a dedicated shard (virtual sharding — one user maps to multiple sub-shards).

2. *"How do you generate unique IDs across shards?"*  
   → Can't use auto-increment (each shard would generate overlapping IDs). Solutions: UUID (globally unique but large, unordered), Snowflake ID (Twitter's approach — 64-bit: 41 bits timestamp + 10 bits machine ID + 12 bits sequence → globally unique, time-ordered, compact).

3. *"A user's order needs to join with their profile — but they're on different shards. What do you do?"*  
   → Co-locate: use same shard key (user_id) for both users and orders tables — related data lands on same shard, JOIN works within shard. If already separated: fetch from both shards and join in application layer. Or denormalize — store user name/email directly in orders table to avoid join.

4. *"When would you NOT use sharding?"*  
   → When replication + caching + vertical scaling is sufficient. When your data model requires frequent cross-shard joins (consider a different DB like Cassandra designed for this). When team lacks operational expertise — sharding is operationally very complex. When data is small enough to fit on one server.

5. *"What is a virtual shard / logical shard?"*  
   → Instead of mapping data directly to physical shards, create many more logical shards (e.g., 1000) than physical servers (e.g., 10). Each physical server handles 100 logical shards. When you add a new physical server, move some logical shards to it — much smaller data movement than full resharding. Used by Discord, Slack for flexible scaling.

---

## ⚠️ Common Mistakes Candidates Make

1. **Jumping to sharding before replication and caching**  
   → Premature. Sharding is the most complex scaling solution. Exhaust simpler options first.

2. **Choosing a bad shard key**  
   → Low cardinality (country), changes over time (email), causes hotspots (timestamp for range sharding). This is the most impactful decision in sharding — interviewers probe this hard.

3. **Forgetting cross-shard query problem**  
   → Must always mention scatter-gather and how to minimize it with good shard key design.

4. **Not knowing how to generate unique IDs across shards**  
   → UUID or Snowflake ID. Know why auto-increment fails with multiple shards.

5. **Forgetting resharding complexity**  
   → Adding shards isn't free — data migration is complex and risky. Consistent hashing minimizes this.

6. **Not combining sharding with replication**  
   → Each shard should have its own replicas. Sharding alone doesn't give you read scaling or HA within a shard.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Sharding = split data across multiple DB instances — each shard owns a subset — solves write bottleneck and storage limits that replication can't fix
- Shard key is the most critical decision — needs high cardinality, even distribution, query alignment, stability
- Hotspot = some shards get more traffic — caused by bad shard key (timestamp) or data skew (celebrity users) — fix with consistent hashing + caching
- Cross-shard queries are slow (scatter-gather) — avoid by co-locating related data on same shard — move analytics to data warehouse
- Always combine: sharding (write scaling) + replication per shard (read scaling + HA) + consistent hashing (easy resharding)

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Replication | Each shard needs its own replicas for HA and read scaling |
| Consistent Hashing | Best algorithm for distributing data across shards |
| CAP Theorem | Sharding = distributed system = must choose between C and A |
| SAGA Pattern | Handling transactions across shards without 2PC |
| Caching | Cache hot shard data to reduce hotspot impact |
| Vertical Partitioning | Complementary — shard rows, partition columns |
| Database (ACID) | ACID guarantees within shard, not across shards |
