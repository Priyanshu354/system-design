# 02 — IP Addresses

> **Framework:** WIWD (Foundation Topic)  
> **Category:** Foundations  
> **Interview Importance:** ⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "An IP Address is a unique numerical label assigned to every device on a network — it's how the internet knows where to send data, like a home address for your server."

---

## W — What is it?

An IP (Internet Protocol) Address is a unique identifier assigned to every device connected to a network.

Just like every house has a postal address so mail can be delivered — every server, computer, and phone has an IP address so data packets can be delivered.

```
You → "I want to reach google.com"
DNS  → "google.com lives at 142.250.80.46"
Your request travels across the internet to 142.250.80.46
Google's server receives it and responds
```

Without IP addresses, the internet cannot route data from one device to another.

---

## I — How does It work? (Step by Step)

### IPv4 — The Original

```
Format:  XXX.XXX.XXX.XXX
Example: 192.168.1.1

4 numbers separated by dots
Each number: 0 to 255
Total bits: 32 bits
Total addresses: 2^32 = ~4.3 billion
```

### IPv6 — The Modern Solution

```
Format:  XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX:XXXX
Example: 2001:0db8:85a3:0000:0000:8a2e:0370:7334

8 groups of 4 hex digits
Total bits: 128 bits
Total addresses: 2^128 = 340 undecillion (practically unlimited)
```

### Public vs Private IP

```
PRIVATE IP (inside your network)
┌─────────────────────────────┐
│  Your Home / Office Network │
│                             │
│  Laptop    → 192.168.1.2   │
│  Phone     → 192.168.1.3   │
│  Printer   → 192.168.1.4   │
│                             │
│  Router    → 192.168.1.1   │
└──────────┬──────────────────┘
           │
           │ NAT (Network Address Translation)
           │ All devices share ONE public IP
           ↓
PUBLIC IP → 103.21.244.55 (visible to internet)
```

**Private IP ranges (reserved, not routable on internet):**
| Range | Example |
|-------|---------|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.1 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.1 |
| 192.168.0.0 – 192.168.255.255 | 192.168.1.1 |

### Static vs Dynamic IP

| Type | What it means | Used for |
|------|--------------|---------|
| Static IP | Never changes | Servers, databases — clients need consistent address |
| Dynamic IP | Changes on reconnect (assigned by DHCP) | Home internet, mobile devices |

### How Data Travels Using IP

```
Your laptop (192.168.1.2)
      |
      | 1. You request twitter.com
      ↓
Your Router (NAT)
      |
      | 2. DNS resolves twitter.com → 104.244.42.1
      | 3. Router replaces your private IP with public IP
      ↓
Internet (routing through multiple hops)
      |
      | 4. Data hops across routers
      | 5. Each router reads destination IP
      | 6. Forwards to next closest router
      ↓
Twitter Server (104.244.42.1)
      |
      | 7. Receives your request
      | 8. Responds back to your public IP
      ↓
Your Router
      |
      | 9. NAT maps response back to your private IP
      ↓
Your Laptop receives Twitter's response
```

### Localhost — Special IP

```
127.0.0.1 = localhost = your own machine
Used for local development — your app talks to itself
"ping 127.0.0.1" always works — it never leaves your machine
```

---

## W — What happens When it breaks?

| Failure | What Happens | Fix |
|---------|-------------|-----|
| IP address exhaustion (IPv4) | Can't assign new devices | NAT for private IPs, migrate to IPv6 |
| IP conflict (two devices same IP) | Both devices lose connectivity | DHCP server manages assignments |
| Server IP changes | Clients can't find server | Use DNS — domain stays same even if IP changes |
| DDoS attack on IP | Server gets flooded | CDN, IP filtering, rate limiting |
| Wrong IP routing | Data goes to wrong server | Correct routing tables, BGP configuration |
| IP banned/blocked | Can't reach destination | VPN, proxy, different IP range |

---

## D — How Does it connect to next topics?

```
IP Addresses
     ↓
DNS — converts human-readable domains to IP addresses
     ↓
HTTP/HTTPS — data travels between IPs using HTTP protocol
     ↓
Load Balancer — one domain maps to multiple IPs (multiple servers)
     ↓
CDN — content served from IP closest to user geographically
     ↓
Rate Limiting — limit requests per IP address
     ↓
Proxy/Reverse Proxy — hides real server IP behind proxy IP
```

