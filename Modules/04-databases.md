# Module 04 — Databases (PostgreSQL + SQL)

## 🎯 Module Goal
Learn to **store, query, and manage data** using PostgreSQL.
Connect your Express API to a database and replace in-memory storage with persistent storage.

---

## 📌 Topics

### 1. Introduction to Relational Databases
- What a relational database is
- Tables, rows, and columns
- Primary keys and foreign keys
- Relationships: one-to-one, one-to-many, many-to-many

**Practice:**
1. Draw a simple diagram of a Notes table
2. Identify primary key and potential fields

---

### 2. SQL Basics
- CRUD operations: SELECT, INSERT, UPDATE, DELETE
- Filtering: WHERE, LIKE, AND/OR
- Sorting: ORDER BY
- Aggregates: COUNT, SUM, AVG
- Joins (basic introduction)

**Practice:**
1. Create a table `notes(id SERIAL PRIMARY KEY, title TEXT, content TEXT)`
2. Insert 3 sample notes
3. Run queries to select all notes and filter by title

---

### 3. Connecting Node.js to PostgreSQL
- Install `pg` package
- Create a client or pool
- Perform queries from Node.js

**Practice:**
1. Install `pg`: `npm install pg`
2. Connect to a local database
3. Run a SELECT query and log results in Node.js

---

### 4. Parameterized Queries (Avoid SQL Injection)
- Using `$1`, `$2` placeholders
- Passing user input safely

**Practice:**
1. Write a query to insert a note using parameters
2. Test inserting dynamic data safely

---

### 5. Environment Config for Database
- Store DB credentials in `.env`
- Use `dotenv` to access host, port, user, password, database

**Practice:**
1. Add `.env` with your Postgres credentials
2. Use these variables in your Node.js connection

---

## ✅ Module Project
**Connect Notes API to PostgreSQL**
- Replace in-memory array with `notes` table
- Update all CRUD routes to interact with the database
- Test API endpoints with Postman or curl
- Optional: add timestamps (`created_at`, `updated_at`) to notes

---

## ✅ Mini-Checkpoint
After Module 4, you should be able to:
1. Design basic tables and relationships
2. Write SQL queries for CRUD operations
3. Connect Node.js API to PostgreSQL
4. Use parameterized queries for safety
5. Configure database credentials securely

---

## 📚 Suggested Resources
- [PostgreSQL Official Docs](https://www.postgresql.org/docs/)
- [MDN SQL Guide](https://developer.mozilla.org/en-US/docs/Glossary/SQL)
- FreeCodeCamp: SQL and Databases

---

## 📝 Notes Section
Create `/notes/module-04.md` to track:
- Table designs and SQL queries
- Connection snippets
- Important PostgreSQL commands and tips
