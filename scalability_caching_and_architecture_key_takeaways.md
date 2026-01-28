# Scalability, Caching, and Architecture — Key Takeaways

This document summarizes the core concepts we discussed around **scalability**, **replication**, **NoSQL**, **caching**, and **.NET architecture**.

---

## 1. AMIs vs Containers

### AMI (Amazon Machine Image)
- A **snapshot of an entire machine** (OS + runtime + app code).
- Used to create **identical server clones**.
- Scaling unit = **virtual machines**.
- Startup time = minutes.
- Best for immutable infrastructure, but slow for frequent deploys.

### Docker / Containers
- A **snapshot of an application**, not a machine.
- Shares host OS kernel; includes app + dependencies only.
- Scaling unit = **processes (containers)**.
- Startup time = seconds.
- Enables fast CI/CD, microservices, and orchestration (Kubernetes, ECS).

**Mental model:**
> AMIs clone machines; Docker clones applications.

---

## 2. Master–Slave (Primary–Replica) Replication

- **Does NOT split the database**.
- Master and all slaves store the **entire dataset**.
- Writes go to the **master**.
- Reads are served from **replicas**.

### Purpose
- Scale **reads**
- Improve availability

### Limitation
- Does not scale writes

**Replication ≠ Sharding**
- Replication = copying data
- Sharding = partitioning data

---

## 3. Why NoSQL Is More Scalable

NoSQL databases are designed for **horizontal scaling**.

### Key reasons
- Simple data models (key-value, document, wide-column)
- Denormalization instead of joins
- Built-in sharding and replication
- Tunable or eventual consistency
- Assumes machines will fail

### Tradeoff
- Weaker consistency guarantees
- Less powerful ad-hoc querying

**Core idea:**
> NoSQL scales by reducing coordination between machines.

---

## 4. Caching Strategies

### Dataset (Query Result) Caching
- Caches raw DB query results
- Example: list of rows
- Still requires business logic on cache hits

### Object Caching (Preferred)
- Caches **fully assembled business objects**
- Combines multiple tables + computed fields
- Returned directly to caller

**Analogy:**
- Dataset caching = ingredients
- Object caching = finished meal

---

## 5. Redis Object Caching (Cache-Aside Pattern)

### What is cached
- Serialized business object (JSON / binary)

### Flow
1. Read from Redis
2. If hit → return object
3. If miss → query DB → assemble object → cache → return

### Invalidation
- On write: update DB → delete cache key
- Cache is never the source of truth

---

## 6. MVC and Object Caching in .NET

- MVC helps **organize responsibilities**, but does not enable caching by itself.
- Controllers should be thin.
- **Service layer** assembles business objects and applies caching.

### Correct layering
```
Controller
   ↓
Service  ← caching here
   ↓
Repository
   ↓
Database
```

---

## 7. Repositories and Database Modifications

### Repositories (`IUserRepository`, `IFollowRepository`)
- Encapsulate **database access**
- Contain SQL / ORM logic
- Modify the database

### Service Layer
- Coordinates multiple repositories
- Applies business rules
- Builds DTOs / domain objects
- Handles caching and invalidation

**Rule of thumb:**
- Repositories talk to DB
- Services talk to repositories
- Cache lives in services

---

## One-Line Summary

> Modern scalable systems use containers for fast deployment, replication for read scaling, NoSQL for horizontal growth, and object-level caching in the service layer to avoid unnecessary database work.

