# 13 — Horizontal Scaling

> **Framework:** WWHTT (Design Topic)  
> **Category:** Scalability  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Horizontal Scaling means adding more servers to distribute load — instead of making one server bigger, you run many servers in parallel. Also called 'Scaling Out'. It's the foundation of every large-scale system."

---

## W — What is it?

Horizontal Scaling (Scale Out) = adding **more servers** to handle more load.

```
VERTICAL SCALING (Scale Up):
┌──────────────────────────┐
│   ONE very big server    │
│   32 CPU, 256 GB RAM     │
│   handles 50K req/sec    │
└──────────────────────────┘
         ↑ hits ceiling eventually

HORIZONTAL SCALING (Scale Out):
┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐
│Server 1 │ │Server 2 │ │Server 3 │ │Server N │
│4CPU 16GB│ │4CPU 16GB│ │4CPU 16GB│ │4CPU 16GB│
└─────────┘ └─────────┘ └─────────┘ └─────────┘
     ↑ add as many as you need — no ceiling
     
Each server handles 10K req/sec
4 servers = 40K req/sec
100 servers = 1M req/sec
No hardware limit. Theoretically infinite scale.
```

---

## W — Why does it exist? (Problem it solves)

Vertical scaling hits a hard ceiling — no single machine can handle Google or Facebook scale traffic.

```
Problems Horizontal Scaling solves:

1. Traffic beyond one server's capacity
   → Add more servers, distribute the load

2. Single Point of Failure
   → If one server dies, others keep serving traffic
   → High Availability achieved

3. Geographic distribution
   → Run servers in multiple regions
   → Serve users from closest server = lower latency

4. Cost efficiency at scale
   → Many cheap commodity servers cheaper than
     one super expensive server
```

---

## H — How does it work? (Internals)

### The Core Requirement — Stateless Servers

For horizontal scaling to work, **servers MUST be stateless.**

```
STATEFUL SERVER — Cannot horizontally scale easily:

User logs in → Server 1 stores session in memory
Next request  → goes to Server 2 → "Who are you?" ❌
                Session not found on Server 2

┌─────────┐     ┌─────────┐
│Server 1 │     │Server 2 │
│session: │     │         │
│user=john│     │(no sess)│
└─────────┘     └─────────┘
Request must always go to Server 1 — sticky sessions
Can't freely distribute load ❌

STATELESS SERVER — Horizontal scaling works perfectly:

Session stored in external Redis, not in server memory
Any server can handle any request ✅

┌─────────┐     ┌─────────┐
│Server 1 │     │Server 2 │
│no state │     │no state │
└────┬────┘     └────┬────┘
     └──────┬─────────┘
            ↓
    ┌──────────────┐
    │  Redis Cache │
    │ session:john │  ← shared state lives here
    └──────────────┘
```

### Full Horizontal Scaling Architecture

```
                    [Users — millions]
                           |
                           ↓
                  [DNS — domain to LB IP]
                           |
                           ↓
                  [Load Balancer]
                  /    |    |    \
                 ↓     ↓    ↓     ↓
            [S1]  [S2]  [S3]  [S4]   ← Stateless App Servers
              \     \    /     /
               ↓     ↓  ↓    ↓
              [Shared Redis Cache]    ← Sessions, hot data
                        |
                        ↓
              [Primary Database]
              /                  \
    [Read Replica 1]      [Read Replica 2]  ← DB horizontal scale
```

### Auto Scaling — Dynamic Horizontal Scaling

```
Normal traffic (9 AM):          Peak traffic (sale event):
┌──────┐ ┌──────┐               ┌──────┐ ┌──────┐ ┌──────┐
│ S1   │ │ S2   │    ──────►    │ S1   │ │ S2   │ │ S3   │
└──────┘ └──────┘               └──────┘ └──────┘ └──────┘
2 servers enough                         ┌──────┐ ┌──────┐
                                         │ S4   │ │ S5   │
                                         └──────┘ └──────┘
                                5 servers auto-spun up

After traffic drops → auto terminates extra servers → save cost
```

**AWS Auto Scaling Group:**
- Define min/max server count
- Scale out when CPU > 70%
- Scale in when CPU < 30%
- New instances launched from same AMI (Amazon Machine Image)

### Consistent Hashing — For Distributed Caching

When you scale horizontally, you need to distribute data across servers consistently.

