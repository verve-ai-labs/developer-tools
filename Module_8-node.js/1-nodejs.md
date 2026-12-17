
# Introduction to Node.js

You will learn backend development using JavaScript and Node.js. This guide covers the fundamentals of Node.js, Express.js, REST APIs, databases, authentication, and testing.

---

## 1. Introduction to Node.js

Node.js is an open-source JavaScript runtime environment used to execute JavaScript outside the browser.

### Uses

- Backend development
- REST API development
- Real-time applications
- Microservices

### JavaScript vs Node.js

| JavaScript | Node.js |
|---|---|
| Programming language | Runtime environment |
| Runs in browsers and other environments | Executes JavaScript outside browsers |
| Used for frontend interactions | Commonly used for backend development |

## 2. Installation

Download Node.js:

https://nodejs.org/

Verify installation:

```bash
node -v
npm -v
```

**npm (Node Package Manager):** Used to install and manage project dependencies.

## 3. First Node.js Program

Create `app.js`:

```javascript
console.log("Welcome to Node.js!");
```

Run:

```bash
node app.js
```

## 4. Project Structure

```text
my-node-project/
│
├── node_modules/
├── src/
│   └── app.js
├── package.json
├── package-lock.json
└── README.md
```

- `node_modules/`: Installed packages.
- `src/`: Application source code.
- `package.json`: Project configuration and dependencies.
- `package-lock.json`: Exact dependency versions.

## 5. npm and package.json

Initialize a project:

```bash
npm init -y
```

### Important Commands

```bash
npm install express
npm uninstall express
npm install
npm list
npm update
```

`package.json` stores project information, dependencies, and scripts.

## 6. Node.js Modules

Modules make code reusable and maintainable.

### Types

- **Built-in:** fs, http, path, os.
- **Local:** Developer-created modules.
- **Third-party:** Express, Mongoose, Axios.

### Example

Create `math.js`:

```javascript
function add(a, b) {
    return a + b;
}

module.exports = add;
```

Import:

```javascript
const add = require("./math");

console.log(add(10, 20));
```

## 7. CommonJS and ES Modules

### CommonJS

```javascript
const fs = require("node:fs");
```

### ES Modules

```javascript
import fs from "node:fs";
```

ES Modules can be enabled using `"type": "module"` in `package.json`.

## 8. File System Module (fs)

Used to read, write, append, and delete files.

### Example

```javascript
const fs = require("node:fs");

// Read a file
fs.readFile("sample.txt", "utf8", (err, data) => {
    if (err) return console.log(err);
    console.log(data);
});

// Write a file
fs.writeFile("sample.txt", "Hello Node.js", err => {
    if (err) console.log(err);
});
```

## 9. Asynchronous Programming

Allows operations to complete without blocking the main JavaScript execution flow while waiting for I/O.

### Important Concepts

- **Callback:** Function passed to another function.
- **Promise:** Represents an asynchronous operation.
- **Async/Await:** Simplifies Promise-based code.

### Example

```javascript
async function getData() {
    return "Data received";
}

getData().then(console.log);
```

## 10. Event Loop

The Event Loop coordinates asynchronous execution in Node.js.

### Important Concepts

- Call Stack
- Event Loop
- Callback Queue
- Microtask Queue
- Node.js asynchronous APIs

## 11. HTTP Server

Node.js provides the HTTP module to create web servers.

### Example

```javascript
const http = require("node:http");

const server = http.createServer((req, res) => {
    res.writeHead(200, {
        "Content-Type": "text/plain"
    });

    res.end("Welcome to Node.js");
});

server.listen(3000);
```

Open:

http://localhost:3000

## 12. Express.js

Express.js is a lightweight Node.js framework used to build web applications and REST APIs.

Install:

```bash
npm install express
```

### Example

```javascript
const express = require("express");

const app = express();

app.get("/", (req, res) => {
    res.send("Welcome to Express.js");
});

app.listen(3000);
```

## 13. HTTP Methods

| Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Create data |
| PUT | Replace data |
| PATCH | Partially update data |
| DELETE | Remove data |

## 14. REST APIs and JSON

REST APIs enable communication between applications through HTTP.

JSON (JavaScript Object Notation) is a lightweight data exchange format.

### Example

```json
{
    "id": 1,
    "name": "John",
    "role": "Intern"
}
```

## 15. Middleware

Middleware functions execute during the request-response cycle.

### Common Uses

- Logging
- Authentication
- Validation
- Error handling
- Request body parsing

### Example

```javascript
app.use(express.json());

app.use((req, res, next) => {
    console.log(req.method, req.url);
    next();
});
```

## 16. Request Parameters

Express provides different ways to access request data:

- `req.params`: Route parameters.
- `req.query`: Query string parameters.
- `req.body`: Request body.

### Example

```javascript
app.get("/users/:id", (req, res) => {
    res.json({
        id: req.params.id
    });
});
```

## 17. Error Handling

Error handling manages application failures.

### Example

```javascript
app.use((err, req, res, next) => {
    res.status(500).json({
        error: "Internal Server Error"
    });
});
```

## 18. Environment Variables

Used to store application configuration separately from source code.

Install:

```bash
npm install dotenv
```

Create `.env`:

```env
PORT=3000
NODE_ENV=development
```

Load:

```javascript
require("dotenv").config();

const port = process.env.PORT || 3000;
```

**Important:** Never commit sensitive `.env` files to GitHub. Add `.env` to `.gitignore`.

## 19. Database Integration

Node.js supports databases such as:

- MongoDB
- MySQL
- PostgreSQL
- SQLite

**MongoDB:** NoSQL document database.

**Mongoose:** Library used to interact with MongoDB.

Install:

```bash
npm install mongoose
```

## 20. CRUD Operations

CRUD represents the four basic database operations.

| Operation | Purpose |
|---|---|
| Create | Add records |
| Read | Retrieve records |
| Update | Modify records |
| Delete | Remove records |

### Example

```javascript
const user = await User.create({
    name: "John",
    age: 22
});

const users = await User.find();

await User.findByIdAndUpdate(user._id, {
    age: 23
});

await User.findByIdAndDelete(user._id);
```

## 21. Authentication and Authorization

- **Authentication:** Verifies user identity.
- **Authorization:** Manages user permissions.
- **JWT:** A token format used to represent authentication claims.
- **bcrypt:** Can securely hash passwords.

## 22. Testing and Debugging

Testing verifies application functionality.

### Popular Tools

- Jest
- Mocha
- Supertest
- Postman
- Node.js Test Runner

### Debugging

```javascript
console.log("Debug message");
console.error("Error message");
```

---

## 24. Learning Resources

- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
- [npm Documentation](https://docs.npmjs.com/)
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)


