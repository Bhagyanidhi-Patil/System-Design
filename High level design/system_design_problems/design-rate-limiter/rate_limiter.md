### Problem Statement

A rate limiter controls how many requests a user/client can make within a specific time period.

**Examples:**
- A user can send 100 API requests per minute
- A client can make 1000 requests per hour
- Login attempts limited to 5 per minute

If the limit is exceeded:
- Reject request (429 Too Many Requests)
- Delay request
- Queue request


When an interviewer asks you to **Design a Rate Limiter**, they generally expect you to design two major things:
1. **Rate Limiting Logic:** Choose and implement an algorithm such as Token Bucket, Leaky Bucket, or Sliding Window.
    
2. **Storage Layer:** Decide where and how to store request counts, timestamps, tokens, etc. Redis is a common choice.

### Why Do We Need Rate Limiting?

#### Protect Servers

Prevent overload from excessive traffic.

#### Prevent Abuse

Stop bots, brute-force attacks, API misuse.

#### Fair Resource Usage

Prevent one user from consuming all resources.

#### Cost Control

Reduce infrastructure costs, Reduces unnecessary backend work by rejecting excess traffic early.

**Example:**

**Without rate limiting:**

User A → 1,000,000 requests
Server crashes

**With rate limiting:**

Allowed = 100 requests/minute
Excess requests rejected

### Functional Requirements
- Allow requests within limit
- Reject requests beyond limit
- Support different users
- Support configurable limits

**Example:**
User A → 100 req/min
User B → 1000 req/min

##### Nice to Have
- Distributed deployment
- Low latency
- High availability
- Analytics

### Non-Functional Requirements

##### High Performance

Rate limit check should be very fast.

Target: < 1 ms

##### Scalable
Millions of users.

##### Fault Tolerant
Failure of one node shouldn't disable rate limiting.

##### Consistent
Avoid allowing excess requests.

### High-Level Design

```
                +------------+
Client -------> | API Gateway |
                +------------+
                       |
                       v
                +------------+
                | RateLimiter|
                +------------+
                       |
           Allowed?    |
          Yes / No     |
             |         |
             v         v
      Backend API   Reject 429
```

Flow:
- Request arrives
- Rate limiter checks count
- If under limit → allow
- Else → reject

## Key Design Decision

**Where should Rate Limiter be placed?**

meaning, **Where should we implement the rate-limiting logic?**

**OPTION 1 : Client-side Rate Limiting**

Here, rate-limiting logic is implemented inside the client application itself (browser/mobile app).

For example, imagine you have a mobile application.

How it works:
1. User clicks Login.
2. Client checks its local request counter.
3. If fewer than 5 requests have been made, it sends the request to the backend.
4. If the limit is reached, it blocks the request on the client itself.
    
**Important:** The request never reaches the server when the client blocks it.

Problem: A user can bypass this restriction by modifying the application or directly calling the API using Postman or another HTTP client.

So client-side rate limiting is not reliable for security.


**Option 2: Server-Side Rate Limiter**

Here, rate-limiting logic is implemented inside your backend application (backend application runs on server so we say server side).

**The request reaches the server first, and then the rate limiter checks whether it should be processed.**

How it works:

1. Client sends a request.
2. Request reaches your backend server.
3. Rate limiter middleware executes before business logic.
4. Middleware checks Redis for the user's request count.
5. If the user is within the limit, the request moves to business logic.
6. Otherwise, the server returns HTTP 429.

For example:

```
Client
  |
  v
Backend Server
  |
  v
Rate Limiter Middleware
  |
  |---- Redis: Check user count
  |
  |---- Allowed? 
           |
       Yes | No
           |  \
           v   v
      Business  HTTP 429
       Logic    Rejected
```

**Why use this?**
Suppose you have 3 backend services:
- User Service
- Payment Service
- Order Service
    
You can implement rate-limiting middleware inside each service.

**For example:**
- Payment Service: 5 payment requests per minute.
- User Service: 100 profile requests per minute.
- Order Service: 20 order requests per minute.
    
This is useful when different services need different rate-limiting rules.

**It has one drawback 

Suppose your backend server can comfortably handle 1,000 requests per second.
During sale or high season you get 10000 request per second. 

