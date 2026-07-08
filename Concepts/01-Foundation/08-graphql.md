# 08 — GraphQL

> **Framework:** WIWD (Foundation Topic)  
> **Category:** Foundations  
> **Interview Importance:** ⭐⭐⭐⭐

---

## ⚡ One Line Answer
> "GraphQL is a query language for APIs where the client decides exactly what data it needs — solving over-fetching and under-fetching problems of REST, with a single endpoint and strongly typed schema."

---

## W — What is it?

GraphQL is an **API query language** developed by Facebook in 2012, open-sourced in 2015.

Instead of the server deciding what data to return, **the client specifies exactly what it needs.**

```
REST:
  Client → GET /user/1 → Server returns EVERYTHING about user (over-fetching)
  Client → GET /user/1 → needs posts too → another request (under-fetching)

GraphQL:
  Client → "give me name, email, and last 3 posts only"
  Server → returns EXACTLY that. Nothing more, nothing less.
```

One endpoint. Client controls the shape of the response.

---

## I — How does It work? (Step by Step)

### The 3 Core Operations

| Operation | What it does | REST Equivalent |
|-----------|-------------|-----------------|
| **Query** | Read data | GET |
| **Mutation** | Write / update / delete | POST / PUT / DELETE |
| **Subscription** | Real-time data stream | WebSockets |

### Step by Step Flow

```
[Client]
    |
    | POST /graphql
    | Body:
    | {
    |   query {
    |     user(id: "1") {
    |       name
    |       email
    |       posts {
    |         title
    |       }
    |     }
    |   }
    | }
    ↓
[GraphQL Server]
    |
    | 1. Parse the query
    | 2. Validate against Schema
    | 3. Execute Resolvers
    |    → user resolver → DB query for user
    |    → posts resolver → DB query for posts
    | 4. Build response with EXACTLY requested fields
    ↓
[Response]
    {
      "data": {
        "user": {
          "name": "Priyanshu",
          "email": "p@gmail.com",
          "posts": [
            { "title": "System Design 101" }
          ]
        }
      }
    }
```

### Schema — The Contract Between Client and Server

```graphql
type User {
  id: ID!
  name: String!
  email: String!
  posts: [Post]
}

type Post {
  id: ID!
  title: String!
  content: String!
}

type Query {
  user(id: ID!): User
  posts: [Post]
}

type Mutation {
  createUser(name: String!, email: String!): User
  deleteUser(id: ID!): Boolean
}

type Subscription {
  newPost: Post
}
```

### Resolvers — The Implementation

```javascript
const resolvers = {
  Query: {
    user: (parent, args, context) => {
      return db.findUserById(args.id);
    },
    posts: () => db.getAllPosts()
  },
  Mutation: {
    createUser: (parent, args) => {
      return db.createUser(args.name, args.email);
    }
  }
}
```

### The N+1 Problem — Most Asked GraphQL Interview Topic

```
Query: Get 10 users and their posts

WITHOUT DataLoader:
→ 1 query: SELECT * FROM users LIMIT 10
→ 10 queries: SELECT * FROM posts WHERE user_id = 1
              SELECT * FROM posts WHERE user_id = 2
              ... 10 times
= 11 DB queries ❌ kills performance at scale

WITH DataLoader (Batching):
→ 1 query: SELECT * FROM users LIMIT 10
→ 1 query: SELECT * FROM posts WHERE user_id IN (1,2,3,4,5,6,7,8,9,10)
= 2 DB queries ✅
```

DataLoader collects all individual IDs during a single event loop tick,
then fires ONE batched query instead of N individual queries.

---

## W — What happens When it breaks?

| Problem | What Happens | Fix |
|---------|-------------|-----|
| N+1 queries | 1 user list query + N post queries = DB overload | DataLoader for batching |
| Deeply nested queries | Client sends 10-level deep query, kills DB | Query depth limiting |
| No rate limiting | Malicious client sends massive complex query | Query complexity scoring + rate limiting |
| Single endpoint | All POST requests — CDN can't cache easily | Persisted queries + GET requests |
| Schema breaking changes | Old clients crash on schema update | Deprecation strategy, versioning |
| No introspection in prod | Attackers explore your entire API schema | Disable introspection in production |

---

## D — How Does it connect to next topics?

