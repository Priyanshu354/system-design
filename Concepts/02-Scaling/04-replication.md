# 15 — Replication

> **Framework:** WWHTT (Design Topic)  
> **Category:** Scalability  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Replication is the process of copying and maintaining the same data across multiple database servers — improving read performance, availability, and fault tolerance."

---

## W — What is it?

Replication means keeping **copies of the same data on multiple servers.**

```
WITHOUT Replication:
[App Servers] ──── ALL reads + writes ────► [Single DB]
                                              Overloaded 🔥
                                              Dies = all data inaccessible ❌

WITH Replication:
                              ┌──► [Primary DB] ← all writes go here
[App Servers] ──────────────► │
                              ├──► [Replica 1]  ← reads distributed here
                              └──► [Replica 2]  ← reads distributed here

Primary handles writes.
Replicas handle reads.
If Primary dies → promote a Replica → zero data loss.
```

In most real systems, **reads massively outnumber writes.**
Twitter: 300K reads/sec vs 6K writes/sec.
Replication solves the read bottleneck.

---

## W — Why does it exist? (Problem it solves)

```
Problems Replication solves:

1. Read bottleneck
   → Single DB can't handle 300K reads/sec
   → Distribute reads across multiple replicas

2. Single Point of Failure
   → Primary DB dies = entire app goes down
   → With replicas: promote replica to primary in seconds

3. Geographic latency
   → Users in India hitting DB in US = 200ms latency
   → Add replica in India = 10ms latency

4. Backup and disaster recovery
   → Replica is always up-to-date copy of data
   → Point-in-time recovery from replica

5. Analytics without impacting production
   → Run heavy analytical queries on replica
   → Production primary unaffected
```

---

## H — How does it work? (Internals)

### Types of Replication

#### 1. Master-Slave Replication (Primary-Replica)
```
[Primary / Master]
      |
      | Write happens on Primary
      | Primary writes to its WAL (Write Ahead Log)
      | Replica reads WAL and applies same changes
      ↓
[Replica 1]  [Replica 2]  [Replica 3]
(read only)  (read only)  (read only)

Flow:
App writes → Primary DB → WAL log generated
                              ↓
                    Replica 1 reads WAL → applies changes
                    Replica 2 reads WAL → applies changes

App reads → routed to any Replica (or Primary if needed)
```

#### 2. Master-Master Replication (Multi-Primary)
```
[Primary 1] ◄──────────────► [Primary 2]
Both accept reads AND writes
Both sync changes to each other

Pros: higher write availability
Cons: conflict resolution nightmare
      What if same row updated on both simultaneously?
      
Example: User changes email on Primary 1
         Same user changes email on Primary 2 at same time
         Which one wins? ← very hard to resolve correctly

Use case: geographically distributed writes where
          conflict probability is low
          (CouchDB, Cassandra handle this with eventual consistency)
```

#### 3. Synchronous vs Asynchronous Replication

```
SYNCHRONOUS REPLICATION:
[App] ──write──► [Primary]
                     |
                     | waits for replica to confirm
                     ↓
                 [Replica]
                     |
                     | "confirmed, data written"
                     ↓
                 [Primary] ──► "write successful" ──► [App]

✅ Zero data loss — replica always up to date
❌ Higher write latency — must wait for replica confirmation
❌ If replica is slow/down — primary writes slow down too
Use for: financial transactions, critical data

ASYNCHRONOUS REPLICATION:
[App] ──write──► [Primary] ──► "write successful" ──► [App]
                     |
                     | (sends to replica in background, doesn't wait)
                     ↓
                 [Replica] (slightly behind primary — replication lag)

✅ Low write latency — primary doesn't wait
❌ Replication lag — replica may be seconds/minutes behind
❌ Data loss if primary dies before replication completes
Use for: most web apps, social media, where slight lag is acceptable
```

#### Replication Lag — The Core Problem
```
Timeline:
T=0:  User updates profile picture
T=0:  Write hits Primary ✅
T=2s: Replication lag — Replica still has old picture

T=1s: User refreshes page
T=1s: Read hits Replica → returns OLD profile picture ❌
      User sees their old picture — confusing!

This is called "Read-Your-Writes" consistency violation.

Solutions:
1. Read from Primary after a write (for critical reads)
2. Session-based routing — route user to primary for N seconds after write
3. Synchronous replication — eliminate lag (at cost of latency)
4. Version stamps — client knows what version it needs, 
   retry if replica not caught up yet
```

#### Failover — When Primary Dies
```
MANUAL FAILOVER:
Primary dies → DBA notified → manually promotes replica → updates app config
Time: minutes to hours ❌

AUTOMATIC FAILOVER:
Primary dies → 
  ├── Replica detects primary is down (heartbeat timeout)
  ├── Replica with most up-to-date data is elected new primary
  ├── Other replicas point to new primary
  └── App (via DNS or service discovery) routes writes to new primary
Time: seconds ✅

Tools:
PostgreSQL: Patroni + etcd for automatic failover
MySQL: MySQL Router + Group Replication  
AWS: RDS Multi-AZ (automatic failover in ~60 seconds)
MongoDB: Replica sets with automatic primary election
```