```
Problem without consistent hashing:
- 3 cache servers: key goes to server = hash(key) % 3
- Add 1 more server: key goes to server = hash(key) % 4
- Almost ALL keys map to different servers → cache miss tsunami ❌

With Consistent Hashing:
- Keys and servers placed on a ring
- Adding/removing a server only remaps ~1/N keys
- Minimal cache invalidation ✅
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Theoretically unlimited scale | Requires stateless architecture |
| No single point of failure | More complex to set up and manage |
| High availability — servers fail independently | Need load balancer (another component) |
| Cost efficient — commodity hardware | Data consistency across servers is hard |
| Rolling deployments — zero downtime | Distributed system bugs are harder to debug |
| Auto scaling — pay only for what you use | Session management needs external store (Redis) |
| Geographic distribution possible | Network latency between servers |

---

## T — This vs Alternatives

| Scenario | Vertical | Horizontal |
|----------|----------|------------|
| Early stage startup | ✅ Start here | ❌ Overkill |
| Database (writes) | ✅ Scale up first | ⚠️ Sharding — complex |
| App servers | ⚠️ Limited | ✅ Perfect fit |
| Need zero downtime | ❌ Downtime required | ✅ Rolling deploys |
| 10M+ users | ❌ Ceiling hit | ✅ Only option |
| Stateful app | ✅ Simpler | ⚠️ Need to make stateless first |
| Cost at massive scale | ❌ Exponentially expensive | ✅ Linear cost scaling |
| High availability | ❌ Single point of failure | ✅ Built-in redundancy |

---

## 🎯 Interview Questions & Answers

### Q1: What is horizontal scaling and how is it different from vertical scaling?
**Answer:**  
Horizontal scaling adds more servers to distribute load. Vertical scaling makes one server more powerful.  
Key differences: Horizontal has no theoretical ceiling, vertical hits hardware limits. Horizontal gives high availability (multiple servers), vertical is still a single point of failure. Horizontal needs stateless architecture, vertical works with stateful apps. Horizontal is cost-efficient at scale using commodity hardware, vertical becomes exponentially expensive.  
Real systems use both — vertically size each server appropriately, then run many of them horizontally.

---

### Q2: Why must servers be stateless for horizontal scaling to work?
**Answer:**  
If servers store state (user sessions) in memory, the load balancer must always route a user to the same server (sticky sessions). This breaks even distribution and defeats the purpose of horizontal scaling. If that server dies, the session is lost.  
Stateless means each request contains all information needed to process it (JWT token) or shared state lives in external store (Redis). Now any server can handle any request, load balancer can freely distribute, and losing one server doesn't lose any sessions.

---

### Q3: How do you handle user sessions in a horizontally scaled system?
**Answer:**  
Three approaches:
- **Sticky sessions** — load balancer always routes user to same server. Simple but defeats horizontal scaling benefits. That server becomes a bottleneck.
- **External session store** — store sessions in Redis. Any server reads from Redis. Preferred approach. Stateless servers, free distribution.
- **JWT tokens** — encode user info in signed token sent with every request. Server needs no session lookup — just validates the token. Fully stateless. Best for APIs.

---

### Q4: What is Auto Scaling and how does it work?
**Answer:**  
Auto Scaling automatically adds or removes servers based on traffic. Define a minimum and maximum server count, and scaling policies — scale out when CPU exceeds 70%, scale in when CPU drops below 30%. Cloud provider (AWS Auto Scaling Groups, GCP Managed Instance Groups) monitors metrics and launches or terminates instances automatically.  
Benefits: handle traffic spikes without manual intervention, pay only for what you use, resilient to instance failures — ASG automatically replaces failed instances.

---

### Q5: What is consistent hashing and why is it needed in horizontal scaling?
**Answer:**  
When horizontally scaling cache servers, you need to know which server stores which key. Simple approach: server = hash(key) % N. Problem: adding or removing a server changes N, remapping almost all keys to different servers — massive cache miss.  
Consistent hashing places both keys and servers on a circular ring. Each key is served by the nearest server clockwise. Adding or removing a server only remaps 1/N keys instead of almost all keys. Essential for distributed caches like Redis Cluster, Memcached, and DynamoDB.

---

### Q6: How do you deploy updates to a horizontally scaled system with zero downtime?
**Answer:**  
Rolling deployment — update one server at a time while others keep serving traffic.
- Take Server 1 out of load balancer rotation
- Deploy new version to Server 1
- Health check passes → add back to rotation
- Repeat for Server 2, 3, N
- At no point is the entire system offline

Blue-Green deployment — run two identical environments (Blue=current, Green=new). Deploy to Green, test it, then switch load balancer to point to Green. Instant switch, easy rollback by switching back to Blue.

---

### Q7: What challenges does horizontal scaling introduce for databases?
**Answer:**  
Databases are hard to horizontally scale compared to app servers because of data consistency requirements.  
Read scaling: add read replicas — relatively easy. All writes go to primary, reads distributed to replicas. Replication lag can cause stale reads.  
Write scaling: sharding — partition data across multiple DB instances. Each shard owns a subset of data. Complex — cross-shard queries, transactions across shards become very hard.  
This is why we vertically scale databases first and only shard when absolutely necessary.

---

### Q8: Design a horizontally scaled system for a flash sale handling 1M requests/second.
**Answer:**  
```
[Users] → [CDN — static assets]
        → [Load Balancer — multiple, active-active]
              → [Auto Scaling Group — app servers]
                    → [Redis Cache — product/inventory data]
                    → [Message Queue — Kafka]
                          → [Order Service]
                                → [DB Primary — writes]
                                → [DB Read Replicas — reads]
