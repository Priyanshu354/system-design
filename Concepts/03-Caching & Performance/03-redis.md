# 20 — Redis

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Redis is an in-memory data structure store used as a cache, message broker, and database — supporting rich data structures like strings, lists, sets, sorted sets, and hashes with sub-millisecond latency."

---

## W — What is it?

Redis (Remote Dictionary Server) is an open-source, **in-memory key-value store** that supports multiple data structures and is used for caching, session management, pub/sub messaging, leaderboards, rate limiting, and more.

```
Simple analogy:
Regular DB  = library (slow, organized, persistent, huge)
Redis       = your desk (fast, limited space, what you're actively using)

Redis lives entirely in RAM:
RAM access  → ~100 nanoseconds
Disk access → ~100 microseconds (1000x slower)
Network DB  → ~50 milliseconds (500,000x slower)

Result: Redis handles 100,000+ operations/second on a single node.
```

---

## W — Why does it exist? (Problem it solves)

```
Problems Redis solves:

1. DB too slow for repeated reads
   → Same query 10,000 times/second → cache in Redis

2. Session storage for stateless servers
   → JWT alternative: store session in Redis
   → Any server can look up session → horizontal scaling works

3. Real-time leaderboards
   → Top 10 players, trending posts → Sorted Sets in Redis

4. Rate limiting
   → Count requests per user per minute → Redis INCR + EXPIRE

5. Pub/Sub messaging
   → Lightweight message broker for real-time notifications

6. Distributed locks
   → Prevent race conditions across multiple servers

7. Queues and background jobs
   → Redis Lists as task queues (used by Bull, Sidekiq)
```

---

## H — How does it work? (Internals)

### Redis Data Structures — The Core of Redis

#### 1. String — Most Basic
```
Key → Value (any text, number, binary, JSON, image bytes)

Commands:
SET user:123:name "Priyanshu"
GET user:123:name          → "Priyanshu"
SET counter 0
INCR counter               → 1 (atomic increment)
INCRBY counter 10          → 11
SET otp:user123 "4892" EX 300  // expires in 5 min

Use cases:
→ Cache any single value
→ Counters (views, likes, rate limit hits)
→ OTPs with TTL
→ Feature flags ("feature:dark_mode" → "enabled")
→ Distributed locks (SET if not exists)
```

#### 2. Hash — Object Storage
```
Key → { field: value, field: value, ... }
Like a mini dictionary inside Redis.

Commands:
HSET user:123 name "Priyanshu" city "Pune" role "SDE"
HGET user:123 name             → "Priyanshu"
HGETALL user:123               → { name, city, role }
HINCRBY user:123 login_count 1 → increment one field
HDEL user:123 role             → delete one field

Use cases:
→ Cache user/product objects (don't serialize whole object for one field)
→ Session data (store individual session attributes)
→ Shopping cart (product_id → quantity)
→ Config/settings per user

vs String:
String: cache.set('user:123', JSON.stringify(user))  // must fetch whole JSON
Hash:   HGET user:123 name  // fetch only what you need ✅
```

#### 3. List — Ordered Collection (Linked List)
```
Key → [item1, item2, item3, ...]
Ordered. Allows duplicates. Push/pop from both ends.

Commands:
LPUSH notifications:user123 "New follower"  // push to LEFT (front)
RPUSH notifications:user123 "Post liked"    // push to RIGHT (back)
LRANGE notifications:user123 0 9            // get first 10 items
LPOP notifications:user123                  // remove from front
LLEN notifications:user123                  // count items

Use cases:
→ Recent activity feed (latest N items)
→ Task queues (LPUSH to add job, BRPOP to consume)
→ Chat message history
→ Notification lists
→ Undo history

BRPOP = blocking pop (worker waits for item → lightweight queue)
```

