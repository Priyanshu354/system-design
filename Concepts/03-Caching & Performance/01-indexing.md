# 18 — Indexing

> **Framework:** WWHTT (Design Topic)  
> **Category:** Caching & Performance  
> **Interview Importance:** ⭐⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "An index is a separate data structure that allows the database to find rows without scanning the entire table — like a book's index that tells you exactly which page a topic is on instead of reading the whole book."

---

## W — What is it?

An index is a data structure built on one or more columns of a table that speeds up data retrieval at the cost of additional storage and slower writes.

```
WITHOUT Index:
SELECT * FROM users WHERE email = 'priyanshu@gmail.com'

DB scans EVERY row top to bottom:
Row 1:  raj@gmail.com      ← not it, skip
Row 2:  john@gmail.com     ← not it, skip
Row 3:  alice@gmail.com    ← not it, skip
...
Row 999999: priyanshu@gmail.com ← FOUND ✅

Full Table Scan — O(N) — scanned 1 million rows to find 1 ❌
Time: seconds on large tables

WITH Index on email column:
DB looks up index → finds exact location → jumps directly to row

B-Tree lookup → O(log N) — checked ~20 nodes to find 1 ✅
Time: milliseconds regardless of table size
```

---

## W — Why does it exist? (Problem it solves)

```
Problems Indexes solve:

1. Slow queries on large tables
   → Full table scan on 100M rows = seconds
   → Index lookup = milliseconds

2. Slow ORDER BY and GROUP BY
   → Without index: DB sorts all rows in memory
   → With index: data already sorted in index structure

3. Slow JOIN operations
   → Joining 2 tables without index = nested loop scan = O(N×M)
   → With index on JOIN column = O(N log M)

4. Slow range queries
   → WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'
   → Without index: full scan
   → With B-Tree index: jump to start of range, scan forward

5. Enforce uniqueness
   → UNIQUE index ensures no duplicate emails
   → DB checks index on every insert — O(log N) instead of O(N) scan
```

---

## H — How does it work? (Internals)

### B-Tree Index — The Default Index

```
B-Tree (Balanced Tree) is the default index type in
PostgreSQL, MySQL, Oracle, SQL Server.

Table: users (user_id, email, name, age)
Index on: email column

B-Tree structure for email index:

                    [m@g.com]
                   /          \
          [d@g.com]            [r@g.com]
          /       \            /        \
    [a@g.com] [g@g.com] [p@g.com]  [z@g.com]

Each leaf node stores: (email_value → row_pointer)
Row pointer = physical location of full row on disk

Query: WHERE email = 'p@gmail.com'
1. Start at root
2. p > m → go right
3. p < r → go left
4. Found 'p@gmail.com' → follow pointer to full row
5. Return row

O(log N) — for 1 million rows = ~20 comparisons ✅

B-Tree supports:
✅ Equality:  WHERE email = 'x@g.com'
✅ Range:     WHERE age BETWEEN 20 AND 30
✅ Prefix:    WHERE name LIKE 'Pri%'
✅ ORDER BY:  data already sorted in tree
✅ Composite: WHERE country = 'IN' AND age = 25
```

### Hash Index

```
Hash index: hash(column_value) → pointer to row

Query: WHERE email = 'p@gmail.com'
hash('p@gmail.com') = 8a3f2b → bucket → row ✅

O(1) lookup — faster than B-Tree for exact match ✅

BUT:
❌ No range queries (hash destroys ordering)
❌ No ORDER BY (no sorting)
❌ No LIKE prefix queries

Use when: ONLY doing exact equality lookups
          Redis uses hash indexes internally
          PostgreSQL supports hash indexes but rarely used
```

### Composite Index (Multi-Column Index)

```
Index on multiple columns together:
CREATE INDEX idx_country_age ON users(country, age);

Covers queries like:
✅ WHERE country = 'IN'
✅ WHERE country = 'IN' AND age = 25
✅ WHERE country = 'IN' AND age BETWEEN 20 AND 30
✅ ORDER BY country, age

Does NOT help:
❌ WHERE age = 25 (without country)
   Index is sorted by country FIRST, age second
   Skipping country = can't use index

LEFT-PREFIX RULE:
Composite index (A, B, C) helps queries that use:
✅ (A)
✅ (A, B)
✅ (A, B, C)
❌ (B) alone
❌ (C) alone
❌ (B, C) without A

→ Put highest cardinality / most filtered column FIRST
```

### Covering Index

```
A covering index includes ALL columns a query needs.
DB never touches the main table — reads everything from index.

Query: SELECT email, name FROM users WHERE country = 'IN'

Regular index on country:
1. Find rows in index where country = 'IN'
2. For each match, follow pointer to main table → fetch email, name
= Two reads per row (index + table) ❌

Covering index on (country, email, name):
1. Find rows in index where country = 'IN'
2. email and name are right there in the index
= One read only ✅ (Index-only scan)

Massive performance boost for high-frequency queries.
Trade-off: larger index size.
```

