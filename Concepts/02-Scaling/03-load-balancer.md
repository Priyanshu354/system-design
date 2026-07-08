# 14 — Load Balancer

> **Framework:** WWHTT (Design Topic)  
> **Category:** Scalability  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "A Load Balancer distributes incoming network traffic across multiple servers to ensure no single server is overwhelmed — improving availability, reliability, and scalability of your system."

---

## W — What is it?

A Load Balancer is a component that sits between clients and servers, distributing incoming requests across a pool of servers.

```
WITHOUT Load Balancer:
[All Users] ──────────────────► [Single Server]
                                  CPU: 100% 🔥
                                  OVERLOADED ❌

WITH Load Balancer:
                              ┌──► [Server 1] CPU: 33%
[All Users] ──► [Load     ]───┼──► [Server 2] CPU: 33%
                [Balancer ]   └──► [Server 3] CPU: 33%
                                   All healthy ✅
```

It's the entry point of every large-scale system. Every request goes through it first.

---

## W — Why does it exist? (Problem it solves)

```
Problems Load Balancer solves:

1. Single server overload
   → Distributes traffic evenly across servers
   → No one server gets overwhelmed

2. Single Point of Failure
   → If Server 1 dies, LB detects it and stops sending traffic
   → Server 2 and 3 keep serving — zero downtime

3. Scaling friction
   → Add new server → register with LB → immediately gets traffic
   → Remove server → deregister → traffic redistributes

4. Maintenance without downtime
   → Take Server 1 offline for updates
   → LB routes to Server 2 and 3
   → Update done → bring Server 1 back

5. Geographic distribution
   → Route users to nearest data center
   → Lower latency for global users
```

---

## H — How does it work? (Internals)

### Load Balancing Algorithms

#### 1. Round Robin
```
Request 1 → Server 1
Request 2 → Server 2
Request 3 → Server 3
Request 4 → Server 1 (cycles back)
Request 5 → Server 2
...

Simple. Equal distribution. 
Problem: doesn't account for server load or request complexity.
Best for: identical servers, similar request types.
```

#### 2. Weighted Round Robin
```
Server 1: weight 3 (powerful machine)
Server 2: weight 1 (weaker machine)

Request 1 → Server 1
Request 2 → Server 1
Request 3 → Server 1
Request 4 → Server 2
Request 5 → Server 1 (cycles)
...

Best for: servers with different capacities.
```

#### 3. Least Connections
```
Server 1: 100 active connections
Server 2: 20 active connections  ← next request goes here
Server 3: 60 active connections

Always sends to server with fewest active connections.
Best for: long-lived connections (WebSockets, file uploads)
         where requests take varying amounts of time.
```

#### 4. IP Hash
```
hash(client_IP) % number_of_servers = server index

Same client IP always goes to same server.
Provides session persistence without sticky sessions in Redis.

Problem: if a server goes down, all its users lose session.
Best for: stateful apps that can't be made stateless quickly.
```

#### 5. Least Response Time
```
Tracks response time of each server.
Routes to server with lowest response time + fewest connections.
Most intelligent algorithm.
Best for: heterogeneous workloads where some requests are heavy.
```

#### 6. Random
```
Pick a server randomly.
Simple, works well at large scale (law of large numbers).
Used by some large distributed systems internally.
```

### Layer 4 vs Layer 7 Load Balancing

```
OSI MODEL:
Layer 7 — Application  (HTTP, HTTPS, WebSocket)
Layer 6 — Presentation
Layer 5 — Session
Layer 4 — Transport    (TCP, UDP)
Layer 3 — Network      (IP)
Layer 2 — Data Link
Layer 1 — Physical
```

#### Layer 4 Load Balancer (Transport Layer)
```
Works at TCP/UDP level.
Looks at: Source IP, Destination IP, Port
Does NOT look at: HTTP headers, URL paths, cookies

[Client] ──TCP packet──► [L4 LB] ──TCP packet──► [Server]

Fast — minimal processing, just forwards packets
Cannot make intelligent routing decisions
Cannot do SSL termination
Example: AWS Network Load Balancer (NLB)
Use when: raw TCP performance matters, non-HTTP protocols
```

