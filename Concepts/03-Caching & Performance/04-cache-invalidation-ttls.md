# 21 — Cache Invalidation & TTLs

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Cache invalidation is the process of removing or updating stale cached data when the source of truth changes — TTL (Time To Live) is the simplest form, automatically expiring cache entries after a set duration."

---

## W — What is it?

Cache invalidation answers one question:
**"When data changes in the DB, how do we ensure the cache doesn't serve stale data?"**

```
The Problem:
T=0:  User profile cached → { name: "Priyanshu", city: "Bhopal" }
T=5m: User updates city to "Pune" → DB updated ✅
T=6m: Another user views profile → Cache returns "Bhopal" ❌
      Cache is STALE — serving wrong data

Cache Invalidation = detecting and handling this situation

TTL = simplest solution:
Cache entry expires after N seconds automatically
T=0:  Cache set with TTL=3600 (1 hour)
T=60m: Cache entry deleted automatically
T=61m: Next request → cache miss → fresh data from DB ✅
       (But user saw stale city for 60 minutes — acceptable?)
```

Phil Karlton's famous quote:
> *"There are only two hard things in Computer Science: cache invalidation and naming things."*

Why is it hard?
- Data can be cached in multiple places simultaneously (L1, Redis, CDN)
- Multiple services may cache the same data
- Race conditions between writes and invalidations
- One update may require invalidating many related cache keys

---

## W — Why does it exist? (Problem it solves)

```
Problems Cache Invalidation solves:

1. Stale data served to users
   → User changes password → old session still valid in cache
   → User sees their old profile picture after updating

2. Security vulnerabilities from stale cache
   → User account banned → cache still shows active session
   → Must invalidate immediately, not wait for TTL

3. Consistency across distributed caches
   → App Server 1 has cached version A
   → App Server 2 has cached version B
   → DB has version C (latest)
   → Users see different data depending on which server handles them

4. Memory waste from indefinitely cached stale data
   → Without TTL or invalidation, cache fills with outdated entries
   → Cache memory wasted on data nobody reads
```

---

## H — How does it work? (Internals)

### Strategy 1 — TTL (Time To Live) — Simplest

```
Every cache entry gets an expiry time.
After expiry → automatically deleted → next read goes to DB.

Redis TTL example:
SET user:123 "{name: Priyanshu}" EX 3600   // expires in 1 hour
SET post:456 "{title: System Design}"  EX 300  // expires in 5 min
SET config:rate_limit "100" EX 60             // expires in 1 min

TTL by data type (general guidelines):
┌────────────────────────┬──────────────────┬──────────────────────┐
│ Data Type              │ Recommended TTL  │ Reason               │
├────────────────────────┼──────────────────┼──────────────────────┤
│ User session           │ 24 hours         │ Login persistence    │
│ User profile           │ 15-60 minutes    │ Changes occasionally │
│ Product details        │ 1-6 hours        │ Rarely changes       │
│ Product inventory      │ 30-60 seconds    │ Changes frequently   │
│ News feed / timeline   │ 5-10 minutes     │ New content arrives  │
│ Search results         │ 1-5 minutes      │ Dynamic results      │
│ Config/feature flags   │ 5 minutes        │ Deploy without cache │
│ Rate limit counters    │ 60 seconds       │ Per-minute windows   │
│ OTP codes              │ 5-10 minutes     │ Security expiry      │
│ Static reference data  │ 24 hours         │ Rarely changes       │
│ Trending topics        │ 5 minutes        │ Changes rapidly      │
└────────────────────────┴──────────────────┴──────────────────────┘

TTL Trade-off:
Short TTL → more cache misses → more DB load → fresher data
Long TTL  → fewer cache misses → less DB load → staler data

Choose based on:
- How often does this data change?
- How bad is it if users see stale data?
- What is the DB load we can tolerate?
```

### Strategy 2 — Active Invalidation (Event-Driven) — Most Correct