#### 4. Set — Unique Collection (Unordered)
```
Key → {item1, item2, item3, ...}
No duplicates. No order. Fast membership check.

Commands:
SADD post:123:likes user:1 user:2 user:3
SISMEMBER post:123:likes user:2  → 1 (true)
SCARD post:123:likes             → 3 (count)
SMEMBERS post:123:likes          → all users who liked
SUNION set1 set2                 → union of two sets
SINTER set1 set2                 → intersection (common friends)
SDIFF set1 set2                  → difference

Use cases:
→ Like/dislike tracking (unique users who liked a post)
→ Tags on items
→ Unique visitors per day
→ "Friends in common" (SINTER user:1:friends user:2:friends)
→ Blocking/following lists
```

#### 5. Sorted Set (ZSet) — Most Powerful ⭐
```
Key → { member: score, member: score, ... }
Unique members. Each has a float score. Ordered by score.

Commands:
ZADD leaderboard 9500 "player1"
ZADD leaderboard 8200 "player2"
ZADD leaderboard 9800 "player3"

ZRANGE leaderboard 0 -1 WITHSCORES    → all players, lowest first
ZREVRANGE leaderboard 0 9 WITHSCORES  → top 10 players
ZRANK leaderboard "player1"           → rank of player1
ZINCRBY leaderboard 100 "player1"     → add 100 to player1's score
ZRANGEBYSCORE leaderboard 8000 10000  → players with score 8000-10000

Use cases:
→ Leaderboards (game scores, followers count)
→ Trending content (sort by engagement score)
→ Priority queues (score = priority)
→ Time-series (score = timestamp → range by time)
→ Rate limiting with sliding window
→ "Top N" anything

This is why Redis is irreplaceable — no other cache has sorted sets.
```

#### 6. Bitmap
```
Compact bit array. Each position = 0 or 1.
512MB bitmap = track 4 billion users.

Commands:
SETBIT user:login:2024-01-15 userId 1  // user logged in today
GETBIT user:login:2024-01-15 userId    // did user login today?
BITCOUNT user:login:2024-01-15         // how many users logged in?

Use cases:
→ Daily active user tracking (1 bit per user per day)
→ Feature flag rollout (which users have feature enabled)
→ Bloom filter (probabilistic membership)
Extremely memory efficient: 100M users = 12MB
```

#### 7. HyperLogLog
```
Probabilistic data structure.
Estimates cardinality (unique count) with ~0.81% error.
Uses only 12KB regardless of set size!

Commands:
PFADD unique_visitors:2024-01-15 user1 user2 user3
PFCOUNT unique_visitors:2024-01-15  → ~3 (approximate)

Use cases:
→ Unique visitor counting (exact count would need to store all user IDs)
→ Unique search queries
→ Approximate distinct counts at massive scale

Trade-off: ~0.81% error but O(1) memory vs O(N) for exact count.
```

### Redis Persistence — Surviving Restarts

```
Redis is in-memory. Server restart = data lost? Not necessarily.

Option 1: RDB (Redis Database Backup) — Snapshots
→ Takes point-in-time snapshot of entire dataset
→ Saves to disk at intervals (every 5 min if 100+ writes)
→ On restart: loads last snapshot
→ Fast restarts ✅
→ Data loss = changes since last snapshot ❌
→ Use for: cache (some data loss OK on restart)

Option 2: AOF (Append Only File) — Write Log
→ Logs every write command to disk
→ On restart: replays all commands to rebuild state
→ Near-zero data loss ✅ (can sync every write or every second)
→ Slower restarts (replays all history) ❌
→ Larger file size ❌
→ Use for: when Redis is primary store, not just cache

Option 3: RDB + AOF (Recommended for production)
→ AOF for durability (near-zero data loss)
→ RDB for faster restarts (don't replay entire AOF)
→ Best of both worlds ✅

Option 4: No persistence
→ Pure cache mode
→ On restart: cold cache, DB takes hit temporarily
→ Use when: Redis is purely cache, data loss on restart is fine
```

### Redis High Availability

