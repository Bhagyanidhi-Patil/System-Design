# CDN - (Content Delivery Network)

A CDN is a globally distributed network of servers that delivers content to users from the nearest location instead of the main server.

It helps websites/apps become:
- faster
- more scalable
- more reliable

Instead of sending request every time to the one place (the main server), a CDN puts copies of your website's stuff (like images, videos, and code) on many computers around the world.  
So when someone visits, they get the content from the closest computer — which makes it load faster.

---

### Simple Analogy

Imagine:
- Your main server is in the US
- A user opens your app from India

##### Without CDN

```text
India User → US Server → Response
```

This is slow because data travels very far.

##### With CDN

```text
India User → India CDN Edge Server → Response
```

Much faster.

---

### What Does CDN Store?

Usually:
- images
- videos
- CSS
- JavaScript
- PDFs
- static assets

Modern CDNs can also cache:
- API responses
- HTML pages
- dynamic content

---

### How CDN Works

There are three important components:
1. **Origin Server:** Your actual application server where original content is stored.
2. **Edge Server:** CDN server geographically closer to the user.
3. **Cache:** Stores copies of frequently requested content.

**A CDN has its own cache at its edge locations (PoPs) - Points of Presence.**

Some CDNs use:
- **Edge PoP:** Closest to the user.
- **Regional cache / parent cache:** Shared cache serving multiple edge locations.
- **Origin shield:** An additional cache layer protecting the origin from too many requests.
- **Origin server:** The original source of content.

#### **Request flow**

**Imagine:**
- User is in Bengaluru.
- Nearest CDN edge server is in Bengaluru.
- Regional CDN cache is in Mumbai.
- Origin server is in the USA.

**Scenario 1: Cache Hit**

1. User requests image.jpg.
2. Bengaluru CDN checks its local cache.
3. Image is available.
4. CDN returns the image.

No origin request needed

**Scenario 2: Cache Miss**

There are two common architectures.

***Architecture A: Direct origin fetch**

```
User (Bengaluru)
       |
       v
CDN Edge (Bengaluru)
       |
       | Cache MISS
       v
Origin Server (USA)
       |
       v
CDN Edge caches response
       |
       v
User
```


***Architecture B: Hierarchical CDN caching**

```
User (Bengaluru)
       |
       v
CDN Edge (Bengaluru)
       |
       | Cache MISS
       v
Regional CDN Cache (Mumbai)
       |
       | Cache MISS
       v
Origin Server (USA)
       |
       v
Regional Cache
       |
       v
Edge Cache
       |
       v
User
```


In Architecture B, the regional cache is checked before reaching the origin.

---
### Architecture

```text
                 +------------------+
                 |   User / Client  |
                 +------------------+
                          |
                          v
                 +------------------+
                 |   DNS Resolution |
                 +------------------+
                          |
                          v
                 +------------------+
                 |  CDN Edge Server |
                 |   (Local Cache)  |
                 +------------------+
                          |
                          v
                 +------------------+
                 |   Cache Hit ?    |
                 +------------------+
                    /          \
                  YES           NO
                   |             |
                   v             v
            +-------------+  +------------------+
            | Return Data |  |  Regional Cache  |
            | to User     |  +------------------+
            +-------------+          |
                   |                 v
                   |         +------------------+
                   |         |   Cache Hit ?    |
                   |         +------------------+
                   |            /         \
                   |          YES          NO
                   |           |            |
                   |           v            v
                   |    +-------------+  +------------------+
                   |    | Return Data |  |  Origin Shield    |
                   |    +-------------+  +------------------+
                   |                         |
                   |                         v
                   |                  +------------------+
                   |                  |   Cache Hit ?    |
                   |                  +------------------+
                   |                    /          \
                   |                  YES           NO
                   |                   |             |
                   |                   v             v
                   |             +-----------+  +----------------+
                   |             | Return    |  | Origin Server  |
                   |             | Data      |  +----------------+
                   |             +-----------+          |
                   |                                    v
                   |                             Fetch Original
                   |                                Content
                   |                                    |
                   |                                    v
                   |                             Cache at Origin
                   |                                Shield
                   |                                    |
                   |                                    v
                   |                             Regional Cache
                   |                                    |
                   |                                    v
                   |                               Edge Cache
                   |                                    |
                   +------------------------------------+
                                    |
                                    v
                              Return to User
```
              
              


---
### Common CDN Providers

Popular companies:

- Cloudflare
- Akamai Technologies
- Amazon Web Services
- Fastly
- Google Cloud

---
### Example in Real Life

When you open:
- Netflix
- YouTube
- Instagram

The videos/images are usually delivered from nearby CDN servers instead of one central server.

That’s why content loads quickly worldwide.

---

### Is CDN Replica of Application Server?

A CDN is not a replica of the application server.

> A CDN stores cached copies of static or frequently accessed content (HTML, CSS, JS, images, videos, cached API responses) closer to users. The content may originate from the application server, but the CDN is not a full replica of the application server because it does not contain the complete business logic or application processing capabilities.

---
### What Application Server Does

Application server handles:
- business logic
- authentication
- payments
- DB queries
- API processing

Example:

```js
login()
checkout()
createOrder()
```

Examples:
- Node.js server
- Spring Boot app
- Django backend

---
### What CDN Does

CDN mainly serves:
- cached images
- videos
- JS/CSS
- static files
- few dynamic contents 
- cached API responses
It tries to avoid hitting the app server repeatedly.

---

### How CDNs Handle Freshness

A CDN handles **freshness** by deciding how long cached content can be served without checking the origin server again.
There are several mechanisms.

#### 1. TTL (Time To Live)

Most common.

Example:

```text
Cache this image for 5 minutes
```

After 5 minutes:
- CDN discards old copy
- fetches latest from origin

---
#### 2. Cache Invalidation / Purge

When data changes:
you tell CDN:

```text
Delete old cached version
```

Then next request fetches latest version.

Used heavily in:
- e-commerce
- news websites
- social media

---
#### 3. Versioned Assets

Very common trick.

Instead of:

```text
logo.png
```

Use:

```text
logo_v2.png
```

or:

```text
app.js?v=123
```

New filename = CDN treats it as new content.

---
#### 4. Revalidation

CDN asks:

```text
“Has this file changed?”
```

Origin responds:

- yes → send new version
- no → keep cached version

Using:

- ETag
- Last-Modified headers

---

### What is Replica Then?

A replica usually means: Another copy of the SAME system/service

Example:

```text
App Server 1
App Server 2
App Server 3
```

These are replicas of the application server.

Or:

```text
Primary DB
Read Replica DB
```
c
Replica means:
same functionality duplicated.