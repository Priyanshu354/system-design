# 17 — Vertical Partitioning

> **Framework:** WWHTT (Design Topic)  
> **Category:** Scalability  
> **Interview Importance:** ⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "Vertical Partitioning splits a database table by columns — moving different columns (or entire tables) to separate databases or servers — reducing the amount of data scanned per query and allowing different parts of your data to scale independently."

---

## W — What is it?

Vertical Partitioning = splitting a table **by columns**, not by rows.

```
WITHOUT Vertical Partitioning:
One giant users table with everything:

┌─────────────────────────────────────────────────────────────────┐
│ users                                                           │
├────────┬──────────┬───────┬──────────┬───────────┬─────────────┤
│user_id │ username │ email │ password │ profile   │ avatar_blob │
│        │          │       │          │ bio (4KB) │ (2MB each!) │
├────────┼──────────┼───────┼──────────┼───────────┼─────────────┤
│   1    │ priy354  │p@g.com│ hash.... │ Engineer  │ [2MB blob]  │
│   2    │ john_doe │j@g.com│ hash.... │ Designer  │ [2MB blob]  │
└────────┴──────────┴───────┴──────────┴───────────┴─────────────┘

Query: SELECT username, email FROM users WHERE user_id = 1
→ DB loads ENTIRE row including 2MB avatar blob
→ Massive unnecessary I/O for every simple query ❌
→ Table size = millions of rows × 2MB = terabytes just for avatars

WITH Vertical Partitioning:
Split into focused tables:

┌──────────────────────────────────┐     ┌──────────────────────┐
│ users_core (hot data — accessed  │     │ users_profile (cold  │
│ on every request)                │     │ data — accessed less) │
├────────┬──────────┬──────────────┤     ├────────┬─────────────┤
│user_id │ username │ email        │     │user_id │ bio         │
├────────┼──────────┼──────────────┤     ├────────┼─────────────┤
│   1    │ priy354  │ p@gmail.com  │     │   1    │ Engineer... │
└────────┴──────────┴──────────────┘     └────────┴─────────────┘

┌───────────────────────────┐
│ users_media (blob data — │
│ stored in object storage) │
├────────┬──────────────────┤
│user_id │ avatar_url       │
├────────┼──────────────────┤
│   1    │ s3.aws.com/1.jpg │
└────────┴──────────────────┘

Query: SELECT username, email FROM users_core WHERE user_id = 1
→ Tiny table, no blobs, fast I/O ✅
```

---

## W — Why does it exist? (Problem it solves)

```
Problems Vertical Partitioning solves:

1. Wide tables with mixed hot/cold data
   → Queries always scan full row even if they need 2 columns
   → Separate hot columns (accessed always) from cold columns (rarely)

2. Large blob columns killing query performance
   → Avatar, bio, description stored alongside user_id, email
   → Every query loads MB of data it doesn't need
   → Move blobs to separate table or object storage

3. Different access patterns for different columns
   → user_id, email, username → read on every login (hot)
   → profile bio, settings → read on profile page only (warm)
   → audit logs, metadata → read rarely (cold)
   → Each group can be stored and cached differently

4. Different security requirements
   → PII (email, phone) → encrypted, restricted access
   → Public data (username, avatar) → open access
   → Payment data (card numbers) → separate PCI-compliant DB
   → Separate physical storage per sensitivity level

5. Different scaling requirements
   → Core user data → fast SSD, lots of RAM
   → Media/blobs → cheap object storage (S3)
   → Analytics columns → columnar storage (Redshift)
```

---

## H — How does it work? (Internals)

### Type 1 — Column-Level Partitioning (Same DB, Different Tables)

```
Original monolithic table:
products (product_id, name, price, description, images, reviews_count, inventory)

Split by access frequency:

products_core (queried on every product listing):
┌────────────┬──────────────┬────────┐
│ product_id │ name         │ price  │
└────────────┴──────────────┴────────┘
→ Fits in memory, blazing fast ✅

products_detail (queried only on product detail page):
┌────────────┬──────────────────────┬───────────────┐
│ product_id │ description (10KB)   │ reviews_count │
└────────────┴──────────────────────┴───────────────┘

products_inventory (queried only at checkout):
┌────────────┬───────────┬──────────────┐
│ product_id │ inventory │ warehouse_id │
└────────────┴───────────┴──────────────┘

products_media (stored in S3, URL stored here):
┌────────────┬───────────────────────────┐
│ product_id │ image_urls (JSON array)   │
└────────────┴───────────────────────────┘
```