```
Single Redis node = single point of failure.

Option 1: Redis Sentinel
[Redis Primary] ──replicates──► [Redis Replica 1]
                             ──► [Redis Replica 2]

[Sentinel 1] [Sentinel 2] [Sentinel 3]  ← monitoring cluster
(quorum-based — 2 of 3 must agree primary is down)

Primary fails:
Sentinels detect → elect new primary from replicas → update clients
Failover time: ~30 seconds
Use for: moderate scale, simple setup

Option 2: Redis Cluster (Sharding + HA)
Data sharded across multiple primary nodes.
Each primary has replicas.

[Primary 1: slots 0-5460]    → [Replica 1a] [Replica 1b]
[Primary 2: slots 5461-10922] → [Replica 2a] [Replica 2b]
[Primary 3: slots 10923-16383]→ [Replica 3a] [Replica 3b]

16384 hash slots distributed across primaries.
key → CRC16(key) % 16384 → which slot → which primary

One primary fails → its replica promoted automatically
✅ Horizontal scaling (distribute data across primaries)
✅ High availability (replicas for each primary)
❌ Cross-slot commands limited (MGET with keys on different shards)
Use for: large scale, need to shard Redis data
```

### Redis Pub/Sub
```
Lightweight messaging within Redis.

Publisher:
PUBLISH notifications:user123 "You have a new follower"

Subscriber:
SUBSCRIBE notifications:user123
→ Receives message in real-time

Pattern subscribe:
PSUBSCRIBE notifications:*  → subscribe to all notification channels

Use cases:
→ Real-time notifications
→ Chat messages between services
→ Cache invalidation broadcasts (publish "invalidate:user:123")
→ Live score updates

Limitations:
❌ No message persistence (if subscriber offline → message lost)
❌ No acknowledgment (fire and forget)
❌ No consumer groups
→ For reliable messaging: use Kafka or RabbitMQ
→ For simple real-time: Redis Pub/Sub is fine
```

### Redis as Rate Limiter
```
Classic rate limiting with Redis:

Fixed Window:
key = "rate:userId:minute:2024011514"  // per-minute window
INCR key          → returns new count
EXPIRE key 60     → window expires in 60 seconds

if count > 100:
    return 429 Too Many Requests

Sliding Window (more accurate):
ZADD "requests:userId" timestamp timestamp  // score = timestamp = member
ZREMRANGEBYSCORE "requests:userId" 0 (now - 60000)  // remove old entries
count = ZCARD "requests:userId"
if count > 100: reject

✅ Atomic operations — no race conditions
✅ Sub-millisecond — doesn't slow down requests
✅ Auto-expiry — no cleanup needed
```

