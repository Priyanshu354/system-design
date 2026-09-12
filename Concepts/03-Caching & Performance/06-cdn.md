# 22 — CDN (Content Delivery Network)

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "A CDN is a globally distributed network of servers (edge servers) that caches and serves content from locations closest to users — dramatically reducing latency, origin server load, and improving availability worldwide."

---

## W — What is it?

A CDN is a network of geographically distributed servers called **edge servers** or **Points of Presence (PoPs)** that cache copies of your content close to end users.

```
WITHOUT CDN:
Every user hits your origin server regardless of location.

[User in Mumbai] ────────────────────────────────► [Origin Server — US]
                          200ms latency ❌

[User in London] ────────────────────────────────► [Origin Server — US]
                          120ms latency ❌

[User in Tokyo]  ────────────────────────────────► [Origin Server — US]
                          180ms latency ❌

Origin server handles ALL traffic from ALL users worldwide 🔥

WITH CDN:
Users served from nearest edge server.

[User in Mumbai] ──► [CDN Edge — Mumbai]     5ms ✅
[User in London] ──► [CDN Edge — London]     8ms ✅
[User in Tokyo]  ──► [CDN Edge — Tokyo]      6ms ✅

Origin server only handles cache misses and dynamic content ✅
```

CDN providers: Cloudflare, AWS CloudFront, Akamai, Fastly, Google Cloud CDN

---

## W — Why does it exist? (Problem it solves)

```
Problems CDN solves:

1. High latency for distant users
   → Mumbai user hitting US server = 200ms
   → Mumbai edge server = 5ms
   → 40x faster ✅

2. Origin server overload
   → 10M users request same video → origin serves 10M times ❌
   → CDN caches video → origin serves once, CDN serves 10M ✅

3. Origin server bandwidth costs
   → Serving 1TB video from origin = expensive
   → CDN absorbs 90%+ of traffic → massive cost savings

4. DDoS protection
   → Attack traffic hits CDN edge (massive capacity)
   → Origin server shielded behind CDN
   → Cloudflare absorbs 100+ Gbps attacks routinely

5. Single region = single point of failure
   → Origin server goes down → everyone affected
   → CDN serves cached content even if origin is down
   → High availability for static content

6. Slow static asset delivery
   → Images, CSS, JS, videos from origin = slow
   → From CDN edge = fast, always
```

---

## H — How does it work? (Internals)

### CDN Architecture

```
[Origin Server — US East]
        |
        | Content replicated/cached to edge servers
        ↓
┌───────────────────────────────────────────────────────┐
│                    CDN Network                        │
│                                                       │
│  [Edge — Mumbai] [Edge — London] [Edge — Tokyo]      │
│  [Edge — São Paulo] [Edge — Sydney] [Edge — NYC]     │
│  [Edge — Singapore] [Edge — Frankfurt] [Edge — LA]   │
│                                                       │
│  Cloudflare: 300+ PoPs worldwide                     │
│  Akamai: 4000+ PoPs worldwide                        │
└───────────────────────────────────────────────────────┘
        |
        ↓
[User in Mumbai] → CDN routes to Mumbai Edge Server
```

### How CDN Routes Users to Nearest Edge

```
Method 1: Anycast Routing (best — used by Cloudflare)
Same IP address announced from multiple locations.
Internet routing (BGP) automatically sends user to nearest node.

User in Mumbai queries 1.1.1.1:
→ Multiple servers globally have IP 1.1.1.1
→ BGP routes to nearest: Mumbai node responds ✅

No DNS change needed. Automatic. Sub-millisecond routing decision.

Method 2: GeoDNS (used by AWS CloudFront, Akamai)
DNS returns different IP based on user's location.

User in Mumbai → DNS returns Mumbai edge IP
User in London → DNS returns London edge IP

Slightly slower (DNS lookup involved) but very flexible.
Allows different content per region if needed.
```

### CDN Caching — Push vs Pull