The problem is that all 10,000 requests have already reached your backend server.

Even though 9,000 requests will be rejected, the server still spends resources on:
- Receiving network connections.
- Parsing HTTP requests and headers.
- Running rate-limiter middleware.
- Communicating with Redis, if used.
If too many requests arrive, the server itself might become overloaded before it can reject them.


 **Option 3: API Gateway Rate Limiter (Industry Standard)**
 
An API Gateway is the entry point for requests coming from clients.

```
Client
   |
   v
API Gateway
   |
Rate Limiter
   |
Backend Services
```

**How it works**
The gateway sits in front of all backend services.
Requests are checked before reaching your backend application (server).

```
Request
   |
Gateway
   |
Rate Limit Check
   |
Allowed? ---- No --> 429
   |
  Yes
   |
Backend
```

How it works:
1. Client sends a request.
2. Request reaches API Gateway.
3. API Gateway invokes its rate-limiting logic.
4. Rate limiter checks Redis.
5. If allowed, Gateway forwards the request to the appropriate backend service.
6. If rejected, Gateway directly returns HTTP 429.


#### What Large Companies Usually Do

Companies such as Netflix, Uber, and Stripe typically use multiple layers:

```
Client
   |
Client-side limiter
   |
CDN / Edge
   |
API Gateway Rate Limiter
   |
Backend Rate Limiter
   |
Service
```

This is called defense in depth.

### Core Algorithms

In real-world production systems, **Token Bucket is one of the most commonly used rate-limiting algorithms.** Sliding Window Counter is also popular.

##### **1. Fixed Window Counter**

**Allow 5 requests per minute.**
The algorithm divides time into fixed windows.

Example:

|Time|Requests allowed|
|---|---|
|10:00–10:01|5|
|10:01–10:02|5|
|10:02–10:03|5|

How it works:
1. Start a counter at 0.
2. Every request increases the counter.
3. If counter is less than or equal to 5, allow it.
4. If counter exceeds 5, reject it.
5. When the next minute starts, reset the counter.

**Problem:** At the boundary, a user can make 5 requests at 10:00:59 and another 5 at 10:01:00.

That's 10 requests almost instantly!

##### **2. Sliding Window Log**

This algorithm remembers the exact time of every request.
Example: Allow 5 requests in any 60-second period.

How it works:
1. Store the timestamp of each request.
2. When a new request comes, remove timestamps older than 60 seconds.
3. Count the remaining timestamps.
4. If fewer than 5 exist, allow the request.
5. Otherwise, reject it.

**Advantage:** Very accurate.

**Disadvantage:** Uses more memory because it stores timestamps.

##### **3. Sliding Window Counter**

This is an improved version of Fixed Window Counter.

Instead of tracking every request timestamp, it combines:
- Previous window's request count.
- Current window's request count.
- How much of the previous window overlaps the current rolling period.

It calculates an approximate request count for the last 60 seconds.

Suppose an API has this rule:

**A user can make only 10 requests in any 1-minute period.**

Imagine requests coming in:
- 10:00–10:01 → 8 requests
- 10:01–10:02 → 6 requests

Now it's 10:01:30, and a new request arrives.

We need to know how many requests happened in the last 60 seconds (10:00:30 to 10:01:30).

But we don't store every request timestamp. Instead, we use a clever calculation.

**Advantage:** More accurate than Fixed Window and uses less memory than Sliding Window Log.

##### **4. Token Bucket Algorithm**

Imagine a bucket containing tokens.

Rules:
- Bucket can hold maximum 10 tokens.
- Every second, 2 new tokens are added.
- Each API request consumes 1 token.
    
How it works:
1. A request arrives.
2. Check whether a token is available.
3. If available, consume one token and allow the request.
4. If no token is available, reject the request.
5. Tokens continuously refill over time.
    
**Example:**

If the bucket has 10 tokens, a user can make 10 requests immediately.

After that, they get 2 new requests per second.

**Advantage:** Allows sudden bursts of requests while controlling average traffic.

##### **5. Leaky Bucket Algorithm**

Imagine you have a server that can process **2 requests per second**.

But suddenly, a user sends 10 requests.

What happens?

