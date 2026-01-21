# Module 02 — Node.js Core

## 🎯 Module Goal
Learn how **JavaScript works on the server** using Node.js.
Understand its runtime, async behavior, core modules, and how to build simple server applications.

---

## 📌 Topics

### 1. Introduction to Node.js
- What is Node.js and why use it
- Node.js vs browser JS
- Event-driven architecture
- Single-threaded, non-blocking I/O

**Practice:**
1. Install Node.js and check version: `node -v`
2. Run a simple `console.log("Hello Node")` file

---

### 2. Node.js Core Modules
- `fs` — file system operations
- `http` — creating a basic server
- `path` — file and directory paths
- `process` — environment and process info
- `os` — operating system info

**Practice:**
1. Create a text file and read it with `fs.readFile`
2. Create a basic server that responds with "Hello Node" using `http`

---

### 3. npm & Packages
- What is npm (Node Package Manager)
- Installing packages: `npm install <package>`
- `package.json` basics
- `scripts` section

**Practice:**
1. Initialize your project: `npm init -y`
2. Install a package like `chalk`
3. Use it to color console output

---

### 4. Asynchronous Programming
- Callbacks
- Promises
- async/await
- Error handling in async functions

**Practice:**
1. Write a function that returns a Promise and resolves after 2 seconds
2. Use `async/await` to call it and log the result
3. Handle errors with try/catch

---

### 5. Simple HTTP Server
- Using the `http` module
- Responding with JSON
- Handling basic routes

**Practice:**
1. Create a server on port 3000
2. Respond with JSON `{ "message": "Hello Node!" }`
3. Add a second route `/status` returning `{ "status": "OK" }`

---

## ✅ Mini-Checkpoint
After completing Module 2, you should be able to:
1. Explain Node.js architecture and event loop
2. Use core Node.js modules for file, path, process operations
3. Manage packages with npm
4. Write async functions using Promises and async/await
5. Build a basic HTTP server responding with JSON

---

## 📚 Suggested Resources
- [Node.js Official Docs](https://nodejs.org/en/docs/)
- [MDN Asynchronous JS](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous)
- [FreeCodeCamp Node.js Crash Course](https://www.freecodecamp.org/news/node-js-crash-course/)

---

## 📝 Notes Section
Create `/notes/module-02.md` to record:
- Key Node.js concepts
- Example server scripts
- Async patterns and usage notes