#### Pull CDN (Most Common — Lazy Loading)
```
Edge server fetches from origin only on FIRST request (cache miss).
Subsequent requests served from edge cache.

Flow:
User requests: image.jpg

[Edge Server — Mumbai]
      |
      | Check local cache
      | CACHE MISS (first time)
      ↓
[Origin Server — US]
      |
      | Returns image.jpg
      ↓
[Edge Server — Mumbai]
      | Caches image.jpg with TTL
      ↓
[User] receives image.jpg  (slow first time — cache miss)

Next user requests: image.jpg
[Edge Server — Mumbai]
      | CACHE HIT ✅
      ↓
[User] receives image.jpg in 5ms ✅

✅ Only popular content gets cached (no wasted storage)
✅ No upfront content push needed
❌ First user gets slow response (cache miss → origin roundtrip)
❌ Cache miss storm if many users request uncached content simultaneously

Examples: AWS CloudFront (default), Cloudflare (default)
```

#### Push CDN (Proactive — Pre-populate)
```
You push content to edge servers BEFORE users request it.
Content available at all edges from moment of publish.

Flow:
You upload: new_movie.mp4 to origin
→ CDN SDK/API pushes to ALL edge servers globally immediately
→ Users worldwide get fast response even on first request ✅

✅ Zero cache miss on first request
✅ Consistent experience for all users globally
✅ Perfect for large files you KNOW will be popular
❌ Storage costs — content stored at all edges even if not requested
❌ You manage what gets pushed (more operational work)
❌ Pushing large files takes time

Best for: large video files, software downloads, game updates
          content you know will be globally popular immediately
Examples: Akamai NetStorage, MaxCDN
```

### What CDN Caches

```
ALWAYS cache (static — never changes):
✅ Images (.jpg, .png, .gif, .webp, .svg)
✅ Videos (.mp4, .avi, .mov)
✅ CSS files
✅ JavaScript files (bundled, minified)
✅ Fonts (.woff, .woff2, .ttf)
✅ PDF documents
✅ Software downloads
→ Long TTL: 24 hours to 1 year
→ Versioned URLs force cache bust: style.v2.css

SOMETIMES cache (semi-static — changes occasionally):
✅ API responses for public data (weather, stock prices with short TTL)
✅ HTML pages for logged-out users
✅ Search results pages
✅ Product listing pages (e-commerce)
→ Short TTL: 1-10 minutes
→ Stale-while-revalidate: serve stale while refreshing

NEVER cache (dynamic — user-specific):
❌ Authenticated API responses (user's personal data)
❌ Shopping cart contents
❌ Payment pages
❌ Real-time data (live scores, chat messages)
❌ Admin pages
→ Cache-Control: no-store or private
```

### Cache-Control Headers — How CDN Knows What to Cache

```
Origin server tells CDN what to cache via HTTP headers:

Cache-Control: public, max-age=86400
→ CDN can cache this, valid for 24 hours ✅

Cache-Control: private, max-age=3600
→ Browser can cache, but CDN MUST NOT (user-specific) ❌

Cache-Control: no-store
→ Nobody caches this (sensitive data) ❌

Cache-Control: no-cache
→ Must revalidate with origin before serving (even if cached)

Cache-Control: public, max-age=300, stale-while-revalidate=60
→ Cache for 5 min, serve stale for 60s while refreshing ✅

ETag: "abc123"
→ Fingerprint of content. If ETag matches → content unchanged → 304 Not Modified
→ CDN confirms freshness without re-downloading entire file

Vary: Accept-Encoding
→ Cache different versions per encoding (gzip vs brotli)
→ CDN maintains separate cached copies per Vary value
```

### CDN Cache Invalidation

