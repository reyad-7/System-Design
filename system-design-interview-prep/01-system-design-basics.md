# System Design Basics — Designing a Photo App
 
> A beginner course that designs **one real app** (a photo-sharing site) and improves it step by step.
> Every component appears **only when the app needs it**, so you always know *why* it exists.
> Core pattern of the whole video: **Problem → Fix → New problem the fix creates.**
 
[🔗 Watch the Video](https://www.youtube.com/watch?v=SE2KF-vxvS0&t=644s)
 
---
 
## Table of Contents
 
1. [Big Picture](#1-big-picture)
2. [Fundamentals](#2-fundamentals)
3. [Requirements](#3-requirements)
4. [Architecture Style](#4-architecture-style)
5. [Scaling and the Request Journey](#5-scaling-and-the-request-journey)
6. [Load Balancer and Stateless Servers](#6-load-balancer-and-stateless-servers)
7. [Data Layer](#7-data-layer)
8. [Caching](#8-caching)
9. [Replication and Sharding](#9-replication-and-sharding)
10. [Final Architecture](#10-final-architecture)
11. [Interview Cheat-Sheet](#11-interview-cheat-sheet)
---
 
## 1. Big Picture
 
**System design = choosing the right components and putting them in the right place to solve a software problem.**
We never rewrote the app's code. We only split work across machines and decided where each piece lives.
 
### Mind map
 
```mermaid
mindmap
  root((System Design Basics))
    Fundamentals
      HLD vs LLD
      State your altitude
    Requirements
      Functional
      Non-functional
      5 questions
    Architecture
      Monolith first
      Microservices later
    Scaling
      Vertical first
      Horizontal later
      DNS and HTTPS
      Latency vs bandwidth
    Load Balancer
      Round robin
      Least connections
      Health checks
      Stateless servers
    Data
      Access patterns
      SQL vs NoSQL
      Indexing
    Caching
      Hit and miss
      TTL
      Invalidation
      Stampede
    Replication and Sharding
      Replicas
      Failover
      Shard key
      Consistent hashing
```
 
### The core story: one server breaks in three ways
 
```mermaid
flowchart TD
    A["One server: app + DB + photos"] -->|"10k users arrive"| B{"What breaks?"}
    B --> C["CPU and RAM maxed out"]
    B --> D["DB overloaded by repeated reads"]
    B --> E["Machine dies: single point of failure"]
    C --> C1["Fix: more servers + Load Balancer"]
    D --> D1["Fix: Cache"]
    E --> E1["Fix: DB replicas + object storage"]
    C1 --> C2["New problem: LB can die, shared state needed"]
    D1 --> D2["New problem: stale data"]
    E1 --> E2["New problem: replication lag"]
```
 
---
 
## 2. Fundamentals
 
### HLD vs LLD
 
**High-Level Design (HLD) — zoomed out**
- Looks at the whole system: app servers, database, cache, queue, CDN, and how a request flows between them
- Asked as: *"Design Instagram"*
- Answers: Where does a request go? Where is data stored? What breaks first when traffic grows?
**Low-Level Design (LLD) — zoomed in**
- Looks at one small feature: classes, functions, data structures
- Asked as: *"Design the like feature"*, *"Design an in-memory cache"*
- Answers: How do we check if the user already liked? How do we avoid counting a like twice?
> **Interview tip — state your altitude first.**
> *"I'll stay at the high level: components, data flow, and trade-offs. We can zoom into any one component later."*
> Answering at the wrong altitude (load balancers for a class-design question) is a common way to lose an interview.
 
---
 
## 3. Requirements
 
**Functional requirements: what the app does**
- Features you can see and test: sign up, upload a photo, follow a user, scroll the feed, like and comment
- If one is missing, the app is incomplete and everyone notices
**Non-functional requirements: how well it does it**
- Qualities: speed, durability, scale, availability, cost
- Nobody can point at them in a demo, but everybody feels them
**Why it matters:** a family photo app and Instagram have almost the same feature list. The difference is entirely non-functional. Every component we add exists to meet a non-functional requirement. Users never ask for a cache, they ask for a fast app.
 
> ⚠️ Non-functional requirements **fight each other**. Faster costs more. Never going down means paying for idle spare machines.
 
### The 5 questions to ask before designing
 
| # | Question | Photo-app answer | What it drives |
|---|---|---|---|
| 1 | How many users, how fast growing? | 10k today, doubling every few months → design for millions | Horizontal scaling, sharding later |
| 2 | Read-heavy or write-heavy? | **Read-heavy** (users scroll hundreds of photos, post a few) | Cache, replicas, optimize the feed path |
| 3 | What can we never lose? | Photos: never. Like count: can be off for a few seconds | Durability for photos (object storage, replicas, backups); relax consistency for likes |
| 4 | How much latency can we afford? | Feed under ~200 ms; upload of 2–3 s is fine | Cache and CDN on the feed; heavy work on the upload path |
| 5 | What does it cost? | Meet answers 1–4 for the least money | Do not add components without a reason |
 
> **Interview tip:** the first five minutes are questions, not drawing. Later, justify every component with an earlier answer:
> *"I'm adding a cache because we said reads dominate."*
 
---
 
## 4. Architecture Style
 
```mermaid
flowchart LR
    subgraph M["Monolith: one codebase, one deployment"]
        direction TB
        MA["Signup + Upload + Feed + Likes<br/>talk through plain function calls"]
    end
    subgraph S["Microservices: many codebases, deployed separately"]
        direction TB
        S1["Upload service"]
        S2["Feed service"]
        S3["Likes service"]
        S1 <-->|"network call"| S2
        S2 <-->|"network call"| S3
    end
```
 
**Choose a monolith when**
- ✅ The team is small and the product is early
- ✅ You want one thing to deploy, test, and debug (one log to read)
- ✅ Parts of the app have similar load
**Split into microservices when**
- ✅ **Independent scaling:** the feed needs 10 servers but uploads only 2
- ✅ **Team size:** 40 engineers on one codebase block each other
- ❌ The price: every call between services is a network call that can be slow, time out, or fail halfway, and one request may touch five services when debugging
**Rule:** start with a monolith and split a piece only when it gives you a reason. Most real companies run *a monolith plus a few satellite services*. Decide from requirements, not buzzwords.
 
---
 
## 5. Scaling and the Request Journey
 
### Vertical vs horizontal scaling
 
```mermaid
flowchart LR
    subgraph V["Vertical: one bigger server"]
        direction TB
        V1["1 server<br/>more CPU, RAM, disk"]
        V2["Hard ceiling<br/>still a single point of failure"]
        V1 -.-> V2
    end
    subgraph H["Horizontal: many servers"]
        direction TB
        LB["Load Balancer"]
        H1["Server 1"]
        H2["Server 2"]
        H3["Server N: add more any time"]
        LB --> H1
        LB --> H2
        LB --> H3
    end
```
 
**Choose vertical (scale up) when**
- ✅ It's early, or it's a small internal tool (e.g. 50 users)
- ✅ You want zero code changes
- ❌ There's a hard ceiling, the price grows faster than the power, and one big server is still a single point of failure
**Choose horizontal (scale out) when**
- ✅ It's a consumer app heading for millions of users
- ✅ You can't afford a single point of failure (if one machine dies, the rest keep serving)
- ✅ There's no upper limit, you just add another machine
- ❌ It needs a load balancer and shared state
**Rule of thumb:** scale up first because it is simple, then scale out when you hit the limit or cannot afford a single point of failure. Most systems end up using both.
 
Horizontal scaling creates two new problems: **which server answers?** (→ load balancer) and **where does shared data live?** (→ stateless servers).
 
### What happens when you type `photoapp.com`
 
| Piece | What it is |
|---|---|
| **IP address** | A machine's "phone number" on the network |
| **DNS** | The internet's phone book: name → IP address |
| **HTTP** | The shared language between phone and server (request → response) |
| **HTTPS** | HTTP with encryption (the S). People on the same Wi-Fi cannot read the traffic |
 
```mermaid
sequenceDiagram
    participant P as Phone
    participant D as DNS
    participant L as Load Balancer
    participant S as App Server
    participant DB as Database
    P->>D: Where is photoapp.com?
    D-->>P: IP address of the load balancer
    P->>L: HTTPS GET /feed
    L->>S: Forward to a healthy server
    S->>DB: Read feed data
    DB-->>S: Rows
    S-->>L: Response
    L-->>P: Feed data
```
 
### Latency vs bandwidth
 
**Latency: the time for one round trip**
- 30 thumbnails fetched one by one = 30 round trips = a slow feed, even on fast Wi-Fi
- Fixed by a **cache** (skips the DB trip) and a **CDN** (answers from nearby)
**Bandwidth: how much data fits through at once (the width of the pipe)**
- Thumbnails are small, so bandwidth is not the problem for the feed
- Fixed by a bigger pipe
---
 
## 6. Load Balancer and Stateless Servers
 
### Load balancer
 
- DNS returns the **load balancer's IP**, not any app server's IP.
- A load balancer is **just a server running software**, not special hardware. It is the most common kind of **reverse proxy**.
- Real systems use ready-made ones: **NGINX**, **HAProxy**, or cloud ones such as **AWS Elastic Load Balancer**.
- **Health checks:** every few seconds it pings each server. A dead server stops getting traffic within seconds, so users never see an error.
- **The LB can die too** → production runs **multiple load balancers** so another takes over.
**Round robin:** 1 → 2 → 3 → 1 → ...
- Pick when servers and requests are similar
**Least connections:** send to the server with the fewest open requests
- Pick when requests take uneven time (a slow server keeps its requests pending)
**Weighted:** bigger servers get a bigger share
- Pick when servers are different sizes
### Stateful vs stateless
 
**Problem:** users get randomly logged out after scaling to many servers.
**Cause:** the login session was stored in one server's memory. The next request hit a different server that never heard of the user.
 
```mermaid
flowchart LR
    subgraph Stateful["Stateful: session in server memory"]
        direction TB
        U1["Allen"] --> LB1["Load Balancer"]
        LB1 -->|"login"| S1["Server 1 stores session"]
        LB1 -->|"next request"| S5["Server 5: no session, logged out"]
    end
    subgraph Stateless["Stateless: shared session store"]
        direction TB
        U2["Allen"] --> LB2["Load Balancer"]
        LB2 --> A1["Server 1"]
        LB2 --> A5["Server 5"]
        A1 --> R[("Redis session store")]
        A5 --> R
    end
```
 
**Stateful server**
- Keeps info about previous requests in its own memory or disk
- If it dies, users lose something (e.g. they get logged out)
- Painful to add, kill, or restart
**Stateless server**
- Keeps nothing important in its own memory or disk
- If it dies, nothing is lost
- Easy to add, kill, or restart, so servers become disposable
**Test question:** *"If this server vanished right now, would any user lose something?"* If yes, that data should move to a shared store.
 
> Storing photos in a database or cloud storage does **not** make a server stateful. Stateful means the data lives **inside the server** (its memory or local disk). The question is never "does my app store data" but **"where does the data live"**.
 
**Sticky sessions (the wrong fix):** the LB always sends a user to the same server.
- If that server dies, the session is lost anyway.
- Load cannot spread evenly because users are tied to a server.
> **Interview tip:** mention sticky sessions *before* the interviewer does, and explain why they are wrong. Login is the one request that truly needs memory, so it goes to the shared store. Upload, download, filters and search are stateless.
 
---
 
## 7. Data Layer
 
### Step 1: data modeling starts from access patterns
 
> Order to remember: **questions first → data shape second → technology last.**
 
The 7 questions users ask the app (access patterns):
 
1. Show a user's profile
2. Show all photos uploaded by a user
3. Show my home feed
4. Upload a photo
5. Like a photo
6. Comment on a photo
7. Follow another user
**Example — home feed for a user following 200 people:** find the 200 follows → find their recent photos → sort by time. It touches follows and photos and needs sorting. The most common action in the app is also the most complex query.
 
### The 5 entities
 
```mermaid
erDiagram
    USERS ||--o{ PHOTOS : posts
    USERS ||--o{ LIKES : gives
    PHOTOS ||--o{ LIKES : receives
    USERS ||--o{ COMMENTS : writes
    PHOTOS ||--o{ COMMENTS : has
    USERS ||--o{ FOLLOWS : is_follower
    USERS ||--o{ FOLLOWS : is_followed
    USERS {
        int id PK
        string name
        string email
    }
    PHOTOS {
        int id PK
        int posted_by FK
        string caption
        datetime upload_time
        string image_link
    }
    LIKES {
        int user_id FK
        int photo_id FK
        datetime liked_at
    }
    COMMENTS {
        int user_id FK
        int photo_id FK
        string text
        datetime commented_at
    }
    FOLLOWS {
        int follower_id FK
        int followed_id FK
    }
```
 
- The **image file is not stored in the DB**. The photo record only keeps a link to where the file lives (object storage).
- Every connection is **a pair of IDs plus a little extra info**. That is why users and photos have IDs.
- Like count = count of like records for that photo ID.
- A data model is **not** a database choice.
### Step 2: SQL vs NoSQL
 
```mermaid
flowchart TD
    A{"Structured data connected through IDs, needing joins?"}
    A -->|"Yes"| B["SQL: PostgreSQL, MySQL"]
    A -->|"Not sure"| B
    A -->|"No: flexible shape, huge volume, few relationships"| C["NoSQL: MongoDB, DynamoDB"]
    B --> B1["Photo app: users, photos, likes, comments, follows"]
    C --> C1["Photo app: preferences, click behavior"]
```
 
**Choose SQL when**
- ✅ Data has a fixed shape and connects through IDs
- ✅ You need joins (the feed = follows + photos)
- ✅ You need all-or-nothing transactions (ACID)
- ✅ You're unsure: start with SQL
**Choose NoSQL when**
- ✅ Each record can have a different shape
- ✅ You have very high volume and simple lookups
- ✅ Data must spread across many machines
- ❌ "Because it scales" is not a reason on its own
*(Elasticsearch is often listed under NoSQL, but it is mainly a search engine.)*
 
**Decision for the photo app:** the core data is structured and relational → **PostgreSQL**. Real systems use **both**: the code picks the DB by data type (feed → Postgres, preferences → MongoDB). If unsure, start with SQL.
 
**Transaction example:** deleting a photo must also delete its likes and comments. Group them in one transaction, so either everything is deleted or nothing is. This is the **ACID** guarantee.
 
> A database is not special hardware. It is a program running on a normal server with CPU, RAM and disk.
 
> **Interview tip:** derive the choice from access patterns: *"My data is relational, the feed needs joins, so SQL. If I add high-volume analytics events with no relationships, that piece can go to NoSQL."* Never say *"NoSQL because it scales"*, because the interviewer will ask what exactly stops SQL.
 
### Step 3: indexing
 
**Problem:** at millions of rows, "all photos by Allen" scans every row (a full table scan), so the feed goes from 200 ms to 500 ms.
**Fix:** an **index** on a column, like the index at the back of a book. The DB jumps straight to the matching rows.
 
| | |
|---|---|
| Query path | Query → index → exact rows. The rest of the table is never touched |
| **Cost** | Every write must also update every index |
| Photo-app indexes | `posted_by` (a user's photos), `upload_time` (sort by date) |
| Typical count | About 3–5 indexes per table |
 
> ⚠️ **Do not guess which column to index.** Start with zero indexes, find the slow queries, then index the columns those queries use.
 
---
 
## 8. Caching
 
**Problem:** millions of users ask the DB for the same popular photo or profile, so the DB runs identical queries from scratch every time.
**Fix:** a **cache** (e.g. **Redis**), a small, very fast store placed in front of the DB. It answers in **under 1 ms**, versus about 20–30 ms from the DB.
 
```mermaid
flowchart TD
    R["Request: trending photo"] --> C{"In Redis?"}
    C -->|"Hit"| H["Return from cache"]
    C -->|"Miss"| DB[("Query database")]
    DB --> W["Write result to cache with a TTL"]
    W --> H2["Return to user"]
    U["Data changes in DB"] --> I["Delete the old copy from cache"]
    I -.->|"next request is a miss, so fresh data"| C
```
 
**What to cache:** small, read constantly, changes rarely (trending photos, popular profile cards).
**Redis does two jobs:** caching hot data **and** holding login sessions for stateless servers.
 
### New problem: the cache can show stale data
 
Two copies of the same data (cache and DB) can disagree. Example: a photo is deleted in the DB but is still served from the cache.
 
```mermaid
flowchart TD
    A{"What if users see old data for a few seconds?"}
    A -->|"Harmless: feed, trending, follower count"| B["TTL: let the entry expire"]
    A -->|"Harmful: privacy settings, permissions"| C["Active invalidation: delete from cache when the DB changes"]
    B --> B1["Simple, but stale up to the TTL<br/>Stagger TTLs to avoid a stampede"]
    C --> C1["Fresh instantly, but every write must remember to invalidate"]
```
 
**TTL (time to live):** the entry expires after N seconds. The "lazy" fix.
- ✅ No extra work
- ❌ Data can be stale for up to the TTL
**Active invalidation:** delete the cache entry the moment the DB data changes.
- ✅ Almost no stale window
- ❌ Every write path must remember to invalidate
**Typical starting TTLs** (rules of thumb, tune later):
 
| Data | Strategy |
|---|---|
| Home feed | ~30 s TTL |
| Trending list | ~60 s TTL |
| Profile card | A few minutes TTL |
| Privacy settings, permissions | **No TTL, active invalidation only** |
 
> The worst bugs are not an empty cache. They are a cache **confidently showing wrong data**.
 
### Cache stampede
 
A hot entry expires → thousands of requests miss at once → they all hit the DB with the same query.
 
**Defenses:**
- **Stagger TTLs** (e.g. 60 s and 61 s) so hot entries do not die together, or add random jitter
- Let **one request rebuild** the entry while the others wait or briefly get the old value
- **Refresh hot entries before** they expire
### When the cache is full: LRU
 
**LRU = Least Recently Used.** Evict the item nobody has accessed for the longest time.
 
> **Interview tip:** bring up the stampede *before* being asked. It is a strong signal that you think about failures, not only features.
 
---
 
## 9. Replication and Sharding
 
### Replication
 
**Problem:** one DB is a **single point of failure**, and it still answers every read.
**Fix:** keep **1 primary + 2 replicas** (a common setup). Cost goes up, so use all three.
 
**Reads** go to **all 3 copies**, spread by a load balancer
- This reduces the load on the primary
**Writes** go to the **primary only**
- Writing in several places creates conflicts: if one copy says X = 9 and another says X = 13, which is true?
- Replicas keep an open connection to the primary and **stream changes** from it.
- **Replication lag:** replicas are always slightly behind (often milliseconds).
- **Eventual consistency:** replicas are not identical right now, but will be.
**Eventual consistency:** reads may be slightly old
- Read from replicas (cheap, scales reads)
- Use for most of the photo app: others seeing a photo half a second late hurts no one
**Strong consistency:** every read returns the latest data
- Read from the primary (puts load back on the primary)
- Use when a user reads their **own** fresh data
**Lag bug:** Allen uploads a photo, refreshes his profile, and the read hits a lagging replica, so his photo seems missing. The data is **not lost**.
**Fix:** read your **own recent data from the primary**. Other users can read from replicas.
 
**Failover:** if the primary dies, **promote a replica** to primary. The app stays up.
 
> ⚠️ **Replicas are not backups.** A wrong `DELETE` on the primary is copied to every replica within milliseconds, so all three copies end up empty. Keep **backups** (snapshots stored away from the system) so Tuesday's disaster can be restored from Monday night.
 
### Sharding
 
**Problem:** the data no longer fits on one machine. Replicas cannot help, because each replica holds a full copy.
**Fix:** **sharding** splits data across many databases. Each slice is a **shard** (one shard ≈ one DB machine). Out of space? Add a shard.
 
- **Shard key:** the field used to decide where a row lives. For the photo app, `user_id`.
- Simplest rule: `shard = user_id % number_of_shards`. Example: ID 10 with 4 shards → 10 % 4 = **2**, so shard 2.
**Problem 1 — hot shard.** If celebrity accounts land on one shard, it gets far more load than the others. Choose a shard key that spreads load evenly.
 
**Problem 2 — adding a shard moves almost everything.** Changing from `% 4` to `% 5`:
 
| user_id | % 4 | % 5 | Moves? |
|---|---|---|---|
| 1 | 1 | 1 | No |
| 2 | 2 | 2 | No |
| 3 | 3 | 3 | No |
| 4 | 0 | 4 | **Yes** |
| 5 | 1 | 0 | **Yes** |
| 6 | 2 | 1 | **Yes** |
| 7 | 3 | 2 | **Yes** |
| 8 | 0 | 3 | **Yes** |
| 9 | 1 | 4 | **Yes** |
| 10 | 2 | 0 | **Yes** |
 
7 of 10 users move. At billions of photos that is a nightmare.
 
**Fix: consistent hashing.** The rule does not depend on the total shard count. Each shard owns a **range**, and a new shard takes a slice from **one neighbor only**.
 
| | Shard A | Shard B | Shard C | Shard D | Shard E (new) |
|---|---|---|---|---|---|
| Before | 0–24 | 25–49 | 50–74 | 75–99 | — |
| After | 0–24 | 25–49 | 50–74 | 88–99 | 75–87 |
 
Only users with IDs 75–87 move (~13%). Everyone else stays put. *(Simplified: real systems hash IDs onto a ring, often with virtual nodes.)*
 
> Use sharding **as late as possible**. Once data is split, joining it back together is the hardest thing to undo. Databases like MongoDB have sharding built in.
 
---
 
## 10. Final Architecture
 
```mermaid
flowchart TD
    U["User phone"] -->|"DNS lookup"| LB["Load Balancer"]
    LB --> APP
    subgraph APP["Stateless app servers"]
        S1["Server 1"]
        S2["Server 2"]
        S3["Server N"]
    end
    APP -->|"sessions + hot data"| RD[("Redis")]
    RD -.->|"cache miss"| RLB["Read Load Balancer"]
    APP -->|"writes"| P
    APP -->|"preferences, behavior"| MG[("MongoDB")]
    APP -->|"photo files"| OS[("Object storage, e.g. S3")]
    RLB --> P
    RLB --> R1
    RLB --> R2
    subgraph PG["PostgreSQL with indexes"]
        P[("Primary: all writes")]
        R1[("Replica 1")]
        R2[("Replica 2")]
    end
    P -->|"replication stream"| R1
    P -->|"replication stream"| R2
    PG -.->|"if data outgrows one machine"| SH["Sharding by user_id"]
```
 
| Component | Why it exists |
|---|---|
| Load Balancer | Spread traffic, skip dead servers |
| Stateless servers | Any server can serve any user, and servers are disposable |
| Redis | Fast hot data and shared sessions |
| PostgreSQL + indexes | Structured, relational data with fast queries |
| Replicas | Read scaling and failover |
| MongoDB | Flexible data (preferences, behavior) |
| Object storage | Durable storage for large photo files |
| Sharding | Only when data no longer fits on one machine |
 
---
 
## 11. Interview Cheat-Sheet
 
Read each question, answer it yourself, then expand.
 
<details>
<summary><b>"Design Instagram"</b>: how do you start?</summary>
**Say:** "I'll stay at the high level: components, data flow, trade-offs."
 
**Avoid:** jumping into servers or code without stating the altitude.
 
</details>
<details>
<summary><b>What do you do in the first 5 minutes?</b></summary>
**Say:** ask about users, read vs write, what can't be lost, and latency.
 
**Avoid:** starting to draw immediately.
 
</details>
<details>
<summary><b>How do you justify adding a component?</b></summary>
**Say:** tie it to an earlier requirement ("reads dominate, so a cache").
 
**Avoid:** adding components without a reason.
 
</details>
<details>
<summary><b>Monolith or microservices?</b></summary>
**Say:** monolith first, split for independent scaling or team size.
 
**Avoid:** "microservices because they're modern".
 
</details>
<details>
<summary><b>"Why not just buy a bigger server?"</b></summary>
**Say:** it's simple and buys time, but it has a ceiling and is a single point of failure, so scale out.
 
**Avoid:** defending only one extreme.
 
</details>
<details>
<summary><b>"Users are randomly logged out after scaling." Why?</b></summary>
**Say:** sessions live in each server's local memory, so move them to a shared store. Mention sticky sessions and why they are wrong.
 
**Avoid:** sticky sessions as the answer.
 
</details>
<details>
<summary><b>SQL or NoSQL?</b></summary>
**Say:** derive it from access patterns: relational data and joins, so SQL.
 
**Avoid:** "NoSQL because it scales".
 
</details>
<details>
<summary><b>How do you keep the cache and DB in sync?</b></summary>
**Say:** TTL where slightly old is fine, invalidation where it is not.
 
**Avoid:** just saying "add a cache".
 
</details>
<details>
<summary><b>A hot cache entry expires and thousands of requests miss at once. What happens?</b></summary>
**Say:** name the **cache stampede**, then give one defense (stagger TTLs, or let one request rebuild the entry).
 
**Avoid:** waiting for the interviewer to raise it.
 
</details>
<details>
<summary><b>The cache is full. What do you evict?</b></summary>
**Say:** **LRU**, the least recently used entry.
 
</details>
<details>
<summary><b>Do replicas protect my data?</b></summary>
**Say:** they help reads and failover, but they are **not** backups, because a bad delete is copied to every replica.
 
**Avoid:** "replicas protect my data".
 
</details>
<details>
<summary><b>When do you shard?</b></summary>
**Say:** as a last resort when data doesn't fit on one machine. Mention hot shards and consistent hashing.
 
**Avoid:** sharding early.
 
</details>
 