#### Read/Write Splitting
```
App needs to know: "Should I read from replica or primary?"

Option 1: Application-level splitting
if (operation == WRITE):
    connection = primary_db_connection
elif (operation == READ):
    connection = replica_db_connection  # round-robin across replicas

Option 2: Proxy-level splitting (recommended)
[App] → [ProxySQL / PgBouncer]
              |
              ├── WRITE queries → Primary
              └── READ queries  → Replica (load balanced)

App doesn't need to know about replication topology.
Proxy handles routing automatically.
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Massively improves read performance | Replication lag — replicas behind primary |
| High availability — replica promotes if primary dies | Write bottleneck still exists (all writes → primary) |
| Geographic distribution — lower latency | Storage cost — N copies of data |
| Analytics on replica without affecting production | Replication lag causes consistency issues |
| Disaster recovery built-in | Failover complexity — automatic failover needs careful setup |
| Simple to set up compared to sharding | Read-your-writes violations confuse users |

---

## 🔄 Comparison Table — Replication vs Sharding vs Caching

| Feature | Replication | Sharding | Caching |
|---------|------------|---------|---------|
| What it solves | Read bottleneck, availability | Write bottleneck, storage limits | Repeated read bottleneck |
| Data copies | Full copy on each replica | Partial copy (each shard has subset) | Hot data only |
| Consistency | Eventual (async) or strong (sync) | Strong within shard | Cache invalidation needed |
| Complexity | Low-Medium | Very High | Medium |
| Write scaling | ❌ All writes still to primary | ✅ Distributed writes | N/A |
| Read scaling | ✅ Distribute to replicas | ✅ Each shard handles its reads | ✅ Serve from cache |
| Setup | Easy (AWS RDS 1-click) | Manual, complex data migration | Medium |
| Use first? | ✅ Yes — first scaling step | ❌ Last resort | ✅ Yes — before replication |

---

## 🎯 Interview Questions & Answers

### Q1: What is database replication and why is it used?
**Answer:**  
Replication copies data from a primary database to one or more replica databases. Used for three main reasons — read scaling (distribute read traffic across replicas), high availability (if primary dies, promote a replica), and geographic distribution (serve users from a nearby replica). Most web applications are read-heavy (Twitter: 300K reads vs 6K writes per second), making replication the first and most impactful scaling step for databases.

---

### Q2: What is replication lag and how do you handle it?
**Answer:**  
Replication lag is the delay between a write on the primary and when that change appears on the replica. In async replication this can be milliseconds to seconds.  
Problems it causes: user updates something, immediately reads it back — gets stale data from replica (read-your-writes violation).  
Solutions:
- Route reads to primary immediately after a write for that user (session-based primary reads)
- Use synchronous replication for critical data — no lag but higher write latency
- Let client track version/timestamp, retry read if replica hasn't caught up
- Application-level logic: after write, read from primary for N seconds

---

### Q3: What is the difference between synchronous and asynchronous replication?
**Answer:**  
Synchronous: primary waits for replica to confirm write before acknowledging success to app. Zero data loss but higher write latency. If replica is slow, all writes slow down. Use for financial systems, critical data.  
Asynchronous: primary acknowledges write immediately, replicates in background. Low latency but risk of data loss if primary crashes before replication completes. Acceptable for most social apps, content platforms where slight data loss is tolerable.  
Semi-synchronous (MySQL): primary waits for at least one replica to confirm. Balance between safety and performance.

---

### Q4: What is Master-Master replication and what are its problems?
**Answer:**  
Master-Master (Multi-Primary) allows writes to go to multiple nodes simultaneously. Both nodes replicate to each other.  
Problems: write conflicts — if two users update the same row on different primaries simultaneously, which update wins? Conflict resolution strategies (last-write-wins, application-level merging) are complex and error-prone.  
Used in: systems that need geographically distributed writes where same data is rarely updated simultaneously (CouchDB, Cassandra). Not suitable for ACID-compliant transactional systems where correctness matters.

---

### Q5: How does automatic failover work in database replication?
**Answer:**  
Replicas continuously send heartbeats to primary. If primary doesn't respond within timeout (typically 30 seconds), replicas detect failure. The replica with the most recent data (lowest replication lag) is elected new primary. Other replicas reconfigure to replicate from new primary. Application either uses DNS that updates to point to new primary, or a proxy (ProxySQL) that automatically reroutes writes.  
AWS RDS Multi-AZ does this automatically in ~60 seconds. Patroni + etcd does this for self-managed PostgreSQL.

---

### Q6: How do you scale reads with replication? Walk me through the architecture.
**Answer:**  
```
[App Server 1]  [App Server 2]  [App Server 3]
      |                |                |
      └────────────────┼────────────────┘
                       ↓
               [ProxySQL / PgBouncer]
               (read/write splitting proxy)
                  /              \
                 ↓                ↓
          WRITE queries      READ queries
                 ↓                ↓
          [Primary DB]    [Read Replicas — Round Robin]
                          [Replica 1][Replica 2][Replica 3]
