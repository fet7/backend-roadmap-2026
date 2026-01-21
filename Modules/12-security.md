# Module 12 — Security & Hardening

## 🎯 Module Goal
Learn to **secure your backend applications** and prepare them for production.
Focus on common vulnerabilities, secure coding practices, and server hardening.

---

## 📌 Topics

### 1. Input Validation & Sanitization
- Prevent SQL injection, XSS, and malicious payloads
- Libraries: `express-validator`, `validator.js`
- Validate all user input at API boundaries

**Practice:**
1. Add validation to signup/login routes
2. Sanitize strings to prevent XSS

---

### 2. HTTPS & Secure Communication
- Use HTTPS (TLS/SSL) for all API communication
- Redirect HTTP → HTTPS
- Certificates: Let’s Encrypt or cloud provider SSL

**Practice:**
1. Deploy Notes API with HTTPS on Render/Railway
2. Test that all endpoints redirect to HTTPS

---

### 3. Security Headers
- Use `helmet` to set headers
- Protect against common attacks: XSS, clickjacking, MIME sniffing

**Practice:**
1. Install `helmet`: `npm install helmet`
2. Add `app.use(helmet())` in your Express server

---

### 4. Authentication & Session Security
- Strong passwords & hashing (bcrypt)
- JWT secrets & expiration
- Refresh tokens for session management

**Practice:**
1. Ensure JWT has reasonable expiration
2. Store secrets in `.env` only

---

### 5. Rate Limiting & Brute Force Protection
- Protect login routes with `express-rate-limit`
- Limit repeated requests to sensitive endpoints

**Practice:**
1. Add stricter rate limiting to `/login`
2. Test multiple failed attempts

---

### 6. Logging & Auditing
- Keep logs of important actions (login, failed attempts)
- Avoid logging sensitive data (passwords, secrets)
- Optional: use centralized logging for production

**Practice:**
1. Log all login attempts (success/fail)
2. Ensure passwords are never logged

---

### 7. Dependency & Server Hardening
- Keep packages updated: `npm audit`
- Avoid unnecessary packages
- Use process manager (PM2) with proper permissions
- Limit server access, use firewall or cloud rules

**Practice:**
1. Run `npm audit` and fix vulnerabilities
2. Ensure Notes API runs with minimal privileges

---

## ✅ Module Project
**Secure Notes API for Production**
- Add input validation and sanitization
- Use HTTPS for all routes
- Add `helmet` headers
- Ensure JWT security and proper expiration
- Implement stricter rate limiting on login
- Audit dependencies and logs

---

## ✅ Mini-Checkpoint
After Module 12, you should be able to:
1. Secure user input and endpoints
2. Implement HTTPS and secure headers
3. Protect sensitive routes with rate limiting and strong auth
4. Maintain logs without exposing secrets
5. Audit dependencies and harden your server

---

## 📚 Suggested Resources
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Express Security Best Practices](https://expressjs.com/en/advanced/best-practice-security.html)
- FreeCodeCamp: Node.js Security Guide

---

## 📝 Notes Section
Create `/notes/module-12.md` to track:
- Security best practices and code snippets
- JWT and auth improvements
- Logging and rate limiting notes
- Audit and server hardening steps
