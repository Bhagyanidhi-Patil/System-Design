#### What is dropbox?

**Dropbox** is an online cloud storage service that lets you **save, store, access, and share files over the internet.**

Think of it as an online folder where you can keep your files instead of storing everything only on your computer or mobile phone.

#### Problem Statement

Design a cloud file storage system similar to Google Drive or Dropbox where users can:

- Upload files from their devices.
- Download files from anywhere.
- Organize files into folders.
- Synchronize changes across multiple devices.
- Share files and folders with other users.
- Maintain file version history.
- Recover accidentally deleted files.

#### Functional Requirements

1. User authentication.
2. File and folder management.
3. File upload and download.
4. Large-file and multipart uploads.
5. Cross-device synchronization.
6. File sharing and permissions.
7. File versioning.
8. File deletion and recovery.

**Out of scope:**
- Real-time collaborative document editing.
- Office document rendering.
- Advanced AI-powered search.
- Video streaming.
- Billing and subscription management.

#### Non-Functional Requirements

- Highly Available
- Highly Scalable
- Durable Storage
- Low upload/download latency
- Strong metadata consistency
- Eventual consistency for file sync
- Fault tolerant
- Secure


#### **Important design decision**

Dropbox is primarily a storage and synchronization system.

We need to distinguish two types of data:
1. **Metadata:** File name, owner, size, parent folder, version, permissions, etc.
2. **File content:** Actual binary data such as PDFs, images, videos, and documents.
    
We should not store large binary files directly inside our relational database.
Instead:
- Metadata goes into a database.
- File content goes into distributed object storage.

#### Capacity Estimation

**Assumptions**
- 100 Million Users
- 20 Million Daily Active Users
- Average storage per user : 50 GB

**Total Storage**

```
100M × 50 GB = 5000 PB = 5 EB
```

**Write throughput - Daily Uploads**

```
Daily active users = 20 million
Average upload per active user = 100 MB/day
  
20M users × 100 MB/day = 2 PB/day
```

**Read throughput - Downloads**

```
Daily active users = 20 million
Average download per active user = 200 MB/day

20M users X 200 MB/day = 4PB/day
```


**Note:** Clearly we cannot store files in SQL. We need distributed object storage.

---
#### Why Not SQL Databases?

**What SQL is Good For**

A SQL database (like MySQL or PostgreSQL) is designed to store **structured data (table rows and cols)**, such as:
- User information
- File names
- Folder hierarchy
- Permissions
- Upload timestamps

 **Example: Metadata Table

| User ID | File Name | Size | Created At |
|---------|-----------|------|-----------|
| 101 | photo.jpg | 5 MB | 10:30 AM |
| 102 | report.pdf | 20 MB | 11:15 AM |

This kind of information is **small and easy** for SQL databases to manage.

---
#### The Problem: Storing Actual Files in SQL

**What happens if we store actual files in the database?**

**Scenario:** A user uploads a 2 GB video.

**If we store it in SQL database:**
- ❌ Database becomes extremely large
- ❌ Reading and writing large files becomes much slower
- ❌ Backups take a very long time
- ❌ Replication between servers becomes expensive
- ❌ Database performance degrades for normal queries (login, listing files)

**At scale (100M users × 50 GB each):**
```
100M × 50 GB = 5 EB (Exabytes)
```

That's an **enormous amount of binary data**. 
SQL databases are simply **not optimized** to store petabytes or exabytes of large files.

---
#### The Better Approach: Separation of Concerns

>**Store metadata in SQL, files in object storage.**

##### How It Works

Instead of storing the file itself, **SQL stores only metadata**:

| File ID | User ID | File Name | Storage URL        |
| ------- | ------- | --------- | ------------------ |
| 501     | 101     | photo.jpg | s3://bucket/abc123 |
|         |         |           |                    |

The **actual file** is stored in a **distributed object storage system** such as:
- Amazon S3
- Google Cloud Storage
- Azure Blob Storage

#### Why Object Storage is Better

Object storage is **built specifically for storing huge files** and provides:

✅ **Virtually unlimited storage** (petabytes/exabytes)  
✅ **High durability** (multiple copies of each file)  
✅ **Easy horizontal scaling** (add more storage servers)  
✅ **Fast retrieval** of large files  
✅ **Lower cost** compared to databases  

---
**NOTE** = In systems like Google Drive or Dropbox, the actual file is typically stored in **distributed object storage**, not in a traditional **NoSQL database**.
```
          Upload File
               │
               ▼
         API Server
          /       \
         /         \
        ▼           ▼
 SQL Database   Object Storage
 (Metadata)     (Actual File)
```

