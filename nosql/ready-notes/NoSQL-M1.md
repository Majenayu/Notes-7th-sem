# NoSQL - M1

**Course:** BCINS701 NoSQL Database | **Sem:** VII B.E. | **Textbook 1:** Tiwari, *Professional NoSQL*, Ch 1 and Ch 4

Part A: NoSQL: What It Is and Why You Need It (Chapter 1)
Part B: Understanding the Storage Architecture (Chapter 4)

Source: `module-1/slides/Module1_Chap1.pptx` and `module-1/slides/module1_Ch2.pptx`, plus the Model QP papers.

**Exam tags**

| Tag | Meaning |
|---|---|
| `[QP]` | Asked in a Model Question Paper (set-1 or set-2) |
| `[SLT]` | Self-Learning Topic in the syllabus |
| `[ADD]` | Not in the slides. Standard background added so the answer is complete. Check it against the textbook. |

**Questions asked from this module in the Model QPs**

| Ref | Question | BL |
|---|---|---|
| `[QP]` Set-1 1(a) | Explain the configuration for Memcached in a typical web application with a neat diagram. | L2 |
| `[QP]` Set-1 1(b) | Analyze the challenges when moving from RDBMS to NoSQL. How does this shift involve both technological and behavioral changes? | L4 |
| `[QP]` Set-2 1(a) | Explain the key benefits and limitations of NoSQL databases. | L2 |
| `[QP]` Set-2 1(b) | Compare how HBase stores data using column families and memory-mapped files. How is it different from row-based storage in RDBMS? | L4 |

Module 1 has no internal choice. Q1(a) and Q1(b) are both compulsory, 10 marks each.

---

## 0. Key terms (learn these first)

| Term | Meaning |
|---|---|
| NoSQL | "Not Only SQL". A family of non-relational databases built for large, distributed, flexible-schema data |
| Schema-less | Documents or rows in the same collection or table need not have the same fields |
| Vertical scaling (scale up) | Make one machine more powerful |
| Horizontal scaling (scale out) | Add more commodity machines to a cluster |
| Big Data | Data too large for one machine and too large for classic RDBMS techniques (a few TB and above) |
| MapReduce | Parallel programming model: a `map` step then a `reduce` step over key/value pairs |
| Row-key | Unique ID of a row in a column store. Rows are kept sorted by it |
| Column family | Group of related columns stored together |
| Qualifier | The column name inside a column family (`profile:city`) |
| Cell version | Value of a cell at one timestamp. Column stores keep several |
| Region | A contiguous range of rows of an HBase table |
| WAL | Write-Ahead Log. Updates are logged here before memory |
| MemStore | In-memory sorted write buffer in HBase |
| HFile | The file format HBase uses to store data in HDFS |
| Shard | One slice of a sharded collection, stored on its own server (replica set) |
| Chunk | Contiguous range of shard-key values inside a shard |
| mongos | Query router of a MongoDB sharded cluster |
| BSON | Binary JSON. MongoDB's storage format |
| Memcached | Distributed in-memory object cache |
| Redis | In-memory key-value store with persistence and rich data structures |
| Consistent hashing | Key-to-node mapping where adding or removing a node moves only a few keys |
| Vector clock | Per-participant counters used to order versions of an object |
| Hinted handoff | A healthy neighbour holds writes meant for a down node until it returns |

---

# PART A: NOSQL, WHAT IT IS AND WHY YOU NEED IT (Chapter 1)

## 1. Definition and Introduction

### 1.1 What does NoSQL mean?

- NoSQL = **No** + **SQL**. The first meaning was "No RDBMS" or "No relational database".
- Today it is read as **"Not Only SQL"**. NoSQL systems can still offer SQL-like features, and add more.
- NoSQL does not follow RDBMS principles (fixed tables, joins, full ACID).
- NoSQL is **not one product**. It is a family of products and concepts.
- Typical use: large, fast-growing datasets, web and cloud applications.

### 1.2 Characteristics of NoSQL

| Characteristic | Meaning |
|---|---|
| Schema-less | No fixed tables or columns. Structure can change at any time |
| Horizontal scalability | Handle more data by adding more machines |
| High performance | Fast reads and writes on big data |
| Flexible data models | Key-value, document, column family, graph, JSON |
| Distributed storage | Data is spread over many servers |

### 1.3 Benefits and limitations `[QP]` Set-2 1(a)

**Benefits**

1. **Scalability**: scale out on cheap commodity hardware instead of buying one big machine.
2. **Flexible schema**: add fields without migrating tables. Handles sparse, semi-structured and unstructured data.
3. **Performance**: simple data models, no joins, data kept together, so reads and writes are fast.
4. **Availability and fault tolerance**: data is replicated across nodes. One failure does not stop the system.
5. **Variety of models**: pick the model that fits the data (key-value, document, column, graph).
6. **Cost**: open-source products and commodity servers.

