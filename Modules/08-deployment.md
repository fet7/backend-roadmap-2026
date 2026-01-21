# Module 08 — Deployment & DevOps Basics

## 🎯 Module Goal
Learn to **deploy your backend applications** and understand basic DevOps practices to run your APIs in real-world environments.

---

## 📌 Topics

### 1. Environment Variables
- Why environment variables are important
- Using `.env` files for secrets (DB credentials, JWT secrets)
- Accessing variables in Node.js via `process.env`

**Practice:**
1. Add `.env` file with `PORT=3000` and `DB_URL=...`
2. Update server and database connection to use these variables

---

### 2. Deployment Platforms
- Popular free or low-cost platforms: Render, Railway, Heroku
- Differences: Node.js support, DB hosting, environment configs
- Understanding public URLs and endpoints

**Practice:**
1. Sign up for Render or Railway
2. Deploy a simple "Hello World" Node.js app

---

### 3. Deployment Steps for Notes API
- Install dependencies on server
- Set environment variables
- Start server (use `node` or process managers like `PM2`)
- Test public endpoint

**Practice:**
1. Deploy your Notes API from GitHub repo
2. Test GET `/notes` from public URL

---

### 4. Logging & Monitoring
- Simple logging with `console.log` or `winston`
- Monitoring basic metrics: uptime, errors
- Health check endpoint (`/health` returning status OK)

**Practice:**
1. Add `/health` route returning `{ "status": "OK" }`
2. Log requests and errors to console or file

---

### 5. CI/CD Basics (Optional Advanced)
- Continuous Integration: automated testing on commits
- Continuous Deployment: auto-deploy on merge to main
- Tools: GitHub Actions, Render Auto Deploy

**Practice (Optional):**
1. Create GitHub Action to run tests on push
2. Trigger deployment automatically after tests pass

---

## ✅ Module Project
**Deploy Notes API**
- Hosted on Render or Railway
- Use environment variables for config
- Health endpoint implemented
- Optional: add CI/CD workflow with automated tests

---

## ✅ Mini-Checkpoint
After Module 8, you should be able to:
1. Deploy Node.js apps to the cloud
2. Configure environment variables securely
3. Monitor basic app health
4. Optional: implement CI/CD workflows

---

## 📚 Suggested Resources
- [Render Docs](https://render.com/docs)
- [Railway Docs](https://docs.railway.app/)
- GitHub Actions Docs
- FreeCodeCamp: Node.js Deployment Guide

---

## 📝 Notes Section
Create `/notes/module-08.md` to track:
- Deployment steps
- Environment variables usage
- Logging & monitoring setup
- CI/CD workflow notes