#### Layer 7 Load Balancer (Application Layer)
```
Works at HTTP/HTTPS level.
Looks at: URL paths, HTTP headers, cookies, request body

[Client] ──HTTP Request──► [L7 LB] ──HTTP Request──► [Server]

Can route based on content:
/api/users   → User Service servers
/api/posts   → Posts Service servers
/api/videos  → Video Service servers

Can do:
✅ SSL termination (decrypt HTTPS, forward HTTP internally)
✅ Cookie-based sticky sessions
✅ A/B testing (route 10% traffic to new version)
✅ Rate limiting
✅ Authentication
✅ Compression, caching
✅ WebSocket support

Slower than L4 — more processing
Example: AWS Application Load Balancer (ALB), Nginx, HAProxy
Use when: HTTP traffic, microservices, content-based routing
```

### Health Checks
```
Load Balancer continuously checks if servers are healthy:

Every 30 seconds:
LB → "GET /health HTTP/1.1" → Server 1
Server 1 → "200 OK" → LB marks healthy ✅

LB → "GET /health HTTP/1.1" → Server 2
Server 2 → No response (timeout) → LB marks unhealthy ❌
→ Stops sending traffic to Server 2
→ Traffic redistributes to Server 1 and 3

When Server 2 recovers:
→ Health check passes → LB adds back to rotation ✅

Types of health checks:
- HTTP health check → GET /health → expect 200
- TCP health check → can server accept connections?
- Custom health check → check DB connection, cache connection
```

### SSL Termination
```
WITHOUT SSL Termination:
[Client] ──HTTPS──► [LB] ──HTTPS──► [Server]
                          Server must decrypt — CPU overhead on every server

WITH SSL Termination at LB:
[Client] ──HTTPS──► [LB] ──HTTP──► [Server]
                    LB decrypts      Server gets plain HTTP
                    once             No SSL overhead on servers
                    
Benefits:
- Servers don't need SSL certificates
- Reduce CPU overhead on servers
- Centralized certificate management
- Internal traffic can be plain HTTP (faster)
Note: internal HTTP is fine if servers are in private network (VPC)
```