### Redis Distributed Lock
```
Prevent multiple servers doing the same operation simultaneously.

SETNX (Set if Not eXists):
SETNX lock:payment:order123 "server1" PX 5000
→ Returns 1 if lock acquired, 0 if already locked

Only one server gets the lock.
PX 5000 = expires in 5000ms (prevents deadlock if server crashes).

After operation:
DEL lock:payment:order123  // release lock

Redlock algorithm (multi-node lock):
Acquire lock on majority of Redis nodes (3 of 5).
Even if one node fails → lock still valid on majority.

Use for:
→ Prevent double payment processing
→ Exactly-once job execution
→ Leader election
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Sub-millisecond latency | Data limited by RAM size |
| Rich data structures | Persistence adds latency/complexity |
| Atomic operations | Not suitable for complex queries |
| Built-in TTL per key | Memory is expensive |
| Pub/Sub built-in | Cluster cross-slot limitations |
| Single-threaded = no race conditions on commands | Single-threaded = one core only (mostly) |
| 100K+ ops/second single node | Not a replacement for primary DB |

---

## 🔄 Comparison Table — Redis vs Memcached

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | String, Hash, List, Set, ZSet, Bitmap, HLL | String only |
| Persistence | RDB + AOF | None |
| Pub/Sub | ✅ Built-in | ❌ |
| Clustering | ✅ Redis Cluster | ✅ Client-side |
| Lua scripting | ✅ | ❌ |
| Multi-threading | Single-threaded (mostly) | Multi-threaded |
| Memory efficiency | Slightly less | Slightly more |
| TTL support | ✅ Per key | ✅ Per key |
| Replication | ✅ Primary-Replica | ❌ |
| Use case | Almost everything | Simple key-value at extreme scale |
| Choose when | Almost always | Pure cache, simple values, extreme throughput |

**Verdict: Choose Redis almost always. Memcached only if you need multi-threading for pure key-value at extreme scale.**

---

## 🎯 Interview Questions & Answers

### Q1: What is Redis and what makes it different from a regular database?
**Answer:**  
Redis is an in-memory data structure store — lives entirely in RAM, giving sub-millisecond latency. Unlike regular databases that store on disk and support complex SQL queries, Redis stores in RAM and supports simple key-value operations with rich data structures. It handles 100K+ ops/second vs thousands for disk DBs. Trade-off: limited by RAM size, not suitable as primary DB for large datasets. Used as cache layer, session store, leaderboard engine, rate limiter, and lightweight message broker.

---

### Q2: What Redis data structure would you use for a leaderboard?
**Answer:**  
Sorted Set (ZSet). Each player is a member, their score is the ZSet score. Redis keeps members sorted by score automatically.  
`ZADD leaderboard 9800 "player3"` — add/update score.  
`ZREVRANGE leaderboard 0 9 WITHSCORES` — top 10 players.  
`ZRANK leaderboard "player1"` — player's current rank.  
`ZINCRBY leaderboard 100 "player1"` — add points.  
All operations O(log N). Real-time, always sorted. Handles millions of players. No other data structure (in Redis or elsewhere) is this elegant for leaderboards.

---

### Q3: How would you implement rate limiting using Redis?
**Answer:**  
Fixed window approach:
```
key = f"rate:{userId}:{current_minute}"
count = INCR key
if count == 1: EXPIRE key 60    // set TTL on first request
if count > 100: return 429
```
Problem with fixed window: user can make 100 requests at 12:59 and 100 at 1:00 = 200 in 2 seconds.  
Sliding window with ZSet:
```
ZADD requests:{userId} timestamp timestamp
ZREMRANGEBYSCORE requests:{userId} 0 (now-60000)
count = ZCARD requests:{userId}
if count > 100: return 429
EXPIRE requests:{userId} 60
```
INCR is atomic — no race condition between check and increment.

---

### Q4: What is Redis Sentinel vs Redis Cluster?
**Answer:**  
Redis Sentinel: monitors a primary-replica setup, performs automatic failover when primary fails. No sharding — all data on one primary. Provides HA for single Redis instance. Use for moderate data size where one node is enough.  
Redis Cluster: shards data across multiple primary nodes (16384 hash slots). Each primary has replicas. Provides both horizontal scaling AND HA. Use when data exceeds single node memory or write throughput exceeds single node capacity.  
Start with Sentinel. Move to Cluster when data outgrows single node.

---

### Q5: How does Redis handle persistence?
**Answer:**  
Two mechanisms:  
RDB (snapshot): periodic point-in-time snapshots saved to disk. Fast restarts, but data since last snapshot is lost on crash. Good for pure cache use.  
AOF (append-only file): every write command logged to disk. Near-zero data loss (can sync every write or every second). Slower restarts (must replay log). Larger disk usage.  
Production recommendation: use both. AOF for durability, RDB for fast restarts. Configure AOF to sync every second — at most 1 second of data loss in crash scenario.

---

### Q6: When would you use Redis Hash vs Redis String for caching a user object?
**Answer:**  
String: serialize entire user object to JSON, store as one string. Simple, but to update one field (e.g., login_count) → fetch whole object, deserialize, update, serialize, store. Inefficient for partial updates.  
Hash: store each field separately (HSET user:123 name "X" city "Y"). Update one field without fetching others (HINCRBY user:123 login_count 1). Fetch only needed fields (HGET user:123 name).  
Use Hash when: frequently updating individual fields, fetching partial data.  
Use String when: always fetch entire object, object is small, using JSON serialization library already.

---

### Q7: How would you use Redis for a real-time chat application?
**Answer:**  
```
Message storage:
LPUSH chat:room:123 '{"user":"Priy","msg":"Hello","ts":1234567890}'
LRANGE chat:room:123 0 49  // last 50 messages

