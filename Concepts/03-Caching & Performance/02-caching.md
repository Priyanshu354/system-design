# 19 — Caching

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Caching is storing frequently accessed data in a fast, temporary storage layer so future requests are served faster — avoiding expensive repeated computations or database queries."

---

## W — What is it?

Caching stores copies of expensive-to-fetch data in a faster storage layer closer to the application.

```
WITHOUT Cache:
Every request hits DB:

[User 1] → GET /post/123 → [App] → [DB] → 50ms
[User 2] → GET /post/123 → [App] → [DB] → 50ms
[User 3] → GET /post/123 → [DB] → 50ms
...
[User 10000] → GET /post/123 → [DB] → 50ms
DB overwhelmed 🔥 Same data fetched 10000 times ❌

WITH Cache:
[User 1] → GET /post/123 → [App] → [Cache MISS] → [DB] → 50ms
                                    stores in cache
[User 2] → GET /post/123 → [App] → [Cache HIT] → 1ms ✅
[User 3] → GET /post/123 → [App] → [Cache HIT] → 1ms ✅
...
[User 10000] → GET /post/123 → [App] → [Cache HIT] → 1ms ✅
DB gets 1 request instead of 10000 ✅
```

Cache stores data in memory (RAM) — 100x faster than disk.

```
Storage speed hierarchy:
CPU Cache (L1)  → 0.5 ns
RAM (Redis)     → 100 ns   ← where cache lives
SSD             → 100 μs   ← 1000x slower than RAM
HDD             → 10 ms    ← 100000x slower than RAM
Network DB      → 50+ ms   ← what we're avoiding
```

---

## W — Why does it exist? (Problem it solves)

```
Problems Caching solves:

1. Repeated expensive DB queries
   → Same data read 10000 times → cache it once, serve 9999 times from RAM

2. Expensive computation
   → News feed generation = complex query + ranking algorithm = 2 seconds
   → Cache computed result → serve in 1ms

3. External API rate limits
   → 3rd party API allows 100 calls/minute
   → Cache responses → stay within limit

4. Database overload
   → 80% of traffic is reads for same popular content
   → Cache handles reads → DB only gets writes + cache misses

5. Latency reduction
   → DB in US, user in India = 200ms network latency
   → Cache in India = 1ms latency
```

---

## H — How does it work? (Internals)

### Cache Strategies

#### 1. Cache-Aside (Lazy Loading) — Most Common
```
Application manages the cache manually.

READ flow:
[App] → check cache
   ├── CACHE HIT  → return cached data ✅ (fast path)
   └── CACHE MISS → query DB → store in cache → return data

WRITE flow:
[App] → write to DB → invalidate/delete cache entry
        (next read will repopulate cache from DB)

Code flow:
function getUser(userId):
    user = cache.get('user:' + userId)
    if user is None:                    // cache miss
        user = db.query('SELECT * FROM users WHERE id = ?', userId)
        cache.set('user:' + userId, user, TTL=3600)  // store for 1hr
    return user

✅ Only caches what's actually requested (no wasted memory)
✅ Cache failure doesn't break app (falls back to DB)
✅ Simple to implement
❌ Cache miss = 3 operations (check cache, query DB, write cache)
   = higher latency on first request
❌ Cache stampede: 1000 users request same uncached item simultaneously
   → all 1000 hit DB at once before any cache write ← thundering herd
```

#### 2. Write-Through Cache
```
Every write goes to cache AND DB simultaneously.
Cache always stays in sync with DB.

WRITE flow:
[App] → write to CACHE → cache writes to DB → return success

READ flow:
[App] → check cache → always HIT (data written on every write)

✅ Cache always consistent with DB
✅ No cache miss on reads (data pre-warmed on write)
❌ Every write has extra cache write overhead
❌ Rarely read data still gets cached (wasted memory)
❌ Write latency = DB write + cache write

Best for: data that is written and read frequently
          user preferences, settings, profile data
```