### Type 2 — Service-Level Partitioning (Different DBs/Services)

```
Monolith DB with everything:
┌─────────────────────────────────────────┐
│ Single DB                               │
│ - users table                           │
│ - orders table                          │
│ - payments table                        │
│ - messages table                        │
│ - notifications table                   │
└─────────────────────────────────────────┘
All coupled together — can't scale independently ❌

After Vertical Partitioning by service:

┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  User DB     │  │  Order DB    │  │  Payment DB  │
│  (users,     │  │  (orders,    │  │  (PCI        │
│   profiles)  │  │   items)     │  │   compliant) │
└──────────────┘  └──────────────┘  └──────────────┘

┌──────────────┐  ┌──────────────┐
│  Message DB  │  │  Analytics   │
│  (chats,     │  │  DB          │
│   threads)   │  │  (columnar)  │
└──────────────┘  └──────────────┘

Each DB:
→ Independently scalable
→ Different storage engine per use case
→ Separate access control
→ Can be owned by different teams (microservices)
```

### Type 3 — Columnar Storage (For Analytics)

```
Row-based storage (OLTP — PostgreSQL, MySQL):
Read a row → load all columns even if you need 2

Columnar storage (OLAP — Redshift, BigQuery, Parquet):
Read a column → only that column's data loaded

Example: Analytics query
SELECT AVG(price), COUNT(*) FROM orders WHERE year = 2024

Row storage: loads ALL columns (user_id, product_id, address, etc.)
             for every row — most data wasted ❌

Columnar storage: loads ONLY price and date columns ✅
                  100x faster for analytical queries

Vertical Partitioning at storage level:
→ OLTP data (transactions) → PostgreSQL (row storage)
→ OLAP data (analytics) → Redshift/BigQuery (columnar storage)
→ ETL pipeline moves data from OLTP to OLAP daily/hourly
```

### Hot vs Cold Data Separation