```
When data changes in DB → immediately invalidate the cache entry.
No waiting for TTL. Instant consistency.

Pattern 1: Invalidate on Write (most common)
updateUserProfile(userId, newData):
    db.update('users', userId, newData)   // Step 1: update DB
    cache.delete('user:' + userId)        // Step 2: delete cache
    // next read will fetch fresh from DB and re-cache

Why DELETE instead of UPDATE cache?
→ Safer. If UPDATE fails → cache has wrong data.
→ DELETE forces next read to get fresh DB data.
→ DELETE + re-populate on read = always consistent.

Pattern 2: Event-Driven Invalidation via Message Queue
DB update → publish event to Kafka/Redis pub/sub
                  ↓
          Cache Invalidation Service subscribes
                  ↓
          Deletes relevant cache keys

Flow:
[App] → updates DB
     → publishes event: { type: "USER_UPDATED", userId: 123 }
                              ↓
                    [Kafka Topic: cache-invalidation]
                              ↓
              [Cache Invalidation Worker] subscribes
                              ↓
              cache.delete('user:123')
              cache.delete('user:123:profile')
              cache.delete('feed:followers_of_123')  // related keys

✅ Decoupled — app doesn't know about all cache keys
✅ Works across multiple services and cache layers
✅ Can batch multiple invalidations
❌ Small delay between DB write and cache invalidation
❌ More infrastructure complexity
```

### Strategy 3 — Write-Through Invalidation

```
Update cache at same time as DB write.
Cache always has latest data — no separate invalidation needed.

updateUserProfile(userId, newData):
    db.update('users', userId, newData)           // update DB
    cache.set('user:' + userId, newData, TTL=3600) // update cache

✅ Cache always consistent with DB
✅ No separate invalidation logic needed
❌ Write latency includes cache write
❌ What if cache write succeeds but DB write fails? → inconsistency
   Always write DB FIRST, then cache.
   If cache write fails → stale data until TTL expires → acceptable

Order matters:
CORRECT:   DB write → cache update (if DB fails, no stale cache)
INCORRECT: cache update → DB write (if DB fails, cache has wrong data)
```

### Strategy 4 — Cache Versioning

```
Include version number in cache key.
When data changes → increment version → old key becomes dead.

Old key: 'user:123:v1' → { name: "Priyanshu", city: "Bhopal" }
User updates city.
New key: 'user:123:v2' → { name: "Priyanshu", city: "Pune" }

Old key 'user:123:v1' still in cache but never queried again.
TTL eventually cleans it up.

Version stored in DB:
SELECT version FROM users WHERE id = 123 → returns 2
Cache key = 'user:123:v' + version = 'user:123:v2'

✅ No explicit deletion needed
✅ No race condition between read and invalidate
✅ Old and new versions can coexist safely
❌ Old cache entries accumulate until TTL (memory waste)
❌ Every read needs to fetch version from DB first
   → adds one extra DB read per cache lookup
   → defeats purpose unless version is also cached

Best for: content that has explicit versions (documents, configs)
```

### Strategy 5 — Tag-Based Invalidation

```
Assign tags to cache entries.
Invalidate all entries with a specific tag at once.

Cache a user's posts:
cache.set('post:1', post1, tags=['user:123'])
cache.set('post:2', post2, tags=['user:123'])
cache.set('post:3', post3, tags=['user:123'])

User 123 deletes their account:
cache.invalidate_tag('user:123')
→ Automatically deletes post:1, post:2, post:3

✅ One invalidation call clears multiple related entries
✅ No need to track all individual keys
❌ Requires cache system that supports tags (Redis doesn't natively)
   → Must implement tag index yourself or use libraries

Used in: Varnish, Symfony Cache, some CDN implementations
```

### The Race Condition Problem

```
Classic cache invalidation race condition:

Thread A (read):                Thread B (write):
1. Cache miss                   
2. Fetch from DB → old value
                                3. DB updated to new value
                                4. Cache invalidated (deleted)
5. Write OLD value to cache ← ❌ Stale data back in cache!

Timeline:
T=1: Thread A: cache miss
T=2: Thread A: queries DB → gets old value
T=3: Thread B: updates DB to new value
T=4: Thread B: deletes cache key (invalidation)
T=5: Thread A: writes old value to cache ← BUG!
T=6: All reads: get old value until TTL ❌

Solutions:
1. Check-and-Set (CAS) — only write to cache if key hasn't changed
2. Versioned writes — only cache if version matches expected
3. Short TTL — even if stale data written, expires soon
4. Write-through pattern — invalidation happens before DB write
   (but introduces other consistency issues)

Most production systems accept this race condition 
and rely on TTL to self-heal. Risk window is small.
```