Instead of processing all 10 requests immediately:
1. Put incoming requests into a queue (bucket).
2. Process only 2 requests every second.
3. Keep the remaining requests waiting in the queue.
4. If the queue becomes full, reject new requests.

Suppose:
- Bucket capacity = 5 requests.
- Processing speed = 2 requests per second.
- Incoming requests = 8.

Initially, 8 requests arrive.

|Step|Queue size|Action|
|---|---|---|
|Requests arrive|5|5 accepted, 3 rejected|
|After 1 second|3|Process 2|
|After 2 seconds|1|Process 2|
|After 3 seconds|0|Process 1|

**Notice something important:**
Even though 5 requests arrived together, the server processed them slowly and steadily.

### Flow chart for rate limiter 

The rate-limiting logic runs inside the API Gateway. Depending on whether we apply rate limits per user, per API, or per IP address, we need to maintain/store request counts per user or per IP in the database . We store these counters in Redis so that all API Gateway instances can access and update the same data.


```
                    Clients
                       |
                       v
                 Load Balancer
                       |
        +--------------+--------------+
        |                             |
        v                             v
    Gateway 1                    Gateway 2
        |                             |
        v                             v
     RL-1                          RL-2
        |                             |
        +------------+----------------+
                     |
                     v
              Redis Cluster
          +--------+--------+
          |        |        |
          v        v        v
      Shard1   Shard2   Shard3

                     |
                     v
                Backend APIs
```

 **1. RL-1 and RL-2 (Rate Limiter)**

RL-1 and RL-2 are the rate-limiting logic running inside different API Gateways.

Their job is to decide:
- Should this request be allowed?
- Has this user exceeded the request limit?
    
For example:
- RL-1 receives a request from User A.
- RL-2 receives another request from User A.
Both need to check User A's request count.

**RL-1 and RL-2 execute the same rate-limiting logic but run independently.**

**2. Redis Cluster**

Redis Cluster is a collection of Redis servers working together.

Its job is to:
- Store rate-limit counters.
- Distribute data across servers.
- Provide scalability.
- Support availability through replication and failover.

Think of it as a group of Redis servers working as one logical database.

 **3. Redis Shards**

A shard is an individual partition of the data inside the Redis Cluster.

Imagine you have 3 shards:

Instead of storing all user counters on one Redis server, data is distributed across multiple shards.

For example:

```
User A → Shard 1
User B → Shard 2
User C → Shard 3
```

Redis Cluster uses hash slots to decide which shard owns a particular key.


#### Database Design

**A Rate Limiter is an algorithm/feature, whereas Redis is a tool (database) that can help implement it.**
You can implement rate limiting using Redis.

**Redis is a separate server/service that your application servers communicate with. Rate limiter is the logic implemented using Redis.**


#### **Why do we use Redis for Rate Limiting?**

Imagine you have an application running on 3 servers.

Suppose the user is allowed 10 API requests per minute.

The problem:
- Request 1 goes to Server 1.
- Request 2 goes to Server 2.
- Request 3 goes to Server 3.
    
If each server maintains its own counter, each might allow 10 requests.
That means the user could make 30 requests instead of 10!

**Solution: Use Redis as a shared counter.**
All 3 servers access the same Redis counter.

**Why Redis?**

Redis is:
- In-memory (very fast). Redis is fast mainly because **it stores and processes most data in memory (RAM) instead of reading from disk like traditional databases.**
- Supports millions of operations/sec
- Atomic operations
- TTL support
- Easy clustering

A rate limit check usually becomes:
INCR user A

Redis automatically increments the value.

##### Race Condition Problem

**Scenario:**
- Current count: **99**
- Limit: **100**
- Two requests arrive simultaneously

**Without Atomicity:**

| Operation | RL1 | RL2 |
|-----------|-----|-----|
| Read | 99 | 99 |
| Write | 100 | 100 |

**Result:**
- Both requests are allowed
- Actual total: **101 requests happened**
- ❌ Limit violated!

#### How Redis Solves It

**Redis supports atomic operations.** This is one of the main reasons Redis is popular for implementing rate limiters.
Redis executes commands **sequentially** (atomic operations).

**Command:** `INCR userA`

- **Request 1:** 99 → 100 ✓ (allowed)
- **Request 2:** 100 → 101 ✓ (rejected, exceeds limit)