### Clustered vs Non-Clustered Index

```
CLUSTERED INDEX:
The actual table data is stored in the index order.
Only ONE clustered index per table (it IS the table).

Example: MySQL InnoDB PRIMARY KEY is always clustered.
Table rows physically stored sorted by primary key.

user_id=1  → row data here
user_id=2  → row data here
user_id=3  → row data here
(data physically ordered by user_id)

Query WHERE user_id = 5 → directly at physical location ✅
Query WHERE user_id BETWEEN 1 AND 100 → sequential read ✅

NON-CLUSTERED INDEX:
Separate structure with pointers to actual rows.
Multiple non-clustered indexes per table.

Index on email → stores (email, pointer to row location)
Finding row = index lookup + pointer follow (two reads)

Choose clustered index on: primary key, most common range query column
```

### When Index HURTS Performance

```
1. Write operations are slower:
   INSERT / UPDATE / DELETE must update ALL indexes on table
   
   Table with 5 indexes:
   INSERT one row → update 5 index structures
   Each update = O(log N) → 5 × O(log N) overhead
   
   Write-heavy tables → fewer indexes ← critical rule

2. Too many indexes = index bloat:
   Each index takes storage (sometimes as big as the table)
   More indexes = more RAM needed to cache them
   
3. Low cardinality columns (bad index):
   INDEX on gender column ('M', 'F', 'Other')
   Only 3 distinct values for millions of rows
   Index finds 33% of table → might as well full scan
   DB query optimizer may IGNORE this index

4. Small tables (bad index):
   100 row table → full scan is faster than index lookup
   Index overhead not worth it

5. Leading wildcard LIKE queries (index not used):
   WHERE name LIKE '%Kumar' ← index cannot help
   WHERE name LIKE 'Kumar%' ← index CAN help (prefix match)
```

### Index Selectivity

```
Selectivity = unique values / total rows
High selectivity = more unique values = better index candidate

email column: 1M unique values / 1M rows = 1.0 selectivity ✅ Perfect
user_id:      1M unique values / 1M rows = 1.0 selectivity ✅ Perfect
country:      200 unique values / 1M rows = 0.0002 selectivity ❌ Poor
gender:       3 unique values / 1M rows   = 0.000003 selectivity ❌ Terrible

Rule: Index columns with selectivity > 0.1 (at minimum)
      Always index: primary keys, foreign keys, email, username
      Never index: boolean, gender, status (few distinct values)
```

### EXPLAIN — How to Know If Index Is Being Used

```sql
EXPLAIN SELECT * FROM users WHERE email = 'p@gmail.com';

Output WITHOUT index:
Seq Scan on users (cost=0.00..18334.00 rows=1000000)
← Sequential scan = full table scan ❌

Output WITH index:
Index Scan using idx_email on users (cost=0.42..8.44 rows=1)
← Index scan = fast ✅

EXPLAIN ANALYZE actually runs the query and shows real times.
Use this to verify indexes are working.
Always EXPLAIN before and after adding an index.
```

---

## T — Trade-offs

| Pros | Cons |
|------|------|
| Dramatically faster SELECT queries | Slower INSERT / UPDATE / DELETE |
| Enables efficient range queries | Additional storage space per index |
| Makes ORDER BY / GROUP BY faster | More RAM needed to cache indexes |
| Speeds up JOIN operations | Index maintenance overhead |
| Enforces UNIQUE constraints efficiently | Too many indexes = write bottleneck |
| Covering index = zero table reads | Wrong index can be ignored by optimizer |

---

## 🔄 Comparison Table — Index Types

| Index Type | Best For | Not Good For | Example DB |
|------------|---------|--------------|------------|
| B-Tree | Equality, range, sort, prefix LIKE | N/A — general purpose | PostgreSQL, MySQL, Oracle |
| Hash | Exact equality only, O(1) | Range queries, sorting | Redis, PostgreSQL (rarely) |
| Composite | Multi-column filters | Queries skipping left prefix | All major DBs |
| Covering | Read-heavy, specific queries | Write-heavy tables | All major DBs |
| Full-Text | Text search (LIKE '%word%') | Exact match, numeric range | PostgreSQL, Elasticsearch |
| Partial | Subset of rows (WHERE status='active') | Full table queries | PostgreSQL |
| Clustered | Primary key, range on PK | Secondary lookups | MySQL InnoDB |
| Spatial (GiST) | Geographic queries (lat/lng) | Non-spatial data | PostgreSQL, PostGIS |

---

## 🎯 Interview Questions & Answers