#### 3. Write-Behind (Write-Back) Cache
```
Write to cache immediately, write to DB asynchronously later.

WRITE flow:
[App] → write to CACHE → return success immediately ✅ (fast!)
                   ↓ (async, batched)
              [DB write happens later]

✅ Fastest writes — DB write is async
✅ Batch DB writes = more efficient
❌ Data loss risk: if cache crashes before DB write = data lost
❌ Complex implementation
❌ DB temporarily inconsistent with cache

Best for: write-heavy workloads where some data loss is acceptable
          analytics counters, view counts, like counts
          (losing 5 likes is okay — losing a payment is not)
```

#### 4. Read-Through Cache
```
Cache sits in front of DB.
App only talks to cache — cache talks to DB automatically.

READ flow:
[App] → ask cache
   ├── CACHE HIT  → return data ✅
   └── CACHE MISS → cache fetches from DB → stores → returns to app

App never directly queries DB for reads.
Cache library handles DB fetching transparently.

✅ Simple app code — app doesn't know about DB for reads
✅ Cache always populated on miss
❌ First request always slow (cache miss, cache fetches DB)
❌ Cache becomes critical path — if cache down, reads fail
   (unlike cache-aside where app falls back to DB directly)

Best for: read-heavy workloads, content that changes infrequently
```

#### 5. Refresh-Ahead Cache
```
Cache predicts what will be needed and pre-fetches before expiry.

Before TTL expires:
Cache: "This item expires in 10 seconds, access rate is high"
Cache: → pre-fetches fresh data from DB in background
Cache: → updates entry before anyone notices TTL expired

✅ No cache miss on popular items
✅ Users always get fast responses
❌ Complex to implement
❌ May refresh data nobody ends up requesting (wasted)

Best for: predictable access patterns, highly popular content
          (homepage, trending items)
```

### Cache Eviction Policies

```
Cache has limited memory. When full, must evict (remove) entries.
Which entries to remove?

1. LRU (Least Recently Used) — Most Common
   Remove the item that hasn't been accessed the longest.
   
   Cache: [A(10s ago), B(5s ago), C(1s ago), D(just now)]
   Cache full, new item E arrives:
   Evict A (used 10 seconds ago — longest)
   
   ✅ Good for most workloads
   Used by: Redis (with maxmemory-policy allkeys-lru)

2. LFU (Least Frequently Used)
   Remove item with lowest access count.
   
   Cache: [A(accessed 2x), B(accessed 100x), C(accessed 1x)]
   Evict C (used least frequently)
   
   ✅ Better than LRU for skewed access patterns
   ✅ Keeps frequently accessed items regardless of recency
   ❌ New items may be evicted before getting a chance

3. FIFO (First In First Out)
   Remove oldest cached item regardless of usage.
   Simple but not smart — doesn't consider access patterns.

4. TTL (Time To Live) — Used alongside above policies
   Each cached item has an expiry time.
   After TTL, item is automatically removed.
   
   cache.set('user:1', userData, TTL=3600)  // expires in 1 hour
   
   Ensures data freshness — stale data auto-removed.
   Must set appropriate TTL:
   → Too short: high cache miss rate, defeats purpose
   → Too long: stale data served to users

5. Random Replacement
   Evict a random item when cache is full.
   Simple, surprisingly effective at scale.
```

### Cache Invalidation — The Hard Problem

```
"There are only two hard things in Computer Science:
 cache invalidation and naming things." — Phil Karlton

Problem: DB data changes. Cache has old version. Users see stale data.

Strategy 1: TTL-based expiry (simplest)
   Set a TTL. Cache auto-expires. Accept stale data for TTL window.
   User updates profile → cache shows old profile for up to 1 hour
   → Good enough for most content (posts, products)

Strategy 2: Write-through invalidation
   On every write to DB → delete/update cache entry
   Next read will get fresh data from DB
   
   updateUser(userId, newData):
       db.update('users', userId, newData)
       cache.delete('user:' + userId)  // invalidate
   
   → Zero stale data but more complex code

Strategy 3: Event-driven invalidation
   DB change triggers event → cache listens → invalidates entry
   
   DB → Kafka event "user:123 updated" → Cache service → delete key
   → Decoupled, works across services
   → Small delay between DB change and cache invalidation

Strategy 4: Cache versioning
   Include version in cache key: 'user:123:v2'
   On update: increment version in DB
   Old cache entries for 'user:123:v1' naturally become stale
   New reads auto-generate 'user:123:v2' key
```