Result:
- RL2 sees: `101 > 100`
- Request rejected
- ✅ Only one request crosses the boundary

#### Is Redis a Bottleneck?

**Single Redis becomes a bottleneck:**

```
RL1
RL2
RL3
RL4
  |
Redis (overloaded)
```

⚠️**Problems:**
- Eventually Redis becomes overloaded
- Single point of failure
- Scaling bottleneck

**Solution: Redis Cluster**

```
          Redis Cluster
    +---------+---------+
    |                   |
  Shard1             Shard2
    |                   |
  user1,user2       user3,user4
```

**Sharding Strategy:**
- Use: `hash(userId) % N`
- Example:
  - `user123` → Shard1
  - `user456` → Shard2
- ✅ Load gets distributed

### Distributed Rate Limiter

#### Single Rate Limiter Server

Suppose we have only one rate limiter server.

```
Client
   |
   v
Rate Limiter
   |
Backend
```

Limit:

`User A → 100 requests/minute`

The rate limiter maintains:

User A = 75

Every request goes through the same server, so counting is easy.

### Why Doesn't This Scale?

**Scenario:**
- 10 million users
- 100,000 requests/sec
- One rate limiter server cannot handle all traffic

**Multiple Rate Limiters with Local Counters:**

```
        Load Balancer
             |
      +------+------+
      |             |
     RL1           RL2
```

**Problem: Inconsistent Counters**

User A sends 110 requests:
- 55 requests → RL1
- 55 requests → RL2

| Server | Local Count | Check | Decision |
|--------|-------------|-------|----------|
| RL1 | 55 | 55 < 100 | ✓ Allow |
| RL2 | 55 | 55 < 100 | ✓ Allow |

**Actual Result:**
- Total requests: 55 + 55 = **110**
- Limit: **100**
- ❌ **Rate limit is broken!**

### Centralized Redis Solution

**Architecture: Single Source of Truth**

RL1 and RL2 mean **Rate Limiter instances (Rate Limiter 1 and Rate Limiter 2).**

```
        Load Balancer
             |
      +------+------+
      |             |
     RL1           RL2
      \             /
       \           /
        +---+---+
        |  Redis|
        +-------+
```

Imagine 2 application servers:
- **RL1:** Rate limiter running on Application Server 1.
- **RL2:** Rate limiter running on Application Server 2.
- **Redis:** Shared storage for request counters.


**Request Flow:**

**Request 1 hits RL1:**
- User A current count in Redis: `90`
- RL1 increments: `90 → 91`
- Check: `91 < 100` ✓ Allow

**Request 2 hits RL2:**
- UserA current count in Redis: `91`
- RL2 increments: `91 → 92`
- Check: `92 < 100` ✓ Allow

**Key Advantage:**
- ✅ RL1 and RL2 share the **same count**
- ✅ Single source of truth (Redis)
- ✅ Consistent regardless of which server receives the request

**Remember:**
- RL1 and RL2 = Rate limiter logic on different application servers.
- Redis = Shared counter storage.
- Load Balancer = Distributes incoming requests.
This is called **Distributed Rate Limiting**.


### API Design

##### Successful Request

**Request:**
```
GET /api/orders
```

**Response:**
```json
{
  "allowed": true
}
```

##### Rate Limit Exceeded

**Response Status:** `429 Too Many Requests`

```json
{
  "error": "Rate limit exceeded"
}
```

**Response Headers:**
```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 12
Retry-After: 45
```

#### Scaling to Millions of Users

**Architecture:**

```
    Load Balancer
        |
  Rate Limiter Nodes
        |
   Redis Cluster
  +---+---+---+
  |   |   |   |
 Sh1 Sh2 Sh3 Sh4
```

**Sharding Strategy:**
- `user1` → Shard1
- `user2` → Shard2
- Sharding by: `hash(userId) % N`

#### Handling Redis Failure

**Problem:** Redis goes down

**Options:**

 Fail Open
- **Strategy:** Allow traffic
- **Trade-off:**
  - ✅ Availability: **HIGH**
  - ❌ Security: **LOW**

 Fail Closed
- **Strategy:** Block traffic
- **Trade-off:**
  - ❌ Availability: **LOW**
  - ✅ Security: **HIGH**

---
