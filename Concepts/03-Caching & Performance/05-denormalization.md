# 23 — Denormalization

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Denormalization is intentionally introducing redundancy into a database by duplicating data across tables — trading storage space and write complexity for dramatically faster read performance by eliminating expensive JOIN operations."

---

## W — What is it?

Denormalization is the opposite of normalization — instead of eliminating redundancy, you **deliberately add redundancy** to speed up reads.

```
NORMALIZED (3NF — no redundancy):
┌─────────────────────────────┐     ┌──────────────────────────────┐
│ posts                       │     │ users                        │
├────────┬─────────┬──────────┤     ├────────┬──────────┬──────────┤
│post_id │user_id  │ content  │     │user_id │ username │ avatar   │
├────────┼─────────┼──────────┤     ├────────┼──────────┼──────────┤
│   1    │   101   │"Hello.." │     │  101   │"priy354" │"pic.jpg" │
│   2    │   101   │"World.." │     │  102   │"john_doe"│"pic2.jpg"│
└────────┴─────────┴──────────┘     └────────┴──────────┴──────────┘

Query: "Show post with author info"
SELECT p.content, u.username, u.avatar
FROM posts p JOIN users u ON p.user_id = u.user_id
WHERE p.post_id = 1;

JOIN = expensive at scale ❌
100M posts × JOIN = slow

DENORMALIZED (redundant data):
┌──────────────────────────────────────────────────────────┐
│ posts                                                    │
├────────┬─────────┬──────────┬──────────────┬────────────┤
│post_id │ user_id │ content  │ author_name  │author_avatar│
├────────┼─────────┼──────────┼──────────────┼────────────┤
│   1    │   101   │"Hello.." │  "priy354"   │ "pic.jpg"  │
│   2    │   101   │"World.." │  "priy354"   │ "pic.jpg"  │
└────────┴─────────┴──────────┴──────────────┴────────────┘

Query: "Show post with author info"
SELECT content, author_name, author_avatar
FROM posts WHERE post_id = 1;

No JOIN needed ✅ Single table scan ✅ 10-100x faster ✅
Trade-off: username duplicated in every post row
```

---

## W — Why does it exist? (Problem it solves)

```
Problems Denormalization solves:

1. Slow JOIN operations at scale
   → 100M posts JOIN 1M users = catastrophically slow
   → Pre-join data at write time → reads need no JOIN

2. Read-heavy systems where JOIN overhead is unacceptable
   → Social media feed: 300K reads/sec → JOINs kill DB
   → Denormalize → single table reads → 10x throughput

3. Distributed databases where JOINs are impossible
   → Data sharded across multiple DBs
   → Can't JOIN across shards
   → Must denormalize (copy data to where it's needed)

4. Analytics and reporting queries
   → Complex multi-table JOINs for every dashboard query
   → Pre-compute and store aggregated results

5. Microservices architecture
   → User service owns user data
   → Post service can't JOIN with user service DB
   → Post service must store copy of username/avatar
```

---

## H — How does it work? (Internals)

### Denormalization Techniques

#### Technique 1 — Storing Redundant Columns
```
Copy frequently-joined columns directly into the table.

Normalized:
orders (order_id, user_id, product_id, quantity, price)
users (user_id, name, email, shipping_address)
products (product_id, name, category, weight)

Query: Order confirmation page
SELECT o.*, u.name, u.email, u.shipping_address, p.name, p.category
FROM orders o
JOIN users u ON o.user_id = u.user_id
JOIN products p ON o.product_id = p.product_id
WHERE o.order_id = 123
= 2 JOINs on every order page load ❌

Denormalized:
orders (
  order_id,
  user_id,
  user_name,          ← copied from users
  user_email,         ← copied from users
  shipping_address,   ← copied from users
  product_id,
  product_name,       ← copied from products
  product_category,   ← copied from products
  quantity,
  price
)

Query: SELECT * FROM orders WHERE order_id = 123
= Single table, no JOINs ✅

IMPORTANT: Copy data AS IT WAS AT ORDER TIME.
If user changes address after ordering → order still shows correct address.
This is actually MORE CORRECT for orders (historical snapshot).
```