```
Problem: You deployed new CSS. CDN has old CSS cached.
Users get broken styling until TTL expires. ❌

Solutions:

1. Versioned URLs (best practice — no invalidation needed):
   Old: /static/style.css
   New: /static/style.v2.css  or  /static/style.abc123.css (hash)
   
   CDN treats as completely new URL → fetches from origin ✅
   Old URL's cached version naturally expires
   Used by: webpack, Vite (content-hash in filename)

2. CDN Purge API (manual invalidation):
   AWS CloudFront: CreateInvalidation API
   → "Purge /static/style.css from all edges"
   → Takes 10-30 seconds to propagate globally
   
   Cloudflare: Purge by URL or tag via API
   → Near-instant (seconds) ✅
   
   Cost: AWS charges per invalidation request
   Complexity: must call CDN API on every deployment

3. Short TTL + Cache-Control:
   Set TTL=300 (5 min) for files that change often
   Stale for at most 5 minutes — acceptable for most cases
   Simpler than manual invalidation

4. Surrogate Keys / Cache Tags:
   Tag cached objects with logical groups
   POST /cdn/purge?tag=product:123
   → Invalidates ALL cached objects tagged product:123
   → Product listing, product images, product description all purged
   Used by: Cloudflare, Fastly, Varnish
```

### CDN and Security

```
1. DDoS Protection:
   CDN absorbs massive attack traffic at edge.
   Origin never sees the attack.
   Cloudflare: handles 100+ Gbps DDoS attacks routinely.

2. TLS/SSL Termination:
   HTTPS handshake happens at edge server (near user).
   Edge → Origin can be HTTP (if same network) or HTTPS.
   Reduces TLS handshake latency (200ms → 10ms).

3. WAF (Web Application Firewall):
   CDN inspects HTTP traffic at edge.
   Blocks: SQL injection, XSS, bad bots, scrapers.
   Rules applied before traffic reaches origin.

4. Bot Protection:
   CDN fingerprints requests → identifies bots.
   Challenge suspicious traffic (CAPTCHA).
   Rate limit aggressive crawlers.

5. Origin IP Hiding:
   Users see CDN IP, never origin server IP.
   DDoS attackers can't target origin directly.
   Important: don't leak origin IP in error messages or headers.

6. Hotlink Protection:
   Prevent other sites from embedding your images.
   Check Referer header → block if not your domain.
   Saves bandwidth costs.
```

### CDN for APIs (API Acceleration)