**Limitations**

1. **Weaker transactions**: most products give up full ACID. Many offer eventual consistency.
2. **Limited querying and indexing**: no joins, no standard ad-hoc SQL, weaker reporting.
3. **No common standard**: each product has its own API and query language, so switching is costly.
4. **Immature tooling and skills**: fewer tools, fewer experienced people than for RDBMS.
5. **Data modeling effort**: the design is query-driven and often denormalized, so data may be duplicated and must be kept in step by the application.
6. **Consistency work moves to the developer**: conflict handling, versioning and so on.

> Short answer: benefits are scale, flexibility, speed and availability. Limitations are no ACID, limited queries and indexes, and no standards.

---

## 2. Context and a Bit of History

- Google published three papers that started the movement: **GFS (2003) → MapReduce (2004) → Bigtable (2006)**. Amazon published **Dynamo (2007)**.
- Goal of the ecosystem: store huge datasets, process them in parallel, scale across thousands of machines.
- Result: a distributed computing ecosystem. Open-source copies followed: HDFS, Hadoop, HBase, Cassandra.

### 2.1 Challenges of RDBMS with web-scale data

- A single RDBMS server hits limits as data and users grow.
- The usual fixes make an RDBMS look like NoSQL: add caching, denormalize, drop joins, drop constraints, shard by hand.
- After these changes, much of what made the RDBMS useful is gone, so NoSQL is the cleaner answer.

**Advantages of NoSQL here:** handles large, sparse, unstructured or semi-structured data better and is more flexible than a rigid RDBMS.
**Limitations:** loses ACID guarantees. Has less flexible indexing and querying.

### 2.2 Moving from RDBMS to NoSQL: challenges `[QP]` Set-1 1(b)

The shift is **technological** and **behavioral**. Use this two-part structure in the answer.

**A. Technological challenges**

| Area | RDBMS | NoSQL | Challenge |
|---|---|---|---|
| Schema | Fixed, normalized | Flexible, denormalized | Redesign the data model around queries, not around entities |
| Joins | Built in | Mostly absent | Embed related data, or join in application code |
| Transactions | Full ACID | Often BASE or eventual | Application must cope with stale reads and conflicts |
| Query language | Standard SQL | Product-specific APIs | Relearn queries. Rewrite existing code |
| Indexing | Rich | Limited and product-specific | Plan access paths up front |
| Scaling | Mostly vertical | Horizontal | Distributed systems problems: partitioning, replication, failures |
| Tools | Mature (BI, reporting, backup) | Less mature | Rebuild reporting and operations |
| Data migration | n/a | Needed | Transform tables into documents, key-value pairs or column families |

**B. Behavioral (people and process) challenges**

- Developers and DBAs think in normalized tables. They must think in **access patterns** and accept duplicated data.
- Teams must accept **eventual consistency** and give up "always correct right now".
- DBAs lose the central schema as a safety net. **Data discipline moves into application code.**
- New skills are needed: distributed systems, CAP trade-offs, product-specific operations.
- Resistance to change, doubt about unproven products, and the need to choose among many NoSQL types.
- Treat it as **polyglot persistence**. Keep RDBMS where ACID matters and use NoSQL where scale or flexibility matters. Do not replace everything.

---

## 3. Big Data

- Today, any dataset over a few terabytes counts as Big Data.
- Reason: at this size the data spans several storage units and RDBMS techniques struggle.
- A few years ago 1 TB seemed large. Consumer disks now reach it.

**Real-world data points (from the slides)**

| Source | Figure |
|---|---|
| Google (2009) | 24 PB per day processed with MapReduce |
| Facebook (2009) | 1.5 PB of photos, about 60 billion images |
| Internet Archive | About 2 PB stored, growing 20 TB a month |
| Movie *Avatar* | 1 PB for 3D CGI rendering |

**Challenges of Big Data**

1. Store and access massive data efficiently, with fault tolerance and backups.
2. Process it in parallel, and recover when parts fail.
3. Manage schema and metadata for semi-structured and unstructured data.

Traditional methods are not enough. NoSQL and other Big Data solutions are the first step.

---

## 4. Scalability

**Scalability** = the ability to raise throughput by adding resources to handle higher load.

| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | Add power to one machine (CPU, RAM, disk) | Add more machines to a cluster |
| Example | Supercomputer | Google, Amazon, Facebook, eBay, Yahoo |
| Pros | Simple. No distributed-system complexity | Commodity hardware, cheaper, very scalable |
| Cons | Expensive, proprietary, hardware limit | Needs distributed computing techniques |