#### Technique 2 — Storing Derived/Computed Data
```
Pre-compute expensive calculations and store results.

Normalized (compute at read time):
SELECT COUNT(*) FROM followers WHERE followed_user_id = 123
→ COUNT on millions of rows = slow ❌
→ Run on every profile page load = very slow ❌

Denormalized (pre-computed):
users table:
┌─────────┬──────────┬──────────────────┐
│ user_id │ username │ followers_count  │  ← pre-computed!
├─────────┼──────────┼──────────────────┤
│  123    │ priy354  │    45231         │
└─────────┴──────────┴──────────────────┘

Query: SELECT followers_count FROM users WHERE user_id = 123
= Instant ✅ No COUNT needed ✅

Update strategy:
When someone follows user 123:
→ INSERT into followers table
→ UPDATE users SET followers_count = followers_count + 1 WHERE user_id = 123

Other pre-computed columns:
→ posts_count, likes_count, comments_count
→ avg_rating on products (instead of AVG across reviews table)
→ total_revenue per month (instead of SUM across orders)
→ unread_messages_count (instead of COUNT on messages table)
```

#### Technique 3 — Duplicating Data Across Tables/Services
```
Copy data to where it's needed, even if redundant.

Microservices scenario:
User Service DB:          Post Service DB:
┌──────────────────┐      ┌───────────────────────────────┐
│ users            │      │ posts                         │
├────────┬─────────┤      ├────────┬─────────┬────────────┤
│user_id │username │      │post_id │ user_id │author_name │
│  101   │priy354  │      │   1    │   101   │  priy354   │← duplicated
└────────┴─────────┘      └────────┴─────────┴────────────┘

Post service copies author name at write time.
When displaying posts: no cross-service API call needed.
Single DB query to post service ✅

Sync strategy:
User changes username:
→ User service publishes event: "USER_UPDATED" to Kafka
→ Post service subscribes → updates author_name in posts table
→ Eventual consistency: posts show new name after seconds/minutes
```

#### Technique 4 — Pre-aggregated Tables (Rollup Tables)
```
Create summary tables with pre-computed aggregations.

Raw data (too slow to query directly):
events (event_id, user_id, event_type, timestamp, revenue)
= Billions of rows

Analytics query (too slow on raw data):
SELECT DATE(timestamp), SUM(revenue), COUNT(DISTINCT user_id)
FROM events
WHERE timestamp >= '2024-01-01'
GROUP BY DATE(timestamp)
= Full table scan on billions of rows ❌ (minutes to run)

Pre-aggregated daily summary table:
daily_stats (date, total_revenue, unique_users, event_count)
= 365 rows per year

Query: SELECT * FROM daily_stats WHERE date >= '2024-01-01'
= 365 row scan ✅ (milliseconds)

Background job runs nightly:
INSERT INTO daily_stats
SELECT DATE(timestamp), SUM(revenue), COUNT(DISTINCT user_id), COUNT(*)
FROM events WHERE DATE(timestamp) = YESTERDAY
GROUP BY DATE(timestamp)
```

#### Technique 5 — Embedding (NoSQL Denormalization)
```
In MongoDB/document databases — embed related data inside document.

Normalized (two collections):
users: { _id: 123, name: "Priyanshu" }
addresses: { user_id: 123, street: "MG Road", city: "Pune" }

Query: needs application-level join ❌

Denormalized (embedded):
users: {
  _id: 123,
  name: "Priyanshu",
  addresses: [                    ← embedded array
    { street: "MG Road", city: "Pune", type: "home" },
    { street: "Tech Park", city: "Pune", type: "work" }
  ]
}

Query: db.users.findOne({ _id: 123 })
→ Gets user + all addresses in single read ✅
No JOIN, no second collection query.

Rule: Embed when data is ALWAYS accessed together.
      Reference when data is accessed independently.
```