---

## ⚖️ Trade-offs Table

| | IPv4 | IPv6 |
|-|------|------|
| Address space | 4.3 billion (exhausted) | 340 undecillion (unlimited) |
| Format | Simple (32-bit) | Complex (128-bit) |
| Adoption | Universal | Growing but not universal |
| NAT required | Yes (addresses exhausted) | No (enough for every device) |
| Performance | Slightly faster (smaller header) | Slightly slower (larger header) |
| Security | Optional (IPSec) | Built-in (IPSec mandatory) |

---

## 🔄 Comparison Table — Public vs Private vs Static vs Dynamic

| Type | Changes? | Visible on internet? | Used for |
|------|----------|---------------------|---------|
| Public Static | Never | Yes | Production servers, databases |
| Public Dynamic | Yes (DHCP) | Yes | Home internet connections |
| Private Static | Never | No | Internal servers, printers |
| Private Dynamic | Yes (DHCP) | No | Laptops, phones on local network |

---

## 🎯 Interview Questions & Answers

### Q1: What is an IP address and why does it matter in system design?
**Answer:**  
An IP address is a unique identifier for every device on a network — like a postal address for servers. In system design it matters because every component (web server, database, cache, load balancer) has an IP. DNS maps human-readable domains to IPs. Load balancers distribute traffic across multiple server IPs. CDNs serve content from geographically close IPs. Rate limiting often works per IP. Understanding IPs is the foundation of how all network communication works.

---

### Q2: What is the difference between IPv4 and IPv6?
**Answer:**  
IPv4 is 32-bit, supports ~4.3 billion addresses — now exhausted. IPv6 is 128-bit, supports 340 undecillion addresses — practically unlimited.  
IPv4 exhaustion is why NAT exists — multiple devices share one public IP. IPv6 gives every device its own globally routable IP without NAT.  
Most production systems still use IPv4 with NAT, but IPv6 adoption is growing. AWS, Google Cloud, and Azure all support both.

---

### Q3: What is the difference between public and private IP?
**Answer:**  
Public IP is globally unique and routable on the internet — assigned by ISP. Your server's public IP is what the world uses to reach it.  
Private IP is used within a local network — not routable on internet. Multiple organizations can use 192.168.x.x without conflict because these never appear on the public internet.  
NAT (Network Address Translation) maps private IPs to a public IP at the router level — this is how your entire office shares one public IP.

---

### Q4: Why do servers use static IPs and home devices use dynamic IPs?
**Answer:**  
Servers need static IPs because clients (and DNS) need a consistent address to reach them. If your server's IP changes, DNS records become stale and clients can't connect.  
Home devices use dynamic IPs (assigned by DHCP) because it's efficient — ISPs have limited IPs, and home devices don't need consistent addresses since they're clients, not servers.  
In production, your server has a static IP, DNS points to it, and even if you deploy a new server you update DNS to point to the new static IP.

---

### Q5: What is NAT and why does it exist?
**Answer:**  
NAT (Network Address Translation) lets multiple devices share a single public IP address. Your router has one public IP but assigns private IPs to all home devices. When your laptop makes a request, NAT replaces the private IP with the public IP before sending it to internet, and maps the response back to the correct private IP.  
NAT exists because IPv4 addresses are exhausted — not enough public IPs for every device. It's a workaround until IPv6 is fully adopted.

---

### Q6: How does IP address relate to load balancing?
**Answer:**  
In load balancing, one domain (twitter.com) resolves to the load balancer's IP. Behind the load balancer, multiple servers each have their own private IP. The load balancer receives traffic on its public IP and forwards to server private IPs based on the algorithm (Round Robin, Least Connections, etc.). Clients never know individual server IPs — they only know the load balancer's IP. This is how you scale horizontally while keeping one public-facing address.

---

### Q7: What is 127.0.0.1 and why is it special?
**Answer:**  
127.0.0.1 is the loopback address — also called localhost. Any request to this IP never leaves your machine — it loops back to itself. Used for local development (your app on port 8080 is at 127.0.0.1:8080). In microservices running on the same machine, services communicate via localhost. It's useful for testing without a network.

---