NoSQL is built for horizontal scaling.

---

## 5. MapReduce

**Definition:** a parallel programming model for processing large datasets across a cluster. Google patented it, but the idea is open and has many implementations (for example Hadoop).

**Origin:** functional programming. Data is **immutable** and not shared across threads, so parallelizing is easy.

| Function | Meaning | Example |
|---|---|---|
| **Map** | Apply an operation to each element | `×2` on `[1,2,3,4]` → `[2,4,6,8]` |
| **Reduce** (fold, accumulate, compress, inject) | Aggregate all elements into one result | sum of `[2,4,6,8]` → `20` |

**For Big Data:** it works on **key/value pairs**.

- Map: apply a function to each key/value pair and emit new pairs.
- Reduce: aggregate the map output per key to give the final result.

```
 input  ->  MAP  ->  (key, value) pairs  ->  group by key  ->  REDUCE  ->  output
```

---

## 6. The four types of NoSQL stores

### 6.1 Sorted, ordered column-oriented stores

- Data is stored by **column family**, not by row. Each row has a unique **row-key**.
- Number of columns can vary per row. **Null values are not stored**, which saves space.
- Rows are kept **sorted by row-key**.
- Example: **Google Bigtable**, Apache HBase, Hypertable, Cloudata.

Two rows from a People table (row-key → columns present):

```
Row-key 1 : first_name=John, last_name=Doe, zip_code=10001, gender=male
Row-key 2 : first_name=Jane, zip_code=94303      (no last_name, gender: nothing stored)
```

**Bigtable logical layout:** row-key → column families (name, location, profile, they act like folders) → columns (key/value pairs). Missing values are not stored.

### 6.2 Key/value stores

- Data is a collection of **key → value** pairs. The value can be a string, number, object or any structure.
- Implemented like a **hash map**, so lookup is **O(1) on average**.
- Some keep data in memory, some persist to disk. Pairs can be spread across a cluster.
- A common use is a **cache**: an in-memory copy of the most-used data, to reduce disk I/O.
- Examples: Amazon DynamoDB, Memcached, Redis.

### 6.3 Document databases

- Data is stored as **documents** (JSON, BSON, XML), not rows and columns.
- A document is a nested structure of keys and values. Values can be atomic or lists, arrays, nested objects.
- No foreign keys. Documents are retrieved by their unique key.
- Example: MongoDB, CouchDB.

### 6.4 Graph databases

- Data is stored as **nodes** (entities) and **edges** (relationships), and the focus is on relationships.
- Fast graph traversal gives quick answers such as "friends of friends".
- Examples: Neo4j, InfiniteGraph.

### 6.5 Comparison

| Type | Data model | Best for | Example |
|---|---|---|---|
| Column-oriented | Row-key → column families → columns | Huge sparse tables, time-versioned data | Bigtable, HBase |
| Key/value | Key → value | Caching, sessions, shopping carts | Memcached, Redis, DynamoDB |
| Document | JSON/BSON documents | Flexible content, catalogs | MongoDB |
| Graph | Nodes and edges | Social networks, recommendations | Neo4j |

---

# PART B: UNDERSTANDING THE STORAGE ARCHITECTURE (Chapter 4)

## 7. Working with column-oriented databases

### 7.1 Why they became popular

- Google File System (2003): reliable, fault-tolerant storage across many machines.
- MapReduce (2004): parallel processing with simple `map` and `reduce` functions.
- Bigtable (2006): column-oriented store holding `(row, column, timestamp) → value`. Scales to billions of rows and millions of columns.
- These led to **HDFS, Hadoop, HBase, Cassandra** (Cassandra uses ideas from Bigtable and Dynamo).
- Lessons from Google: keep data in a networked file system that grows across machines. Make storage flexible for sparse data and schema changes. **Process data where it is stored**, in parallel.

### 7.2 Using tables and columns in relational databases

An RDBMS table is a fixed grid. Each row has a value (or NULL) for every column.

| First Name | Middle Name | Last Name | Street Address | ZIP | D/R | Veg/Non-Veg |
|---|---|---|---|---|---|---|

Adding a column later is costly and every row pays for it.

### 7.3 Column-oriented database with a time dimension

Think of a **3-D spreadsheet**: rows are records, columns are attributes, and the third dimension is **time** (t1, t2, t3), which holds versions of the same cell.
Each cell can hold several values in time order. This is how Bigtable and HBase keep history.

### 7.4 Contrasting column databases with RDBMS `[QP]` Set-2 1(b) (part)

