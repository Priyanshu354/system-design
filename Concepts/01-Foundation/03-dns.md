# 03 — DNS (Domain Name System)

> **Framework:** WIWD (Foundation Topic)  
> **Category:** Foundations  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "DNS (Domain Name System) is the internet's phone book — it translates human-readable domain names like google.com into machine-readable IP addresses like 142.250.80.46 so browsers can find and connect to servers."

---

## W — What is it?

DNS converts domain names → IP addresses.

```
Without DNS:
You'd have to remember: "142.250.80.46" to visit Google
                        "31.13.64.35"   to visit Facebook
                        "104.244.42.1"  to visit Twitter
Impossible at scale ❌

With DNS:
You type: google.com
DNS says: that's 142.250.80.46
Browser connects to 142.250.80.46
You see Google ✅

DNS = phonebook of the internet
Domain Name → DNS → IP Address → Server
```

DNS is a **distributed, hierarchical system** — no single server knows all domain names. Knowledge is distributed across millions of DNS servers worldwide.

---

## I — How does It work? (Step by Step)

### Full DNS Resolution Flow

```
You type: www.google.com in browser

Step 1: Browser Cache
Browser checks its own DNS cache.
"Have I looked up google.com recently?"
→ YES: use cached IP, skip all steps below ✅ (fastest)
→ NO: continue to Step 2

Step 2: OS Cache
Browser asks Operating System's DNS cache.
(Windows: ipconfig /displaydns | Mac: dscacheutil -cachedns)
→ YES: return cached IP ✅
→ NO: continue to Step 3

Step 3: Router Cache
OS asks local router.
Router has its own DNS cache.
→ YES: return cached IP ✅
→ NO: continue to Step 4

Step 4: Recursive Resolver (ISP's DNS Server)
Router asks ISP's recursive resolver.
(Or configured DNS: 8.8.8.8 = Google, 1.1.1.1 = Cloudflare)

Recursive resolver is the "detective" — it does all the work.

Step 5: Root Name Server
Recursive resolver asks Root Name Server:
"Who knows about .com domains?"
Root Server: "Ask the .com TLD server at 192.5.6.30"

13 sets of Root Name Servers worldwide (A through M)
Managed by ICANN, operated by different organizations.

Step 6: TLD (Top Level Domain) Name Server
Recursive resolver asks .com TLD server:
"Who knows about google.com?"
TLD Server: "Ask Google's authoritative server at 216.239.32.10"

Different TLDs: .com, .org, .net, .in, .io, .ai

Step 7: Authoritative Name Server
Recursive resolver asks Google's authoritative DNS:
"What is the IP for www.google.com?"
Authoritative Server: "It's 142.250.80.46"

This is the FINAL answer — authoritative server
knows the actual IP for the domain.

Step 8: Response travels back
Authoritative → Recursive Resolver (caches it with TTL)
Recursive Resolver → Router (caches it)
Router → OS (caches it)
OS → Browser (caches it)
Browser → connects to 142.250.80.46

Total time: 20-120ms on first lookup
Subsequent lookups: <1ms (from cache)
```

### DNS Record Types

```
A Record (most common):
domain → IPv4 address
google.com → 142.250.80.46

AAAA Record:
domain → IPv6 address
google.com → 2607:f8b0:4004:c09::64

CNAME Record (Canonical Name / Alias):
alias → another domain name
www.google.com → google.com
blog.company.com → company.ghost.io  (point to 3rd party)

MX Record (Mail Exchange):
Specifies mail servers for domain
google.com MX → aspmx.l.google.com
(Your email to @gmail.com goes here)

TXT Record:
Text data — used for:
→ Domain verification (Google: "add this TXT to prove you own domain")
→ SPF records (which servers can send email for this domain)
→ DKIM keys (email signing)

NS Record (Name Server):
Which DNS servers are authoritative for this domain
google.com NS → ns1.google.com, ns2.google.com

SOA Record (Start of Authority):
Administrative info about the zone
(Primary nameserver, admin email, serial number, TTL values)

SRV Record:
Specifies server and port for specific services
_http._tcp.example.com → server1.example.com port 80

PTR Record (Reverse DNS):
IP address → domain name (reverse of A record)
142.250.80.46 → google.com
Used for: spam detection (verify email server IP matches domain)
```

### DNS TTL (Time To Live)

