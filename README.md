# System Design Notes

> **System design is hard. This repo makes it less hard.**
> A structured, growing collection of notes from system design playlists — Mermaid diagrams, comparison tables, and Q&As included. Built to actually understand the concepts, not just watch the videos.

---

## Repo Structure

```
├── system_design_caleb_course/       # Playlist 1 — Videos 01–08
├── system-design-interview-prep/     # Playlist 2 — basics + interview problems
├── seperate_concepts_I_face/         # Standalone concepts, not tied to a video
└── README.md                         # You are here
```

---

## Playlist 1 — Caleb Course

All notes in this section are based on this playlist — highly recommended to watch alongside the notes:

[🔗 Watch the Playlist](https://youtube.com/playlist?list=PL_c9BZzLwBRLSs6x50D5WIH76VCUxJs9E&si=4iIgSbWFqBroQXqc)

| # | Title | Key Topics | File |
|---|---|---|---|
| 01 | Intro to Software Architecture | MVC, Monolith vs Microservices, Three-Tier Architecture, Request Flow | [video-01](./system_design_caleb_course/Video%2001%20%E2%80%94%20Introduction%20to%20Software%20Architecture%20%26%20System%20Design.md) |
| 02 | System Design Terminology | Availability, Reliability, Consistency, Scalability, Fault Tolerance, ACID, Sharding | [video-02](./system_design_caleb_course/Video%2002%20%E2%80%94%20System%20Design%20Terminology.md) |
| 03 | App Scalability | Load Balancer, Caching, CDN, Cache Invalidation, Stateless Backend, Microservices | [video-03](./system_design_caleb_course/Video%2003%20app%20scalability%20.md) |
| 04 | Horizontal & Vertical Scaling | Scaling Strategies, Diminishing Returns, Cost Crossover, Serverless, NoSQL vs Relational | [video-04](./system_design_caleb_course/Video%2004%20%E2%80%94%20Horizontal%20%26%20Vertical%20Scaling%3A%20A%20Deep%20Dive.md) |
| 05 | Global App Scaling | Data Centres, Availability Zones, Multi-Region, Geo DNS, Cross-Region DB Latency, Edge Workers | [video-05](./system_design_caleb_course/Video%2005%20%E2%80%94%20Global%20App%20Scaling%20.md) |
| 06 | CAP Theorem | CAP Theorem, Network Partitions, CP vs AP, Consistency vs Latency, Quorums | [video-06](./system_design_caleb_course/Video%2006%20%E2%80%94%20CAP%20Theorem%20.md) |
| 07 | Database Replication & Sharding | WAL, Read Replicas, Multi-Master, OLTP vs OLAP, Data Warehouse, Sharding | [video-07](./system_design_caleb_course/Video%2007%20%E2%80%94%20Database%20Replication%20%26%20Sharding%20.md) |
| 08 | NoSQL Databases | Aggregates, Schema Flexibility, MongoDB, Embedding vs Referencing, RF + Quorum, Snowflake IDs | [video-08](./system_design_caleb_course/Video%2008%20%E2%80%94%20Introduction%20to%20NoSQL%20Databases%20.md) |

---

## Playlist 2 — System Design Interview Prep

Beginner course: system design basics through one photo-sharing app, then a 6-step interview framework applied to real problems.

[🔗 Watch the Video](https://youtu.be/SE2KF-vxvS0)

| # | Title | Key Topics | File |
|---|---|---|---|
| 01 | System Design Basics (Photo App) | HLD vs LLD, Functional vs Non-Functional Requirements, Monolith vs Microservices, Vertical vs Horizontal Scaling, DNS & HTTPS, Load Balancer, Stateless Servers, SQL vs NoSQL, Indexing, Caching, Replication, Sharding | [notes](./system-design-interview-prep/01-system-design-basics.md) |
| 02 | URL Shortener | Counter + Base62, Hashing, Hot Keys, Caching, 301 vs 302 Redirects | *coming soon* |
| 03 | Rate Limiter | Token Bucket, Sliding Window, Redis Atomic Scripts, Fail Open vs Fail Closed | *coming soon* |

---

## Standalone Concepts

Topics that don't belong to a single video.

| Concept | File |
|---|---|
| Design Patterns | [design-patterns](./seperate_concepts_I_face/design-patterns/) |
| Idempotency | [idempotency](./seperate_concepts_I_face/idempotency.md) |
| Rate Limiting | [RateLimiting](./seperate_concepts_I_face/RateLimiting.md) |
| Transaction Isolation Levels | [Transaction Isolation Levels](./seperate_concepts_I_face/Transaction%20Isolation%20Levels.md) |