```
GraphQL
   ↓
REST (direct alternative — when to pick which?)
   ↓
gRPC (better for internal microservice communication)
   ↓
API Gateway (GraphQL often sits behind one for auth + rate limiting)
   ↓
Caching (GraphQL caching is harder than REST — important trade-off)
   ↓
Rate Limiting (protecting GraphQL from expensive query attacks)
   ↓
WebSockets (GraphQL Subscriptions use WebSockets under the hood)
```

---

## ⚖️ Trade-offs Table

| Pros | Cons |
|------|------|
| No over-fetching or under-fetching | N+1 problem if not handled |
| One endpoint for everything | Harder to cache than REST |
| Strongly typed schema = self-documenting | Steeper learning curve |
| Multiple clients get different data shapes | Complex queries can overload server |
| Frontend works independently from backend | Introspection is a security risk in prod |
| Real-time with Subscriptions | File uploads are awkward |

---

## 🔄 Comparison Table — GraphQL vs REST vs gRPC

| Feature | GraphQL | REST | gRPC |
|---------|---------|------|------|
| Data fetching | Client specifies exactly | Server specifies | Server specifies |
| Endpoints | Single `/graphql` | Multiple `/users`, `/posts` | Multiple methods |
| Over-fetching | Never | Common | Never |
| Caching | Hard (all POST) | Easy (GET is cacheable) | Hard |
| Real-time | Subscriptions | WebSockets separately | Streaming built-in |
| Type safety | Schema-defined | OpenAPI/Swagger optional | Protobuf enforced |
| Performance | Medium | Medium | Fastest (binary) |
| Best for | Multi-client apps | Public APIs, simple CRUD | Internal microservices |
| Learning curve | Medium | Low | High |
| Example | GitHub API, Shopify | Twitter API, Stripe | Google internal, Netflix |

---

## 🎯 Interview Questions & Answers

### Q1: What is GraphQL and why was it created?
**Answer:**  
GraphQL is a query language for APIs created by Facebook in 2012 to solve REST's over-fetching and under-fetching problems. Facebook had a mobile app that needed minimal data to save bandwidth, but REST endpoints returned fixed large responses. GraphQL let the mobile client ask for only the fields it needed. Open-sourced in 2015 and now used by GitHub, Shopify, Twitter, and many others.

---

### Q2: What is over-fetching and under-fetching in REST?
**Answer:**  
Over-fetching: server returns more data than the client needs. Example: GET /user/1 returns 20 fields but you only need name and email. Wastes bandwidth, especially on mobile.  
Under-fetching: one request isn't enough. Example: to show a user's profile with their posts, you need GET /user/1 then GET /user/1/posts — two round trips.  
GraphQL solves both — one request, exactly the fields you need.

---

### Q3: What is the N+1 problem and how do you solve it?
**Answer:**  
N+1 happens when fetching a list of N items triggers N additional DB queries for related data. Example: fetch 100 users → then 100 separate queries for each user's posts = 101 queries.  
Solution is DataLoader — it batches all individual requests in a single event loop tick into one query. SELECT * FROM posts WHERE user_id IN (1..100) instead of 100 separate queries. This reduces 101 queries to 2.

---

### Q4: How does caching work in GraphQL vs REST?
**Answer:**  
REST caching is natural — GET /users/1 always returns same resource, CDNs cache by URL.  
GraphQL is all POST to one endpoint with different query bodies — CDN can't cache by URL.  
Solutions:
- Persisted queries — hash the query, send GET request with hash, CDN caches by hash
- Apollo Client — normalized client-side cache by entity ID
- Redis at resolver level — cache individual resolver results
- HTTP caching headers on persisted query responses

---

### Q5: When would you choose GraphQL over REST?
**Answer:**  
Choose GraphQL when:
- Multiple clients (web, iOS, Android) need different data shapes from same API
- Rapid frontend iteration — frontend changes data needs without waiting for backend
- Highly interconnected data (social graph, e-commerce with products/orders/reviews)
- Mobile apps where bandwidth matters

Stick with REST when:
- Simple CRUD with predictable data shapes
- Public API where caching is critical
- Team unfamiliar with GraphQL complexity
- File uploads are primary use case

---

### Q6: What is a GraphQL Subscription?
**Answer:**  
Subscriptions are GraphQL's real-time feature. Client subscribes to an event, server pushes updates when data changes. Uses WebSockets under the hood. Example: chat app where new messages are pushed instantly to all subscribers. Defined in schema with `type Subscription` and resolved with pub/sub pattern — usually Redis pub/sub or a message broker.

---

