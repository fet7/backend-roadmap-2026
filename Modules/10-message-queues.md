# Module 10 — Message Queues & Async Work

## 🎯 Module Goal
Learn to **handle asynchronous background tasks** using message queues.
This allows you to process jobs like emails, reports, or notifications without blocking the main API.

---

## 📌 Topics

### 1. Introduction to Message Queues
- What are message queues
- Why use them: decouple tasks, scale async workloads
- Producer/consumer pattern

**Practice:**
1. Draw a simple diagram showing producer, queue, and consumer
2. Identify tasks in Notes API that could be async (e.g., sending email notifications)

---

### 2. Popular Tools
- Bull / BullMQ (Node.js + Redis)
- RabbitMQ (AMQP)
- Kafka (event streaming, advanced)

**Practice:**
1. Install Bull: `npm install bull`
2. Install Redis if not done (required by Bull)

---

### 3. Producer/Consumer Model
- Producer: adds a job to the queue
- Consumer: processes job in the background

**Practice:**
1. Create a job queue for sending a "Welcome Email" when a user signs up
2. Producer: enqueue job on signup
3. Consumer: simulate sending email with `console.log`

---

### 4. Job Management & Error Handling
- Retry failed jobs
- Job completion callbacks
- Job priorities
- Monitoring queues (Bull Board optional)

**Practice:**
1. Set retry attempts for failed jobs
2. Log job success or failure

---

### 5. Integrating with Your API
- Async jobs should not block main endpoints
- Example: POST `/signup` returns immediately, email is sent asynchronously

**Practice:**
1. Update Notes API to add a background task for notifications
2. Test that API responds immediately while job processes

---

## ✅ Module Project
**Async Welcome Email System**
- Implement a queue using Bull + Redis
- Producer: user signup enqueues job
- Consumer: processes job (console simulates email)
- Retry logic for failed jobs
- Optional: monitor queue with Bull Board

---

## ✅ Mini-Checkpoint
After Module 10, you should be able to:
1. Understand message queue concepts
2. Implement producer/consumer jobs in Node.js
3. Run async tasks without blocking main endpoints
4. Handle job retries and logging

---

## 📚 Suggested Resources
- [BullMQ Docs](https://docs.bullmq.io/)
- [Redis for Node.js Queues](https://redis.io/)
- FreeCodeCamp: Background Jobs & Async Processing

---

## 📝 Notes Section
Create `/notes/module-10.md` to track:
- Producer/consumer patterns
- Job creation and processing snippets
- Error handling and retries
