# Module 05 — REST API Design & Best Practices

## 🎯 Module Goal
Learn to design **clean, predictable, and professional REST APIs** that follow best practices.
Understand API standards, response conventions, versioning, and documentation.

---

## 📌 Topics

### 1. REST Principles
- Representational State Transfer (REST) basics
- CRUD operations mapped to HTTP methods:
  - GET → Read
  - POST → Create
  - PUT/PATCH → Update
  - DELETE → Delete
- Statelessness & resource-based URLs

**Practice:**
1. Map CRUD operations for a Notes API to proper HTTP methods
2. Create a diagram showing endpoints and actions

---

### 2. Status Codes
- 2xx → Success
- 4xx → Client errors
- 5xx → Server errors
- Use meaningful codes for API responses

**Practice:**
1. Update your Notes API to return proper status codes for each action
2. Write a small table mapping endpoints to status codes

---

### 3. Filtering, Sorting, Pagination
- Query parameters for filtering: `?title=example`
- Sorting: `?sort=created_at`
- Pagination: `?page=1&limit=10`

**Practice:**
1. Add filtering by title to `/notes`
2. Add pagination to GET `/notes`

---

### 4. API Versioning
- Why version APIs: backward compatibility
- Common approaches:
  - URL versioning: `/api/v1/notes`
  - Header versioning
- Prepare for future changes without breaking clients

**Practice:**
1. Prefix your Notes API with `/api/v1`
2. Document your reasoning in notes

---

### 5. API Documentation
- Swagger/OpenAPI basics
- Importance of documenting endpoints, inputs, and outputs
- Tools: Swagger UI, Postman

**Practice:**
1. Document all endpoints of your Notes API using Swagger or Postman
2. Include request body examples and expected responses

---

## ✅ Module Project
**Upgrade Notes API**
- Implement:
  - Filtering, sorting, and pagination
  - Proper status codes for all routes
  - API versioning (`/api/v1/notes`)
  - Basic Swagger documentation

---

## ✅ Mini-Checkpoint
After Module 5, you should be able to:
1. Map CRUD actions to REST methods
2. Handle filtering, sorting, and pagination
3. Version your API correctly
4. Return proper HTTP status codes
5. Document your API professionally

---

## 📚 Suggested Resources
- [REST API Tutorial](https://restfulapi.net/)
- [Swagger/OpenAPI Docs](https://swagger.io/docs/)
- FreeCodeCamp: RESTful API design

---

## 📝 Notes Section
Create `/notes/module-05.md` to track:
- REST principles and best practices
- Status codes table
- Pagination and filtering examples
- API versioning rationale