```
Every DNS record has a TTL — how long resolvers cache it.

google.com A record TTL = 300 seconds (5 minutes)
→ After 5 minutes, resolver asks again for fresh IP

TTL trade-offs:
Short TTL (60 seconds):
✅ Changes propagate quickly (useful during migrations)
❌ More DNS queries → more load on DNS servers
❌ Higher latency (cache misses more frequent)

Long TTL (86400 seconds = 24 hours):
✅ Fewer DNS queries → less load
✅ Faster for users (longer cache hits)
❌ Changes take 24 hours to propagate worldwide

Strategy:
Normal operation: long TTL (3600-86400 seconds)
Before server migration: lower TTL to 60 seconds (wait for caches to expire)
After migration: update IP, raise TTL back
```

### DNS in System Design — Load Balancing

```
DNS Round Robin:
One domain → multiple IP addresses

google.com → [142.250.80.46, 142.250.80.47, 142.250.80.48]

Each DNS query returns IPs in different order:
Client 1 gets: [.46, .47, .48] → connects to .46
Client 2 gets: [.47, .48, .46] → connects to .47
Client 3 gets: [.48, .46, .47] → connects to .48

Simple load distribution across servers ✅
No dedicated load balancer needed ✅
❌ No health checks — if .46 dies, clients still try it
❌ Not truly balanced (caching means same IP used multiple times)
❌ No session persistence

GeoDNS (Geographic DNS):
Return different IPs based on user's location.

User in India  → DNS returns IP of Mumbai server
User in US     → DNS returns IP of Virginia server
User in Europe → DNS returns IP of Frankfurt server

Reduces latency dramatically:
Mumbai server for Indian user: 10ms vs 200ms for US server ✅

Used by: Cloudflare, AWS Route53, Akamai
```

### DNS Propagation

```
When you change a DNS record:
→ Your authoritative DNS updated immediately
→ But cached entries worldwide take TTL time to expire
→ "DNS propagation" = waiting for all caches to expire

If TTL = 24 hours → full global propagation = up to 48 hours
(Some resolvers ignore TTL and cache longer)

This is why:
→ Lower TTL before major DNS changes
→ Wait for TTL to expire before making change
→ After change: TTL can be increased again

DNS propagation checker: dnschecker.org
Shows which resolvers worldwide have your new record
```

---

## W — What happens When it breaks?

```
DNS Failure Scenarios:

1. Authoritative DNS server down
   → Domain unreachable worldwide ❌
   → Fix: multiple authoritative nameservers (always have 2+)
   → AWS Route53, Cloudflare — highly available DNS

2. DNS cache poisoning (Cache Poisoning Attack)
   Attacker injects fake DNS records into resolver cache
   User types bank.com → DNS returns attacker's IP → phishing site
   Fix: DNSSEC (DNS Security Extensions) — cryptographically signed records

3. DDoS on DNS servers
   Dyn DNS attack (2016): took down Twitter, Netflix, Reddit
   Attackers flooded Dyn's DNS with traffic → no DNS resolution
   Fix: use multiple DNS providers, Anycast routing spreads attack

4. DNS hijacking
   Attacker compromises router or ISP DNS
   Returns wrong IPs for legitimate domains
   Fix: HTTPS (certificate validation catches wrong server),
        DNSSEC, DoH (DNS over HTTPS)

5. Slow DNS resolution
   DNS server far from user → high latency on first lookup
   Fix: use Anycast (1.1.1.1, 8.8.8.8) — nearest node responds
        CDN's DNS resolver at edge locations

6. TTL too long during migration
   Change server IP but TTL = 24 hours
   Clients connecting to old server for 24 hours
   Fix: lower TTL to 60s before migration, change IP, then restore TTL
```

---

## D — How Does it connect to next topics?

```
DNS
 ↓
IP Addresses — DNS resolves domains TO IP addresses
 ↓
HTTP/HTTPS — after DNS gives IP, browser makes HTTP request to it
 ↓
Load Balancer — DNS points to load balancer IP, not individual servers
 ↓
CDN — GeoDNS routes users to nearest CDN edge server
 ↓
Microservices — Service discovery is "DNS for internal services"
 ↓
Rate Limiting — DNS-level rate limiting (block domains, not IPs)
```

---

## ⚖️ Trade-offs Table

| Feature | DNS Round Robin | Dedicated Load Balancer |
|---------|----------------|------------------------|
| Cost | Free | Additional infrastructure |
| Health checks | ❌ None | ✅ Built-in |
| Session persistence | ❌ No | ✅ Cookie-based |
| Intelligent routing | ❌ No | ✅ L7 routing |
| Geographic routing | ✅ GeoDNS | ✅ (more complex) |
| Failover speed | Slow (TTL-based) | Fast (seconds) |
| SSL termination | ❌ | ✅ |

---

## 🔄 Comparison Table — DNS Components

