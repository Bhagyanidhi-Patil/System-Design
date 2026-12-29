### What is Caching?

Caching means:
Storing frequently used data in a fast storage layer so it can be accessed quickly without going to the main database every time.

Example:
Instead of asking the database again and again, we store result in cache.

---
### Why caching is used?

- Faster response time  
- Reduces database load  
- Improves scalability  
- Reduces cost  

---

### Main Caching Strategies

#### 1️⃣ Cache-Aside (Lazy Loading) (Most common)

Application checks the cache first. If data is unavailable, it fetches from the database and populates the cache.

**How it works:**
- App first checks cache  
- If data is not there → go to DB  
- Store result in cache  
- Next time → serve from cache  

**Flow:**
`Client → Cache → (miss) → Database → Cache → Client  

👍 **Pros**  
- Simple  
- Only needed data is cached  
- Reduces database load.

👎**Cons**
- First request is slower. 
- Cache and database can become inconsistent.

---
#### 2️⃣ Write-Through Cache

Whenever an application writes data, both cache and database are updated synchronously.
**How it works:**
- Every write goes to *cache AND database* at the same time  

**Flow:**
Client → Cache → DB (both updated)  

👍 **Pros**  
- Cache stays consistent with database after successful writes.
- Reads are generally faster after data is cached.

👎 **Cons ** 
- Write latency increases.
- Every write goes through the cache.

---
#### 3️⃣ Write-Back (Write-Behind) Cache

Application writes to cache first. Cache asynchronously writes changes to the database.
**How it works:**
- Write only to cache first  
- DB is updated later asynchronously  

**Flow:**
Client → Cache → (later) DB  

👍 **Pros**  
- Very fast writes. 
- Database writes can be batched.

👎 **Cons**  
- Data loss risk if cached writes are not persisted and the cache fails.
- More complicated consistency handling. 

---
#### 4️⃣ Write-Around Cache

Application writes directly to the database. Cache is updated only when the data is subsequently read.
**How it works:**
- Write directly to DB  
- Cache is not updated immediately  
- Cache updates only on read  

**Flow:**
Write → DB only  
Read → Cache (miss → DB → cache)  

👍 **Pros**  
- Avoids caching data that is rarely read.
- Reduces cache pollution. 

👎 **Cons**  
- First read after a write causes a cache miss.

---
#### **5. Read-Through Cache**

Application always reads from the cache.
If data is missing, the cache itself fetches it from the database.


---

## **Cache eviction strategies**

**When cache memory is full, which entry should be removed?**

These are especially important for coding interviews.

#### **1. LRU – Least Recently Used**

Remove the item that has not been accessed for the longest time.

Example: 
Cache capacity = 3.
Access A, B, C, A, D. 
Evict B.

**Implementation:** HashMap + Doubly Linked List.


#### **2. LFU – Least Frequently Used**

Remove the item with the lowest access frequency.

**Implementation:** HashMap + Frequency Map + Doubly Linked Lists.


#### **3. FIFO – First In First Out**

Remove the item that entered the cache first.

**Implementation:** Queue.


#### **4. Random Replacement**

Randomly remove an entry when cache is full.

**Implementation:** Array + random index.


#### **5. TTL – Time To Live**

Remove or expire entries after a configured duration.

Example: Cache an OTP for 5 minutes.