| Feature | RDBMS | Column database |
|---|---|---|
| Unit of storage | Column (inside a row) | **Column family** |
| Schema | Fixed up front. Change is costly | Define only column families. Columns can be added any time |
| Schema flexibility | Low | High |
| Nulls | Stored explicitly | **Not stored at all** |
| Column types | Fixed | Flexible. Value is just a byte array |
| Row contents | All columns per row | Only columns that have values |
| Versions | Usually one value per cell | Many timestamped versions per cell |
| Scaling | Mostly vertical | Horizontal, by row-key ranges |
| Physical layout | Whole row stored together (row-based) | Column-family data stored together |

**Column family:** a bundle of logically related columns. Example families: `Name` (First_name, Last_name), `Location` (City, State, Country), `Preferences` (Food, Music, Hobbies). Columns of one family are stored together, so related data is read quickly.

### 7.5 Column databases as nested maps of key/value pairs

Think of a column database as **nested hash maps** instead of a table:

```
RowKey -> ColumnFamily -> ColumnQualifier -> Timestamp -> Value
   1           2               3                4          value
```

| Level | Key | Notes |
|---|---|---|
| 1 | Row-key | Unique record ID (for example `user123`). Rows are sorted by it |
| 2 | Column family | Fixed when schema is defined (`name`, `location`, `preferences`) |
| 3 | Column qualifier | Actual column. Differs from row to row, so data is sparse |
| 4 | Timestamp | Version number (t5, t7, t9). Latest = highest timestamp |
| Value | Bytes | String, number or binary |

**Worked example (user123):**

```json
"user123": {
  "name":        { "first_name": { "t5": "Alice",   "t9": "Alicia" },
                   "last_name":  { "t5": "Johnson", "t9": "Fernandez" } },
  "location":    { "city":       { "t5": "Chennai", "t7": "Delhi", "t8": "Mumbai", "t9": "Bangalore" } },
  "preferences": { "dine_type":  { "t5": "Delivery", "t7": "Restaurant", "t9": "Delivery" },
                   "food_type":  { "t5": "Veg", "t8": "Non-Veg" } }
}
```

- Latest value: name = Alicia Fernandez, city = Bangalore (t9).
- History: where she lived at t7 → Delhi.

| row-key | time | name | location | preferences |
|---|---|---|---|---|
| user123 | t9 | Alicia Fernandez | Bangalore | Delivery, Non-Veg |
| user123 | t8 | Alice Fernandez | Mumbai | Restaurant, Non-Veg |
| user123 | t7 | Alice Johnson | Delhi | Restaurant, Veg |
| user123 | t5 | Alice Johnson | Chennai | Delivery, Veg |

### 7.6 Laying out the Webtable