### Load Balancer as Single Point of Failure
```
Problem:
[Users] → [Load Balancer] → [Servers]
               ↑
          If THIS dies, everything dies ❌

Solution — Redundant Load Balancers:

Active-Passive:
[Users] → [LB Primary] → [Servers]
          [LB Standby]    (on hot standby, takes over if primary dies)
          
Active-Active:
[Users] → [LB 1] → [Servers]
        → [LB 2] → [Servers]
Both handle traffic. DNS round-robin between them.
If one dies, DNS stops returning its IP.
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Eliminates single point of failure for servers | LB itself becomes single point of failure |
| Even traffic distribution | Added network hop = slight latency |
| Health checks = automatic failover | L7 LB = more processing overhead than L4 |
| SSL termination = offloads servers | Cost — managed LBs are expensive |
| Enables zero-downtime deployments | Complex configuration for content-based routing |
| Enables horizontal scaling | Session persistence needs careful handling |
| Centralized logging and monitoring | |

---

## 🔄 Comparison Table — L4 vs L7 vs DNS Load Balancing

| Feature | Layer 4 LB | Layer 7 LB | DNS Load Balancing |
|---------|-----------|-----------|-------------------|
| Works at | TCP/UDP | HTTP/HTTPS | DNS level |
| Routing based on | IP + Port | URL, headers, cookies | Domain resolution |
| Speed | Fastest | Slower | Fast |
| SSL termination | ❌ | ✅ | ❌ |
| Content routing | ❌ | ✅ | ❌ |
| Health checks | Basic (TCP) | Rich (HTTP) | Basic (TTL-based) |
| Sticky sessions | IP-based only | Cookie-based | ❌ |
| Cost | Lower | Higher | Cheapest |
| Example | AWS NLB | AWS ALB, Nginx | Route53, Cloudflare |
| Use case | TCP, gaming, IoT | HTTP APIs, microservices | Global traffic routing |

---

## 🎯 Interview Questions & Answers

### Q1: What is a load balancer and why is it needed?
**Answer:**  
A load balancer distributes incoming requests across multiple servers. It's needed for three reasons — scalability (one server can't handle millions of users), availability (if one server dies, others keep serving), and maintainability (update servers without downtime). Every large-scale system has a load balancer as the entry point. Without it, you're limited to a single server which is both a performance bottleneck and single point of failure.

---

### Q2: What are the different load balancing algorithms? When would you use each?
**Answer:**  
- **Round Robin** — equal rotation. Use when servers are identical and requests take similar time.
- **Weighted Round Robin** — servers get traffic proportional to weight. Use when servers have different capacities.
- **Least Connections** — route to server with fewest active connections. Use for long-lived connections like WebSockets or file uploads where request duration varies significantly.
- **IP Hash** — same client always goes to same server. Use when session persistence is needed without external session store.
- **Least Response Time** — route to fastest responding server. Use for heterogeneous workloads.

---

### Q3: What is the difference between Layer 4 and Layer 7 load balancing?
**Answer:**  
Layer 4 operates at TCP/UDP level — routes based on IP and port only. It's faster because it just forwards packets without inspecting content. Can't do content-based routing or SSL termination.  
Layer 7 operates at HTTP level — can inspect URLs, headers, cookies. Enables routing /api/users to user service and /api/videos to video service. Does SSL termination. Supports A/B testing, rate limiting, authentication at the LB level. Slightly slower due to content inspection.  
Use L4 for raw TCP performance. Use L7 for HTTP microservices — which is most modern systems.

---

### Q4: What is SSL termination and why is it done at the load balancer?
**Answer:**  
SSL termination means the load balancer decrypts HTTPS traffic and forwards plain HTTP to backend servers. Benefits: servers don't need SSL certificates or decryption overhead — saves CPU on every server. Centralized certificate management — update one certificate on LB instead of every server. Internal traffic between LB and servers is plain HTTP (acceptable if they're in same private VPC network).  
The trade-off is internal traffic is unencrypted — for very sensitive data, you may want end-to-end encryption (re-encrypt at LB and forward HTTPS internally).

---

### Q5: The load balancer itself is a single point of failure — how do you fix it?
**Answer:**  
Two approaches:  
Active-Passive: primary LB handles all traffic, standby LB monitors via heartbeat. If primary fails, standby takes over using floating IP (virtual IP that moves between them). Failover takes seconds. Downtime risk is minimal.  
Active-Active: multiple LBs all handle traffic simultaneously. DNS returns multiple LB IPs. If one fails, DNS health checks stop returning its IP. Zero downtime. Used by large-scale systems.  
Cloud managed LBs (AWS ALB, GCP Cloud Load Balancing) handle redundancy automatically — you don't manage it yourself.

---

### Q6: How does a load balancer handle sticky sessions?
**Answer:**  
Sticky sessions (session persistence) ensure a user's requests always go to the same server. Needed when session state is stored on the server.  
Implementation: LB sets a cookie (AWSALB for AWS ALB) with the server ID on first request. Subsequent requests include this cookie, LB routes to same server.  
Problem: defeats load balancing — some servers get overloaded. If that server dies, session is lost.  
Better solution: make servers stateless. Store sessions in Redis. Any server can handle any request. No sticky sessions needed.

---

### Q7: How does a load balancer enable zero-downtime deployments?
**Answer:**  
Rolling deployment with load balancer:
1. Deregister Server 1 from LB — LB stops sending traffic to it
2. Deploy new version to Server 1
3. Health check passes — LB registers Server 1 back
4. Repeat for Server 2, Server 3
At no point is all capacity offline. Users never see downtime.  
Blue-Green with LB: deploy new version to entirely new set of servers (Green). Switch LB to point to Green. If issues arise, switch back to Blue instantly.

---

### Q8: How would you design a load balancer for 10 million concurrent users?
**Answer:**  
```
[Users] → [DNS — Anycast routing to nearest PoP]
        → [Global Load Balancer — GeoDNS]
              → [Regional LB — US East]
              → [Regional LB — EU West]  
              → [Regional LB — APAC]
                    ↓
              [L7 Application LB]
              (content-based routing)
              /           \
    [API Servers]    [Static Asset Servers]
          |
    [Service Mesh]
    (internal L4 LB between microservices)
```
Key decisions: GeoDNS for global routing, regional LBs for locality, L7 ALB for content routing, active-active LB redundancy, auto scaling behind LB, health checks every 10 seconds.

---

## 🏗️ Real System Example — Netflix Load Balancing

```
Netflix serves 250 million users globally