### Cache Stampede (Thundering Herd Problem)
```
Problem:
Popular cache entry expires at T=0.
10,000 concurrent users try to read it at T=0.
All get cache miss → all query DB simultaneously → DB crashes 🔥

Solutions:

1. Mutex/Lock
   First request acquires lock → fetches from DB → populates cache
   Other requests wait → get cache value after lock released
   ❌ All requests wait — high latency spike

2. Probabilistic Early Expiry (jitter)
   Before TTL expires, some requests randomly decide to refresh early
   Spreads the refresh load over time instead of all at once
   
3. Background refresh
   Cache entry near expiry → background thread refreshes it
   Users keep getting old (valid-enough) value during refresh
   New value ready before expiry → no stampede

4. Different TTLs (jitter)
   Instead of exact TTL: TTL = base_ttl + random(0, 300)
   Different entries expire at different times
   No synchronized mass expiry ✅
```

### Where Cache Lives — Cache Layers

```
L1: In-Process Cache (fastest, smallest)
    Lives in application server memory
    [App Server] → local HashMap/Guava cache → 0ms lookup
    ❌ Not shared across servers
    ❌ Lost on server restart
    Use for: very hot config data, reference data

L2: Distributed Cache (shared across all servers)
    Separate cache service (Redis, Memcached)
    [App Server 1] → Redis → 1ms
    [App Server 2] → Redis → 1ms  (same cache, shared)
    ✅ Shared state across all app servers
    ✅ Persists across server restarts (Redis AOF/RDB)
    Use for: user sessions, frequently read data

L3: Database Query Cache
    DB caches query results internally
    Same query → served from DB memory, not disk
    Usually automatic, less control

L4: CDN Cache (furthest from DB, closest to user)
    Static and semi-static content cached at edge
    [User in Mumbai] → [CDN Edge Mumbai] → 5ms
    instead of → [Origin Server US] → 200ms
    Use for: images, CSS, JS, API responses with Cache-Control headers
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| 100x+ faster reads | Cache invalidation complexity |
| Reduces DB load dramatically | Stale data risk |
| Lower latency for users | Memory cost (RAM is expensive) |
| Can absorb traffic spikes | Cache stampede / thundering herd |
| Reduces infrastructure cost | Additional operational component |
| Enables scaling without DB changes | Data consistency challenges |
| Works at multiple layers | Cold start — empty cache on restart |

---

## 🔄 Comparison Table — Caching Strategies

| Strategy | Read Speed | Write Speed | Consistency | Best For |
|----------|-----------|-------------|-------------|---------|
| Cache-Aside | Fast (on hit) | Fast (no cache write) | Eventual | Read-heavy, general use |
| Write-Through | Fast | Slower (double write) | Strong | Frequently read+written data |
| Write-Behind | Fast | Fastest (async) | Eventual | Write-heavy, loss-tolerant |
| Read-Through | Fast (on hit) | Fast | Eventual | Read-heavy, simple app code |
| Refresh-Ahead | Always fast | N/A | Near-real-time | Predictable popular content |

---

## 🎯 Interview Questions & Answers

### Q1: What is caching and why is it used?
**Answer:**  
Caching stores frequently accessed data in fast temporary storage (RAM) to avoid repeated expensive operations like DB queries or computations. It works because most applications follow the Pareto principle — 80% of requests access 20% of the data. Caching that 20% in memory serves 80% of traffic without touching the DB. Benefits: 100x faster response (RAM vs disk), reduced DB load, lower latency for users.

---

### Q2: What is cache-aside vs write-through caching?
**Answer:**  
Cache-aside (lazy loading): application checks cache first. On miss, fetches from DB and populates cache. On write, invalidates cache entry. Cache only contains requested data — memory efficient. Risk: cache miss adds latency, thundering herd on popular expired entries.  
Write-through: every write goes to both cache and DB simultaneously. Cache always has fresh data — no stale reads. Risk: every write has cache write overhead, rarely-read data wastes cache memory.  
Cache-aside is most common — use when reads dominate. Write-through when strong consistency between cache and DB is required.

---

### Q3: What is cache invalidation and why is it hard?
**Answer:**  
Cache invalidation is removing or updating stale cache entries when the underlying data changes. It's hard because:
- Distributed systems: data may be cached in multiple places (L1, L2, CDN)
- Timing: invalidation event may arrive before or after cache write
- Cascade: updating one entity may require invalidating many related cached objects (update user → invalidate user profile, user feed, user search result)
- Race conditions: two writes simultaneously, which invalidation wins?
Solutions: TTL (simple but stale window), event-driven invalidation via Kafka (decoupled), write-through (immediate but overhead), cache versioning (no deletion needed).

---

### Q4: What is the thundering herd problem and how do you prevent it?
**Answer:**  
When a popular cache entry expires, thousands of simultaneous requests all get cache miss and hammer the DB simultaneously — potentially crashing it. Called thundering herd or cache stampede.  
Prevention strategies: mutex lock (first request fetches, others wait — but high latency), TTL jitter (randomize expiry times to stagger stampedes), background refresh (refresh before expiry so users never see miss), probabilistic early expiry (some requests refresh randomly before TTL). Most production systems use TTL jitter + background refresh together.

---

### Q5: What is cache eviction? What is LRU vs LFU?
**Answer:**  
When cache is full, eviction policy decides which entries to remove to make room for new data.  
LRU (Least Recently Used): evict entry not accessed for longest time. Good for general workloads where recent access predicts future access.  
LFU (Least Frequently Used): evict entry with lowest access count. Better for skewed workloads where some items are always popular regardless of recency.  
LRU is default in Redis (allkeys-lru policy). LFU added in Redis 4.0 (allkeys-lfu). For most systems, LRU is fine. Use LFU when you have a small set of extremely popular items that should never be evicted.

---

### Q6: Where would you add caching in a system design?
**Answer:**  
Multiple layers:
- **Database query results**: cache SELECT results in Redis for read-heavy tables
- **Computed data**: pre-computed news feeds, recommendation scores
- **Session data**: user sessions in Redis (stateless servers)
- **API responses**: cache GET API responses with appropriate TTL
- **CDN**: cache static assets and public API responses at edge
- **In-process**: application-level cache for hot config, reference data  
Decision framework: Is this data read much more than written? Is it expensive to compute? Can users tolerate slight staleness? If yes to all three → cache it.

---

### Q7: What is cache warming and why does it matter?
**Answer:**  
Cache warming is pre-populating the cache before traffic hits — avoiding a cold start where every request is a cache miss.  
Why it matters: after deployment or restart, empty cache means every request hits DB. For high-traffic systems, this can overwhelm the DB immediately.  
Strategies: pre-warm by running read queries for popular data on startup, gradually shift traffic to new deployment (canary — new servers warm up before full traffic), background job that populates cache for top N popular items, read from old cache nodes while new ones warm up.

---

### Q8: Design the caching layer for Instagram's feed.
**Answer:**  
```
Instagram Feed Caching:

[User requests feed] → [App Server]
                              |
                    ┌─────────┴──────────┐
                    ↓                    ↓
             [Redis Cache]          [Cache Miss]
             'feed:userId'               |
                    |                    ↓
             [Cache HIT]          [Feed Generator]
             return in 1ms        (complex ranking algo)
                                         |
                                  [Multiple DBs]
                                  (posts, likes, follows)
                                         |
                                  [Store in Redis]
                                  TTL = 10 minutes
                                  return feed

Cache strategy: Write-Behind fan-out
When user posts:
→ Kafka event "new_post"
→ Fan-out worker: push post to followers' feed caches
→ Celebrity users (10M+ followers): pull model
  (too many feeds to update synchronously)

Cache keys:
feed:{userId}          → list of post IDs
post:{postId}          → post content (shared across all feeds)
user:{userId}:profile  → user profile data

TTL strategy:
Active user feeds: 1 hour TTL
Inactive user feeds: not cached (compute on request)
Post content: 24 hours TTL
Profile data: 15 minutes TTL
```

---

## 🏗️ Real System Example — Reddit's Caching Architecture

```
Reddit: 50M daily active users, 1.5B votes/day

[User] → [CDN — CloudFront]
              |
              | Cache HIT: static assets, public pages (5ms)
              | Cache MISS: dynamic content
              ↓
         [Load Balancer]
              |
         [App Servers]
              |
    ┌─────────┼──────────┐
    ↓         ↓          ↓
