# Module 09 — Caching & Performance

## 🎯 Module Goal
Learn to **improve API performance** by using caching techniques and optimizing data retrieval.

---

## 📌 Topics

### 1. Why Caching Matters
- Reduce response time
- Decrease load on database
- Improve user experience
- Use cases: frequently accessed data, expensive queries

**Practice:**
1. Identify an endpoint in Notes API that could benefit from caching

---

### 2. In-Memory Caching
- Store data temporarily in Node.js memory
- Use `Map` or simple objects for small-scale caching
- Pros: fast, easy to implement
- Cons: memory limits, not shared between servers

**Practice:**
1. Implement in-memory caching for GET `/notes`
2. Cache results for 10 seconds

---

### 3. External Caching with Redis
- What is Redis and why use it
- Install Redis locally or use cloud instance
- Connect Node.js to Redis
- Store/retrieve cached responses

**Practice:**
1. Install Redis: `npm install redis`
2. Cache GET `/notes` results in Redis for 30 seconds
3. Test cache hit and cache miss

---

### 4. Cache Invalidation Strategies
- Time-based (TTL)
- Manual invalidation on data update
- Stale-while-revalidate

**Practice:**
1. Invalidate cache when a note is created, updated, or deleted
2. Log cache hits and misses

---

### 5. Performance Optimization Tips
- Minimize database queries
- Use indexes for faster searches
- Pagination for large datasets
- Profile API endpoints using console.time or tools like `autocannon`

**Practice:**
1. Add pagination to `/notes` (already introduced in Module 5)
2. Log response time for GET `/notes`

---

## ✅ Module Project
**Optimize Notes API**
- Add caching for GET `/notes` using Redis or in-memory
- Ensure cache invalidates properly on updates
- Test performance improvement
- Optional: Log request timings

---

## ✅ Mini-Checkpoint
After Module 9, you should be able to:
1. Identify endpoints that benefit from caching
2. Implement in-memory or Redis caching
3. Handle cache invalidation
4. Measure and optimize API performance

---

## 📚 Suggested Resources
- [Redis Official Docs](https://redis.io/docs/)
- [Node.js Caching Techniques](https://www.digitalocean.com/community/tutorials/nodejs-caching)
- FreeCodeCamp: Redis & Node.js Integration

---

## 📝 Notes Section
Create `/notes/module-09.md` to track:
- Caching code snippets
- Invalidation strategies
- Performance measurement tips