[User in Mumbai]
      |
      ↓
[AWS Route53 — GeoDNS]
      |
      | Routes to nearest AWS region (Mumbai ap-south-1)
      ↓
[AWS Global Accelerator]
      |
      | Anycast IP routes over AWS backbone (faster than public internet)
      ↓
[AWS Application Load Balancer — Mumbai region]
      |
      | Layer 7 routing:
      | /api/*        → API Gateway → Microservices
      | /static/*     → CDN (CloudFront)
      | /stream/*     → Video Streaming Service
      |
      ├──► [API Servers — Auto Scaling Group]
      |         |
      |    [Internal NLB — Layer 4]
      |         |
      |    [Microservices — User, Recommendation, Billing]
      |
      └──► [Video Streaming Servers]
                |
           [S3 + CloudFront CDN]
           (actual video bytes served from CDN edge,
            not from origin servers)

Health checks: every 10 seconds
Failover time: < 30 seconds
Redundant ALBs: active-active across 2 AZs
SSL termination: at ALB level
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You're using Round Robin — what if one server is processing a heavy request and gets a new one?"*  
   → Switch to Least Connections algorithm. It accounts for active connections, not just rotation order. Heavy request servers get fewer new requests automatically.

2. *"How does the load balancer know a server is healthy vs just slow?"*  
   → Configure both health check thresholds: unhealthy threshold (3 consecutive failures = unhealthy) and timeout (10 second response timeout). Slow responses that timeout also trigger unhealthy status.

3. *"If you terminate SSL at LB and forward HTTP internally — isn't that a security risk?"*  
   → Only acceptable within a private VPC where servers are not internet-accessible. For PCI/HIPAA compliance, use end-to-end encryption — terminate SSL at LB, re-encrypt and forward HTTPS to servers.

4. *"How do you load balance WebSocket connections?"*  
   → WebSockets are long-lived persistent connections. Use Least Connections algorithm (not Round Robin). L7 LB with WebSocket support (AWS ALB supports this). Once established, connection stays with same server — no re-balancing mid-connection.

5. *"What's the difference between a load balancer and an API Gateway?"*  
   → Load balancer distributes traffic, health checks, SSL termination — infrastructure concern. API Gateway does authentication, authorization, rate limiting, request transformation, API versioning — business logic concern. In production, you have both: LB in front of API Gateway, or API Gateway built on top of LB. AWS ALB can do both to some extent.

---

## ⚠️ Common Mistakes Candidates Make

1. **Forgetting LB is also a single point of failure**  
   → Always mention redundant LBs (active-active or active-passive). Interviewers always probe this.

2. **Not knowing L4 vs L7 difference**  
   → Very commonly asked. Know when to use each — L4 for TCP, L7 for HTTP/microservices.

3. **Recommending sticky sessions as a solution**  
   → Anti-pattern. Always push for stateless servers + Redis instead.

4. **Not mentioning health checks**  
   → Health checks are what make LB actually useful for availability. Must mention.

5. **Confusing Load Balancer with API Gateway**  
   → Know the difference. LB = infrastructure. API Gateway = business logic layer.

6. **Not mentioning SSL termination**  
   → Important optimization that interviewers expect you to know about.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Load Balancer distributes traffic across servers — solves overload, single point of failure, and enables zero-downtime deployments
- Algorithms: Round Robin (simple), Least Connections (long-lived), IP Hash (session persistence), Weighted (different server sizes)
- L4 (TCP level, fast, no content routing) vs L7 (HTTP level, content routing, SSL termination, smarter) — use L7 for most modern systems
- LB itself is SPOF — fix with active-active redundant LBs or use managed cloud LB (AWS ALB handles this automatically)
- Health checks every N seconds — unhealthy server removed from rotation automatically, re-added when healthy

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Horizontal Scaling | LB is required to distribute traffic across horizontal servers |
| Caching | LB can cache responses at L7, reducing backend load |
| API Gateway | Often confused with LB — know the difference and how they work together |
| Rate Limiting | L7 LB can enforce rate limiting at the edge |
| Microservices | Service mesh does internal LB between microservices |
| DNS | DNS load balancing for global traffic distribution |
| WebSockets | LB must support persistent connections for real-time apps |
