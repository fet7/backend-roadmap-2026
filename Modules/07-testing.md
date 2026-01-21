# Module 07 — Testing & Quality

## 🎯 Module Goal
Ensure your backend code is **reliable and maintainable** by learning testing and quality practices.
Focus on **unit testing, integration testing, and API testing**.

---

## 📌 Topics

### 1. Introduction to Testing
- Why testing matters: reliability, refactoring, confidence
- Types of tests:
  - Unit tests
  - Integration tests
  - End-to-end (E2E) tests

**Practice:**
1. Identify functions in your API that could benefit from unit tests
2. Make a note of integration points (DB, routes, auth)

---

### 2. Unit Testing
- Using Jest or Mocha
- Testing individual functions/modules
- Mocking dependencies

**Practice:**
1. Install Jest: `npm install --save-dev jest`
2. Write a test for a simple function (e.g., sum or array filter)
3. Run tests using `npm test`

---

### 3. API / Integration Testing
- Testing endpoints
- Using Supertest with Express
- Mocking database responses for controlled tests

**Practice:**
1. Install Supertest: `npm install --save-dev supertest`
2. Write tests for GET `/notes` endpoint
3. Test POST `/notes` with valid and invalid data

---

### 4. Organizing Tests
- Separate folder: `/tests`
- Naming conventions: `*.test.js` or `*.spec.js`
- Setup & teardown hooks (`beforeAll`, `afterAll`)

**Practice:**
1. Create `/tests/notes.test.js`
2. Include tests for all CRUD routes
3. Use hooks to prepare mock data

---

### 5. Error Handling & Edge Cases
- Test invalid inputs, empty bodies, unauthorized access
- Ensure API responds correctly (status codes and messages)

**Practice:**
1. Write tests for invalid requests to `/notes`
2. Check that middleware properly blocks unauthorized access

---

## ✅ Module Project
**Test Notes API**
- Write tests for:
  - All CRUD endpoints
  - Authentication middleware
  - Error handling
- Ensure at least 80% of routes are tested
- Run tests automatically with `npm test`

---

## ✅ Mini-Checkpoint
After Module 7, you should be able to:
1. Write unit and integration tests
2. Test API endpoints with Supertest
3. Ensure proper error handling
4. Maintain a clean `/tests` structure

---

## 📚 Suggested Resources
- [Jest Official Docs](https://jestjs.io/)
- [Supertest NPM Docs](https://www.npmjs.com/package/supertest)
- FreeCodeCamp: Node.js Testing Guide

---

## 📝 Notes Section
Create `/notes/module-07.md` to track:
- Example unit tests and integration tests
- Test organization tips
- Common pitfalls & debugging techniques
