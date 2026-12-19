### Problem Statement

Design a service that:

- Converts long URLs into short URLs.
- Redirects users from short URL to original URL.
- Supports billions of URLs.
- Handles high read traffic.
- Provides low latency redirects.

**Example**:

- Input: `https://www.example.com/blog/system-design/url-shortener`
- Output: `https://short.ly/aB3xYz`

### Functional Requirements

#### Core Requirements

- User submits a long URL.
- System generates a unique short URL.
- User can access original URL using short URL.

#### Additional Requirements

- Custom short URLs
  - `short.ly/myblog`
- URL expiration
- Click analytics
- User accounts

### Non-Functional Requirements

#### Availability
Redirects should always work.

**Target:**
- `99.99%` availability

#### Scalability
- Store billions of URLs.

#### Low Latency
- Redirect should happen within:
- `< 100 ms`

#### Durability
- URLs should never be lost.

### Capacity Estimation

#### Assume:
- Traffic: `100 million new URLs/day`
- Reads are much higher than writes.
- Read : Write = `100 : 1`

#### Decimal Units Reference

Used for quick estimations in interviews.

| Unit   | Bytes                   | Scientific notation |
| ------ | ----------------------- | ------------------- |
| `1 KB` | `1,000`                 | `10³`               |
| `1 MB` | `1,000,000`             | `10⁶`               |
| `1 GB` | `1,000,000,000`         | `10⁹`               |
| `1 TB` | `1,000,000,000,000`     | `10¹²`              |
| `1 PB` | `1,000,000,000,000,000` | `10¹⁵`              |

#### Indian Number System Reference

|Indian system|International system|Number|
|---|---|---|
|1 thousand|1 thousand|1,000|
|10 thousand|10 thousand|10,000|
|1 lakh|100 thousand|100,000|
|10 lakh|1 million|1,000,000|
|1 crore|10 million|10,000,000|
|10 crore|100 million|100,000,000|
|100 crore|1 billion|1,000,000,000|
|1,000 crore|10 billion|10,000,000,000|

#### **Easy order to remember**

**Indian system:**
```
Thousand → Lakh → Crore → Arab → Kharab
```


**International system:**
```
Thousand → Million → Billion → Trillion
```

### Storage

- Average URL length: `500 bytes`

When we say an average URL takes `500 bytes`, it means the stored data for one URL record is approximately `500 bytes` in memory/storage.

#### Example

**URL:**
`https://www.example.com/blog/system-design/url-shortener`

This URL contains about `58` characters.

In UTF-8 encoding, standard English characters usually take `1 byte` each, so:
- `58 characters ≈ 58 bytes`

However, in a real URL shortener database record, you don't store only the URL string.

**Example record:**

```json
{
  "id": 123456789,
  "short_code": "aB3xYz",
  "original_url": "https://www.example.com/blog/system-design/url-shortener",
  "created_at": "2026-05-31T10:00:00Z",
  "user_id": 1001
}
```

| Field                      | Bytes              |
| -------------------------- | ------------------ |
| `id`                       | `8`                |
| `short_code`               | `6-10`             |
| `original_url`             | `50-200+`          |
| `timestamps`               | `8-16`             |
| `user_id`                  | `8`                |
| `DB metadata/index overhead` | `100-300+`       |
| **Total**                  | **~200-500 bytes** |

#### Bit vs Byte

- `1 bit = 0 or 1`
- `8 bits = 1 byte`

**Example:**
- Character `'A'`
- ASCII value = `65`

Binary:
- `01000001`

- `= 8 bits`
- `= 1 byte`

The character `'A'` is typically `1 byte`, not `1 bit`.

**Character:**
- `A`

**ASCII value:**
- `65`

**Binary representation:**
- `01000001`

#### Daily and Yearly Storage

If each URL record is `500 bytes` and you store:
- `100 million URLs/day`

