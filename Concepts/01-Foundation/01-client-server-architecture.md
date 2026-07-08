# 01 — Client-Server Architecture

> **Framework:** WIWD (Foundation Topic)  
> **Category:** Foundations  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Client-Server Architecture is a model where the client initiates requests and the server processes and responds — with clear separation of roles, communicating over a network using protocols like HTTP."

---

## W — What is it?

Client-Server Architecture is a distributed computing model where:
- **Client** → initiates requests, consumes services (browser, mobile app, another microservice)
- **Server** → listens for requests, processes them, returns responses

The client never directly talks to another client. All communication goes through the server.

```
[Client]  ──── Request ────►  [Server]
[Client]  ◄─── Response ────  [Server]
```

---

## I — How does It work? (Step by Step)

### Full Request Lifecycle

```
User types: https://twitter.com

[Browser / Client]
      |
      | 1. Check local DNS cache
      ↓
[DNS Resolver]
      |
      | 2. Resolves twitter.com → 104.244.42.1
      ↓
[TCP Handshake]
      |
      | 3. SYN → SYN-ACK → ACK (connection established)
      ↓
[TLS Handshake] (for HTTPS)
      |
      | 4. Secure channel established
      ↓
[HTTP Request]
      |
      | 5. GET / HTTP/1.1
      |    Host: twitter.com
      |    Authorization: Bearer <token>
      ↓
[Server]
      |
      | 6. Authenticates request
      | 7. Processes business logic
      | 8. Queries database
      | 9. Builds response
      ↓
[HTTP Response]
      |
      | 10. 200 OK
      |     Content-Type: application/json
      |     { data: [...] }
      ↓
[Browser renders the page]
```

### Types of Clients
| Client Type | Example |
|-------------|---------|
| Thin Client | Browser — just renders, server does all logic |
| Thick Client | Mobile app — has its own logic, syncs with server |
| Peer Client | Microservice calling another microservice |

### Communication Models
| Model | How it works | Example |
|-------|-------------|---------|
| Request-Response | Client asks, server answers | REST API |
| Long Polling | Client asks, server holds until data available | Notifications |
| WebSockets | Bidirectional persistent connection | Chat apps |
| Server-Sent Events | Server pushes updates to client | Live scores |

---

## W — What happens When it breaks?

| Failure | Impact | Solution |
|---------|--------|----------|
| Server goes down | All clients get 503 | Multiple servers + Load Balancer |
| Network failure | Request never reaches server | Retry logic + Timeouts |
| Server overloaded | Slow responses, timeouts | Horizontal Scaling + Caching |
| DNS failure | Can't resolve domain | DNS failover + Multiple DNS providers |
| Single Point of Failure | One crash = full outage | Redundancy at every layer |
| High Latency | Poor user experience | CDN + Caching + Edge servers |

---

## D — How Does it connect to next topics?

```
Client-Server Architecture
         ↓
    [DNS] — How client finds server's IP
         ↓
    [HTTP/HTTPS] — Language client and server speak
         ↓
    [Load Balancer] — What if one server isn't enough?
         ↓
    [Horizontal Scaling] — Adding more servers
         ↓
    [Caching] — Avoid hitting server every time
         ↓
    [Microservices] — Server itself becomes multiple clients + servers
```

---

## ⚖️ Trade-offs Table

| Pros | Cons |
|------|------|
| Clear separation of concerns | Server is single point of failure |
| Centralized control and security | Server can become bottleneck |
| Easy to update server without touching clients | Network latency always present |
| Scalable — add more servers | Cost of maintaining servers |
| Easy to maintain and monitor | Client depends entirely on server availability |

---

## 🔄 Comparison Table — Client-Server vs Others

| Feature | Client-Server | Peer-to-Peer | Serverless |
|---------|--------------|--------------|------------|
| Control | Centralized | Decentralized | Cloud provider |
| Scalability | Manual scaling | Self-scaling | Auto-scaling |
| Single Point of Failure | Yes (server) | No | No |
| Security | Easier to secure | Harder | Depends |
| Cost | Server maintenance cost | Low | Pay per use |
| Example | Twitter, Instagram | BitTorrent, Blockchain | AWS Lambda |
| Use Case | Most production apps | File sharing, crypto | Event-driven functions |

---

## 🎯 Interview Questions & Answers

### Q1: What is Client-Server Architecture?
**Answer:**  
Client-Server is a distributed model where clients initiate requests and servers process and respond. There's a clear role separation — client handles presentation/interaction, server handles business logic and data. They communicate over a network using protocols like HTTP, WebSockets, or gRPC.

---

### Q2: What happens step by step when you type google.com in a browser?
**Answer:**  
1. Browser checks local DNS cache for google.com IP
2. If not cached, asks DNS resolver → returns IP address
3. Browser initiates TCP handshake (SYN, SYN-ACK, ACK)
4. TLS handshake for HTTPS — secure channel established
5. Browser sends HTTP GET request
6. Google's server processes request, fetches data
7. Server returns HTTP 200 response with HTML
8. Browser parses HTML, fetches CSS/JS, renders page

---