### TTL Patterns for Common Use Cases

```
Pattern 1: Sliding TTL (reset on access)
   Every time entry is accessed → reset TTL
   Entry stays in cache as long as it's being used
   
   Redis: no built-in, but on every GET → EXPIRE key 3600
   Use for: user sessions (stay logged in while active)

Pattern 2: Fixed TTL (set once, never reset)
   TTL set at creation, never changes regardless of access
   Use for: time-sensitive data (OTPs, flash sale prices)

Pattern 3: Jittered TTL (prevent stampede)
   TTL = base_ttl + random(0, jitter_range)
   Instead of all entries expiring at same time → spread out
   
   Example: 1000 product entries cached at same time
   Without jitter: all expire at T+3600 → 1000 DB queries at once
   With jitter TTL: expire between T+3300 and T+3900 → spread over 10min
   
   code: ttl = 3600 + random.randint(0, 300)  // 60-65 minutes
   
Pattern 4: Stale-While-Revalidate
   Serve stale data immediately while refreshing in background.
   
   User requests data:
   → Cache has entry (even if expired/stale) → serve it immediately ✅
   → Background thread fetches fresh data from DB
   → Updates cache for next request
   
   User never waits. Occasional stale data is acceptable.
   Used by: CDNs (Cache-Control: stale-while-revalidate=60)
   
Pattern 5: No TTL (manual invalidation only)
   Entry stays forever until explicitly deleted.
   Use for: reference data that changes only on deploy
             (country lists, currency codes, feature flags)
   Risk: if invalidation fails → stale data forever
```

---

## T — Trade-offs

| Approach | Consistency | Complexity | DB Load | Best For |
|----------|------------|------------|---------|---------|
| TTL only | Eventual (stale window) | Lowest | Medium | General data |
| Active invalidation | Strong | Medium | Low | User-facing data |
| Write-through | Strong | Medium | Low | Frequently written+read |
| Versioning | Strong | High | Medium (version lookup) | Versioned content |
| Tag-based | Strong | High | Low | Related data groups |
| No invalidation | None (always stale) | None | Lowest | Immutable data |

---

## 🔄 Comparison — TTL Strategies

| TTL Pattern | Stale Risk | Stampede Risk | Best For |
|-------------|-----------|---------------|---------|
| Short TTL (< 1 min) | Low | High | Inventory, prices |
| Long TTL (hours) | High | Low | Profiles, config |
| Jittered TTL | Low | None | Any bulk-cached data |
| Sliding TTL | Low for active | N/A | Sessions |
| Stale-while-revalidate | Brief | None | Public pages, feeds |
| No TTL | Very High | None | Immutable data |

---

## 🎯 Interview Questions & Answers

### Q1: What is cache invalidation and why is it hard?
**Answer:**  
Cache invalidation ensures cached data is removed or updated when the source changes. It's hard because: data can be cached in multiple layers (L1, Redis, CDN) simultaneously; one data change may require invalidating many related cache keys; race conditions exist between reads and writes; in distributed systems, invalidation events may arrive out of order or be lost.  
Phil Karlton called it one of only two hard problems in CS. Most systems accept eventual consistency with TTL as the pragmatic solution, using active invalidation only for security-critical data.

---

### Q2: What is TTL and how do you choose the right value?
**Answer:**  
TTL (Time To Live) is the duration after which a cache entry is automatically deleted. Choosing TTL is a trade-off between freshness and performance.  
Consider: How often does the data change? How bad is stale data? What is the acceptable DB load?  
Guidelines: User sessions → 24 hours. User profiles → 15-60 min. Product prices → 30-60 seconds. Static content → 24+ hours. OTPs → 5-10 min.  
Always add jitter (±10-15% randomness) to prevent stampedes when bulk-loading data.

---

### Q3: What is the difference between cache invalidation and cache eviction?
**Answer:**  
Cache invalidation: explicitly removing or updating a cache entry because the underlying data changed. Driven by application logic or data changes.  
Cache eviction: cache automatically removes entries when it runs out of memory, based on eviction policy (LRU, LFU). Driven by memory pressure, not data changes.  
TTL expiry is technically invalidation (time-based) but feels like eviction since it's automatic. Both result in cache miss on next read, but for different reasons.

