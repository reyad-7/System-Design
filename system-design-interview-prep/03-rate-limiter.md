# Rate Limiter

> Problem: *"Design a rate limiter."*

>[🔗 Watch the Video](https://youtu.be/oz5c88cO5P8?t=2608)
---

## Table of Contents

1. [The Problem](#1-the-problem)
2. [Step 1: Clarify Requirements](#2-step-1-clarify-requirements)
3. [Step 2: Estimation](#3-step-2-estimation)
4. [Step 3: API and Placement](#4-step-3-api-and-placement)
5. [Step 4: High-Level Design](#5-step-4-high-level-design)
6. [Step 5: Deep Dives](#6-step-5-deep-dives)
7. [Step 6: Bottlenecks and Scaling](#7-step-6-bottlenecks-and-scaling)
8. [Follow-up Questions](#8-follow-up-questions)
9. [Takeaways](#9-takeaways)
10. [Final Design](#10-final-design)

---

## 1. The Problem

A rate limiter caps how many API calls one user can make. Past the cap, we stop serving that user's requests.

**Why we need one (using the URL shortener):** anyone can create an account and call the create endpoint. A user called *Shadow* writes a small loop and sends **1 million create calls in one hour**.
- The database fills with 1 million junk links
- Shadow keeps the servers busy, so real users see a slow system
- Shadow **did not hack anything**. They only called the API too many times

It is also a very common interview question on its own, and it is a core part of modern systems (ChatGPT, Claude and similar services all limit usage).

```mermaid
mindmap
  root((Rate Limiter))
    Requirements
      Count per account
      IP for anonymous users
      100 requests per minute
      Reject and do not queue
    Estimation
      50 bytes per user
      500 MB in total
      12k requests per second
      35k at peak
    API and placement
      Allowed or not
      429 plus Retry After
      Remaining and reset headers
      API gateway at the front door
    Algorithms
      Fixed window
      Sliding window log
      Token bucket
    Many gateways
      Local counters lie
      Shared Redis
      Atomic Lua script
    Bottlenecks
      One Redis is enough
      Keep Redis close
      Fail open or fail closed
    Follow ups
      Different rules per API
      Sharded Redis
      Local counter in gateway
```

---

## 2. Step 1: Clarify Requirements

Three questions change the design.

**1. How do we identify who is making the call?**

```mermaid
flowchart TD
    A["Incoming API request"] --> B{"Is the user logged in?"}
    B -->|"Yes"| C["Count per account"]
    B -->|"No"| D["Count per IP address"]
    C --> C1["Not fooled by shared offices<br/>or by changing IP addresses"]
    D --> D1["Weak, but it is the only identity we have<br/>an office of 300 people looks like one noisy user<br/>and attackers can change IPs easily"]
```

**Count per account when**
- ✅ The user is logged in, which is the normal app user
- ❌ It cannot help for requests where nobody is logged in yet

**Count per IP address when**
- ✅ The user is anonymous and the IP is all we have
- ❌ 300 people sharing one office connection look like one noisy user, so we would block all of them
- ❌ An attacker can keep changing their IP address

**Count per API key when**
- ✅ Clean for developers who are given a key
- ❌ Normal app users don't carry one, so it only covers a niche

**2. What is the limit per user?**
- Interviewer says: **100 requests per minute**
- If asked *"why 100?"*, don't invent a number confidently. Look at what a normal user actually does in a minute, then set the limit comfortably above that.

**3. What happens when a user crosses the limit: wait in a queue, or reject?**
- A request waiting in a queue is likely to be sent again by the user's app, so a queue creates **duplicate requests**
- Decision: **reject straight away**, but politely. The user must know they were limited and when they can try again.

> **Scope statement (say this out loud):** About 100 requests per minute per user. We count per account for logged-in users and per IP for anonymous ones. Extra requests are rejected with a clear message. A user under the limit should never notice the rate limiter exists.

---

## 3. Step 2: Estimation

Estimate only the numbers that decide something. Two matter here.

| Question | Assumption | Result |
|---|---|---|
| Memory per user | One counter and one timestamp | About **50 bytes**. For 10 million active users that is about **500 MB**, which fits in one machine's memory |
| Average traffic | 10M users × 100 requests per day = 1 billion per day | About **12,000 requests per second** |
| Peak traffic | 3× the average | About **35,000 requests per second** |

Two things to be clear about:
- **100 per day is an average per user. It is not the limit.** The limit is 100 per minute and exists for heavy users. A normal user makes about 100 requests in an entire day.
- Those daily requests don't arrive evenly. They come in a few short bursts when someone opens the app. That is why a per-minute limit catches abuse without ever touching normal use.

Keep **50 bytes** in mind. It comes back when we compare algorithms.

---

## 4. Step 3: API and Placement

### The API: one check

The rate limiter answers one question: **is this request allowed?**

- **Allowed:** the request goes through. The response also carries two small numbers, how many requests are left and when the limit resets, so a good user can slow down before ever being blocked
- **Not allowed:** respond with **429 Too Many Requests** and a **`Retry-After`** header (for example "try again in 40 seconds")
- Why the header matters: without it, a blocked user keeps retrying again and again, and the limiter ends up handling even more traffic than before

### Where it lives: the front door

This component rejects requests, so it should sit **as early as possible**. That is the **API gateway**, the first server every request passes through.

- ✅ At the gateway, a rejected request costs almost nothing
- ❌ Deep inside the system (say next to the database), a rejected request has already travelled through half the system for no reason

---

## 5. Step 4: High-Level Design

The simplest version: **one gateway server**, with one counter per user in its memory.

- A request from Alan arrives. We check Alan's counter
- If the counter is below 100 in the current minute, we add one and let the request through
- When the minute ends on the clock, the counter resets to zero
- If the counter reaches 100, we answer: *limit reached, try later*

This is the **fixed window** technique: each clock minute is one fixed window.

> Tell the interviewer: **"This simple version already works. Now let's find the hard part."**

---

## 6. Step 5: Deep Dives

### 5.1 The fixed window breaks at the edge

**Problem:** the window has sharp edges.

```mermaid
flowchart LR
    subgraph M1["Minute 1"]
        A["Last second<br/>Alan sends 100 requests<br/>all allowed"]
    end
    subgraph M2["Minute 2: counter reset to 0"]
        B["First second<br/>Alan sends 100 more<br/>all allowed"]
    end
    A -->|"clock ticks over"| B
    B --> C["200 requests in about 2 seconds<br/>while the limit says 100 per minute"]
```

Both bursts were legal, because they fall in two different clock minutes. The reset is the cause. So we stop using fixed windows, and the video offers two ways to count the last minute accurately.

#### Option 1: sliding window log

- Write down the **exact timestamp** of every request
- When a new request arrives, throw away timestamps older than 60 seconds and count what is left
- If the count has reached 100, reject. Otherwise add the new timestamp and let it through
- Example: 94 timestamps are inside the last minute, so Alan is allowed. Ten seconds later some old timestamps have dropped out, so the window has slid forward

**New problem: memory.** We store up to 100 timestamps per active user, about 2.5 KB instead of 50 bytes.

#### Option 2: token bucket

```mermaid
flowchart TD
    A["Request arrives"] --> B["Refill the bucket for the time that passed<br/>1.67 tokens per second, never above 100"]
    B --> C{"At least 1 token?"}
    C -->|"Yes"| D["Take one token<br/>allow the request<br/>report tokens left"]
    C -->|"No"| E["Reject with 429<br/>and a Retry-After header"]
```

- Every user has a bucket holding **100 tokens**. Each request takes one token out
- The bucket refills at **100 tokens per minute, about 1.67 per second**. An idle user's bucket just stays full
- Empty bucket means reject
- **What we store per user:** tokens left and the time of the last refill, about **50 bytes**

**Alan, again:** he drains all 100 tokens in 2 seconds. Then he can make about 2 calls per second, and he is **never fully locked out**, because the bucket keeps refilling.

**What the promise really is:** a token bucket does **not** guarantee a hard ceiling of 100 requests inside every 60-second window. A full bucket can be spent in one go, and after that the user gets a **sustained rate** of 1.67 per second. The burst is a number **we chose on purpose**, not an accident of where the clock resets. For a smaller burst, make the bucket smaller (say 20 tokens) without touching the sustained rate.

#### The three algorithms side by side

| Algorithm | Stored per user | For 10M users |
|---|---|---|
| Fixed window | One counter and one timestamp, about 50 bytes | About 500 MB |
| Sliding window log | Up to 100 timestamps, about 2.5 KB | About **25 GB** |
| Token bucket | Tokens left and last refill time, about 50 bytes | About 500 MB |

**Choose fixed window when**
- ✅ You want the simplest thing, with tiny memory
- ❌ A burst of up to double the limit can slip through at the window edge

**Choose sliding window log when**
- ✅ You need an **exact ceiling on every rolling 60 seconds**
- ❌ Memory grows with the limit. At 10,000 requests per minute it becomes infeasible

**Choose token bucket when** (our choice)
- ✅ Memory stays at about 50 bytes, whatever the limit is
- ✅ The sustained rate and the burst are two separate numbers, which is how real API limits are published
- ✅ A user is never fully locked out
- ✅ The bucket already knows the tokens left, the exact number we return to users in the headers
- ❌ It gives no hard ceiling per 60-second window
- Stripe, GitHub and most API gateways use it, according to the video

> **Interview tip:** put the honest comparison in front of the interviewer. Name what you give up (the exact ceiling of the sliding window) and why (memory).

---

### 5.2 Several gateways: local counters lie

A real system runs more than one gateway behind a load balancer, partly because a single gateway is a single point of failure.

**Problem:** each gateway keeps its own buckets in its own memory.

```mermaid
flowchart LR
    subgraph Local["Local buckets: the count lies"]
        direction TB
        LB1["Load Balancer"] --> G1["Gateway 1<br/>its own bucket for Alan"]
        LB1 --> G2["Gateway 2<br/>another bucket for Alan"]
        G1 -.-> N["Each gateway sees only part of Alan's requests<br/>so Alan effectively has several buckets"]
        G2 -.-> N
    end
    subgraph Shared["Shared Redis: one bucket per user"]
        direction TB
        LB2["Load Balancer"] --> H1["Gateway 1"]
        LB2 --> H2["Gateway 2"]
        H1 --> R[("Redis<br/>the only copy of Alan's bucket")]
        H2 --> R
    end
```

Add a third gateway and Alan gets even more calls. No gateway knows the real total.

**Fix:** move the buckets out of the gateways' memory into **one shared, fast place**: **Redis**. Every gateway asks Redis whether the user may make the call.

**New problem:** two gateways can change the same bucket at the same moment.

---

### 5.3 Two gateways, one bucket: the race

Checking a token bucket is **not one action**. It is three:
1. Read how many tokens are left
2. Calculate how many tokens to add for the time that passed
3. Write back the new value

```mermaid
sequenceDiagram
    participant G1 as Gateway 1
    participant G2 as Gateway 2
    participant R as Redis, 1 token left
    Note over G1,R: Without protection: three separate steps
    G1->>R: read tokens
    R-->>G1: 1 token
    G2->>R: read tokens
    R-->>G2: 1 token
    G1->>R: write 0 tokens
    G2->>R: write 0 tokens
    Note over G1,G2: Both allowed the request, but only one token existed
    Note over G1,R: With one atomic script
    G1->>R: run the script
    R-->>G1: allowed, 0 left
    G2->>R: run the script
    R-->>G2: rejected
```

**Fix: make the three steps one atomic operation.** Instead of the gateway doing the steps one by one over the network, we hand all three to Redis as **one small Lua script**. Redis runs the whole script in one go, and while it runs, no other gateway can touch Alan's bucket.

Now it does not matter how many gateways we run. The bucket is only ever changed by one request at a time.

---

## 7. Step 6: Bottlenecks and Scaling

Ask two questions: **what breaks first?** and **what can we never get wrong?**

**Is one Redis enough?**
- One Redis instance handles about **100,000 operations per second** (a rule of thumb)
- We need about 35,000 at peak, so one instance is enough, with room to grow

**What does the extra trip cost?**
- Every API request now makes one extra trip to Redis
- About **1 ms** if Redis sits close to the gateways
- About **50 ms** if Redis is in another region, and then the rate limiter becomes the slowest thing in the whole system
- So keep Redis **close** to the gateways

**What if Redis goes down?** The gateways cannot count. We must pick one of two failure modes, and this is the classic interview moment.

```mermaid
flowchart TD
    A["Redis is down: gateways cannot count"] --> B{"What are we protecting?"}
    B -->|"A normal product API"| C["Fail open: let everyone through<br/>blocking every real user is worse than<br/>one attacker for a few minutes"]
    B -->|"A sensitive endpoint such as login"| D["Fail closed: block everyone until Redis is back<br/>stops password-guessing attacks"]
    B -->|"Redis died because the system is already overloaded"| E["Be careful with fail open<br/>all traffic goes straight to the servers<br/>and can overload them"]
```

**Choose fail open when**
- ✅ It is a normal product API and availability matters most
- ❌ You accept the risk of abuse for a few minutes
- The video's example: Stripe says its API stays functional if the rate limiter store goes down

**Choose fail closed when**
- ✅ The limiter is the protection, for example login endpoints facing password guessing
- ❌ Every real user is blocked until Redis is back

> **Interview tip:** state the trade-off out loud. The answer depends on the kind of system you are protecting.

> **Closing summary (30 to 60 seconds):** The rate limiter lives at the API gateway, the front door. We count per account for logged-in users and per IP for anonymous traffic. Every user gets a token bucket of about 50 bytes, refilled at about 1.67 tokens per second: a sustained 100 requests a minute with a burst allowance on top. The buckets live in Redis, shared by all gateways, and each check runs as one atomic script, so the count stays correct no matter how many gateways touch the same bucket. When a user crosses the limit we return 429 with a retry note. If Redis fails, we fail open unless the endpoint is security-sensitive.

---

## 8. Follow-up Questions

The interviewer wants to see what you **change** without throwing the design away.

<details>
<summary><b>100 requests per minute can't be the right limit for every API. How do you handle that?</b></summary>

The limit is not one number sitting in the code. We keep a **small set of rules**, one per kind of API:

- **Read a URL:** a high limit, say 10,000 per minute
- **Create a URL:** a lower one, say 100 per minute, because creating costs far more resources
- **Login:** the strictest of all. Three calls back-to-back can already look like a bad actor

When a request arrives, the gateway looks up the rule for that API and uses the matching bucket.

</details>

<details>
<summary><b>The system now takes 1,000,000 requests per second. Is one Redis still enough?</b></summary>

**No**, and say so clearly. One Redis handles about 100,000 operations per second, so we need roughly **10 Redis instances**.

This divides cleanly, because Alan's bucket has nothing to do with John's. We decide which Redis holds which user, so every request for Alan lands on the **same** Redis (say Redis 1). The count stays correct, and the Redis instances never need to talk to each other. It is the same idea as the shard key in [sharding](./01-system-design-basics.md#9-replication-and-sharding).

**One issue is left.** Say Alan is over his limit but keeps hammering at 50,000 requests per second. Every request still triggers a Redis call to check the bucket, so Alan keeps Redis busy even though we allow nothing. The next question solves this.

</details>

<details>
<summary><b>Every request makes a network call to Redis. Can you avoid it?</b></summary>

**Yes.** Each gateway keeps a **small counter in its own memory** and syncs it with Redis every few hundred milliseconds, instead of asking Redis on every request. The video says Stripe does this.

- Once the gateway knows Alan is blocked, it **rejects his requests immediately**, with no network call. That also fixes the hammering problem above
- **Trade-off:** during those few hundred milliseconds before the next sync, the gateway does not know the exact count, so the limit is **slightly loose**

</details>

---

## 9. Takeaways

- **A rate limiter belongs at the front door.** Reject useless work before it becomes work
- **Remember the token bucket.** It is small, and it lets you set the sustained rate and the burst as two separate numbers
- **Local counters lie in distributed systems.** When several servers count the same thing, the count must live in **one shared place**, and the update must happen as **one atomic step**. This pattern comes back: making sure the same concert seat is never sold twice, or the same driver never sent to two riders, is the same problem in a new costume

**Related notes:** [Rate Limiting concept](https://github.com/reyad-7/System-Design/blob/main/seperate_concepts_I_face/RateLimiting.md)


---

## 10. Final Design

The whole process on one path: a request comes in, the gateway checks the user's bucket in Redis, and the request is either allowed or rejected.

```mermaid
flowchart TD
    U["Client"] --> LB["Load Balancer"]
    LB --> GW["API Gateway<br/>the rate limiter<br/>user = account, else IP"]
    GW --> R[("Redis<br/>one token bucket per user<br/>checked by one atomic script")]
    R --> D{"Token left?"}
    D -->|"Yes"| BE["Backend services"]
    D -->|"No"| X["429 + Retry-After<br/>sent back to the client"]
```

**What each piece does**
- **API gateway:** the front door, so rejected requests cost almost nothing (Step 3)
- **Redis:** one shared place for all buckets, so every gateway sees the same count (Step 5)
- **Token bucket with an atomic script:** a correct count even when two gateways touch the same bucket (Step 5)
- **429 with `Retry-After`:** tells the user when to try again (Step 3)
