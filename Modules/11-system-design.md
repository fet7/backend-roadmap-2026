# Module 11 — System Design Basics

## 🎯 Module Goal
Learn to **design scalable, maintainable backend systems**.
Understand how to structure applications, handle traffic, and make architecture decisions.

---

## 📌 Topics

### 1. Introduction to System Design
- What is system design and why it matters
- Components: API servers, databases, caching, message queues
- Scaling: vertical vs horizontal
- Load balancing basics

**Practice:**
1. Sketch a simple architecture for Notes API with database, cache, and queue
2. Identify potential bottlenecks

---

### 2. Application Layering
- Layers: Controllers, Services, Repositories
- Separation of concerns
- Benefits: easier testing, maintenance, and scaling

**Practice:**
1. Refactor Notes API to include:
   - Controllers → handle HTTP requests
   - Services → business logic
   - Repositories → database queries

---

### 3. Database Scaling Basics
- Read replicas
- Partitioning / Sharding
- Indexes for performance

**Practice:**
1. Consider how Notes API would handle 1 million notes
2. Identify queries that could benefit from indexes

---

### 4. API Rate Limiting & Throttling
- Protect server from excessive requests
- Libraries: `express-rate-limit`
- Concepts: requests per minute, per user/IP

**Practice:**
1. Install `express-rate-limit`
2. Limit API requests to 100 per minute per IP

---

### 5. Logging & Monitoring
- Centralized logging vs local logs
- Metrics: request times, error rates
- Tools: PM2, Grafana, Prometheus (optional advanced)

**Practice:**
1. Add basic logging of requests with timestamps
2. Monitor request counts per endpoint

---

## ✅ Module Project
**Notes API System Design Upgrade**
- Refactor code with layered architecture
- Add rate limiting
- Prepare for scaling (caching, database indexing)
- Optional: include monitoring/logging for production

---

## ✅ Mini-Checkpoint
After Module 11, you should be able to:
1. Understand basic system design principles
2. Structure backend applications with separation of concerns
3. Plan for scaling databases and caching
4. Implement rate limiting and basic monitoring

---

## 📚 Suggested Resources
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- FreeCodeCamp: Backend System Design

---

## 📝 Notes Section
Create `/notes/module-11.md` to track:
- Architecture sketches
- Layered code snippets
- Scaling considerations
- Rate limiting setup