### Denormalization in Practice — When to Apply

```
Apply denormalization when:

1. Read-to-write ratio is very high
   Profile views (1M/day) vs profile updates (100/day)
   → Worth denormalizing: reads benefit 10,000x more often

2. JOIN involves large tables
   100M posts × 1M users JOIN → denormalize author info in posts

3. Data is read together almost always
   Post + author name always displayed together
   → Embed author name in post

4. Cross-shard or cross-service queries impossible
   → Must duplicate data where it's needed

5. Pre-computed aggregations (counts, sums, averages)
   → followers_count, avg_rating always better pre-computed

Do NOT denormalize when:
- Data changes frequently and must always be consistent
- Write volume is high (every update touches many rows)
- Storage is severely constrained
- Dataset is small (JOINs are fast on small tables)
- Relationships are complex many-to-many (duplication explodes)
```

### Handling Updates in Denormalized Systems

```
The core challenge: when source data changes, 
all copies must be updated.

Scenario: User changes username from "priy354" to "priyanshu_raj"
Denormalized copies exist in:
→ posts.author_name (millions of posts)
→ comments.author_name (millions of comments)
→ likes.author_name
→ follower_list entries
→ search index

Strategies:

1. Synchronous update (strong consistency):
   UPDATE posts SET author_name = 'priyanshu_raj' WHERE user_id = 101
   UPDATE comments SET author_name = 'priyanshu_raj' WHERE user_id = 101
   ...
   ❌ Slow — millions of rows updated
   ❌ Long transaction — locks tables
   ❌ May timeout for large datasets

2. Async update via events (eventual consistency):
   User service: username updated in users table
   → Publishes: "USER_UPDATED" { userId: 101, username: "priyanshu_raj" }
   → Kafka consumer updates posts table in background
   → Another consumer updates comments table
   → Eventually all copies updated ✅
   ❌ Brief window where different copies show different usernames
   ✅ Non-blocking, scalable, doesn't slow down the username change

3. Accept eventual staleness (pragmatic):
   Twitter, Instagram: changing your username doesn't immediately
   update all your old posts/comments — takes minutes/hours
   Users accept this — it's not a critical inconsistency

4. Denormalize only immutable or rarely-changed data:
   Best strategy: only copy data that doesn't change.
   user_id: never changes → safe to copy everywhere
   created_at: immutable → safe to copy
   username: can change → risky to copy, use user_id + lookup
   order amount: historical fact → safe to copy (snapshot)
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Dramatically faster reads (no JOINs) | Data redundancy — storage increases |
| Simpler read queries | Write complexity — update all copies |
| Works across shards/services | Risk of inconsistency between copies |
| Pre-computed counts are instant | More complex application code |
| Reduces DB load on reads | Schema changes affect multiple places |
| Essential for distributed systems | Harder to maintain data integrity |

---

## 🔄 Comparison Table — Normalization vs Denormalization

| Aspect | Normalization | Denormalization |
|--------|--------------|-----------------|
| Data redundancy | None | Intentional |
| Read performance | Slower (JOINs) | Faster (no JOINs) |
| Write performance | Faster (one place) | Slower (multiple places) |
| Storage | Efficient | More storage needed |
| Consistency | Always consistent | Eventually consistent |
| Query complexity | Complex (JOINs) | Simple (single table) |
| Best for | Write-heavy, OLTP | Read-heavy, scale |
| Use in | Traditional RDBMS | NoSQL, distributed, high-scale |

---

## 🎯 Interview Questions & Answers

### Q1: What is denormalization and when would you use it?
**Answer:**  
Denormalization intentionally adds data redundancy to a database — duplicating data across tables to eliminate JOIN operations and speed up reads. Use it when: read-to-write ratio is very high (reads benefit much more than writes are penalized), tables involved in JOINs are very large (100M+ rows), data must be accessed across service boundaries (microservices can't JOIN each other's DBs), or aggregations (counts, sums) are read far more often than updated.  
Classic example: storing author_name directly in posts table instead of joining with users table every time a post is displayed.

---

### Q2: What is the main trade-off of denormalization?
**Answer:**  
Speed vs consistency. Denormalization makes reads fast by eliminating JOINs, but creates multiple copies of the same data that must be kept in sync.  
When source data changes (user changes username), all copies across all tables must be updated — either synchronously (slow, expensive, may timeout) or asynchronously via events (fast but brief inconsistency window).  
The deeper trade-off: you're moving complexity from read time to write time. Reads become simple. Writes become complex. Choose based on which is more frequent and more latency-sensitive.

---

### Q3: How do you keep denormalized data consistent when the source changes?
**Answer:**  
Three approaches:  
Synchronous update: update all copies in same transaction. Guarantees consistency but slow — millions of rows locked during update. Only feasible for small amounts of denormalized data.  
Async event-driven: source update publishes event to Kafka. Consumers update each copy independently. Eventually consistent — brief window where copies differ. Scalable. Used by most large systems.  
Immutable denormalization: only copy data that never changes (user_id, created_at, order amount at time of order). Avoid copying mutable data like usernames. If mutable data is needed, store ID and do a cached lookup.

---

### Q4: How does denormalization relate to microservices?
**Answer:**  
Microservices make denormalization mandatory. Each service owns its DB — Post Service cannot JOIN with User Service's DB.  
When Post Service needs author information to display posts, it has two options: API call to User Service on every post read (slow, coupling, failure cascade), or store copy of needed author data (name, avatar) in Post Service's own DB at write time.  
Post Service denormalizes: stores author_name and author_avatar when post is created. User Service publishes USER_UPDATED events when profile changes. Post Service subscribes and updates its copies.  
This is why eventual consistency is accepted in microservices — it's the price of independence.

---

### Q5: When should you NOT denormalize?
**Answer:**  
Don't denormalize when:  
Data changes very frequently — every write must update all copies, creating massive write overhead. High-frequency mutable data (stock prices, inventory counts) shouldn't be duplicated everywhere.  
Strong consistency is required — financial transactions, medical records, legal data where all views must always agree. Eventual consistency is unacceptable.  
Tables are small — JOINs on small tables are fast. No performance problem to solve.  
Write volume is high and read volume is low — denormalization penalizes writes more than it benefits reads.  
Rule of thumb: denormalize only when you've profiled and proven JOIN is the bottleneck. Don't denormalize preemptively.

---

### Q6: What is the difference between denormalization and caching?
**Answer:**  
Caching stores computed results in a separate fast store (Redis) outside the DB. Temporary, can be invalidated, lives outside the primary data store. Cache miss = goes to DB. Volatile.  
Denormalization stores redundant data inside the DB itself. Permanent part of the schema. No cache miss — data always there in the table. Persisted.  
They solve the same problem (slow reads) differently. Use caching first — it's simpler and reversible. Use denormalization when the data must always be in the DB (can't tolerate cache miss), or when it's truly permanent redundancy that belongs in the schema (like followers_count in users table).  
In practice: denormalize the most critical counts and join data, cache the complex computed results (news feed, recommendations).

---

### Q7: How does Twitter use denormalization?
**Answer:**  
Twitter denormalizes extensively:  
Tweet display: tweet stores author's name and avatar directly — no JOIN to users table needed to display a tweet.  
Counts: followers_count, tweets_count, likes_count stored directly in users/tweets tables — pre-computed on every follow/tweet/like action using atomic INCR.  
Timeline: user's timeline pre-computed and stored (fan-out on write) — when someone tweets, their tweet ID is written to followers' timeline caches. Reading timeline = single Redis lookup, no complex query.  
Retweet data: retweet stores copy of original tweet data — no recursive lookup needed.  
Trade-off accepted: if user changes display name, old tweets show old name for a brief period (async propagation). Twitter users accept this.

---

### Q8: Design the data model for a social media post feed using denormalization.
**Answer:**  
```
Goal: Display feed post with author info, like count, comment count
      Fast reads (300K/sec), write-heavy (likes, comments)