#### Where does NoSQL fit?

- NoSQL databases are **not usually used to store the file itself**. Instead, they may store metadata that needs to scale horizontally.

#### When should we use SQL?
A SQL database (like MySQL or PostgreSQL) is designed to store **structured data (table rows and cols)**

Use SQL if:
- Relationships are important (users, folders, sharing, permissions)
- ACID transactions are required
- You need joins and complex queries

**Example:**
- Banking system
- E-commerce orders
- User authentication

#### When should we use NoSQL?
NoSQL database doesn't store in rows and cols, **mongo DB**stores as documents, **Redis** in key-value database , **Cassandra** in wide - column db. 

Use NoSQL if:
- You need to scale horizontally to many servers
- You have a massive number of reads/writes
- Your schema changes frequently
- You don't need complex joins

**Examples:**
- Social media posts
- User activity logs
- Session storage
- File metadata at very large scale

---
### High-Level Architecture

```
                         +----------------------+
                         |        CLIENT        |
                         |  Web / Mobile/Desktop|
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |    LOAD BALANCER     |
                         +----------+-----------+
                                    |
                                    v
                         +----------------------+
                         |      API GATEWAY     |
                         | Routing / Rate Limit |
                         +----------+-----------+
                                    |
              +---------------------+---------------------+
              |                     |                     |
              v                     v                     v
       +-------------+      +---------------+      +---------------+
       | AUTH SERVICE|      | METADATA      |      | UPLOAD /      |
       | Login / JWT |      | SERVICE       |      | DOWNLOAD      |
       +-------------+      +-------+-------+      | SERVICE       |
                                   |               +-------+-------+
                                   v                      |
                            +-------------+               v
                            | METADATA DB |        +--------------+
                            | SQL / NoSQL |        | CHUNK SERVICE|
                            +-------------+        | Split / Merge|
                                                   +------+-------+
                                                          |
                                                          v
                                                   +--------------+
                                                   | OBJECT       |
                                                   | STORAGE      |
                                                   | File Chunks  |
                                                   +------+-------+
                                                          |
                                                          v
                                                   +--------------+
                                                   | CDN          |
                                                   | Fast Download|
                                                   +--------------+


       +------------------+    +------------------------+
       |   SYNC SERVICE   |    | NOTIFICATION SERVICE   |
       | Device Sync      |    | Push Notifications     |
       +--------+---------+    +-----------+------------+
                |                          |
                +------------+-------------+
                             |
                             v
                      +-------------+
                      | MESSAGE     |
                      | QUEUE       |
                      +-------------+


       +------------------+    +------------------+
       |  SEARCH SERVICE  |    | VERSION SERVICE  |
       | File Search      |    | File History     |
       +--------+---------+    +--------+---------+
                |                       |
                v                       v
       +------------------+    +------------------+
       | SEARCH INDEX     |    | METADATA DB      |
       +------------------+    +------------------+
```

---
#### High level components
| **Component**            | **Responsibilities**                                                                                                                                                                                                                                     |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **API Gateway**          | • Authentication<br>• Rate limiting<br>• Request routing<br>• Logging & monitoring                                                                                                                                                                       |
| **Metadata Service**     | Manages **file metadata** only (not the actual file). Stores:<br>• File name<br>• Owner<br>• Parent folder<br>• Permissions<br>• Version<br>• Size<br>• Hash<br>• Created/Updated time<br>• Object storage location                                      |
| **Metadata Database**    | Stores metadata with **ACID consistency**.<br><br>**Possible databases:**<br>• MySQL<br>• PostgreSQL<br>• CockroachDB<br>• Spanner<br><br>**Example Schema:**<br>`FileID, OwnerID, FolderID, FileName, Size, Version, StoragePath, CreatedAt, UpdatedAt` |
| **Object Storage**       | Stores the **actual file data** (not metadata). Supports massive scalability.<br><br>**Examples:** S3, Google Cloud Storage, HDFS, Distributed File System.<br><br>Large files are stored as **chunks** (Chunk1, Chunk2, Chunk3, ...).                   |
| **Upload Service**       | • Validate upload request<br>• Split file into chunks<br>• Upload chunks to object storage<br>• Update metadata in the database                                                                                                                          |
| **Download Service**     | • Read metadata<br>• Locate file chunks<br>• Download chunks<br>• Merge chunks<br>• Return the complete file to the user                                                                                                                                 |
| **Sync Service**         | Synchronizes files across all user devices.<br><br>**Example:** Upload from laptop → Phone and tablet automatically receive the latest version.                                                                                                          |
| **Notification Service** | Sends real-time updates using **WebSockets** or **Push Notifications**.<br><br>Examples:<br>• File updated<br>• New version available<br>• File shared with you                                                                                          |
| **Version Service**      | Maintains file version history.<br><br>Example:<br>`Resume.pdf → v1 → v2 → v3`<br>Users can restore any previous version.                                                                                                                                |