Online users:
SADD online_users userId
SREM online_users userId   // on disconnect
SISMEMBER online_users userId  // is user online?

Real-time delivery:
PUBLISH chat:room:123 '{"user":"Priy","msg":"Hello"}'
// All subscribers (WebSocket servers) receive instantly

Typing indicators:
SET typing:room:123:userId 1 EX 3  // expires in 3 seconds
// If not refreshed, user stopped typing

Message seen:
SETBIT seen:message:msgId userId 1
BITCOUNT seen:message:msgId  // how many users saw it
```
For message persistence at scale → Kafka for durability, Redis for real-time delivery.

---

### Q8: Design a session management system using Redis.
**Answer:**  
```
On login:
sessionId = UUID.generate()
HSET session:{sessionId}
    userId "123"
    role "admin"
    loginTime "2024-01-15T10:00:00"
    ipAddress "192.168.1.1"
EXPIRE session:{sessionId} 86400  // 24 hour TTL

Return sessionId as HTTP-only cookie to client.

On each request:
sessionId = cookie from request
session = HGETALL session:{sessionId}
if session is null: return 401 Unauthorized
if session.userId != expectedUser: return 403

// Sliding session — reset TTL on activity
EXPIRE session:{sessionId} 86400

On logout:
DEL session:{sessionId}  // immediate invalidation

On password change / account ban:
DEL session:{sessionId}  // force re-login immediately
// Can also: SMEMBERS user:123:sessions → DEL all sessions for user