```
Proxy detects query type (SELECT = read, INSERT/UPDATE/DELETE = write). Routes accordingly. App servers don't need to know about replication topology. Add more replicas as read load grows — no app code changes needed.

---

### Q7: When would you use replication vs sharding?
**Answer:**  
Use replication first — it's simpler. Solves read bottleneck and availability. Replication lag is manageable. Setting up read replicas on AWS RDS is a few clicks.  
Move to sharding only when: write volume exceeds primary's capacity, or dataset size exceeds single server storage, or primary is CPU-bottlenecked on writes even after vertical scaling.  
Sharding is 10x more complex — changes query patterns, makes cross-shard transactions very hard, requires careful shard key design. Delay it as long as possible with replication + vertical scaling + caching.

---

### Q8: How does replication work in NoSQL databases like MongoDB?
**Answer:**  
MongoDB uses Replica Sets — a group of MongoDB instances that maintain the same dataset. One primary accepts writes. Secondaries replicate from primary asynchronously. If primary goes down, secondaries automatically elect a new primary (using Raft consensus algorithm).  
Reads can be configured: read from primary (strong consistency), read from secondary (eventual consistency, better performance), or read from nearest (lowest latency).  
MongoDB's replica sets also support arbiter nodes — lightweight nodes that participate in elections but don't store data, used to ensure odd number of voters for majority election.

---

## 🏗️ Real System Example — Instagram's Database Replication

```
Instagram at scale (1 billion users):

[App Servers — thousands of them]
           |
           ↓
    [ProxySQL Cluster]
    (read/write splitting)
           |
     ┌─────┴─────┐
     ↓           ↓
  WRITES       READS
     ↓           ↓
[Primary DB]  [Read Replicas — multiple]
PostgreSQL     PostgreSQL
               
Replica setup:
- 1 Primary per shard (Instagram uses sharding too)
- 2-3 Read Replicas per primary
- 1 Replica in different availability zone (disaster recovery)
- 1 Replica with delayed replication (30 min lag — protection against accidental deletes)

Special replica types:
→ Analytics Replica: heavy SQL queries for data science team
   (doesn't impact production)
→ Delayed Replica: 30 min behind primary
   "DROP TABLE users" accident? Roll back from delayed replica ✅

Failover:
- Orchestrator tool monitors primary health
- Automatic failover in < 30 seconds
- DNS updated automatically
- App continues without manual intervention
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You have 3 replicas — how do you distribute reads across them?"*  
   → Round-robin at proxy level (ProxySQL). Or weighted round-robin if replicas have different specs. Health check based — skip replicas with high replication lag.

2. *"What happens to in-flight transactions when primary fails?"*  
   → With async replication: transactions committed on primary but not yet replicated are lost (data loss window = replication lag). With sync replication: no data loss, new primary has all committed transactions. This is why financial systems use synchronous replication.

3. *"How do you add a new replica without downtime?"*  
   → Take a backup of primary (or existing replica). Restore backup on new replica. Start replication from the backup's position in the WAL log. Replica catches up to primary. Register with proxy. Zero downtime — primary stays online throughout.

4. *"Read replicas help reads — but writes still go to one primary. How do you scale writes?"*  
   → Vertical scale primary first (more RAM = bigger buffer pool = faster writes). Add write caching (write-through cache). Use message queue to buffer writes. Eventually: sharding — but that's much more complex.

5. *"What is a cascading replica and why would you use it?"*  
   → Replica replicates from another replica instead of primary. Primary → Replica 1 → Replica 2, 3, 4. Reduces load on primary (only replicates to one node). Useful when you have many replicas. Downside: longer replication chain = higher lag on downstream replicas.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying replication solves write scaling**  
   → Wrong. All writes still go to primary. Replication only solves read scaling and availability. Write scaling needs sharding.

2. **Forgetting replication lag exists**  
   → Major consistency issue. Always mention it and how to handle it. Interviewers probe this.

3. **Not knowing failover mechanism**  
   → Replication without automatic failover is incomplete. Know how failover works.

4. **Recommending Master-Master for everything**  
   → Conflict resolution is hard. Only use when genuinely needed for geo-distributed writes.

5. **Not mentioning read/write splitting**  
   → Just having replicas isn't enough. App needs to actually route reads to them. Mention proxy-level splitting.

6. **Jumping to sharding before replication**  
   → Premature optimization. Replication + caching + vertical scaling should come first.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Replication = copies of same data on multiple servers — primary handles writes, replicas handle reads
- Async replication = low latency writes but replication lag; Sync replication = zero data loss but higher write latency
- Replication lag causes read-your-writes violations — fix with primary reads after writes or session routing
- Automatic failover: replica detects primary down → elects new primary → traffic rerouted in seconds
- Replication solves READ scaling and availability — does NOT solve write scaling (that needs sharding)

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Sharding | Next step when writes outgrow single primary |
| Caching | Try before replication — eliminates most read load |
| CAP Theorem | Async replication = eventual consistency = AP system |
| Load Balancer | Reads load balanced across replicas same way requests LB'd across servers |
| Database (ACID) | Replication affects ACID guarantees — consistency across replicas |
| Vertical Scaling | Scale primary vertically before adding replicas |