Normalized approach (too slow):
SELECT p.*, u.username, u.avatar,
       COUNT(l.id) as likes,
       COUNT(c.id) as comments
FROM posts p
JOIN users u ON p.user_id = u.user_id
LEFT JOIN likes l ON p.post_id = l.post_id
LEFT JOIN comments c ON p.post_id = c.post_id
WHERE p.post_id IN (timeline_ids)
GROUP BY p.post_id, u.username, u.avatar
= 3 JOINs + 2 aggregations on every feed load ❌

Denormalized approach:
posts table:
┌─────────┬─────────┬──────────────┬─────────────┬────────────┬───────────┐
│post_id  │user_id  │author_name   │author_avatar│likes_count │comments   │
│         │         │(denormalized)│(denormalized)│(pre-computed)│_count  │
├─────────┼─────────┼──────────────┼─────────────┼────────────┼───────────┤
│  1      │  101    │  "priy354"   │ "pic.jpg"   │   4521     │   89      │
└─────────┴─────────┴──────────────┴─────────────┴────────────┴───────────┘

Query: SELECT * FROM posts WHERE post_id IN (1, 2, 3, 4, 5)
= Single table, 5 rows ✅ No JOINs ✅

Update strategies:
On like:
  Redis INCR post:1:likes (real-time counter in Redis)
  Background job syncs Redis count to DB every 30 seconds
  