### Q7: How do you handle authentication and authorization in GraphQL?
**Answer:**  
Authentication happens at HTTP layer — JWT token in Authorization header, validated in middleware before reaching GraphQL. Same as REST.  
Authorization happens inside resolvers using context object. The authenticated user is attached to context, and each resolver checks if that user has permission to access that data.  
Never expose sensitive fields in schema without resolver-level authorization checks.

---

### Q8: What are the security concerns with GraphQL?
**Answer:**  
- Introspection exposes entire API schema — disable in production
- Deeply nested queries can cause exponential DB load — add query depth limiting
- No built-in rate limiting — add query complexity scoring, limit expensive queries
- Batching attacks — use persisted queries to only allow pre-approved queries in production

---

## 🏗️ Real System Example — Instagram Multi-Client HLD

**Problem:** Instagram has Web, iOS, Android — each needs different data shapes.

```
[Web App]          [iOS App]        [Android App]
"give me full      "give me name    "give me name
profile + posts    + avatar only"   + avatar + story"
+ stories + ads"
      \                 |                /
       \                |               /
        ↓               ↓              ↓
           [GraphQL API — Single Endpoint]
                        |
           [Query Parser + Validator]
                        |
           [Resolver Execution Engine]
           /            |             \
          ↓             ↓              ↓
    [User          [Posts           [Stories
    Service]       Service]         Service]
       |               |                |
       ↓               ↓                ↓
    [User DB]      [Posts DB]      [Stories DB]
```

**Web query:**
```graphql
query {
  user(id: "123") {
    name
    avatar
    bio
    posts { title image likes }
    stories { url expiresAt }
    ads { imageUrl targetUrl }
  }
}
```

**iOS query (same backend, minimal data):**
```graphql
query {
  user(id: "123") {
    name
    avatar
  }
}
```

Same server. Same endpoint. Completely different response shapes. No separate mobile API needed.

---

## 🔥 Follow-up Questions Interviewers Ask

1. *"GraphQL has one endpoint — how do you rate limit specific operations?"*  
   → Query complexity scoring — assign cost to each field, reject queries over threshold

2. *"How would you handle real-time notifications in GraphQL?"*  
   → GraphQL Subscriptions with WebSockets + Redis pub/sub as the broker

3. *"You said caching is hard in GraphQL — how would you cache at scale?"*  
   → Persisted queries for CDN caching + Apollo normalized cache client-side + Redis at resolver level

4. *"What happens if a client sends a malicious deeply nested query?"*  
   → Query depth limiting middleware — reject queries deeper than N levels

5. *"How do you version a GraphQL API?"*  
   → GraphQL doesn't version like REST. Instead, deprecate fields with @deprecated directive, add new fields alongside old ones, never remove fields until all clients migrate.

---

## ⚠️ Common Mistakes Candidates Make

1. **Saying GraphQL is always better than REST**  
   → Wrong. REST is simpler, more cacheable, better for public APIs. GraphQL shines for complex multi-client apps.

2. **Forgetting N+1 problem**  
   → Most common GraphQL interview trap. Always mention DataLoader as the solution.

3. **Not knowing GraphQL caching is hard**  
   → This is a major trade-off. Missing it shows surface-level knowledge.

4. **Thinking GraphQL replaces the database**  
   → GraphQL is just an API layer. It still calls the same databases behind the scenes.

5. **Not mentioning security concerns**  
   → Introspection in production, deeply nested queries, no built-in rate limiting — must mention these.

6. **Forgetting Subscriptions use WebSockets**  
   → Interviewers love this connection. GraphQL isn't just request-response.

---

## 📋 Quick Revision — 5 Bullets Before Interview

- GraphQL = client decides data shape, one endpoint `/graphql`, strongly typed schema as contract
- 3 operations: Query (read), Mutation (write), Subscription (real-time via WebSockets)
- Solves over-fetching and under-fetching — major REST pain point for multi-client apps
- N+1 problem is biggest pitfall — solve with DataLoader (batch N queries into 1)
- Caching is harder than REST — use persisted queries + Apollo Client cache + Redis at resolver level

---

## 🔗 Topics That Directly Follow This

| Next Topic | Why It's Connected |
|------------|-------------------|
| REST | Direct alternative — understand when to pick each |
| gRPC | Better for internal microservices — complete the API trio |
| API Gateway | GraphQL sits behind gateway for auth + rate limiting |
| Caching | GraphQL caching strategies are a common deep-dive |
| WebSockets | GraphQL Subscriptions are built on WebSockets |
| Rate Limiting | Protecting GraphQL from expensive nested query attacks |