| Component | Role | Example |
|-----------|------|---------|
| Recursive Resolver | Does all the lookup work for clients | 8.8.8.8, 1.1.1.1, ISP DNS |
| Root Name Server | Top of hierarchy, knows TLD servers | 13 root server clusters (A-M) |
| TLD Name Server | Knows authoritative servers for each domain | Verisign (.com), IANA (.org) |
| Authoritative Name Server | Final answer — actual IP for domain | AWS Route53, Cloudflare DNS |
| DNS Cache | Stores recent lookups to skip resolution | Browser, OS, Router, Resolver |

---

## 🎯 Interview Questions & Answers

### Q1: What is DNS and how does it work?
**Answer:**  
DNS (Domain Name System) translates human-readable domain names to IP addresses. It's a distributed hierarchical system — no single server has all records. Resolution flow: browser checks local cache → OS cache → recursive resolver (ISP) → root nameserver → TLD nameserver → authoritative nameserver → returns IP. Responses cached at each layer with TTL. First lookup takes 20-120ms, subsequent are <1ms from cache.

---

### Q2: What are the different types of DNS records?
**Answer:**  
A record: domain → IPv4 address (most common — points domain to server).  
AAAA record: domain → IPv6 address.  
CNAME: alias → another domain (www.example.com → example.com).  
MX: specifies mail servers for domain.  
TXT: text data for domain verification, SPF, DKIM.  
NS: which nameservers are authoritative for domain.  
PTR: reverse DNS — IP → domain name.  
In system design, A and CNAME are most relevant. CNAME allows pointing to another hostname — useful for CDN (CNAME to CDN provider), load balancers, and third-party services.

---

### Q3: What is DNS TTL and why does it matter in system design?
**Answer:**  
TTL (Time To Live) is how long DNS resolvers cache a record before re-querying. Matters during server migrations: if TTL is 24 hours and you change server IP, clients still hit old server for 24 hours.  
Strategy for zero-downtime migration: lower TTL to 60 seconds 48 hours before migration (wait for caches to expire with new short TTL), perform migration, update IP, then restore TTL to 24 hours.  
Short TTL = faster propagation, more DNS queries. Long TTL = slower propagation, less DNS load. Balance based on how often DNS changes are needed.

---

### Q4: What is GeoDNS and how does it improve performance?
**Answer:**  
GeoDNS returns different IP addresses based on the geographic location of the DNS resolver (approximates user location). User in India gets IP of Mumbai server, user in US gets Virginia server.  
Result: dramatically lower latency — 10ms to local server vs 200ms to distant server. Used by every major CDN (Cloudflare, Akamai) and DNS services (AWS Route53 latency-based routing).  
In system design: use GeoDNS to route users to nearest regional deployment. Combine with anycast routing for even better performance.

---

### Q5: What is DNS Round Robin and what are its limitations?
**Answer:**  
DNS Round Robin: one domain maps to multiple IPs. Each DNS response rotates the order. Simple load distribution without a dedicated load balancer.  
Limitations: no health checks (clients try dead servers), DNS caching means rotation isn't truly even (clients reuse cached IP), no session persistence, no intelligent routing based on server load. If one server dies, 1/N of clients get errors until TTL expires.  
Use DNS Round Robin for: simple global traffic distribution, stateless services where any server works. Use dedicated load balancer for: health checks, session persistence, intelligent routing.

---

### Q6: What happened in the Dyn DNS attack of 2016?
**Answer:**  
In October 2016, attackers used a Mirai botnet (IoT devices infected with malware) to DDoS Dyn's DNS infrastructure. Dyn was the DNS provider for Twitter, Netflix, Reddit, GitHub, Spotify, and others. With Dyn's DNS servers overwhelmed, clients couldn't resolve these domains — effectively taking them offline despite their servers being fine.  
Lessons: DNS is critical infrastructure. Single DNS provider = single point of failure. Mitigations: use multiple DNS providers simultaneously, Anycast routing (attack traffic spread across many nodes), rate limiting at DNS level, DDoS protection services.

---

### Q7: How is DNS used in microservices (service discovery)?
**Answer:**  
In microservices, services need to find each other without hardcoded IPs (IPs change on deployment). Service discovery is essentially DNS for internal services.  
Kubernetes DNS: each service gets a DNS name (user-service.default.svc.cluster.local). Pods query this name → Kubernetes DNS returns the service's cluster IP → routes to healthy pod.  
Consul: service registry where services register on startup with their IP/port. Other services query Consul DNS for service name → get current healthy instances.  
This decouples services — they reference each other by name, not IP. New deployments update the DNS record; callers automatically get new IP.

---