The **Webtable** stores crawled web pages (Google's example).

- **Row-key = reversed URL.** `www.example.com` is stored as `com.example.www`.
  Reason: pages of one domain (`www.example.com`, `news.example.com`) sit next to each other, so a range scan for "all pages of example.com" is fast.
- **Column families:**
  - `contents`: HTML or text of the page (several versions over time).
  - `anchors`: anchor text other pages use when linking to this page.
  - `mime`: MIME type (`text/html`, `image/png`).

---

## 8. HBase distributed storage architecture `[QP]` Set-2 1(b)

HBase is modeled on **Google Bigtable**, runs on **Hadoop HDFS**, and follows a **master-worker** design (HBase Master + Region Servers).

### 8.1 Components

```
                      +--------------------+
                      |     ZooKeeper      |   master election, live servers,
                      |  (coordination)    |   location of catalog tables
                      +---------+----------+
                                |
          +---------------------+----------------------+
          |                                            |
   +------v------+                              +------v------+
   | HBase Master|  assigns regions, balances,  |   Client    |
   | (admin only)|  handles schema changes      +------+------+
   +------+------+                                     | reads/writes go
          |                                            | directly to
   +------v--------+  +---------------+  +------------v--+
   | Region Server |  | Region Server |  | Region Server |
   | region a-f    |  | region g-m    |  | region n-z    |
   +------+--------+  +-------+-------+  +-------+-------+
          |                   |                  |
   +------v-------------------v------------------v-------+
   |                 HDFS (NameNode + DataNodes)         |
   +------------------------------------------------------+
```

| Component | Role |
|---|---|
| **HBase Master** | Assigns regions to Region Servers. Balances load. Handles schema changes (create, delete, alter tables, add column families). **Does not serve reads or writes.** |
| **Region Server** (worker) | Stores and serves data. Each manages many regions. Handles client read and write requests |
| **Region** | A range of rows of a table, sorted by row-key. Splits into two when it passes a size threshold |
| **ZooKeeper** | Elects the active master and handles failover. Tracks live Region Servers. Stores location of the catalog tables. Lets clients find regions. (Bigtable uses *Chubby*, Hypertable uses *Hyperspace*) |

**Region example:** table with row-keys a to z → Region 1 (a-f), Region 2 (g-m), Region 3 (n-z). If a region grows too big it splits (for example a-z → a-m and n-z). This balances load.

**Analogy:** Master = librarian, Region Servers = assistants, Regions = bookshelves, ZooKeeper = catalogue and security.

### 8.2 Finding a row (first lookup takes 3 steps)

1. Client → **ZooKeeper** → finds the `-ROOT-` catalog.
2. `-ROOT-` → points to the right `.META.` table.
3. `.META.` → gives the **Region Server** holding the row.

The client **caches** this. Later requests go straight to the Region Server. The lookup is repeated only if the cache is stale or the region was moved or disabled.
Each region is identified by its **smallest row-key**. A row belongs to the region whose start key is ≤ the row-key.

### 8.3 Storage internals: column families, stores and the write path `[QP]` Set-2 1(b)

- A table is organized by **column families**. Data of one family is stored together.
- Inside a region, **each column family has its own Store**. Each store maps to one or more files in HDFS.
- Files are **HFiles**, a thin wrapper over HDFS files. HBase talks to HFiles, not directly to HDFS blocks and replication.

**Write path (WAL → MemStore → flush):**

```
Client write -> WAL (append, on disk) -> MemStore (RAM, sorted by row-key) -> flush -> HFile in HDFS
```

1. **WAL (Write-Ahead Log):** the update is logged first. If a Region Server crashes, the log is replayed. Turning WAL off is faster but risks data loss.
2. **MemStore:** an in-memory, row-key-sorted buffer. Reads are fast here.
3. **Flush:** when MemStore reaches a size threshold it is written to disk as an **HFile**. Many small HFiles are later **compacted** into fewer large ones.

**Why WAL matters:** gives **atomicity** (a write is fully done or not done) and **durability** (survives crashes). HBase guarantees **row-level atomicity**.
Example: a crash after the MemStore write but before the flush loses the data unless the WAL is replayed.

**Filesystem layer:** HBase uses a filesystem **API** over HDFS, so it can run on other stores (for example CloudStore/KFS). HDFS itself is master-worker (NameNode + DataNodes). HBase store files live on DataNodes.

### 8.4 HBase vs row-based RDBMS storage `[QP]` Set-2 1(b)

| Point | HBase (column-family based) | RDBMS (row-based) |
|---|---|---|
| Layout | Data grouped by **column family**. Row-key sorted | Whole **row** stored contiguously |
| Empty cells | Not stored | NULL is stored |
| Schema | Column families fixed. Columns added freely | All columns fixed up front |
| Versions | Many timestamped versions per cell | Normally one current value |
| Scaling | Regions split and move across Region Servers | Mostly scale up. Sharding is manual |
| Write path | WAL → MemStore → HFile in HDFS | Page/buffer pool with transaction log |
| Transactions | Row-level atomicity only | Full multi-row ACID |
| Joins | None | Yes |
| Best for | Huge sparse tables, read by row-key ranges | Structured data, complex queries and transactions |

---

## 9. Document store internals

MongoDB stores **BSON documents** in **collections** (a collection is like a table). Documents need no rigid schema and can hold nested documents and arrays.

```
Database: shopDB
  Collection: students
    Document: { _id: ObjectId("..."), name: "Anu", age: 20,
                address: { city: "Mysuru" }, skills: ["Java","DBMS"], joined: Date(...) }
```

- **BSON** = binary JSON. Supports types such as string, number, date, array, embedded document, ObjectId. Used as a storage and exchange format. It is more flexible and schema-less than protobuf.

### 9.1 ObjectId

- Default `_id` when none is supplied. It is a **12-byte** BSON value, shown as **24 hex characters**.
- Parts: **timestamp** (creation time), **machine** id, **process** id, incrementing **counter**.
- Example: `ObjectId("64a3f8c2d1e2a3b4c5d6e7f8")`.

### 9.2 Storing data in memory-mapped files `[QP]` Set-2 1(b) (part)

A **memory-mapped file** is a segment of virtual memory assigned byte-for-byte to a file. Applications read it as if it were main memory.

```
File on disk -> mapped into virtual memory -> app accesses like memory -> OS page cache keeps hot pages in RAM -> written back to disk
```

| Benefits | Limitations |
|---|---|
| Memory-like access speed | Cache behavior is decided by the OS |
| OS page cache keeps hot pages in RAM | Cache policies vary between OSes |
| Less system-call overhead | About 2 GB data limit on 32-bit systems |
| | Large documents are limited. Use **GridFS** for big files |

**Memory-mapped files vs HBase WAL/MemStore (for the compare question):** MongoDB (older storage engine) lets the **OS** map data files and manage caching. HBase **itself** manages an in-memory MemStore and a WAL, then writes HFiles to HDFS. In both, hot data is served from memory, but in HBase the application controls the memory and durability, in MongoDB's mmap design the OS does.

### 9.3 Guidelines for using collections and indexes in MongoDB `[ADD]`

- Group documents that are queried together in one collection. Put different kinds of entities in separate collections.
- Embed data that is read together and small. Reference data that is large, shared or changes often.
- Index the fields used in `find`, `sort` and joins. Each extra index slows writes and uses memory, so avoid unneeded ones.
- Keep documents under the 16 MB limit. Use GridFS for larger content.
- Check index use with `explain()`.

### 9.4 MongoDB reliability and durability `[ADD]`

- **Journaling** (write-ahead log) lets the server recover after a crash.
- **Replica sets** keep copies on several servers, so another member can take over.
- **Write concern** controls when a write is reported as successful (acknowledged, journaled, or on a majority of members).
- Backups and replication provide disaster recovery.

---

## 10. Horizontal scaling in MongoDB (sharding overview)

- MongoDB scales out by **auto-sharding**: data is split and spread over servers without manual work.
- A big collection is split into **shards**. Each shard holds part of the data on a different machine.
- Each shard is a **replica set**: one **primary** (writes) and **secondaries** (copies for failover).
- Example: 4 shards × 3 replicas = **12 server instances**.
- Sharding is **per collection**, not per database. One collection can stay on one machine while another is spread over several.

### 10.1 Chunks

- A sharded collection is grouped into **chunks**. A chunk is a **contiguous range of documents** ordered by the **shard key**.
- A chunk is defined by **min key, max key and the collection**.
- The shard key can be one field or several, ascending (`1`) or descending (`-1`).
- A good shard key spreads data evenly.

### 10.2 Architecture

```
 Client app -> mongos (router) -> Shard 1 (replica set: primary + secondaries)
                    |         -> Shard 2 (replica set)
                    |         -> Shard 3 (replica set)
                    v
        Config servers x3 (metadata: shards, chunk ranges)
```

| Component | Job |
|---|---|
| **Shards** | Hold the data. Each is a replica set (scaling + availability) |
| **Config servers** | Store cluster metadata: chunk boundaries, shard locations. Run as a replica set |
| **mongos** | Query router. Asks config servers where the chunk is, then talks directly to the shard |

**Targeted vs global query**

| | Targeted | Global |
|---|---|---|
| Uses shard key? | Yes | No |
| Shards contacted | One (or few) | All |
| Efficiency | Higher | Lower |

**Library analogy:** collection = library, shard key = sort order (ISBN), chunks = shelves, shards = rooms or floors, config servers = librarian who knows where every shelf is, mongos = messenger.

> Sharding **scales** data. Replication **protects** it. Detailed notes are in Module 4.

---

## 11. Understanding key/value stores in Memcached and Redis

### 11.1 Memcached under the hood

- **Distributed, high-performance object-caching system.** Used by Facebook, Twitter, Wikipedia, YouTube.
- Very simple, with a minimum feature set and a simple API usable from almost any web language.
- **No backup, failover or recovery.** It is a cache, not a database.
- Main goal: **reduce database load**.
- Memory model: memory is split into **slab classes**, each holding fixed-size **chunks** (for example 128 B, 256 B). Memory comes in **pages** (usually 1 MB) assigned to a slab class and subdivided into chunks. A page stays with its slab class until the process restarts.
- **Each slab class has its own LRU list.** Eviction is per slab class (least recently used goes first). Slabs reduce fragmentation.

### 11.2 Configuration of Memcached in a typical web application `[QP]` Set-1 1(a)

**Idea:** Memcached sits **between the web/application servers and the database**. It holds the results of expensive queries or computed objects, keyed by a string. The database is queried only on a cache miss.

**Diagram:**

```
                         +-------------------+
        Browser  ------> |  Web / App server |   (memcached client library:
                         |  (PHP, Java, ...) |    hashes key -> picks a server)
                         +----+---------+----+
              (1) get(key)    |         |   (3) on miss: query DB
                              |         |
                +-------------v--+   +--v-----------------+
                |   Memcached    |   |  Database (RDBMS / |
                |   pool         |   |  NoSQL)            |
                | +----+ +----+ |   +--------------------+
                | | M1 | | M2 | |      (4) set(key, result) back into cache
                | +----+ +----+ |
                | +----+        |
                | | M3 |        |
                | +----+        |
                +---------------+
```

**Flow (read-through / cache-aside):**

1. App computes the cache **key** and calls `get(key)` on Memcached.
2. **Hit:** the value returns at once. No database access.
3. **Miss:** the app runs the SQL or NoSQL query on the database.
4. The app calls `set(key, value, expiry)` to store the result, then returns it to the user.
5. On an **update**, the app writes to the database and then **deletes or updates** the cached key so stale data is not served.

**Configuration points:**

- Run `memcached` as a daemon on one or more servers with spare RAM. Typical options: `-m` memory in MB, `-p` port (default **11211**), `-l` listen IP, `-c` max connections, `-t` threads, `-d` run as daemon, `-u` user.
- List all Memcached servers in the **client library** configuration of every web server.
- **Servers do not talk to each other.** The client library hashes the key (consistent hashing is commonly used) to pick the server. So the pool behaves as one big cache.
- Set an **expiry (TTL)** on entries. Cache what is read often and changes rarely (sessions, query results, rendered fragments).
- Use more memory by adding Memcached servers (scale out).
- Because there is no replication, losing a server loses its entries, and the app simply re-reads them from the database.

### 11.3 Redis internals

- **Redis = REmote DIctionary Server.** In-memory key-value store with **persistence, replication, clustering and rich data structures**.
- Whole dataset is kept in **RAM**, so reads and writes take microseconds. It persists to disk as needed.
- Strings use **SDS (Simple Dynamic String)** with three parts: `buff` (character array), `len` (length of the buffer in use), `free` (spare bytes available).
- Redis had its own **virtual memory** subsystem. A value swapped to disk leaves a pointer to the disk page next to the key.
- An **event library** coordinates non-blocking socket operations.

**Memcached vs Redis**

| | Memcached | Redis |
|---|---|---|
| Data types | Simple strings/objects | Strings, lists, sets, hashes, sorted sets |
| Persistence | None | Yes (disk) |
| Replication / failover | No | Yes |
| Eviction | Per slab-class LRU | Configurable policies |
| Typical use | Pure cache | Cache, queue, session store, small database |

---

## 12. SLT: Eventually consistent non-relational databases

Based on **Amazon Dynamo (2007)**: a highly available, distributed key-value store behind services such as the shopping cart. It influenced **Cassandra, Riak, DynamoDB**.

Dynamo is built on: **consistent hashing**, **object versioning (vector clocks)**, **gossip-based membership**, **Merkle trees** and **hinted handoff**. API: simple `get` and `put`. A `put` carries object-version information in its *context*.

### 12.1 Consistent hashing

**Plain modulo hashing:** `node = hash(key) % N`.
Example: 7 nodes. Key 85 → 85 % 7 = 1 → Node 1. Key 18 → 18 % 7 = 4 → Node 4.

**Problem:** when N changes (7 → 8), almost every key is remapped. Key 85 → 85 % 8 = 5 → Node 5. Result: massive data movement, cache misses, high network cost.

**Consistent hashing:**

- Keys **and** nodes are hashed onto a **ring** (0 to 2^m), wrapping around at the end.
- A key is stored on the **first node clockwise** from its hash.
- **Add a node:** only keys between the new node and its predecessor move.
- **Node fails:** only its keys move to the next node clockwise.

Ring example (nodes A top, B right, C bottom, D left): keys 1,2,3 → A. Key 4 → B. Keys 5,6 → C. Keys 7,8 → D. If B fails, its key 4 goes to C. If node E is added between B and C, only some keys between them move to E.


- In real systems a large hash space is used (for example SHA-1, up to 2^160).
- Each physical node gets **many virtual nodes** on the ring to balance the load.

### 12.2 Object versioning with vector clocks

Dynamo keeps multiple versions and uses **vector clocks** to find which came first.

**Rules**

1. Each participant keeps a vector of counters, one per participant.
2. When a participant does an event, it **increments its own** counter.
3. When participants communicate, they **merge** by taking the **element-wise max**.
4. Compare two vectors:
   - A **happened before** B if every element of A ≤ B and at least one is <. B overrides A.
   - Otherwise they are **concurrent**, which is a conflict that must be resolved.

**Worked example: hackers' meeting.** Participants Anil (A), Bindu (B), Ganesh (G), Ajay (J). Vector is `[A,B,G,J]`. All start `[0,0,0,0]`.

| Step | Event | Vector | Venue |
|---|---|---|---|
| 1 | Anil proposes | Anil `[1,0,0,0]` | Mysore |
| 2 | Bindu `[0,1,0,0]` and Ganesh `[0,0,1,0]` meet. Merge = max = `[0,1,1,0]` | Bindu, Ganesh `[0,1,1,0]` | Bangalore |
| 3 | Ajay `[0,0,0,1]` talks to Ganesh (his counter goes up to `[0,1,2,0]`). Merge = `[0,1,2,1]` | Ajay, Ganesh `[0,1,2,1]` | Mangalore |
| 4 | Anil sends a reminder, increments again | Anil `[2,0,0,0]` | Mysore |

**Comparison**

- `[0,1,1,0]` (Bangalore) **happened before** `[0,1,2,1]` (Mangalore): all ≤ and one <. So Mangalore is newer.
- Anil's `[2,0,0,0]` is **concurrent** with both, because it is larger in element 1 and smaller in others. He never heard of the later discussions.
- Resolution: **Mangalore** dominates the Bangalore decision and Anil's Mysore is outdated. **Final venue = Mangalore.**

### 12.3 Gossip-based membership

- Decentralized way to track which nodes are alive or dead (used by Dynamo, Cassandra).
- Each node holds **partial** knowledge of the cluster.
- Periodically a node picks a **random** node and exchanges membership info. Like a rumor, it spreads until all nodes agree on the cluster view.
- No central master, so no single point of failure.

### 12.4 Hinted handoff

- When a node is down, a write meant for it is accepted by a **healthy neighbour** with a **hint** naming the intended node.
- When the failed node comes back, the neighbour hands the data over.
- Keeps writes **highly available** even during failures.

`[ADD]` **Merkle trees** are hash trees that compare replicas quickly, to repair differences (anti-entropy).

---

## 13. Practice problem: design a database for an e-commerce site (from the slides)

**Requirements:** register and manage profiles. Browse products by category, brand, price. Cart with quantity changes. Place orders and view history. Recommendations from browsing or purchase history.

**Suggested MongoDB design (document store)**

| Collection | Key fields | Embed or reference |
|---|---|---|
| `users` | `_id`, name, email, addresses[], created | Addresses **embedded** (small, read with user) |
| `products` | `_id`, name, category, brand, price, stock, attributes{}, tags[] | Attributes **embedded**. Reviews summary embedded, full reviews separate |
| `carts` | `_id`, userId, items[{productId, name, price, qty}], updated | Items **embedded** (one cart read) |
| `orders` | `_id`, userId, items[{productId, name, priceAtOrder, qty}], total, status, shippingAddress, date | Items and **price snapshot** embedded. User **referenced** by id |
| `events` (or `browsing_history`) | userId, productId, type, ts | Separate collection (grows without bound). Feeds recommendations |
| `reviews` | productId, userId, rating, text, ts | Separate (unbounded growth) |

**Frequent queries and indexes**

- Browse: `find({category, brand}).sort({price:1})` → compound index `{category:1, brand:1, price:1}`.
- Order history: `find({userId}).sort({date:-1})` → index `{userId:1, date:-1}`.
- Login: unique index on `users.email`.
- Product search: text index on `name` and `tags`.
- Recommendations: aggregate `events` by `userId` and `productId`, or look up co-purchased products from `orders`.

**Why:** embed what is read together and is bounded. Reference what is large, shared or unbounded. Store price in the order so history stays correct if the product price changes. For a large catalog, shard `orders` on `userId` (hashed) for even distribution.

---

## 14. One-page revision

1. **NoSQL** = Not Only SQL. Schema-less, horizontally scalable, distributed, flexible models.
2. **Benefits:** scale, flexibility, speed, availability, cost. **Limits:** no full ACID, weak queries and indexes, no standards, immature tools.
3. **RDBMS → NoSQL:** technological (schema, joins, ACID, query language, tools) and behavioral (query-driven design, eventual consistency, skills, mindset).
4. **Scaling:** vertical = bigger machine. Horizontal = more machines.
5. **MapReduce:** map each key/value pair, reduce per key. Built on immutable data.
6. **Four types:** column-oriented, key/value, document, graph.
7. **Column store:** `RowKey → ColumnFamily → Qualifier → Timestamp → Value`. Nulls not stored. Versions kept. Rows sorted by row-key.
8. **Webtable:** reversed URL as row-key. Families: contents, anchors, mime.
9. **HBase:** Master + Region Servers + ZooKeeper over HDFS. Lookup: ZooKeeper → `-ROOT-` → `.META.` → Region Server (then cached). Write: WAL → MemStore → HFile.
10. **MongoDB:** BSON documents, 12-byte ObjectId, memory-mapped files, auto-sharding (shards, config servers, mongos, chunks).
11. **Memcached:** cache between app and DB. Slab classes with per-slab LRU. No replication or failover. Client picks server by hashing key.
12. **Redis:** in-memory, persistent, SDS strings (buff, len, free), data structures.
13. **Dynamo ideas:** consistent hashing, vector clocks, gossip membership, hinted handoff.