```
CDN traditionally for static files.
Modern CDNs also accelerate APIs:

1. Cache public API responses:
   GET /api/products → cache at edge for 5 minutes
   All users get same product list without hitting origin

2. Edge computing (Cloudflare Workers, Lambda@Edge):
   Run code at CDN edge — not just cache, but compute!
   
   User → Edge (London)
         → Edge runs code (auth check, A/B test, personalization)
         → Serves response without hitting origin at all
   
   Use cases:
   → JWT validation at edge (no origin roundtrip for auth)
   → A/B testing at edge (no extra latency)
   → Response transformation (add headers, modify body)
   → Redirect rules
   → Geoblocking (block users from certain countries)

3. TCP connection reuse (origin shield):
   Edge → Origin: keep persistent TCP connections
   User → Edge: fresh connection (close geographically)
   Reduces TCP handshake overhead between edge and origin
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Dramatically lower latency for global users | Cache invalidation complexity |
| Reduces origin server load 80-95% | Cost (CDN bandwidth fees) |
| DDoS protection at massive scale | Stale content during propagation |
| High availability (origin can go down) | Debugging harder (which edge served request?) |
| SSL termination at edge = faster HTTPS | Not suitable for user-specific dynamic content |
| Global reach without multi-region infrastructure | Vendor lock-in with some CDN features |
| Bandwidth cost savings | Initial cache miss still hits origin |

---

## 🔄 Comparison Table — CDN Providers

| Feature | Cloudflare | AWS CloudFront | Akamai | Fastly |
|---------|-----------|---------------|--------|--------|
| PoPs | 300+ | 400+ | 4000+ | 70+ |
| Anycast | ✅ | ❌ (GeoDNS) | ❌ | ✅ |
| Free tier | ✅ | ❌ | ❌ | ❌ |
| Edge compute | Workers | Lambda@Edge | EdgeWorkers | Compute@Edge |
| DDoS protection | ✅ Best-in-class | ✅ AWS Shield | ✅ | ✅ |
| Cache purge speed | Seconds | 10-30 seconds | Minutes | Seconds |
| Price | Cheapest | Medium | Expensive | Medium |
| Best for | General, DDoS | AWS ecosystem | Enterprise | Real-time purge |

---

## 🎯 Interview Questions & Answers

### Q1: What is a CDN and why is it used?
**Answer:**  
A CDN (Content Delivery Network) is a globally distributed network of edge servers that cache and serve content from locations closest to users. Used for three main reasons: latency (Mumbai user gets content from Mumbai edge in 5ms vs 200ms from US origin), scalability (CDN absorbs 90%+ of traffic — origin only handles misses and dynamic content), and availability (CDN serves cached content even if origin is down).  
Every major website uses CDN — Netflix, YouTube, Facebook all serve video/images from CDN edges worldwide.

---

### Q2: What is the difference between Push CDN and Pull CDN?
**Answer:**  
Pull CDN (lazy loading): edge fetches content from origin on first request, caches it. Subsequent requests served from cache. No upfront work needed. First user gets slow response (origin roundtrip), but all subsequent users get fast cached response. Best for unpredictable traffic — only popular content gets cached, no wasted storage.  
Push CDN: you proactively push content to all edge servers before any user requests it. First user always gets fast response. But requires managing what gets pushed, uses storage at all edges even for unpopular content.  
Use Pull for most web content. Use Push for large files you know will be globally popular (new movie release, game update).

---

### Q3: How does CDN cache invalidation work?
**Answer:**  
Three main approaches:  
Versioned URLs (best practice): include content hash in filename (style.abc123.css). Deploy new version with new hash = new URL = CDN fetches fresh from origin automatically. No explicit invalidation needed. Used by webpack, Vite.  
CDN Purge API: call CDN's API to explicitly invalidate specific URLs. CloudFront takes 10-30 seconds, Cloudflare is near-instant. Needed for content at fixed URLs that changes.  
Short TTL: set Cache-Control max-age=300. Content stale for at most 5 minutes. Simple, no API calls, but brief stale window.  
Production systems use all three: versioned URLs for static assets, purge API for deployments, short TTL as fallback.

---

### Q4: What should and should NOT be cached in a CDN?
**Answer:**  
Cache: static assets (images, CSS, JS, fonts, videos) with long TTL; public API responses with short TTL; HTML for logged-out users.  
Don't cache: authenticated API responses (user-specific data), shopping carts, payment pages, real-time data, anything with private user data.  
Control via Cache-Control header: `public, max-age=86400` for cacheable content; `private` or `no-store` for sensitive content. CDN respects these headers.  
Common mistake: forgetting to set `private` on authenticated endpoints — CDN caches one user's data and serves it to another.

---

### Q5: How does a CDN improve HTTPS performance?
**Answer:**  
TLS handshake is expensive — 2 round trips to establish encrypted connection. Between user in Mumbai and origin in US = 400ms just for TLS handshake.  
With CDN: TLS handshake happens with nearest edge server (Mumbai edge). Only 10ms for handshake instead of 400ms. Edge then communicates with origin over persistent pre-established connection.  
Additional optimization: CDN supports HTTP/2 and HTTP/3 (QUIC) which multiplex requests over single connection, reducing overhead. Session resumption reuses TLS sessions for returning users — skips full handshake.

---

### Q6: What is origin shield in CDN?
**Answer:**  
Origin shield is an additional caching layer between CDN edges and origin server. Instead of all 300 Cloudflare PoPs potentially calling origin on cache miss, they all funnel through one designated "shield" PoP that talks to origin.  
Without origin shield: cache miss on Tokyo edge AND London edge → 2 requests to origin for same content.  
With origin shield: Tokyo miss → asks shield (e.g., US East) → shield asks origin once → both edges get response.  
Dramatically reduces origin load. Origin sees far fewer requests. Makes origin smaller/cheaper. Essential for large CDN deployments.

---

### Q7: How does Cloudflare Workers / Lambda@Edge change CDN?
**Answer:**  
Traditional CDN: either cache hit (fast) or cache miss (slow origin roundtrip). No logic at edge.  
Edge computing: run actual code at CDN edge. User never needs to hit origin for many operations.  
Use cases: JWT validation at edge (validate auth token at edge, don't forward unauthenticated requests to origin), A/B testing (route 10% to new version at edge), personalization (customize response at edge based on user's country/device), redirects (301 redirects at edge with no origin needed), geoblocking (block requests from certain countries at edge).  
Result: sub-10ms response for operations that previously needed origin roundtrip. Cloudflare Workers runs V8 isolates (JavaScript) at 300+ PoPs.

---

### Q8: Design the CDN strategy for a video streaming platform like Netflix.
**Answer:**  
```
Netflix CDN Strategy (Open Connect):