Then:
- `100,000,000 × 500 bytes`
- `= 50,000,000,000 bytes`
- `≈ 50 GB/day`

**Per year:**
- `≈ 18 TB/year`
Need distributed storage.

## High-Level Design

```text
                    +----------------+
                    |     Users      |
                    +--------+-------+
                             |
                             v
                    +----------------+
                    | Load Balancer  |
                    +--------+-------+
                             |
             +---------------+---------------+
             |                               |
             v                               v

    +----------------+             +----------------+
    | URL Service    |             | Redirect       |
    | (Create URL)   |             | Service        |
    +-------+--------+             +-------+--------+
            |                              |
            |                              |
            v                              v
    +----------------+             +----------------+
    | ID Generator   |             | Redis Cache    |
    | (Base62)       |             +-------+--------+
    +-------+--------+                     |
            |                              |
            |                      Cache Miss?
            |                              |
            v                              v
    +---------------------------------------------+
    |             URL Database                    |
    |---------------------------------------------|
    | short_code  |  original_url                 |
    | abc123      |  https://google.com           |
    | xyz789      |  https://amazon.com           | 
    +---------------------------------------------+
                             |
                             |
                             v
                    +----------------+
                    | Kafka / Queue  |
                    +-------+--------+
                            |
                            v
                    +------------------+
                    | Analytics service|
                    | Click Count      |
                    | Geo Stats        |
                    +------------------+
```

## API Design

The first thing after requirements is defining the APIs.

**We have two major operations:**

##### API 1: Create Short URL

**Request:**
- `POST /api/v1/shorten`

**Body:**

```json
{
  "url": "https://www.google.com/search?q=system+design"
}
```

**Response:**

```json
{
  "shortUrl": "https://short.ly/abc123"
}
```

**What happens internally?**

```text
Client
  |
  v
URL Service
  |
Validate URL
  |
Generate Short Code
  |
Store Mapping
  |
Return Short URL
```

**Example:**
- Long URL: `https://google.com/search?q=system+design`
- Generated code: `abc123`
- Stored: `abc123 -> https://google.com/search?q=system+design`

##### API 2: Redirect URL

**Request:**

- `GET /abc123`

**User enters:**

- `https://short.ly/abc123`

**Server finds:**

```text
abc123
   |
   v
https://google.com/search?q=system+design
```

**Response:**
- `302 Redirect`
- `Location: https://google.com/search?q=system+design`

Browser automatically opens Google.

#### Why 302 Redirect?

**HTTP 302 = Found (Temporary Redirect).**
It means the requested URL has temporarily moved to another URL, and the server tells your browser to go there instead.

**Example**
Suppose you visit:
`www.example.com/old-page`

The server responds:

```
HTTP/1.1 302 Found
Location: https://www.example.com/new-page
```

Your browser automatically redirects you to `/new-page`.

- `301`
    - Permanent redirect.
    - Browser caches forever.

- `302`
    - Temporary redirect.
    - Allows analytics tracking.
    - Most URL shorteners use 302.

**Reason:**
- Every click reaches your server.
- You can count clicks.

---
### Database Design

##### Basic Table
`URL_MAPPING`

| Column       | Purpose           |
| ------------ | ----------------- |
| id           | Unique numeric ID |
| short_code   | abc123            |
| original_url | Actual URL        |
| created_at   | Creation time     |
| expiry_time  | Expiration        |
| user_id      | Owner             |

**Example rows:**

| id | short_code | original_url |
| -- | ---------- | ------------ |
| 1  | abc123     | google.com   |
| 2  | xyz999     | amazon.com   |

##### Why Keep an ID?

- Because Base62 encoding needs a unique integer.

**Example:**
- `ID = 1000`
Convert:
- `1000 -> g8`

Store:
- `1000`
- `g8`
- `https://google.com`

### Short URL Generation

#### Requirement

Generate:
- `short.ly/abc123`