### Q3: What is the problem with a single server?
**Answer:**  
Two problems — reliability and scalability.  
Reliability: single server = single point of failure. It goes down, entire app is unavailable.  
Scalability: one machine has limited CPU, RAM, bandwidth. Can't handle millions of users.  
Solution: multiple servers behind a load balancer with horizontal scaling.

---

### Q4: Can a server also act as a client?
**Answer:**  
Yes, very common in microservices. Service A receives a request from frontend (acts as server). To process it, Service A calls Service B (now acts as client). Service B might call a database (client again). This chain is the foundation of distributed systems design.

---

### Q5: What is the difference between stateful and stateless server?
**Answer:**  
Stateful server remembers client information between requests (session stored on server). Hard to scale — request must go to same server.  
Stateless server treats every request independently — no session stored on server. State lives in client (JWT token) or external store (Redis). Much easier to scale horizontally because any server can handle any request.

---

### Q6: How does Client-Server differ from Peer-to-Peer?
**Answer:**  
Client-Server has clear roles — clients only request, servers only respond. Centralized control, easier to secure and monitor.  
P2P has no clear roles — every node is both client and server. No central authority. More resilient but harder to control, secure, and debug.  
Production systems use Client-Server. P2P is used in BitTorrent, blockchain, video conferencing (WebRTC).

---

### Q7: What is a reverse proxy and how does it relate to Client-Server?
**Answer:**  
In basic Client-Server, client talks directly to server. A reverse proxy sits in between — client thinks it's talking to the server but it's actually talking to the proxy. The proxy forwards to actual server.  
Benefits: hides server identity, SSL termination, load balancing, caching, rate limiting.  
Nginx and Cloudflare are common reverse proxies.

---

### Q8: How do you scale a Client-Server architecture to handle 10 million users?
**Answer:**  
1. Add Load Balancer — distribute traffic across multiple servers
2. Make servers stateless — store sessions in Redis
3. Add caching layer — Redis/Memcached to reduce DB hits
4. Database replication — read replicas for read-heavy traffic
5. CDN — serve static assets from edge locations near users
6. Horizontal scaling — add more servers as traffic grows
7. Microservices — split monolith into independent scalable services

---

## 🏗️ Real System Example — Twitter HLD

```
                    [Users — Clients]
                   /        |        \
              [Web]      [iOS]    [Android]
                   \        |        /
                    ↓       ↓       ↓
              [CDN — Static Assets]
                         |
                         ↓
                  [Load Balancer]
                  /      |      \
                 ↓       ↓       ↓
           [Server 1] [Server 2] [Server 3]  ← Stateless
                 \       |       /
                  ↓      ↓      ↓
              [Cache Layer — Redis]
                         |
                         ↓
                [Primary Database]
                /                 \
      [Read Replica 1]    [Read Replica 2]
```

**Why each component exists:**
- Load Balancer → one server can't handle all clients
- Stateless servers → any server can handle any client request
- Redis Cache → avoid hitting DB for every client request
- Read Replicas → read traffic is much higher than write traffic on Twitter
- CDN → static assets served from edge, not from origin server

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You added a load balancer — but isn't that now a single point of failure?"*  
   → Yes! Add redundant load balancers (active-passive or active-active)

2. *"How do you handle sessions if servers are stateless?"*  
   → Store sessions in external Redis cache. Any server can read from Redis.

3. *"What happens if the database becomes the bottleneck?"*  
   → Caching, read replicas, sharding, connection pooling

4. *"How does the client know which server to talk to?"*  
   → Client talks to load balancer. Load balancer decides which server. Client never knows individual servers.

5. *"What protocol would you use between microservices — HTTP or something else?"*  
   → gRPC for internal (faster, binary protocol). HTTP/REST for external client-facing APIs.

---

## ⚠️ Common Mistakes Candidates Make

1. **Thinking server = one machine**  
   → In production, "the server" is hundreds of machines behind a load balancer

2. **Forgetting client can be a microservice**  
   → Any service calling another service is a client

3. **Not mentioning single point of failure**  
   → Always ask "what if this fails?" for every component you draw

4. **Confusing stateful vs stateless**  
   → Stateless is always preferred for scalability. Know why.

5. **Ignoring network latency**  
   → Every client-server hop adds latency. This is why CDN, caching, and edge computing exist.

6. **Drawing client talking directly to DB**  
   → Never. Client → Server → DB. Server is the gatekeeper.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Client requests, Server responds — clear role separation, communicate over HTTP/WebSockets/gRPC
- Full flow: Client → DNS → TCP → TLS → HTTP Request → Server → DB → Response → Client
- Single server = single point of failure + scalability bottleneck → solve with load balancer + horizontal scaling
- Stateless servers are always preferred — store state in Redis, scale any server independently
- Every system design concept (LB, Cache, CDN, Sharding) exists to solve problems born from this model

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| IP Addresses | How client finds server on the network |
| DNS | How domain name resolves to server IP |
| HTTP/HTTPS | The protocol client and server use |
| Proxy / Reverse Proxy | Intermediary sitting between client and server |
| Load Balancer | Distributes client requests across multiple servers |
| Horizontal Scaling | Adding more servers to handle more clients |