### Q8: How would you design a highly available DNS setup for a critical production system?
**Answer:**  
```
Highly Available DNS Architecture:

1. Multiple authoritative nameservers (NS records):
   example.com NS ns1.example.com  (AWS Route53)
   example.com NS ns2.example.com  (Cloudflare)
   Two different providers — if one goes down, other serves ✅

2. Anycast routing:
   Same IP announced from multiple global locations
   Nearest node responds — resilient to DDoS (traffic spread globally)
   
3. Health check-based failover (AWS Route53):
   Primary: A record → 54.32.10.1 (primary server)
   Health check every 30 seconds
   If primary fails → automatically serve 54.32.10.2 (failover)
   TTL: 60 seconds for fast failover

4. GeoDNS for performance:
   Indian users → Mumbai server
   US users → Virginia server
   EU users → Frankfurt server

5. Low TTL for critical records (60-300 seconds):
   Fast failover when server changes

6. DNSSEC enabled:
   Cryptographically sign records → prevent cache poisoning

7. DNS monitoring:
   Alert if DNS resolution fails
   Track DNS propagation after changes
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You changed your server's IP. How long until all users reach the new server?"*  
   → Depends on TTL. If TTL was 24 hours, up to 48 hours (TTL remaining + new TTL). If TTL was 60 seconds, within 2 minutes. Always lower TTL before planned IP changes. In practice, 95% of users within TTL time, stragglers with aggressive caching may take longer.

2. *"Can DNS be used for load balancing? What are the limitations?"*  
   → Yes via DNS Round Robin or weighted routing. Limitations: no health checks (dead server still returned), DNS caching breaks even distribution, no session stickiness, failover is slow (TTL-based). Better: DNS points to load balancer, load balancer handles distribution. DNS handles global routing, LB handles local distribution.

3. *"What is the difference between a CNAME and an A record? When would you use each?"*  
   → A record: directly maps name to IP. CNAME: maps name to another name (which then resolves to IP). Use A record when you know the IP. Use CNAME when pointing to another domain (CDN, SaaS provider) — their IP can change without you updating DNS. Cannot use CNAME at zone apex (root domain like example.com) — must use A record or ALIAS record.

4. *"How does DNS caching affect A/B testing or canary deployments?"*  
   → DNS caching makes it hard to control exactly which users hit which version. Client's cached DNS returns same server for TTL duration. Better for A/B testing: use load balancer (not DNS) to route percentage of traffic. DNS-based approach only suitable for coarse geographic routing, not percentage-based traffic splitting.

5. *"What is DNS over HTTPS (DoH) and why does it matter?"*  
   → Traditional DNS queries are unencrypted — ISP, network admin, or attacker can see every domain you visit (privacy issue) and potentially intercept/modify responses (security issue). DoH encrypts DNS queries inside HTTPS — looks like regular HTTPS traffic. Can't be intercepted or monitored by ISP. Used by Firefox, Chrome, 1.1.1.1. Trade-off: bypasses corporate DNS filters (security teams lose visibility).

---

## ⚠️ Common Mistakes Candidates Make

1. **Not knowing DNS resolution is hierarchical**  
   → Must know: browser cache → OS → resolver → root → TLD → authoritative. Interviewers ask this step by step.

2. **Thinking DNS changes are instant**  
   → TTL-based propagation. Always mention this when discussing server migrations.

3. **Not knowing DNS record types**  
   → A, CNAME, MX, TXT, NS — know all. Interviewers ask which to use for specific scenarios.

4. **Saying DNS is a single server**  
   → Distributed hierarchical system. No single server knows all domains. This is how it scales globally.

5. **Not connecting DNS to load balancing**  
   → GeoDNS, DNS Round Robin, health-check based failover — these are real system design tools.

6. **Forgetting DNS is a single point of failure**  
   → Always mention multiple DNS providers, anycast, and health-check based failover for critical systems.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- DNS = distributed hierarchical phonebook — translates domain → IP via: browser cache → OS → resolver → root → TLD → authoritative nameserver
- Key record types: A (domain→IPv4), CNAME (alias→domain), MX (mail), TXT (verification), NS (nameservers)
- TTL controls cache duration — lower TTL before migrations for fast propagation; long TTL reduces DNS load
- GeoDNS routes users to nearest server (India→Mumbai, US→Virginia) — foundation of global CDN performance
- DNS is critical infrastructure — always use multiple providers + anycast + health-check failover; Dyn 2016 attack proves single provider = single point of failure

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| IP Addresses | DNS resolves domain names to IP addresses |
| HTTP/HTTPS | After DNS resolves IP, HTTP request is made to that IP |
| Load Balancer | DNS typically points to load balancer IP, not individual servers |
| CDN | GeoDNS routes to nearest CDN edge — core CDN mechanism |
| Microservices | Service discovery = DNS for internal microservice communication |
| Proxy/Reverse Proxy | DNS points to reverse proxy which hides real server IPs |