[L1 Cache] [Redis     ] [PostgreSQL]
(in-memory  Cluster]     (source of truth)
 per server)
    |         |
    |    ┌────┴────────────────┐
    |    ↓                     ↓
    | [Hot posts cache]  [User session cache]
    | TTL: 5 min         TTL: 24 hours
    | (vote counts,      (auth tokens,
    |  comment counts)    preferences)
    |
    | [Subreddit listing cache]
    | TTL: 1 min
    | (top posts per subreddit)

Vote counting:
→ Votes written to Redis counter first (write-behind)
→ Batched to PostgreSQL every 30 seconds
→ Acceptable: losing 30 seconds of votes is fine
→ Not acceptable: losing a post or user account

Cache hit rate target: 95%+
(95% of requests served from cache, 5% hit DB)
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"What happens if your Redis cache goes down?"*  
   → Depends on strategy. Cache-aside: all requests fall through to DB — DB gets hammered. Need circuit breaker to prevent DB overload. Solution: Redis Sentinel (automatic failover) or Redis Cluster (distributed, no single point of failure). Also: graceful degradation — serve stale data if available.

2. *"How do you handle cache consistency in a distributed system with multiple app servers?"*  
   → Use a centralized distributed cache (Redis) — single source of truth for cache. All app servers read/write same Redis. Avoid L1 per-server caches for data that must be consistent across servers. For L1 caches: use short TTL or pub/sub invalidation.

3. *"You cached user profile for 1 hour TTL. User changes their name — how long until all users see the new name?"*  
   → Up to 1 hour with pure TTL. For better consistency: on profile update, delete the cache key (write-through invalidation). Next read for any user gets fresh data from DB. Trade-off: more DB reads after popular user updates.

4. *"How do you cache data that's different per user (personalized content)?"*  
   → Cache per user: key = 'feed:{userId}'. Works but memory intensive for millions of users. Optimization: cache only active users' data (LRU eviction handles inactive). For semi-personalized (same content, different permissions): cache base content, apply user-specific filtering in app layer.

5. *"What's the difference between Redis and Memcached?"*  
   → Redis: supports rich data structures (strings, lists, sets, sorted sets, hashes), persistence (AOF, RDB snapshots), pub/sub, Lua scripting, built-in clustering. Memcached: simple key-value only, no persistence, multi-threaded (slightly faster for simple gets). Choose Redis for almost all cases — richer features, persistence, active development. Memcached only if pure key-value at extreme scale with simple needs.

---

## ⚠️ Common Mistakes Candidates Make

1. **Only mentioning one caching strategy**  
   → Know all 5: cache-aside, write-through, write-behind, read-through, refresh-ahead. Know when to use each.

2. **Not mentioning cache invalidation**  
   → The hardest part of caching. Always bring it up and explain your strategy.

3. **Forgetting thundering herd problem**  
   → Interviewers love this. Always mention TTL jitter + background refresh.

4. **Not mentioning TTL**  
   → Every cached item needs a TTL. No TTL = stale data forever. What TTL you choose and why matters.

5. **Treating cache as always consistent**  
   → Cache is EVENTUALLY consistent. Acknowledge stale data risk and how you handle it.

6. **Not knowing Redis vs Memcached difference**  
   → Basic question. Redis wins almost always. Know why.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Caching stores frequent data in RAM (100x faster than disk) — cache-aside is most common (check cache → miss → DB → populate cache)
- 5 strategies: Cache-Aside (general), Write-Through (consistency), Write-Behind (fast writes), Read-Through (simple), Refresh-Ahead (popular content)
- Cache invalidation is hardest part — TTL (simple), write-through delete (immediate), event-driven via Kafka (decoupled)
- Thundering herd: popular entry expires → thousands hit DB → use TTL jitter + background refresh to prevent
- LRU eviction (default Redis) evicts least recently used; always set TTL; cache-aside is most memory-efficient strategy

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Redis | The most common cache implementation — data structures, persistence |
| Cache Invalidation & TTLs | Deep dive into the hardest caching problem |
| CDN | Caching at the network edge — closest to users |
| Replication | Cache reduces read load before needing read replicas |
| Rate Limiting | Cache stores rate limit counters (Redis INCR) |
| Message Queues | Write-behind caching uses queues for async DB writes |