### Q8: How does IP addressing work in cloud environments like AWS?
**Answer:**  
In AWS, every EC2 instance gets a private IP within the VPC (Virtual Private Cloud). To make it publicly accessible, you assign an Elastic IP (static public IP) or use a Load Balancer with a public IP.  
Internally, microservices communicate via private IPs — faster, free, and secure.  
Externally, traffic comes in through the public IP or load balancer IP.  
Security Groups act as firewalls — control which IPs can reach which ports on your instances.

---

## 🏗️ Real System Example — URL Shortener HLD

**How IP addresses appear in a real system design:**

```
User types: short.ly/abc123

[User's Browser]
      |
      | DNS lookup: short.ly → 54.32.10.1 (Load Balancer Public IP)
      ↓
[Load Balancer — Public IP: 54.32.10.1]
      |
      | Forwards to one of the servers using private IPs
      |
      ├──→ [Server 1 — Private IP: 10.0.1.1]
      ├──→ [Server 2 — Private IP: 10.0.1.2]
      └──→ [Server 3 — Private IP: 10.0.1.3]
                    |
                    | Server queries DB using private IP
                    ↓
      [Database — Private IP: 10.0.2.1]
                    |
                    | Returns redirect URL
                    ↓
      [Server sends 301 redirect to user]

Rate Limiting: block IPs making > 100 requests/minute
CDN: static assets served from IP closest to user
```

**Key IP decisions in this design:**
- Load balancer has public static IP — DNS points to it
- All servers have private IPs — never exposed to internet
- Database has private IP — only servers can reach it
- Rate limiting works per source IP — blocks abuse

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"If you have multiple servers, how does DNS know which IP to return?"*  
   → DNS can return multiple IPs (Round Robin DNS) or return the load balancer's single IP which then distributes traffic

2. *"How do you handle IP-based rate limiting if users are behind NAT?"*  
   → All users behind same NAT share one IP — rate limiting per IP may block legitimate users. Use user ID or API key based rate limiting instead for authenticated endpoints

3. *"What's the difference between a server's IP and its domain?"*  
   → IP is the actual network address. Domain is human-readable alias that DNS maps to IP. Domain stays constant even when IP changes — that's why we use domains, not hardcoded IPs

4. *"How do microservices discover each other's IPs?"*  
   → Service Discovery (Consul, Kubernetes DNS, AWS Service Discovery) — services register their IP on startup, others look up by service name not IP

5. *"Why shouldn't you hardcode IP addresses in your application code?"*  
   → IPs change when servers are replaced, scaled, or redeployed. Use DNS names or service discovery instead — they abstract away the underlying IP

---

## ⚠️ Common Mistakes Candidates Make

1. **Not knowing private IP ranges**  
   → 10.x.x.x, 172.16-31.x.x, 192.168.x.x — memorize these, they come up in system design diagrams

2. **Forgetting servers need static IPs**  
   → Dynamic IPs break DNS. Production servers always have static IPs or use DNS-based service discovery

3. **Not mentioning IPv4 exhaustion**  
   → This is why NAT exists, why IPv6 was created, why cloud providers charge for public IPs

4. **Hardcoding IPs in system design**  
   → Always use DNS or service discovery. Never hardcode IPs — they change

5. **Forgetting IP in rate limiting context**  
   → Rate limiting per IP is common but has the NAT problem — multiple users share one IP. Know the trade-off

6. **Not knowing localhost = 127.0.0.1**  
   → Basic but interviewers sometimes ask this to test fundamentals

---

## 📋 Quick Revision — 5 Bullets Before Interview

- IP address = unique identifier for every device on a network, like a postal address for servers
- IPv4 = 32-bit, 4.3 billion addresses (exhausted) → NAT solves this; IPv6 = 128-bit, unlimited
- Public IP = globally routable, visible on internet; Private IP = local network only, not internet-routable
- Static IP = never changes (servers, DBs); Dynamic IP = changes on reconnect (home devices, DHCP)
- In HLD: LB has public static IP, servers have private IPs, DB has private IP — never expose DB to internet

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| DNS | Translates domain names to IP addresses |
| HTTP/HTTPS | Data travels between IP addresses using HTTP |
| Load Balancer | One public IP distributes to multiple private server IPs |
| Proxy/Reverse Proxy | Hides real server IP, exposes proxy IP to clients |
| CDN | Serves content from geographically closest IP |
| Rate Limiting | Often implemented per IP address |
| Microservices | Services communicate via private IPs + service discovery |