Benefits over JWT:
→ Instant invalidation (DEL key → session dead immediately)
→ Server controls session (JWT is stateless — can't invalidate)
→ Can store server-side state (role changes reflected immediately)
```

---

## 🏗️ Real System Example — Twitter's Redis Usage

```
Twitter uses Redis extensively:

1. Timeline Cache (most important):
   LPUSH timeline:userId tweetId  // new tweet from followed user
   LRANGE timeline:userId 0 799   // fetch 800 tweet IDs for feed
   // actual tweet content fetched separately from tweet cache

2. Tweet Content Cache:
   SET tweet:tweetId '{"text":"...","user":"...","likes":0}' EX 86400
   // Cache tweet objects, 24 hour TTL

3. Like Counts (write-behind):
   INCR tweet:tweetId:likes  // atomic, sub-millisecond
   // Background job syncs to DB every minute

4. Trending Topics (Sorted Set):
   ZINCRBY trending:hashtags:1hour 1 "#SystemDesign"
   ZREVRANGE trending:hashtags:1hour 0 9  // top 10 trending

5. Rate Limiting:
   INCR rate:userId:minute:202401151030
   EXPIRE key 60
   // Prevent tweet spam

6. Distributed Locks:
   SETNX lock:tweet:tweetId serverId PX 5000
   // Prevent duplicate tweet processing

7. User Session:
   HSET session:sessionId userId role ...
   EXPIRE session:sessionId 86400

Result:
→ 99% of feed reads served from Redis (never hit DB)
→ Timeline fetch: <1ms
→ Handles 300K reads/second per Redis node
→ Saves thousands of DB servers
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"Redis is single-threaded — how does it handle 100K requests/second?"*  
   → Single thread means no thread context switching overhead and no locking — every operation is atomic. Redis I/O is handled by an event loop (like Node.js). Network I/O is the bottleneck, not CPU. Redis 6.0+ added I/O threading for network but command processing still single-threaded. Result: simple, fast, no race conditions.

2. *"What happens if Redis runs out of memory?"*  
   → Depends on maxmemory-policy config. Options: noeviction (reject writes — safe, app gets error), allkeys-lru (evict least recently used — good for cache), volatile-lru (evict LRU keys with TTL only), allkeys-random (random eviction). For pure cache: allkeys-lru. For mixed (some keys must not be evicted): volatile-lru, set TTL only on evictable keys.

3. *"How do you handle a Redis cluster node failure during a write?"*  
   → If primary fails before replication to replica: writes since last replication are lost (async replication = small data loss window). Sentinel or Cluster promotes replica to primary in ~30 seconds. During failover: writes rejected or client retries. For zero data loss: synchronous replication (WAIT command) but increases write latency. Accept small data loss for cache data; use synchronous replication for critical data.

4. *"Can Redis replace your primary database?"*  
   → For most use cases, no. Redis data limited by RAM — too expensive for terabytes of data. No complex queries (no JOIN, no GROUP BY, no complex WHERE). No strong ACID guarantees. However, Redis Stack adds JSON, search, time-series capabilities. For specific use cases (session store, leaderboards, rate limiting) Redis IS the primary store. For general application data: Redis + PostgreSQL together.

5. *"How does Redis Pub/Sub differ from Kafka?"*  
   → Redis Pub/Sub: fire-and-forget, no message persistence, no consumer groups, no acknowledgment, message lost if subscriber offline. Simple, low latency. Kafka: persistent messages (retained for days), consumer groups, exactly-once delivery, replay capability, ordered within partition. Use Redis Pub/Sub for ephemeral real-time events (typing indicators, live scores). Use Kafka for important events that must not be lost (order placed, payment processed).

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying Redis is just a cache**  
   → Redis is a multi-purpose tool — cache, session store, leaderboard, rate limiter, pub/sub, distributed lock, queue. Know all use cases.

2. **Not knowing Redis data structures**  
   → Interviewers specifically ask: "Which data structure would you use for X?" Know String, Hash, List, Set, Sorted Set at minimum.

3. **Not knowing Redis is single-threaded**  
   → Common interview question. Explain why it's still fast (no locking overhead, event loop).

4. **Recommending Redis as primary DB**  
   → Redis complements the primary DB, doesn't replace it. Acknowledge RAM cost and lack of complex query support.

5. **Not knowing Redis persistence options**  
   → RDB vs AOF vs both. Interviewers ask this to check depth of knowledge.

6. **Forgetting Redis Cluster cross-slot limitations**  
   → MGET/MSET with keys on different shards doesn't work in Redis Cluster. Use hash tags to force co-location: {user:123}:name and {user:123}:email always on same slot.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Redis = in-memory data structure store — sub-millisecond latency, 100K+ ops/sec — supports String, Hash, List, Set, Sorted Set, Bitmap, HyperLogLog
- Sorted Set is Redis's killer feature — leaderboards, trending, priority queues — ordered by score, O(log N) operations
- Persistence: RDB (snapshots, fast restart, some data loss) + AOF (every write logged, near-zero loss) — use both in production
- HA: Sentinel (automatic failover for single primary) vs Cluster (sharding + HA for large datasets) — start Sentinel, move to Cluster when needed
- Use Redis for: cache, sessions, rate limiting (INCR+EXPIRE), leaderboards (ZSet), pub/sub, distributed locks (SETNX) — not a primary DB replacement

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Cache Invalidation & TTLs | Redis implements TTL natively per key |
| CDN | CDN caches at edge; Redis caches at application layer |
| Rate Limiting | Redis INCR + EXPIRE is the standard rate limiting pattern |
| Message Queues | Redis Lists as queues; Redis Pub/Sub vs Kafka |
| Session Management | Redis is the standard session store for stateless servers |
| Distributed Systems | Redis Cluster, Sentinel, distributed locks |