On author username change:
  Publish "USER_UPDATED" event to Kafka
  Consumer async updates posts.author_name
  Eventual consistency: takes seconds — acceptable

Pre-computed feed:
feed:{userId} in Redis → [post_id1, post_id2, ...]
Read post content: Redis MGET [post:1, post:2, ...]
= 2 Redis calls, zero DB queries for feed display ✅
```

---

## 🏗️ Real System Example — Amazon's Denormalization

```
Amazon Product Page — must load in < 100ms

Normalized approach (too slow):
products (product_id, seller_id, category_id, name, price)
sellers (seller_id, name, rating, location)
categories (category_id, name, parent_id)
reviews (review_id, product_id, user_id, rating, text)
inventory (product_id, warehouse_id, quantity)

Query: single product page
= 4 JOINs + COUNT reviews + AVG rating + SUM inventory
= 100ms+ on large tables ❌

Amazon's denormalized product document (DynamoDB):
{
  product_id: "B09XYZ123",
  name: "Wireless Headphones",
  price: 2999,
  
  // Seller info denormalized
  seller_id: "S456",
  seller_name: "AudioTech India",    ← copied from sellers
  seller_rating: 4.7,               ← pre-computed
  
  // Category denormalized
  category_path: "Electronics > Audio > Headphones", ← pre-computed
  
  // Review summary denormalized
  avg_rating: 4.3,                  ← pre-computed
  review_count: 1247,               ← pre-computed
  
  // Inventory denormalized
  in_stock: true,                   ← pre-computed from inventory
  prime_eligible: true,
  
  // Images
  images: ["img1.jpg", "img2.jpg"]  ← embedded
}

Single DynamoDB read → entire product page rendered ✅
No JOINs, no aggregations at read time.

Update strategy:
Seller changes name:
  → Event published
  → Background job updates all products by that seller
  → Eventual consistency: minutes to hours (acceptable)