Must be:
- Unique
- Small
- Fast
- Scalable
#### Approach 1: Hashing

**SHA-256 and MD5 are both hashing algorithms.**

Suppose:
```
 URL
  ↓
 MD5
  ↓
7f138a09169bwgu990...
```

Take first 7 chars.
- `7f138a0`

Short URL:
- `short.ly/7f138a0`

**Problem: Collision**
- Two URLs may generate same prefix.

Example:
- `URL1 -> 7f138a0`
- `URL2 -> 7f138a0`

Now both want same short code.
- Need collision handling.
- This adds complexity.

#### Approach 2: Base62 Encoding

**Character Set**

- `a-z = 26`
- `A-Z = 26`
- `0-9 = 10`

Total = `62`

Hence Base62.

**Example**
- Database ID: `125`

Convert to Base62:
- `125 -> cb`

Short URL:
- `short.ly/cb`

#### Why Base62?

- Base62 is used in URL shorteners because it converts large numerical IDs into **shorter strings**, making URLs compact and easy to share.
- **Decimal (Base 10):** 10 symbols (0–9).
- **Base 62:** 62 symbols (0–9, A–Z, a–z).
	More symbols mean we can represent a larger number using fewer characters.

 **Let's understand with an example**
Suppose a URL shortener generates a unique ID for every URL.

| URL   | ID    |
| ----- | ----- |
| URL A | 12555 |
| URL B | 12690 |
| URL C | 12724 |

If we directly use decimal IDs:

```
short.ly/12555
short.ly/12690
short.ly/12724
```

But using Base62:
- 125 → `21`
- 126 → `22`
- 127 → `23`

So:

```
short.ly/21
short.ly/22
short.ly/23
```

##### **Why Base62 specifically?**

It uses 62 characters:
- 0–9 (10 characters)
- A–Z (26 characters)
- a–z (26 characters)
This gives us 62 possible characters for every position.

For example:
- 1 character can represent 62 different values.
- 2 characters can represent \(62^2 = 3,844\) values.
- 3 characters can represent \(62^3 = 238,328\) values.
- 6 characters can represent \(62^6 approx. 56.8\) billion values.

#### Capacity Calculation

Suppose:
- `100 Million URLs/day`

Per Year:
- `100M × 365`
≈
- `36.5 Billion URLs`

#### Base62 Capacity

Base62 means we have:
- `a-z = 26`
- `A-Z = 26`
- `0-9 = 10`

Total:
- `26 + 26 + 10 = 62`

possible characters for each position.
- Suppose code length is 1.
  - Number of possibilities: `62`
- Suppose code length is 2.
  - Number of possibilities: `62² = 3,844`

Length = `7`

Possible combinations:
- `62^7`

Let's calculate:
- `62^7 = 3,521,614,606,208`
≈
- `3.5 Trillion URLs`

Enough for years.

#### Redirect Flow

Reads are much more frequent than writes.

**Example:**
- You create: `short.ly/abc123`
- This is 1 write.
- Now imagine you share it on social media and 1 million people click it.
- `1 write`
- `1,000,000 reads`

If every click goes to the database:

```text
User
  ↓
Database
```

the database gets overloaded.

So we add a cache (Redis).

#### Without Cache

Suppose:
- `abc123 -> https://google.com`
stored in DB.

User clicks:
- `short.ly/abc123`

Flow:

```text
User
 ↓
Redirect Service
 ↓
Database
 ↓
Get URL
 ↓
302 Redirect
```

Every click hits DB.

#### With Cache

Store in Redis:
- Key: `abc123`
- Value: `https://google.com`

Now flow becomes:

```text
User
 ↓
Redirect Service
 ↓
Redis
Cache Hit
```

Redis finds:
- `abc123 -> google.com`

Immediately return:
- `302 Redirect`

No DB call.

#### Cache Miss

Redis doesn't have it.