---
#### 1. Upload Workflow

**Upload API**
`POST /files`

Request

```json
{
  "file_name": "presentation.pptx",
  "file_size": 52428800,
  "file_bytes": "<binary>"
}
```

Response (`201 Created`)

```json
{
  "file_id": "file_8fK2x",
  "updated_at":
    "2026-05-16T12:00:00Z"
}
```

- When a user uploads a file (e.g., Vacation.mp4), the request passes through multiple services before the upload is completed.

```
Client
   │
   ▼
API Gateway
   │
   ▼
Upload Service
   │
   ▼
Split File into Chunks
   │
   ▼
Store Chunks in Object Storage
   │
   ▼
Metadata Service
   │
   ▼
Metadata Database
   │
   ▼
Upload Successful
```

**Sequence of Operations**

- The client sends a `POST /file` request.
- The API Gateway `authenticates` the `user` and forwards the request.
- The Upload Service generates a `unique FileID`.
- The file is divided into smaller chunks (e.g., 64 MB each).
- Each chunk is uploaded to Object Storage.
- Once all chunks are uploaded successfully, the `Metadata Service stores the file metadata` (name, size, owner, storage path, version, etc.) in the Metadata Database.
- The server returns a success response to the client.

##### Why Do We Use Chunking ?

Instead of uploading a large file (e.g., 5 GB) as a single unit, it is divided into smaller chunks (e.g., 64 MB each).

```
5 GB File
      │
      ▼
64 MB | 64 MB | 64 MB | ... | 64 MB
```

**Benefits of Chunking:**
- **Resume uploads**: If the upload is interrupted, only the remaining chunks need to be uploaded instead of restarting the entire file.
- **Parallel uploads**: Multiple chunks can be uploaded simultaneously, reducing the total upload time.
- **Efficient retries**: If a chunk fails, only that specific chunk is retried.
- **Faster downloads**: Different chunks can be downloaded in parallel and merged on the client side.
- **Improved reliability**: Large uploads become more resilient to network failures.

#### Chunk upload

Consider a 1 GB file.
- If each chunk is 64 MB, the file is split into approximately 16 chunks.
```
1 GB File
      │
      ▼
Chunk 1
Chunk 2
Chunk 3
...
Chunk 16
```
- Each chunk is uploaded and stored independently in the object storage system. Once all chunks are successfully uploaded, the metadata database records information about the file and the location of its chunks.

#### Parallel upload

Uploading chunks one after another is slower.

**Sequential Upload**
```
Chunk 1
   │
   ▼
Chunk 2
   │
   ▼
Chunk 3
   │
   ▼
Chunk 4
```
Only one chunk is uploaded at a time, so the total upload time is the sum of the upload time for all chunks.

**Parallel Upload**
```
Chunk 1    Chunk 2    Chunk 3    Chunk 4    Chunk 5
     \         |          |          |         /
      \________Uploaded Simultaneously________/
```
Multiple chunks are uploaded concurrently, making full use of the available network bandwidth.

**Advantages of Parallel Upload**
- Reduces overall upload time.
- Utilizes network bandwidth more efficiently.
- Improves user experience, especially for large files.
- If one chunk fails, only that chunk needs to be retried while the others continue uploading.

---
#### 2. Download Workflow

**Download API** 
`GET /files/{file_id}`

**Response:** `200 OK`

```json
{
  "file_id": "file_8fK2x",
  "file_name": "presentation.pptx",
  "file_size": 52428800,
  "file_bytes": "<binary>"
}
```

When a user downloads a file, the system first retrieves the file's metadata to locate its chunks, then downloads and combines them before returning the complete file.
```
Client
   │
   ▼
API Gateway
   │
   ▼
Download Service
   │
   ▼
Metadata Service
   │
   ▼
Metadata Database
   │
   ▼
Get Chunk Locations
   │
   ▼
Object Storage
   │
   ▼
Download Chunks
   │
   ▼
Merge Chunks
   │
   ▼
Return Complete File
```
##### Sequence of Operations