### Q1: What is a database index and how does it work?
**Answer:**  
An index is a separate data structure built on one or more table columns that enables fast data lookup without scanning every row. The most common type is B-Tree — a balanced tree where each node stores column values in sorted order with pointers to the actual rows. Query like WHERE email = 'x@g.com' traverses the tree in O(log N) — for 1 million rows, ~20 comparisons vs 1 million for full scan. Trade-off: faster reads, slower writes (every write must update all indexes).

---

### Q2: What is the difference between clustered and non-clustered index?
**Answer:**  
Clustered index: table data physically stored in index order. Only one per table. In MySQL InnoDB, the primary key is always the clustered index — rows are physically ordered by PK. Range queries on PK are extremely fast because data is sequential on disk.  
Non-clustered index: separate structure with pointers to actual rows. Multiple per table. Finding a row = index lookup + pointer follow to table (two reads). Slower than clustered but flexible — can create many non-clustered indexes on different columns.  
Best practice: clustered index on primary key or most common range query column. Non-clustered on frequently filtered columns.

---

### Q3: What is the left-prefix rule for composite indexes?
**Answer:**  
A composite index (A, B, C) is sorted by A first, then B within same A, then C within same B. The index can only be used if the query includes the leftmost columns in order.  
Works: WHERE A=x, WHERE A=x AND B=y, WHERE A=x AND B=y AND C=z  
Doesn't work: WHERE B=y alone, WHERE C=z alone, WHERE B=y AND C=z  
Practical rule: put the most selective column first, then the next most selective. Put the column used in ORDER BY last in composite index if also used in WHERE clause.

---

### Q4: When would you NOT add an index?
**Answer:**  
Don't index when:
- Low cardinality columns (gender, boolean, status) — index finds too many rows to be useful
- Small tables — full scan is faster than index overhead
- Write-heavy tables — every write updates all indexes, degrading write throughput
- Leading wildcard LIKE queries (LIKE '%keyword') — index can't help
- Columns rarely used in WHERE, JOIN, or ORDER BY — wasted storage and write overhead
Rule: profile first with EXPLAIN, add index only when proven needed.

---

### Q5: What is a covering index and when would you use it?
**Answer:**  
A covering index includes all columns a query needs — the DB serves the query entirely from the index without touching the main table. This is called an index-only scan.  
Example: frequent query SELECT email, name FROM users WHERE country = 'IN'. Create composite index (country, email, name) — all three columns are in the index. Query never reads the main table. Dramatically faster for read-heavy queries.  
Trade-off: larger index size, slower writes. Only worth it for very high-frequency queries.

---

### Q6: How do indexes affect write performance?
**Answer:**  
Every INSERT, UPDATE, DELETE must update all indexes on that table. A table with 5 indexes means 5 B-Tree updates per write — each O(log N). For write-heavy tables (high-frequency inserts like logs, events, metrics), too many indexes become a bottleneck.  
Solutions for write-heavy tables:
- Minimize indexes — only critical ones
- Partial indexes — index only active rows, not entire table
- Batch writes — bulk insert is more efficient than individual inserts
- Write to append-only log first (Kafka), then async index update
- Use write-optimized DB (Cassandra uses LSM tree — writes always fast)

---

### Q7: What is index selectivity and why does it matter?
**Answer:**  
Selectivity = unique values / total rows. High selectivity means the index is effective at filtering — it narrows down to very few rows. Low selectivity means the index matches too many rows — might as well full scan.  
Email (1M unique/1M rows = 1.0) — perfect, index every time.  
Country (200 unique/1M rows = 0.0002) — poor, DB optimizer may ignore it.  
Boolean (2 unique/1M rows) — terrible, never index.  
The query optimizer calculates selectivity and decides whether to use the index or do a full scan. Even if an index exists, the optimizer may skip it if selectivity is too low.

---

### Q8: How would you optimize a slow query on a table with 100 million rows?
**Answer:**  
Step-by-step approach:
1. **EXPLAIN the query** — identify if it's doing a sequential scan
2. **Check existing indexes** — is the WHERE column indexed?
3. **Add index on filter columns** — index columns in WHERE, JOIN ON, ORDER BY
4. **Composite index** — if querying multiple columns together
5. **Covering index** — if query selects only a few columns, include them in index
6. **Avoid functions on indexed columns** — WHERE YEAR(created_at) = 2024 breaks index. Use WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'
7. **Partition the table** — vertical or horizontal partitioning to reduce table size
8. **Caching** — if same query runs repeatedly, cache result in Redis
9. **Denormalization** — pre-compute expensive JOINs
10. **EXPLAIN ANALYZE** — verify index is actually being used after changes

---

## 🏗️ Real System Example — Twitter's Indexing Strategy