Content Types and Caching:
→ Video files (MP4, HLS segments): Push CDN
  Pre-push popular titles to edges before peak hours
  "House of Cards" pushed to all edges before Sunday 8PM
  TTL: days/weeks (content rarely changes)

→ Thumbnails, artwork: Pull CDN
  Long TTL: 24 hours
  Versioned URLs: thumbnail.v2.jpg for updates

→ API responses (what's on homepage): Short TTL
  Cache-Control: public, max-age=300
  Same homepage content for all logged-out users

→ User-specific (my list, watch history): No CDN
  Cache-Control: private
  Always hits origin API

Architecture:
[User] → [Cloudflare/Open Connect Edge — nearest PoP]
              |
              | Cache HIT: video segment served from edge ✅
              | Cache MISS: fetch from origin shield
              ↓
         [Origin Shield — regional hub]
              |
              | Shield cache HIT: serve without hitting origin ✅
              | Shield cache MISS: fetch from origin
              ↓
         [Origin — S3 + video servers]

Adaptive Bitrate (ABR):
→ Video split into 2-10 second segments
→ Each segment cached independently at edge
→ Player requests next segment while current plays
→ Each segment: Cache-Control: public, max-age=31536000 (1 year)
→ Segment URL changes per quality (720p vs 1080p vs 4K)

Result:
→ 95%+ of video bytes served from CDN edge
→ Origin sees only 5% of traffic
→ Global users get <10ms time-to-first-byte
→ Origin bandwidth costs reduced 20x
```

---

## 🏗️ Real System Example — Hotstar's CDN Architecture (IPL Streaming)

```
Hotstar IPL 2023: 35 million concurrent viewers peak

Challenge:
→ 35M users simultaneously watching live cricket
→ All in India but different cities
→ Origin can't handle 35M concurrent streams

Solution:
[Origin — Mumbai]
      |
      | Live video encoded → HLS segments (2-sec chunks)
      | Each segment pushed to CDN immediately
      ↓
[Akamai CDN — 4000+ PoPs]
  Mumbai PoPs: 50 servers
  Delhi PoPs: 40 servers
  Bangalore PoPs: 30 servers
  Chennai, Kolkata, etc.
      |
      ↓
[35M Users across India]
Each user: ~4 Mbps stream
Total: 35M × 4 Mbps = 140 Tbps peak throughput

Without CDN: Origin needs 140 Tbps capacity — impossible
With CDN: Origin needs ~1 Gbps (push segments once per CDN PoP)
          CDN distributes to all users locally

Live stream caching:
→ HLS segments: Cache-Control: public, max-age=10
→ Short TTL — new segment every 2 seconds
→ Each PoP caches current segments locally
→ Manifest file: max-age=2 (players refresh every 2 seconds)

Result:
→ 95%+ segments served from CDN (cache hit ratio)
→ Origin load: 1000x less than without CDN
→ Average latency: <50ms for video chunk delivery
→ Zero origin overload despite record traffic
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"CDN caches a page that shows user's name. Another user gets served that page. What went wrong?"*  
   → Forgot to set Cache-Control: private. CDN cached personalized response. Fix: never cache authenticated/personalized responses. Set Cache-Control: private or no-store for any response containing user-specific data. Use Vary: Cookie header if needed.

2. *"How do you handle A/B testing with CDN caching?"*  
   → Three approaches: bypass CDN for A/B tested pages (Cache-Control: no-store) — simple but loses CDN benefits. Use edge computing (Cloudflare Workers) to assign variant at edge — fast, no origin needed. Include variant in cache key (Vary: X-AB-Variant header) — CDN maintains separate cache per variant, but increases cache misses.

3. *"Your CDN is serving stale content after deployment. How do you fix it urgently?"*  
   → Immediate: call CDN purge API to invalidate affected URLs. All edges purged in seconds (Cloudflare) to minutes (CloudFront). Long-term fix: use versioned URLs (hash in filename) so deployments automatically bust cache without manual invalidation.

4. *"How does CDN help with SEO?  "*  
   → Page speed is a Google ranking factor. CDN reduces page load time for global users → better Core Web Vitals (LCP, FID, CLS) → better SEO ranking. Also: CDN provides HTTPS everywhere → Google prefers HTTPS → better ranking. CDN reduces server errors (DDoS protection) → fewer 5xx errors → better crawl budget utilization.

5. *"What is the difference between CDN and a reverse proxy?"*  
   → Reverse proxy: single server in front of origin — handles load balancing, SSL termination, caching for one location. CDN: globally distributed reverse proxies — hundreds of PoPs worldwide. CDN IS a distributed reverse proxy. Nginx as reverse proxy caches in one location. Cloudflare is a CDN — same concept but globally distributed with anycast routing.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying CDN only serves static files**  
   → Modern CDNs cache API responses, do edge computing, handle dynamic content routing. Much more than static files.

2. **Forgetting Cache-Control headers**  
   → CDN behavior is controlled by headers. Not setting them = CDN may cache everything or nothing. Must mention in design.

3. **Not mentioning cache invalidation strategy**  
   → Interviewers always ask "what if content changes?" Have an answer: versioned URLs + purge API.

4. **Confusing CDN cache miss path**  
   → Pull CDN: first user always hits origin. Must mention origin shield to reduce origin load on misses.

5. **Not knowing CDN helps with DDoS**  
   → CDN's scale means it absorbs DDoS traffic at edge. Critical security benefit interviewers expect you to know.

6. **Caching user-specific data in CDN**  
   → Classic mistake. Never cache responses containing user data without Cache-Control: private.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- CDN = globally distributed edge servers caching content closest to users — reduces latency (200ms → 5ms), offloads origin (90%+ traffic absorbed), DDoS protection
- Pull CDN (lazy) = edge fetches on first miss, caches for TTL — best for unpredictable traffic; Push CDN = pre-populate edges — best for known popular large files
- Cache-Control header controls what CDN caches: public (CDN can cache), private (browser only), no-store (nobody caches) — NEVER cache authenticated/personalized responses
- Cache invalidation: versioned URLs (hash in filename — best practice, no manual work) + purge API (urgent updates) + short TTL (fallback)
- CDN is NOT just for static files — modern CDNs cache API responses, run edge computing (Cloudflare Workers), do A/B testing, WAF, bot protection at edge

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| DNS | GeoDNS routes users to nearest CDN PoP — they work together |
| Caching | CDN is caching at the network edge — same principles apply |
| Cache Invalidation & TTLs | CDN cache invalidation is critical — versioned URLs, purge API |
| Load Balancer | CDN + LB work together: CDN at edge, LB at origin |
| Rate Limiting | CDN enforces rate limiting at edge before origin |
| Blob Storage | Static assets stored in S3/blob storage, served via CDN |