- The client sends a `GET /download/{fileId}` request.
- The `API Gateway authenticates the user` and forwards the request to the Download Service.
- The Download Service requests the `file metadata from the Metadata Service`.
- The Metadata Service retrieves the metadata from the Metadata Database, including the locations of all file chunks.
- The Download Service `fetches the required chunks from Object Storage` (often in parallel).
- The downloaded chunks are merged in the correct order to reconstruct the original file.
- The complete file is returned to the client.

##### Why download in chunks?

- `Faster downloads`: Multiple chunks can be downloaded simultaneously.
- `Efficient retries`: If a chunk download fails, only that chunk needs to be downloaded again.
- `Supports large files`: Even very large files can be downloaded efficiently without loading the entire file at once.
- `Better reliability`: The download can often resume from the last successfully downloaded chunk if the connection is interrupted.

---
#### 3. Synchronization

**Sync API
`GET /sync?since={timestamp}`

`since` is the latest `updated_at` timestamp the device has already received, so the server only returns files that changed after it.

**Response:** `200 OK`

```json
{
  "changes": [
    {
      "type": "updated",
      "file_id": "file_8fK2x",
      "updated_at":
        "2026-05-16T12:00:00Z"
    }
  ]
}
```

- The Sync Service ensures that all devices logged into the same account stay up to date with the latest file changes.

**Example**

Suppose a user is logged in on:
- 💻 Laptop
- 📱 Phone
- 📲 Tablet

The user uploads Photo.jpg from the laptop.

```
Laptop uploads Photo.jpg
          │
          ▼
     Sync Service
          │
          ▼
 Publishes "File Updated" event
      │                │
      ▼                ▼
   Phone            Tablet
      │                │
      ▼                ▼
Download latest version automatically
```
- As soon as the upload is completed, the Sync Service notifies the other devices that the file has changed. The phone and tablet then download the latest version, keeping all devices synchronized.

##### Real-Time Synchronization

To notify devices immediately when a file changes, the system can use:

- WebSocket – Maintains a persistent connection between the client and server for instant updates.
- Long Polling – The client repeatedly checks the server for updates.
- Push Notifications – The server pushes notifications to devices when a change occurs.

**Note**: Services like `Google Drive` primarily use `Push Notifications` for real-time synchronization across devices.

---
#### 4. Share file/ folder

**Share a file or folder**

`POST /shares`

Request

```json
{
  "resource_id": "file_8fK2x",
  "target_user_id": "user_xyz",
  "permission": "read"
}
```

Response (`201 Created`)

```json
{
  "share_id": "share_99f"
}
```

`permission` is `read` or `write` (sharing a folder covers everything inside it).

---
#### Conflict Resolution

- A conflict occurs when the same file is modified simultaneously on multiple devices or from multiple users (when it is shared with multiple people) .

**Example**
- Laptop edits Report.pdf
- Phone also edits Report.pdf
- Both users save their changes at nearly the same time.

The system must decide how to handle these conflicting updates.

**Option 1: Last Write Wins (LWW)

The most recent update overwrites the previous one.

```
Laptop saves
      │
      ▼
Phone saves later
      │
      ▼
Phone version replaces Laptop version
```

**Advantages**
- Simple to implement.
- Minimal storage overhead.

**Disadvantage**
- Changes from the earlier update may be permanently lost.


**Option 2: Version Numbers

Each file has a version number.

**Example:**
Current Version = 5

```
Laptop downloads Version 5
Phone downloads Version 5

Laptop uploads → Version 6 ✔

Phone uploads → Based on Version 5 ❌
               Conflict Detected
```

Since the phone is uploading an outdated version, the system detects a conflict instead of silently overwriting the latest file.

**Advantages**

- Prevents accidental overwrites.
- Makes conflict detection straightforward.

**Option 3: Keep Both Copies (Recommended)

Instead of overwriting either version, the system saves both copies.

**Example:**
```
Report.pdf
Report (Laptop Copy).pdf
Report (Phone Copy).pdf
```
The user can later compare the two versions and decide which one to keep.

**Advantages**
- No data is lost.
- Safest approach for collaborative editing.

**Real-world example**: `Dropbox` uses this approach by creating a `conflicted copy` when simultaneous edits cannot be merged automatically.

---
#### Versioning

Instead of overwriting a file every time it is updated, the system creates a new version. This allows users to restore previous versions if needed.

**Example**
```
Resume.pdf

Version 1
      │
      ▼
Version 2
      │
      ▼
Version 3
```
Every upload increments the version number (Version++), while older versions are retained.

**Benefits**

- Restore previous versions.
- Recover accidentally deleted or modified content.
- Maintain an audit/history of changes.