---

### Q4: What is the write-through invalidation pattern? When would you use it?
**Answer:**  
On every DB write, also update or delete the corresponding cache entry. Cache stays consistent with DB at all times — no stale data window.  
Always write DB first, then update cache. If DB write fails, don't update cache. If cache update fails after successful DB write, accept brief staleness until TTL.  
Use when: data is read extremely frequently and stale data causes user confusion (e.g., username change, account status), security-sensitive data (session validity, account banned status).  
Don't use when: data changes very frequently and many cache keys need updating — write overhead accumulates.

---

### Q5: How do you invalidate cache across multiple services in a microservices architecture?
**Answer:**  
Event-driven invalidation via message queue:
1. Service A updates user data in its DB
2. Service A publishes event: "USER_PROFILE_UPDATED" to Kafka
3. All services that cache user data subscribe to this event
4. Each service deletes its local cache entry for that user
This decouples services — Service A doesn't need to know which other services cache its data. Small delay (milliseconds) between DB write and cache invalidation is acceptable for most use cases.  
For immediate consistency (security-critical): synchronous invalidation — Service A directly calls cache invalidation API of all dependent services before returning success.

---

### Q6: What is stale-while-revalidate and when would you use it?
**Answer:**  
Stale-while-revalidate serves the stale (expired) cache entry immediately to the user while simultaneously fetching fresh data from the DB in the background. User gets instant response (fast) without waiting for DB. Next user gets the fresh data.  
Use when: slight staleness is acceptable, user experience (speed) is more important than perfect freshness, content changes gradually (news feed, product listings, trending topics).  
Don't use when: data must always be current (bank balance, stock price, inventory count), or security-sensitive (session validity).  
CDN implementation: `Cache-Control: max-age=300, stale-while-revalidate=60` — serve stale for up to 60 seconds while revalidating.

---

### Q7: How do you handle cache invalidation for a user's social media feed?
**Answer:**  
```
Feed cache: 'feed:userId' → list of post IDs, cached 10 minutes

Invalidation triggers:
1. New post from followed user:
   → Kafka event "NEW_POST" → fan-out worker
   → Prepend post to followers' feed caches
   → Update cache in-place (not invalidate)
   
2. User unfollows someone:
   → Delete 'feed:userId' entirely
   → Next request recomputes feed
   
3. Post deleted:
   → Remove post ID from affected feed caches
   → Event-driven: "POST_DELETED" → remove from all cached feeds
   → Impractical for viral posts (millions of feeds)
   → Better: keep post ID in feed, mark post as deleted in post cache
   → Feed rendering skips deleted posts

4. TTL-based fallback:
   → All feed caches expire after 10 minutes regardless
   → Catches any missed invalidations
   → Safety net for consistency
```

---

### Q8: What is a cache avalanche and how is it different from thundering herd?
**Answer:**  
Thundering herd: one popular cache entry expires → many requests simultaneously miss and hammer DB.  
Cache avalanche: MANY cache entries expire at the same time → massive simultaneous DB load across many keys.  
Example: you deploy new service, pre-populate 1 million cache entries all with TTL=3600. In 1 hour, all 1 million expire simultaneously → 1 million DB queries at once → DB crashes.  
Prevention:  
- Jittered TTL: spread expiry across a time window (TTL = 3600 + random(0, 600))
- Staggered cache warming: don't populate all keys simultaneously on startup
- Circuit breaker: if DB under severe load, serve stale data rather than letting DB die

---

## 🏗️ Real System Example — Facebook's Cache Invalidation (Memcache)