New review posted:
  → Recalculate avg_rating in background
  → Update product document
  → Cache-invalidated for fresh data
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"User changes their username. You have 10 million posts with denormalized author_name. How do you update them?"*  
   → Don't update synchronously — 10M row update would lock the table. Publish "USER_UPDATED" event to Kafka. Background worker batches updates (UPDATE posts SET author_name = 'new' WHERE user_id = 101 LIMIT 1000 each run). Completes in minutes/hours. Accept brief inconsistency. Or — don't denormalize mutable data like username; store user_id and do a cached lookup with Redis (username rarely changes, cache TTL = 1 hour).

2. *"How do you prevent denormalized counts (likes_count) from being wrong under high concurrency?"*  
   → Use atomic operations. Redis INCR is atomic — no race condition. Counter in Redis is always correct. Sync to DB periodically (every 30 seconds) or on specific thresholds. In DB: use `UPDATE posts SET likes_count = likes_count + 1` (atomic SQL increment) instead of read-modify-write (read count, add 1, write back) which has race conditions.

3. *"Is denormalization always an anti-pattern in relational databases?"*  
   → No. It's a deliberate trade-off. Normalization ensures correctness. Denormalization ensures performance. Most high-scale production systems use both — normalized for correctness in write paths, denormalized for performance in read paths. The art is knowing which data is safe to duplicate (immutable, slowly-changing, high read/write ratio).

4. *"How does denormalization affect database migrations?"*  
   → Schema changes become harder — changing a column may require updating it in multiple tables. Migrations must update all copies. This is a real operational pain. Mitigate: keep denormalized columns clearly labeled in schema (author_name_denormalized), document all copies in schema comments, automate sync via events so migration + event replay keeps copies fresh.

5. *"What is the relationship between denormalization and CQRS?"*  
   → CQRS (Command Query Responsibility Segregation) is architectural denormalization. Separate write model (normalized, handles commands) from read model (denormalized, optimized for queries). Writes go to normalized DB (correctness). Events from writes update denormalized read DB (performance). Each model optimized for its purpose. Denormalization IS the read model in CQRS.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying denormalization is always bad**  
   → It's a deliberate trade-off, not an anti-pattern. Every large-scale system uses it. Know when it's the right choice.

2. **Forgetting update complexity**  
   → Always mention how copies are kept in sync. Interviewers probe this immediately.

3. **Denormalizing mutable, frequently-changed data**  
   → Copy data that rarely changes (user_id, created_at). Don't blindly copy usernames, prices, or other mutable data without a sync strategy.

4. **Confusing denormalization with caching**  
   → Caching is temporary, outside DB. Denormalization is permanent, inside DB schema. Know the difference.

5. **Not mentioning eventual consistency trade-off**  
   → Async sync means brief inconsistency. Must acknowledge this and explain when it's acceptable.

6. **Not knowing pre-computed aggregations are denormalization**  
   → followers_count, avg_rating, likes_count stored in table = denormalization. Interviewers love asking about these.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Denormalization = intentional redundancy — duplicate data across tables to eliminate JOINs and speed up reads at cost of write complexity and storage
- 5 techniques: redundant columns, pre-computed aggregates (likes_count), duplicating across services, rollup/summary tables, embedding (NoSQL)
- Trade-off: reads become simple and fast; writes become complex (must update all copies); eventual consistency is the accepted cost
- Only copy immutable or slowly-changing data (user_id, created_at) — avoid denormalizing frequently-changed data without a solid async sync strategy
- Denormalization is MANDATORY in microservices (can't JOIN across service DBs) and sharded systems (can't JOIN across shards)

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Caching | Both solve slow reads — denormalize in DB, cache outside DB |
| Sharding | Cross-shard JOINs impossible — denormalization is the solution |
| Microservices | Cross-service JOINs impossible — each service must denormalize |
| Message Queues | Async sync of denormalized copies uses Kafka/events |
| CAP Theorem | Denormalization introduces eventual consistency — trade-off |
| CQRS Pattern | Architectural denormalization — separate read and write models |