---
#### File Deduplication

Deduplication avoids storing multiple copies of the same file.

**Example**

Suppose 100 users upload the same file (Ubuntu.iso).

`Without deduplication:`
```
100 Users
    │
    ▼
100 Copies Stored
```
`With deduplication:`
```
100 Users
    │
    ▼
1 File Stored
    │
    ▼
100 Metadata Entries → Same Object
```

The system computes a SHA-256 hash for every uploaded file.
- If the hash already exists, the file is not uploaded again.
- Only a new metadata entry is created for that user.

**Benefit**: Saves a significant amount of storage space.

---
#### Upload Workflow with Deduplication

- Before uploading a file, the system checks whether an identical file already exists.
- If the file already exists, only the metadata is stored, avoiding duplicate uploads.
Suppose User A uploads Ubuntu.iso.

`First upload`
```
User A uploads Ubuntu.iso
        │
        ▼
Calculate SHA-256 Hash
        │
        ▼
Hash not found
        │
        ▼
Store file in Object Storage
        │
        ▼
Store metadata
```
***Metadata stored:***

| FileID | UserID | FileName   | StoragePath | Hash   |
| ------ | ------ | ---------- | ----------- | ------ |
| F101   | User A | Ubuntu.iso | object123   | abc123 |


The actual file is stored once in object storage as `object123`.

Now User B uploads the same file.

`Second upload`
```
User B uploads Ubuntu.iso
        │
        ▼
Calculate SHA-256 Hash
        │
        ▼
Hash already exists ✔
        │
        ▼
Do NOT upload file again
        │
        ▼
Create new metadata entry
```
New metadata stored:

| FileID | UserID | FileName   | StoragePath | Hash   |
| ------ | ------ | ---------- | ----------- | ------ |
| F205   | User B | Ubuntu.iso | object123   | abc123 |

**Notice:**
- A `new FileID` is created.
- The `Owner/UserID` is different.
- The `StoragePath points to the same object` (object123).
- `No new copy` of the file is stored.

##### Object Storage

Only one copy exists.
```
Object Storage

object123  ---> Ubuntu.iso
```

##### Metadata Database

```
FileID   User      StoragePath
--------------------------------
F101     User A    object123
F205     User B    object123
F350     User C    object123
```
Three users have uploaded the same file, but all metadata entries point to the same object in storage.

#### What if User A deletes the file?

We don't delete object123 immediately, because User B and User C are still using it.

The system usually maintains a reference count.
```
object123
Reference Count = 3
User A deletes → count becomes 2
User B deletes → count becomes 1
User C deletes → count becomes 0
```
Only when the **reference count reaches 0 is the actual file removed from object storage.**

---
#### Caching

***Frequently accessed metadata*** is stored in a cache such as Redis to reduce database load.

**Example**
```
Client
   │
   ▼
Redis Cache
   │
(Cache Hit)
   │
   ▼
Return Metadata
```

If the metadata is not in the cache (cache miss), it is fetched from the database and stored in the cache for future requests.

---
#### Content Delivery Network (CDN)

- A CDN stores copies of frequently downloaded files on servers close to users.

**Workflow**
```
Client
   │
   ▼
CDN
   │
(Cache Hit)
   │
   ▼
Return File

(Cache Miss)
   │
   ▼
Object Storage
```
**Benefits**

- Lower latency.
- Faster downloads.
- Reduced load on object storage.


---
#### Scaling

A cloud storage system should scale independently for different components.

Metadata Database
```
Shard data using UserID.
Add Read Replicas for read-heavy workloads.
```

Object Storage
```
Add more storage servers as capacity grows.
Stateless Services
```

Services such as:
```
Upload Service
Download Service
Sync Service
```
do not maintain session state, so additional instances can simply be added behind a Load Balancer to handle increased traffic.

---
#### How can we make sure we never lose a file?

The bytes in S3 are already safe. S3 copies every object across multiple data centers, and it's designed for 99.999999999% (11 nines) durability.

Whenever a file is uploaded, store multiple replicas across different storage nodes or availability zones.
If one storage node or zone fails, the other replicas are still available.

The weak spot is Postgres (Metadata DB) . If it runs on a single machine and that machine's disk fails, the bytes are still in S3, but we no longer know which objects belong to which user or folder, so every file is effectively gone. We told those users that their uploads succeeded, so we can't let that happen.

Take regular backups of:
- Metadata database.
- File metadata and chunk references.
- Important configuration and access-control data.
    
Keep backups in a separate location or region so a disaster affecting the primary environment doesn't destroy the backups too.