```
Facebook's Memcache at scale (2013 paper — "Scaling Memcache at Facebook"):

Challenge:
- Billions of objects cached
- Millions of requests per second
- Data changes constantly (posts, likes, comments)
- Multiple data centers

Their solution — McSqueal (MySQL → Memcache pipeline):

[MySQL DB Primary]
      |
      | MySQL binlog (write-ahead log of all DB changes)
      ↓
[Invalidation Pipeline — McSqueal]
      |
      | Reads binlog entries
      | Extracts which cache keys are affected
      ↓
[Broadcast to all Memcache clusters]
      |
      | cache.delete(affected_key) in all regions

Why binlog-based invalidation?
→ DB changes are the ground truth
→ Even if app crashes mid-request, binlog still has the change
→ Guarantees every DB change results in cache invalidation
→ Scales to billions of invalidations per day

Race condition they solved — "Lease" mechanism:
When client gets cache miss:
→ Cache issues a "lease" token to client
→ Client fetches from DB
→ Before writing to cache: check if lease is still valid
→ If data changed between miss and DB read: lease invalidated
→ Client must retry → gets fresh data from cache or DB

Result:
→ Sub-millisecond invalidations across all Memcache nodes
→ Handles billions of cache invalidations per day
→ Race conditions eliminated by lease mechanism
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You invalidate cache on write — what if invalidation fails? DB has new data but cache has old."*  
   → Retry invalidation with exponential backoff. Use TTL as safety net — even if invalidation fails, cache expires eventually. For critical data: use transactional outbox pattern — store invalidation event in DB in same transaction as data write, separate worker reads and executes invalidation (guaranteed delivery).

2. *"How do you invalidate a cache entry that's used by 10 different microservices?"*  
   → Event-driven: publish one invalidation event to Kafka. All 10 services subscribe and handle their own cache deletion. One event → N services invalidate. Decoupled and scalable.

3. *"User updates their profile picture. How many cache keys might need invalidating?"*  
   → More than you think: user:123:profile, user:123:avatar, feed entries showing their avatar, comment sections showing their avatar, search results with their avatar, CDN cache of their profile image URL. This cascading invalidation is why it's hard. Solution: lazy invalidation (TTL for most) + immediate invalidation only for the critical user:123:profile key.

4. *"What TTL would you set for a product price in an e-commerce flash sale?"*  
   → Very short — 10-30 seconds. Flash sale prices change frequently. Users seeing wrong price = bad UX and business impact. Alternative: no cache for price during flash sale, always read from DB or use write-through so cache is always current. Cache everything else (product name, images, description) with long TTL.

5. *"How does CDN cache invalidation work? Is it instant?"*  
   → CDN invalidation sends delete request to all edge servers. Not instant — can take seconds to minutes to propagate globally (thousands of edge servers). AWS CloudFront: invalidation takes ~1-10 seconds. Some CDNs offer instant purge (Cloudflare, Fastly). For critical updates: use versioned URLs (image_v2.jpg) — no invalidation needed, new URL bypasses old cache.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying "just set a TTL" for everything**  
   → TTL is a fallback, not a complete strategy. Security-sensitive data (sessions, bans) needs immediate active invalidation.

2. **Not knowing the race condition problem**  
   → Classic interview trap. Read-then-write race can put stale data back into cache even after invalidation.

3. **Updating cache instead of deleting on write**  
   → Risky. If app logic is wrong, cache has wrong data. Delete is safer — forces fresh DB read.

4. **Not mentioning jittered TTL**  
   → Cache avalanche is a real production problem. Jitter is simple and essential.

5. **Forgetting CDN cache invalidation is a separate concern**  
   → Redis/Memcache invalidation doesn't invalidate CDN. Need separate CDN purge API call.

6. **Not considering cascading invalidations**  
   → One data change often requires invalidating many related keys. Must think through all affected cache entries.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- TTL = simplest invalidation — auto-expiry after N seconds; trade-off: short TTL = more DB load, long TTL = staler data; always add jitter to prevent cache avalanche
- Active invalidation: delete cache key on every DB write — safer to DELETE than UPDATE (forces fresh DB read on next miss)
- Event-driven invalidation via Kafka: DB write → publish event → cache workers subscribe → delete keys — decoupled, works across microservices
- Race condition: read miss → fetch DB (old) → DB updated → cache invalidated → write old value back to cache — accept with short TTL or use lease mechanism (Facebook)
- Cache avalanche = many keys expire simultaneously → jitter TTL; Thundering herd = one key expires + many requests → background refresh + mutex lock

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Redis | Implements TTL natively — SET key value EX seconds |
| CDN | CDN has its own cache invalidation — separate from Redis |
| Caching Strategies | Invalidation strategy depends on which caching pattern used |
| Message Queues (Kafka) | Event-driven invalidation uses Kafka/pub-sub |
| Consistency (CAP) | Cache invalidation is a consistency problem |
| Microservices | Cross-service invalidation is hardest form |