```
Twitter's tweets table: 500 billion rows

Key queries and their indexes:

1. Get tweet by ID (most common):
   SELECT * FROM tweets WHERE tweet_id = 12345
   → Primary key index (clustered) on tweet_id
   → O(log N) — milliseconds ✅

2. Get user's tweets (profile page):
   SELECT * FROM tweets WHERE user_id = 999 ORDER BY created_at DESC
   → Composite index (user_id, created_at DESC)
   → Covers both filter and sort ✅

3. Hashtag search:
   SELECT * FROM tweets WHERE text CONTAINS '#SystemDesign'
   → Full-text index / inverted index (Elasticsearch)
   → Regular B-Tree can't do text search efficiently
   → Separate search cluster entirely

4. Timeline (home feed — most complex):
   SELECT tweets FROM users WHERE user_id IN (following_list)
   ORDER BY created_at DESC LIMIT 20
   → NOT solved by indexes alone — too complex
   → Pre-computed: fan-out writes to Redis timeline cache
   → Reads from Redis, not from DB ← indexes can't save this

5. Trending topics:
   SELECT hashtag, COUNT(*) FROM tweets
   WHERE created_at > NOW() - INTERVAL 1 HOUR
   GROUP BY hashtag ORDER BY COUNT DESC LIMIT 10
   → Index on created_at for range filter
   → But aggregation still heavy → pre-computed by background job
   → Result cached in Redis, refreshed every 5 minutes

Lesson: Indexes solve lookup problems.
        For complex aggregations → pre-compute + cache.
        For text search → dedicated search engine (Elasticsearch).
        Indexes alone can't solve every performance problem.
```

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"You added an index — how do you verify it's actually being used?"*  
   → EXPLAIN or EXPLAIN ANALYZE the query. Look for "Index Scan" vs "Seq Scan". If still doing Seq Scan, check: is column in WHERE clause? Is selectivity too low? Is there a function wrapping the column?

2. *"What happens to indexes during a large batch INSERT of 10 million rows?"*  
   → Every row insert updates all indexes — extremely slow. Better approach: drop indexes, bulk insert, rebuild indexes. PostgreSQL COPY command with index rebuild is much faster than 10M individual INSERTs.

3. *"Two queries are slow — Query A filters by country, Query B filters by country AND age. Can one index serve both?"*  
   → Composite index (country, age) serves both. Query A uses left prefix (country only). Query B uses full composite. One index, two queries covered.

4. *"Your write throughput dropped 80% after adding indexes. What do you do?"*  
   → Audit all indexes — remove unused ones (pg_stat_user_indexes shows index usage stats). Identify which index is causing the bottleneck. Consider partial index (only active rows). Consider write-optimized DB for that table. Maybe the write table shouldn't have indexes — write to append-only store, sync to read DB with indexes.

5. *"Can you index a JSON column?"*  
   → PostgreSQL supports GIN index on JSONB columns — indexes all keys and values inside the JSON. Enables queries like WHERE data->>'city' = 'Mumbai' to use an index. MySQL supports functional indexes for JSON. Useful for semi-structured data but index can be very large.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying "just add an index" for every slow query**  
   → Indexes have costs. Wrong index doesn't help. Must analyze query pattern, selectivity, write impact first.

2. **Not knowing the left-prefix rule**  
   → Very commonly tested. Composite index (A, B) doesn't help WHERE B = x alone.

3. **Indexing low cardinality columns**  
   → Boolean, gender, status columns — index often ignored by optimizer. Waste of storage and write overhead.

4. **Not knowing indexes slow down writes**  
   → Critical trade-off. Every index = slower INSERT/UPDATE/DELETE.

5. **Using LIKE '%keyword%' expecting index to help**  
   → Leading wildcard breaks B-Tree index. Use full-text search (Elasticsearch) for this case.

6. **Wrapping indexed column in a function**  
   → WHERE YEAR(created_at) = 2024 doesn't use index on created_at. Use range query instead: WHERE created_at BETWEEN '2024-01-01' AND '2024-12-31'.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- Index = separate data structure (B-Tree by default) that enables O(log N) lookups instead of O(N) full table scans
- B-Tree supports equality, range, prefix LIKE, ORDER BY; Hash supports only exact equality (O(1) but no ranges)
- Composite index (A, B, C) — left-prefix rule: works for queries on A, A+B, A+B+C; NOT for B or C alone
- Indexes slow down writes — every INSERT/UPDATE/DELETE updates all indexes; write-heavy tables need fewer indexes
- Never index low-cardinality columns (gender, boolean); always index primary keys, foreign keys, high-selectivity filter columns

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| Caching | When indexes aren't enough — cache query results in Redis |
| Sharding | Indexes within each shard; cross-shard queries can't use single index |
| Replication | Indexes replicated to all replicas — all benefit from same index structure |
| Denormalization | Pre-computed JOINs reduce need for indexes on foreign keys |
| Full-Text Search | When B-Tree index can't do text search — Elasticsearch |
| Database (ACID) | Index updates must be atomic with row changes |
