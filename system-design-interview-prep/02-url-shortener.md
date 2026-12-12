# URL Shortener

> Problem: *"Design a URL shortener like Bitly."*

[🔗 Watch the Video](https://www.youtube.com/watch?v=oz5c88cO5P8)

---

## Table of Contents

1. [The Problem](#1-the-problem)
2. [Final Design](#2-final-design)
3. [Step 1: Clarify Requirements](#3-step-1-clarify-requirements)
4. [Step 2: Estimation](#4-step-2-estimation)
5. [Step 3: API and Data Model](#5-step-3-api-and-data-model)
6. [Step 4: High-Level Design](#6-step-4-high-level-design)
7. [Step 5: Deep Dives](#7-step-5-deep-dives)
8. [Step 6: Bottlenecks and Scaling](#8-step-6-bottlenecks-and-scaling)
9. [Follow-up Questions](#9-follow-up-questions)
10. [Takeaways](#10-takeaways)

---

## 1. The Problem

A user pastes a long link and gets back a short, neat link. Anyone who clicks the short link is redirected to the original page.

It sounds almost too simple, and that is exactly why interviewers love it: the simple version works in five minutes, so the interview is about **finding the hard parts** (unique codes, one viral link, redirect behavior).

```mermaid
mindmap
  root((URL Shortener))
    Requirements
      No custom links
      Links never expire
      Analytics nice to have
    Estimation
      12 writes per second
      11k reads per second
      3.6B links in 10 years
      Read heavy 1000 to 1
    API and data
      Create
      Redirect
      short_code to long_url
      PostgreSQL plus index
    Code generation
      Hashing and collisions
      Counter plus base62
      Shuffle against guessing
      Atomic counter
    Reads
      Redis cache
      LRU eviction
      Hot key
      App memory and CDN
    Redirect
      301 permanent
      302 temporary
    Bottlenecks
      Cache is not the source of truth
      Replica and backups
      Counter blocks
```

---

## 2. Final Design

This is where we are heading. Steps 4 to 6 rebuild it piece by piece.

```mermaid
flowchart TD
    U["User"] -->|"POST: create short link"| APP
    U -->|"GET: open short link"| APP
    subgraph APP["App servers"]
        L["Local memory<br/>top few thousand hot links"]
        G["Code generator<br/>next number, shuffle, base62"]
    end
    APP -->|"check first"| RD[("Redis cache<br/>LRU eviction")]
    RD -.->|"miss: read DB once, then cache"| PG
    APP -->|"save short to long"| PG
    APP -->|"get a block of 10,000 numbers"| CT[("Global counter<br/>atomic increment")]
    subgraph PG["PostgreSQL with index on short_code"]
        P[("Primary")]
        R[("Replica")]
        P -->|"replication"| R
    end
    PG -.-> BK[("Regular backups")]
    APP -->|"302 redirect to long URL"| U
```

**Which step added what**
- **App server + PostgreSQL with an index on the short code:** Step 4, the simple version that already works
- **Counter + shuffle + base62:** Step 5, unique short codes with no collisions
- **Redis with LRU eviction:** Step 5, because reads are 1000:1 and a viral link is a hot key
- **Local memory on app servers:** Step 5, for the few thousand hottest links
- **302 redirect:** Step 5, so we keep analytics and can kill a bad link
- **Replica + backups:** Step 6, because the mapping table can never be lost
- **Counter blocks of 10,000:** Step 6, so the counter is no longer a single point of failure

---

## 3. Step 1: Clarify Requirements

Ask only questions whose answer **changes the design**. Three are enough here.

**1. Can users pick their own custom short links?**
- Why it matters: custom links change how codes get created
- Interviewer says: **no custom links**

**2. Do short links expire, or live forever?**
- Why it matters: expiry means cleanup work and an extra check on every click
- Interviewer says: **links live forever**

**3. Do we need analytics (how many times each link was opened)?**
- Why it matters: it decides what we are allowed to cache and how we redirect (see the 301 vs 302 section)
- Interviewer says: **nice to have, not required**

> **Scope statement (say this out loud):** We create a short link that redirects to the original link. No custom links, no expiry. Analytics is good to have if there is spare time.

---

## 4. Step 2: Estimation

Estimate only the numbers that decide something.

| Question | Assumption | Result |
|---|---|---|
| New links per day | 1 million | About **12 writes per second** (1M / 86,400 s). Any database handles that |
| Clicks per link | 1,000 | About 1 billion redirects per day, about **11,500 reads per second** |
| Links stored in total | 1M per day for 10 years | About **3.6 billion** rows |

**The conclusion that shapes everything:** for every link created there are about 1,000 clicks, so the system is **massively read-heavy**. Spend the effort on the redirect (read) path.

---

## 5. Step 3: API and Data Model

### API: two calls are enough

- **Create:** the user sends a long URL and gets back a short code
- **Redirect:** the browser asks for a short code and is sent to the long URL

### Data model: one table

```mermaid
erDiagram
    URL_MAPPING {
        string short_code PK
        string long_url
    }
```

*(An expiry-date column is added only if the interviewer asks, see follow-up 3.)*

### Which database?

A weak answer is *"we need scale, so NoSQL"*. A strong answer comes from the **access pattern**:

- ✅ We look up one long URL from one short code: a plain **key → value** shape
- ✅ No joins, nothing that touches many rows
- ✅ So **PostgreSQL with an index on `short_code`** handles it comfortably

---

## 6. Step 4: High-Level Design

The simple version that already works:

```mermaid
flowchart LR
    U["User"] -->|"1. create: long URL"| S["App server"]
    S -->|"2. make code, save"| DB[("PostgreSQL<br/>short_code, long_url")]
    S -->|"3. return short link"| U
    V["Anyone who clicks"] -->|"open short link"| S
    S -->|"look up long URL"| DB
    S -->|"redirect"| V
```

> Tell the interviewer: **"This simple version already works. Now let's find the hard part."**

We said the server "makes a code", but how? That is the first deep dive.

---

## 7. Step 5: Deep Dives

### 5.1 Generating the short code

**Two constraints:** the code must be **short** and must **never repeat**. If two links get the same code, one short URL points to two long URLs and everything breaks.

#### Option 1: hashing

Hash the long URL and keep the first 7 characters. The same input always gives the same output.

```mermaid
flowchart TD
    A["Long URL"] --> B["Hash function"]
    B --> C["Take the first 7 characters = candidate code"]
    C --> D{"Code already in the DB?"}
    D -->|"No"| E["Use it: save short to long"]
    D -->|"Yes: collision"| F["Add one extra character to the long URL"]
    F --> B
```

- **Problem:** two different URLs can share the same first 7 characters (a **collision**), so every create must check the DB first
- **New problem:** the fuller the table, the more collisions, the more retries, and creation gets slower as the system gets busier

#### Option 2: counter + base62

Keep one global counter. Every new link gets the next number, which is encoded in **base62** (digits, lowercase and uppercase letters = 62 symbols per position).

```mermaid
flowchart LR
    A["Global counter<br/>next number"] --> B["Shuffle<br/>secret reversible rule"]
    B --> C["Encode in base62<br/>0-9, a-z, A-Z"]
    C --> D["7-character short code"]
    D --> E[("Save short to long in PostgreSQL")]
```

- **Room to spare:** 7 characters give 62^7, about **3.5 trillion** codes, and we need only 3.6 billion in 10 years
- **No collisions and no retries**, no matter how full the table gets, because a counter never repeats

**Choose hashing when**
- ✅ You want the simplest thing and traffic is low
- ❌ Collisions grow as the table fills

**Choose a counter when**
- ✅ You need guaranteed uniqueness at scale (our case)
- ❌ It brings two new problems, below

#### New problem A: a counter is easy to guess

An attacker with one real short link decodes it from base62 back to a number, adds 1, encodes it again, and gets a valid link nobody shared with them. Repeat, and they walk through every link.

**Fix:** **shuffle the number before encoding** with a secret rule where every step is **reversible**, so two different numbers can never shuffle into the same result. Uniqueness is kept, and the codes look random from outside.

#### New problem B: two requests read the same counter

```mermaid
sequenceDiagram
    participant A as Request 1
    participant B as Request 2
    participant C as Counter at 100
    Note over A,C: Without protection
    A->>C: read
    C-->>A: 100
    B->>C: read
    C-->>B: 100
    A->>C: write 101
    B->>C: write 101
    Note over A,B: Both encode 100, so two links get the same code
    Note over A,C: With an atomic increment
    A->>C: increment and return
    C-->>A: 101
    B->>C: increment and return
    C-->>B: 102
```

**Fix:** only one request may read, increment, and store the counter at a time. The next request waits until those three steps are done.

---

### 5.2 Reads: the hot key

On a normal day: 1M links × 1,000 clicks is about **11,500 reads per second** (an average, peaks are higher). Each read asks a question whose answer **never changes**, so the DB repeats the same answer 1,000 times.

Now add a celebrity who posts one short link: millions of clicks, all asking for the **same** key. That is a **hot key**, the signature failure of a read-heavy system.

**Fix:** a **cache** (Redis, under 1 ms) in front of the database. The first click reads the DB once and fills the cache, and the remaining millions are served from the cache.

```mermaid
flowchart TD
    R["Click on a short link"] --> L{"In app server memory?<br/>top few thousand links"}
    L -->|"Hit"| OUT["302 redirect"]
    L -->|"Miss"| C{"In Redis?"}
    C -->|"Hit"| OUT
    C -->|"Miss"| DB[("PostgreSQL: read once")]
    DB --> W["Write into Redis"]
    W --> OUT
    classDef new fill:#fde68a,stroke:#b45309,color:#000
    class C new
```

**Why a URL shortener is a dream case for caching:** a short code always points to the same long URL. We write the mapping once and never update it, so the cache can **never serve a wrong answer**. Say this to the interviewer: *"I can cache this aggressively because the data never changes."*

**Extra layers**
- **LRU eviction:** cache memory is limited, so Redis drops entries nobody used recently. Popular links stay, dead links go
- **App server memory:** each server keeps its own copy of the top few thousand links, for the case where even Redis is overloaded
- **CDN:** servers across countries answer from the user's region (Tokyo gets its answer nearby instead of from Virginia)

---

### 5.3 Redirect type: 301 vs 302

```mermaid
sequenceDiagram
    participant U as Browser
    participant S as Our service
    participant L as Long URL site
    Note over U,L: 301: moved permanently
    U->>S: open short link
    S-->>U: 301 to long URL
    U->>L: open long URL
    Note over U: Browser remembers the answer
    U->>L: next click goes straight here, our service never sees it
    Note over U,L: 302: go there for now
    U->>S: open short link
    S-->>U: 302 to long URL
    U->>L: open long URL
    U->>S: next click asks us again
```

**Choose 301 when**
- ✅ You want less load and faster repeat clicks
- ❌ Clicks never reach you, so **analytics is impossible**
- ❌ You **lose control**: browsers have memorized the answer, so a link that turns out to be a scam page cannot be killed

**Choose 302 when**
- ✅ Every click flows through your service: you keep **analytics** and can **disable any link**
- ❌ You pay for more traffic

Most candidates pick 301 because "our mapping is permanent". Our decision: **302**, because the business may want click data or the power to kill a link. The exact browser behavior also depends on configuration and headers, so what matters in the interview is the reasoning.

---

## 8. Step 6: Bottlenecks and Scaling

Ask two questions: **what breaks first?** and **what can we never lose?**

**If Redis crashes**
- Every read lands on the database, so the system becomes **slow, but not wrong**
- When Redis returns, it refills as requests arrive
- Say it out loud: **the cache is a performance layer, not the source of truth**

**What we can never lose**
- **The mapping table.** Losing one row kills that link forever for everyone who has it. So PostgreSQL gets a **replica** and **regular backups**
- **The counter's no-repeat guarantee,** even after a crash. A repeated number means two links with the same code, which is what really breaks the system

> **Closing summary (30 to 60 seconds):** A click hits our servers. Most of the time the answer comes straight from the cache, and the user is redirected within milliseconds with a **302**, so we keep visibility and control. The database has replicas and backups because the mapping can never be lost. New links come from a global counter, shuffled and base62-encoded. Reads scale through caching, and writes were never the problem because the system is read-heavy.

---

## 9. Follow-up Questions

<details>
<summary><b>Two create requests arrive at the same instant. Can they get the same code?</b></summary>

This attacks the counter. **No**, we make the counter update atomic: only one request may read it, increment it, and store the new value at a time. The next request waits until those three steps are finished.

</details>

<details>
<summary><b>The counter is one shared thing. What happens when it goes down?</b></summary>

It is a **single point of failure**. Fix: instead of asking for one number at a time, each app server gets a **block of 10,000 numbers** in one call (server 1 gets 1,000,000 to 1,010,000, server 2 gets the next block, and so on). Servers hand out numbers from their block on their own, so the counter is touched rarely, and a short outage does not stop link creation.

</details>

<details>
<summary><b>We want links to expire after some time. What changes?</b></summary>

Add an **expiry date** column to the mapping table. On every redirect, compare the date with now. If it has passed, block the link or answer "does not exist". **Trade-off:** every redirect does one extra comparison.

</details>

---

## 10. Takeaways

- This was a **read-heavy** problem, so **caching** is the first tool: whenever you serve the same thing again and again, think cache
- Unique short codes: **counter + base62**, and know the **hashing** alternative with its collisions
- **301 vs 302** is a business decision about analytics and control, not about which sounds more correct

---