```
Key decisions:
- Pre-warm cache with product/inventory data before sale
- App servers stateless — sessions in Redis
- Use message queue to handle order spikes asynchronously — decouple frontend from DB writes
- Auto scaling pre-scheduled to scale out before sale starts (not reactive)
- Rate limiting per user to prevent single user from buying all inventory

---

## 🏗️ Real System Example — Twitter's Horizontal Scaling

```
Twitter serves 500M tweets/day, 350K tweets/second peak

[Twitter Clients — Web, iOS, Android]
              |
              ↓
    [Global Load Balancers]
    (multiple regions — US, EU, APAC)
              |
    ┌─────────┼─────────┐
    ↓         ↓         ↓
[API Server][API Server][API Server]  ← 100s of stateless servers
    |              Auto Scaling Group   all identical, any handles any request
    ↓
[Redis Cluster]          ← Timeline cache, session store
    |                       Horizontally scaled with consistent hashing
    ↓
[Kafka]                  ← Fan-out tweet to followers' timelines
    |                       Async, decouples write spike from reads
    ↓
[Manhattan DB]           ← Twitter's distributed key-value store
(horizontally sharded)      Each shard = subset of user data

Result: Can add more API servers in minutes during traffic spikes
        Super Bowl, elections, breaking news — auto scales up, then back down
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You added multiple servers — how do you ensure they all have the same code version during deployment?"*  
   → Container orchestration (Kubernetes) or rolling deployment with AMI-based Auto Scaling Groups. All servers launched from same Docker image.

2. *"What happens if one server in your horizontal cluster crashes?"*  
   → Load balancer health checks detect it within seconds, stops sending traffic to it. Auto Scaling Group launches a replacement. Other servers absorb the traffic. Zero user impact.

3. *"How does horizontal scaling affect your database?"*  
   → More app servers = more DB connections. Can overwhelm DB with connection count. Solution: connection pooling (PgBouncer for Postgres) — pool of reusable connections between app servers and DB.

4. *"You said stateless servers — but what about file uploads? Where do files go?"*  
   → Never store files on app server disk. Use shared object storage (S3, GCS). All servers read/write to same S3 bucket. Server remains stateless.

5. *"How do you handle distributed transactions across horizontally scaled services?"*  
   → Avoid distributed transactions where possible. Use eventual consistency, Saga pattern for multi-service transactions, or 2PC for strong consistency (with performance cost).

---

## ⚠️ Common Mistakes Candidates Make

1. **Forgetting servers must be stateless**  
   → Most common mistake. Always mention stateless requirement and how sessions are handled (Redis/JWT).

2. **Not mentioning the DB bottleneck**  
   → Horizontally scaling app servers is easy. DB becomes the new bottleneck. Always address this.

3. **Forgetting the load balancer is now a single point of failure**  
   → Add redundant load balancers (active-active or active-passive).

4. **Not mentioning consistent hashing for distributed cache**  
   → Shows depth of knowledge about distributed systems.

5. **Saying horizontal scaling solves everything**  
   → It solves app server scaling. DB scaling, distributed transactions, consistency — all become harder. Be honest about trade-offs.

6. **Not mentioning Auto Scaling**  
   → In cloud environments, manual horizontal scaling is outdated. Always mention auto scaling.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Horizontal scaling = add more servers (scale out) — theoretically unlimited, no single point of failure
- Servers MUST be stateless — store sessions in Redis or use JWT, never in server memory
- Auto Scaling — automatically add/remove servers based on CPU/traffic metrics — pay for what you use
- DB is the hardest part to horizontally scale — read replicas for reads, sharding for writes (complex)
- Real pattern: stateless app servers horizontally scaled + Redis for sessions + vertically scaled DB with read replicas

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Load Balancer | Required to distribute traffic across horizontal servers |
| Caching (Redis) | Required to make servers stateless (session store) |
| Database Replication | Horizontal scaling for DB reads |
| Sharding | Horizontal scaling for DB writes |
| Consistent Hashing | Algorithm for distributing data across horizontal nodes |
| CAP Theorem | Horizontal = distributed system = CAP becomes relevant |
| Microservices | Horizontal scaling taken to extreme — each service scales independently |