```
Data temperature model:
HOT data  → accessed in < 1 second, every request
WARM data → accessed occasionally, page-load level
COLD data → accessed rarely, archival

Storage strategy:
HOT  → RAM (Redis cache) or fast NVMe SSD
WARM → Standard SSD database
COLD → HDD or object storage (S3 Glacier)

Vertical partitioning enables this:
users_core (hot)     → SSD DB + Redis cache
users_profile (warm) → SSD DB, no cache
users_audit (cold)   → S3 / archive storage

Cost savings: storing 90% cold data in S3 vs SSD
              S3: $0.023/GB/month
              SSD DB: $0.10/GB/month
              4x cheaper for cold data ✅
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Faster queries — smaller rows, less I/O | JOINs needed to reconstruct full data |
| Hot data fits in memory more easily | More complex queries and application code |
| Different scaling per column group | Cross-table transactions more complex |
| Better security — isolate sensitive columns | Data consistency across partitions harder |
| Cost optimization — cold data on cheap storage | Operational complexity — multiple tables/DBs |
| Enables different storage engines per use case | Schema changes affect multiple tables |
| Reduces lock contention on wide tables | Initial migration from monolith is complex |

---

## 🔄 Comparison Table — Vertical vs Horizontal Partitioning

| Feature | Vertical Partitioning | Horizontal Partitioning (Sharding) |
|---------|-----------------------|-------------------------------------|
| Split by | Columns | Rows |
| Each partition has | Subset of columns, all rows | All columns, subset of rows |
| Solves | Wide table I/O, mixed access patterns | Write bottleneck, storage limits |
| Query impact | JOINs needed for full record | Scatter-gather for cross-shard queries |
| Complexity | Medium | Very High |
| When to use | Wide tables, mixed hot/cold columns | Massive row count, write overload |
| Example | user_core + user_profile + user_media | user_shard_1 + user_shard_2 |
| Can combine? | ✅ Yes — shard each vertical partition | ✅ Yes — partition each shard vertically |

---

## 🎯 Interview Questions & Answers

### Q1: What is vertical partitioning and how is it different from sharding?
**Answer:**  
Vertical partitioning splits a table by columns — different columns go to different tables or databases. Sharding splits by rows — different rows go to different database instances.  
Vertical partitioning solves wide table I/O waste, mixed hot/cold access patterns, and different security/scaling requirements per column group. Sharding solves write bottleneck and storage limits.  
They complement each other — you can vertically partition first (separate hot from cold columns), then shard each vertical partition horizontally if needed.

---

### Q2: When would you use vertical partitioning?
**Answer:**  
Use vertical partitioning when:
- Table has wide rows with mixed access frequency (some columns hit every request, others rarely)
- Large blob columns (images, documents) are slowing down queries that don't need them
- Different columns have different security requirements (PII vs public data vs payment data)
- Different column groups need different storage engines (OLTP vs columnar for analytics)
- Moving toward microservices — each service gets its own DB (natural vertical partitioning by domain)

---

### Q3: How does vertical partitioning improve query performance?
**Answer:**  
Databases load data page by page from disk. A wide row with blobs means fewer rows fit per page. Even SELECT username FROM users loads the entire row including 2MB avatar blob — wasting I/O.  
After vertical partitioning: users_core has only small columns (user_id, username, email). Many more rows fit per page. SELECT username FROM users_core loads only what's needed.  
Result: same query scans less data, more rows fit in buffer pool (RAM), cache hit rate improves, query is 10-100x faster for the common case.

---

### Q4: What is the difference between vertical partitioning and normalization?
**Answer:**  
Normalization splits tables to eliminate redundancy and update anomalies — it's about data integrity. Vertical partitioning splits tables to improve performance and scalability — it's about access patterns.  
They can look similar but motivation differs. Normalization: "this column belongs logically in a different table." Vertical partitioning: "this column is accessed rarely and shouldn't slow down queries that don't need it."  
In practice, a well-normalized schema already does some vertical partitioning naturally.

---

### Q5: How do you handle vertical partitioning in a microservices architecture?
**Answer:**  
Microservices IS vertical partitioning at the service level. Each service owns its domain's data:
- User Service → user DB (profile, auth)
- Order Service → order DB (orders, items)
- Payment Service → payment DB (PCI compliant, separate)
- Notification Service → notification DB

No service accesses another service's DB directly. Communication via APIs or events. This enables independent scaling, different DB technologies per service, and separate security controls.  
The challenge is data that spans services — handle with API composition (fetch from multiple services, join in application) or event-driven data replication.

---

### Q6: How does vertical partitioning relate to the hot/cold data pattern?
**Answer:**  
Hot/cold is a natural application of vertical partitioning. Identify columns by access frequency:
- Hot columns (every request): user_id, username, email → fast SSD + Redis cache
- Warm columns (occasional): profile bio, settings → SSD DB
- Cold columns (archival): audit logs, old data → cheap object storage (S3 Glacier)

Vertically partition by temperature. Hot data stays small, fits entirely in memory. Cold data moves to cheap storage. Both performance and cost improve simultaneously.

---

### Q7: What are the challenges of vertical partitioning?
**Answer:**  
Main challenges:
- **JOINs**: to get full user data, must JOIN users_core + users_profile + users_media. More complex queries.
- **Transactions**: updating columns across partitions requires distributed transaction or careful ordering.
- **Data consistency**: if write to users_core succeeds but users_profile fails, data is inconsistent.
- **Application complexity**: code must know which table to query for which columns.
- **Migration complexity**: moving from monolith table to partitioned tables requires careful data migration with zero downtime.

Mitigation: abstract partitioning behind a repository/DAO layer — application code calls UserRepository.findById(), doesn't know about multiple tables.

---

### Q8: Design the data layer for an e-commerce product catalog with 100M products.
**Answer:**  
```
Vertical partitioning strategy:

products_core (hot — product listing page):
→ product_id, name, price, category, rating
→ Accessed on every search result, every listing
→ Fully cached in Redis
→ Fast SSD, heavily indexed

products_detail (warm — product detail page):
→ product_id, description (long text), specs (JSON)
→ Accessed when user clicks product
→ CDN cached, SSD DB

products_media (warm — images):
→ product_id, image_urls (array)
→ Actual images in S3 + CloudFront CDN
→ URLs in DB, images never in DB

products_inventory (hot for checkout — cold for browsing):
→ product_id, quantity, warehouse_id
→ Separate DB, high write throughput (inventory updates)
→ In-memory cache with short TTL

products_analytics (cold — internal):
→ product_id, views, clicks, conversion_rate
→ Columnar storage (Redshift)
→ Updated by ETL pipeline, not real-time

Then horizontally shard products_core by category
(Electronics shard, Clothing shard, etc.)
```

---

## 🏗️ Real System Example — LinkedIn's Vertical Partitioning

```
LinkedIn profile page needs many types of data:

Original: One giant profile table
→ name, headline, experience (JSON), education (JSON),
  skills (array), connections_count, profile_picture_blob,
  recommendations (text), activity_feed...
→ SELECT * loads megabytes per profile ❌

After Vertical Partitioning:

[Profile Core DB] ← hot, queried on every profile view
  → member_id, name, headline, location, connections_count
  → Small rows, fits in Redis cache
  → PostgreSQL on fast SSD

[Profile Detail DB] ← warm, queried when scrolling profile
  → member_id, experience (JSON), education (JSON), skills
  → Larger data, SSD DB, selective caching

[Media DB / S3] ← profile pictures, background images
  → URLs in DB, actual images in S3 + CloudFront CDN
  → Never stored in relational DB

[Recommendations DB] ← cold, separate service
  → endorsements, written recommendations
  → Queried rarely, separate microservice

[Activity DB] ← different access pattern
  → posts, shares, comments
  → High write throughput
  → Separate scaling from profile data

[Analytics DB] ← Kafka → Hadoop
  → Profile views, search appearances
  → Columnar storage, batch processed
  → Completely separate from OLTP

Result:
→ Profile page loads name/headline from Redis (hot cache) in <1ms
→ Experience/education loaded from Profile Detail DB on scroll
→ Profile picture served by CloudFront CDN in <50ms
→ Each partition scales independently
→ Analytics don't impact production performance
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You split the table — now a query needs data from both partitions. How do you handle it?"*  
   → Application-level join: fetch from both tables in parallel (async calls), merge in application code. Or database JOIN if same DB. Avoid if possible by designing queries to hit one partition.

2. *"What happens if write to partition 1 succeeds but partition 2 fails?"*  
   → Inconsistency. Solutions: wrap in transaction if same DB. Use saga pattern if different DBs. Or accept eventual consistency — write to partition 2 via retry queue (Kafka), idempotent write.

3. *"How is vertical partitioning different from just having a well-designed normalized schema?"*  
   → Normalization is about eliminating redundancy and logical correctness. Vertical partitioning is about performance — splitting based on access patterns, hot/cold, security, not logical relationships. They overlap but the motivation differs.

4. *"When would you NOT use vertical partitioning?"*  
   → When table is already narrow (few columns). When most queries need all columns anyway. When JOIN overhead outweighs I/O savings. When team is small and operational complexity isn't worth it. Start simple, partition when profiling proves it's needed.

5. *"How do you migrate a live production table to vertically partitioned tables without downtime?"*  
   → Dual-write strategy: write to both old monolith table and new partitioned tables simultaneously. Backfill historical data to new tables. Gradually migrate reads to new tables. Once all reads migrated and data verified, stop writing to old table. Eventually drop old table.

---

## ⚠️ Common Mistakes Candidates Make

1. **Confusing vertical partitioning with sharding**  
   → Vertical = columns split. Horizontal/Sharding = rows split. Very different. Interviewers test this specifically.

2. **Confusing vertical partitioning with normalization**  
   → Normalization = data integrity. Vertical partitioning = performance. Know the difference.

3. **Not mentioning JOIN overhead as trade-off**  
   → Splitting tables means JOINs. Must acknowledge this cost and how to mitigate.

4. **Not connecting to microservices**  
   → Microservices IS vertical partitioning at service level. Connecting these shows depth.

5. **Not mentioning hot/cold data pattern**  
   → The most practical use case. Missing it shows surface knowledge.

6. **Suggesting vertical partitioning before profiling**  
   → Always profile first. Partition only what profiling proves is the bottleneck.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Vertical partitioning = split table by COLUMNS (not rows) — hot columns separated from cold/blob columns for faster queries
- Solves: wide table I/O waste, mixed hot/cold access patterns, different security/scaling requirements per column group
- Hot/cold pattern: hot columns (user_id, email) → SSD + Redis; cold columns (audit, blobs) → cheap object storage
- Microservices IS vertical partitioning at service level — each service owns its domain's data in its own DB
- Main trade-off: JOINs needed to reconstruct full record — mitigate with application-layer joins or repository pattern abstraction

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Sharding | Complement — shard each vertical partition horizontally if needed |
| Caching | Hot vertical partitions are ideal candidates for Redis caching |
| Microservices | Service-level vertical partitioning — each service owns its DB |
| Denormalization | Opposite trade-off — sometimes duplicate data to avoid JOINs |
| Blob Storage | Blob columns moved out of DB into object storage (S3) |
| CAP Theorem | Cross-partition consistency trade-offs |
