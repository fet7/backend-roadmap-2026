# Module 06 — Authentication & Authorization

## 🎯 Module Goal
Secure your API by implementing **user authentication** and controlling access through **authorization**.
Learn industry-standard methods like password hashing and JSON Web Tokens (JWT).

---

## 📌 Topics

### 1. Password Hashing
- Why plain-text passwords are dangerous
- Use `bcrypt` for hashing and verifying passwords
- Salt and hash: `bcrypt.hash()` and `bcrypt.compare()`

**Practice:**
1. Install `bcrypt`: `npm install bcrypt`
2. Hash a sample password and verify it
3. Test incorrect password verification

---

### 2. User Signup and Login Flow
- Create `/signup` and `/login` routes
- Validate user input
- Store hashed password in database
- Generate JWT on successful login

**Practice:**
1. Add a `users` table with columns: `id`, `email`, `password`, `created_at`
2. Implement signup route storing hashed password
3. Implement login route returning JWT

---

### 3. JSON Web Tokens (JWT)
- What is JWT and how it works
- Signing tokens with a secret
- Validating tokens on protected routes

**Practice:**
1. Install `jsonwebtoken`: `npm install jsonwebtoken`
2. Generate a token on login
3. Protect `/notes` routes using a middleware that checks the token

---

### 4. Middleware for Protected Routes
- Create `authMiddleware` to check JWT
- Apply middleware to routes that require authentication

**Practice:**
1. Only logged-in users can create, update, or delete notes
2. Public users can only read notes (GET `/notes`)

---

### 5. Role-Based Authorization (Optional Advanced)
- Add roles: `user`, `admin`
- Middleware to restrict certain routes based on role

**Practice (Optional):**
1. Add `role` column to `users` table
2. Protect admin-only endpoints (e.g., deleting all notes)

---

## ✅ Module Project
**Secure Notes API**
- Implement:
  - User signup/login
  - Password hashing with bcrypt
  - JWT-based authentication
  - Middleware to protect routes
  - Optional: Role-based access control

**Test:**
- Use Postman to test signup, login, and protected routes.

---

## ✅ Mini-Checkpoint
After Module 6, you should be able to:
1. Hash and store passwords securely
2. Implement login/signup with JWT
3. Protect API routes with middleware
4. Optional: Restrict actions based on user roles

---

## 📚 Suggested Resources
- [JWT.io Introduction](https://jwt.io/introduction/)
- [bcrypt NPM Docs](https://www.npmjs.com/package/bcrypt)
- FreeCodeCamp: Node.js Authentication

---

## 📝 Notes Section
Create `/notes/module-06.md` to track:
- Hashing and JWT code snippets
- Auth middleware examples
- Role-based access notes