```text
User
 ↓
Redirect Service
 ↓
Redis (miss)
 ↓
Database
 ↓
Get URL
 ↓
Save in Redis
 ↓
Return Redirect
```

Future requests become cache hits.

This is the essence of Point 10.

#### Why Redis?
- Redis stores data in RAM.

RAM access:
- Microseconds

Database:
- Milliseconds

Much faster.

### Database Choice ? SQL or NoSQL?

#### **1. SQL vs NoSQL**

|SQL|NoSQL|
|---|---|
|Relational database|Non-relational database|
|Tables, rows, columns|Documents, key-value, graphs, etc.|
|Fixed or predefined schema|Flexible schema|
|Supports joins|Usually avoids complex joins|
|Strong relational capabilities|Designed for different data access patterns|
|Examples: MySQL, PostgreSQL|Examples: MongoDB, Cassandra, DynamoDB|

#### **2. Why might a URL shortener use NoSQL?**

Imagine millions or billions of shortened URLs are generated.

A URL shortener mainly needs to perform two operations:
1. **Write:** Store short ID → original URL.
2. **Read:** Given a short ID, retrieve the original URL.
    
Example database record:

```
{
  "shortId": "aB12x",
  "originalUrl": "https://example.com/very/long/url",
  "createdAt": "2026-12-19"
}
```

When someone visits:

```
short.ly/aB12x
```

The application looks up `aB12x` and retrieves the original URL.

NoSQL databases such as DynamoDB or Cassandra can be useful because:
- They support efficient key-based lookups.
- They can scale horizontally across multiple machines.
- They can handle large volumes of reads and writes.
- They work well when the access pattern is simple: lookup by short ID.
    
#### **3. When should we use SQL?**

Use SQL when your application has structured data and relationships between entities.

Examples:
- Banking applications
- E-commerce orders and payments
- Employee management systems
- Inventory management
    
**Why SQL?**
Suppose an e-commerce application has:
- Users table
- Orders table
- Products table
- Payments table
    
These tables are related. SQL makes it easy to maintain relationships, use joins, and perform transactions.

For example, when a payment happens, you may need to update the payment record and order status together. SQL databases support ACID transactions for this.

#### **4. When should we use NoSQL?**

Use NoSQL when your data model and access patterns benefit from flexible structures or distributed scaling.

Examples:
- URL shorteners
- Caching systems
- Real-time analytics
- IoT applications
- Large-scale event logging

### Why scaling in sql is difficult ?

SQL scaling is considered more difficult mainly because **relational databases have relationships, joins, and transaction requirements that make distributing data across multiple machines more complex.**

Let's understand with an example.

 **1. Vertical scaling (easy initially)**
Suppose you have a MySQL database running on one server.

As users increase, you can upgrade the server:
- More RAM
- More CPU
- More storage
This is called vertical scaling.

**Problem:** A single machine has hardware limits, and upgrading becomes increasingly expensive.

**2. Horizontal scaling (more difficult)**

Horizontal scaling means adding more servers instead of upgrading one server.

Now some challenges arise:

**1. Joins become difficult**
Suppose Users are stored on Server 1 and Orders on Server 2.
If you need to join Users and Orders, data may need to travel between servers.

**2. Transactions become difficult**
Suppose one transaction updates data on two different servers.
You need to ensure both updates succeed or are rolled back appropriately.

**3. Data consistency becomes difficult**
When data is distributed or replicated across servers, keeping all copies consistent requires additional coordination.

 **3. Why is NoSQL often easier to scale horizontally?**
 
Many NoSQL databases are designed with distributed storage and partitioning in mind.

For example, a URL shortener:

```
shortId → originalURL
```

You can partition records based on the short ID.
- Server 1 → IDs starting with certain hash ranges
- Server 2 → Other hash ranges
- Server 3 → Remaining hash ranges
A lookup can be routed to the appropriate server.

This avoids many complex cross-server joins.

