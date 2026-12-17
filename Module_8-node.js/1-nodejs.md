# Introduction to Node.js

Node.js is an open-source JavaScript runtime environment used to execute JavaScript outside the browser.

Uses:

Backend development
**REST** **API** development
Real-time applications
Microservices

## JavaScript vs Node.js

JavaScript	Node.js
Programming language	Runtime environment
Runs in browsers and other environments	Executes JavaScript outside browsers
Used for frontend interactions	Commonly used for backend development

## Installation

Download Node.js: [https://nodejs.org/](https://nodejs.org/)

Verify installation:

```
bash node -v npm -v
```

npm (Node Package Manager): Used to install and manage project dependencies.

## First Node.js Program

Create app.js:

```
javascript console.log(*Welcome to Node.js!*);
```

Run:
```
bash node app.js
```

## Project Structure

```
text my-node-project/ ├── node_modules/ ├── src/ │   └── app.js ├── package.json ├── package-lock.json └── **README**.md
```

node_modules: Installed packages.
src: Application source code.
package.json: Project configuration and dependencies.
package-lock.json: Exact dependency versions.
6. npm and package.json

Initialize a project:

bash npm init -y

Important commands:

bash npm install express npm uninstall express npm install npm list npm update

package.json stores project information, dependencies and scripts.

## Node.js Modules

Modules make code reusable and maintainable.

Types:

Built-in: fs, http, path, os. Local: Developer-created modules. Third-party: Express, Mongoose, Axios.

Example:

javascript
function add(a, b) {
    return a + b;
}

module.exports = add;

Import:

javascript const add = require(*./math*); console.log(add(10, 20));

## CommonJS and ES Modules

CommonJS:

javascript const fs = require(*fs*);

ES Modules:

javascript import fs from *node:fs*;

ES Modules can be enabled using *type*: *module* in package.json.

## File System Module (fs)

Used to read, write, append and delete files.

javascript const fs = require(*fs*);

// Read
fs.readFile(*sample.txt*, *utf8*, (err, data) => {
    if (err) return console.log(err);
    console.log(data);
});

// Write
fs.writeFile(*sample.txt*, *Hello Node.js*, err => {
    if (err) console.log(err);
});

## Asynchronous Programming

Allows operations to complete without blocking the main JavaScript execution flow while waiting for I/O.

Callback: Function passed to another function.
Promise: Represents an asynchronous operation.
Async/Await: Simplifies Promise-based code.
javascript
async function getData() {
    return *Data received*;
}

getData().then(console.log);

## Event Loop

The Event Loop coordinates asynchronous execution in Node.js.

Important concepts:

### Call Stack

### Event Loop ### Callback Queue ### Microtask Queue Node.js asynchronous APIs ## HTTP Server

Node.js provides the **HTTP** module to create web servers.

javascript const http = require(*http*);

const server = http.createServer((req, res) => {
    res.writeHead(**200**, {
    *Content-Type*: *text/plain*
    });
    res.end(*Welcome to Node.js*);
});

server.listen(**3000**);

Open: [http://localhost:**3000**](http://localhost:**3000**)

## Express.js

Express.js is a lightweight Node.js framework used to build web applications and **REST** APIs.

Install:

bash npm install express

Example:

javascript const express = require(*express*); const app = express();

app.get(*/*, (req, res) => {
    res.send(*Welcome to Express.js*);
});

app.listen(**3000**);

## HTTP Methods

Method	Purpose
**GET**	Retrieve data
**POST**	Create data
**PUT**	Replace data
**PATCH**	Partially update data
**DELETE**	Remove data
## REST APIs and JSON

**REST** APIs enable communication between applications through **HTTP**.

**JSON** (JavaScript Object Notation) is a lightweight data exchange format.

Example:

json
{
    *id*: 1,
    *name*: *John*,
    *role*: *Intern*
}

## Middleware

Middleware functions execute during the request-response cycle.

Common uses:

Logging Authentication Validation Error handling Request body parsing javascript app.use(express.json());

app.use((req, res, next) => {
    console.log(req.method, req.url);
    next();
});

## Request Parameters

req.params: Route parameters. req.query: Query string parameters. req.body: Request body.

Example:

javascript
app.get(*/users/:id*, (req, res) => {
    res.json({ id: req.params.id });
});

## Error Handling

Error handling manages application failures.

javascript
app.use((err, req, res, next) => {
    res.status(**500**).json({
    error: *Internal Server Error*
    });
});

## Environment Variables

Used to store application configuration separately from source code.

Install:

bash npm install dotenv

Create .env:

env **PORT**=**3000** NODE_ENV=development

Load:

javascript require(*dotenv*).config();

const port = process.env.**PORT** || **3000**;

Important: Never commit sensitive .env files to GitHub. Add .env to .gitignore.

## Database Integration

Node.js supports databases such as:

MongoDB MySQL PostgreSQL SQLite

MongoDB: NoSQL document database.

Mongoose: Library used to interact with MongoDB.

Install:

bash npm install mongoose

## CRUD Operations

Operation	Purpose
Create	Add records
Read	Retrieve records
Update	Modify records
Delete	Remove records

Example:

javascript
const user = await User.create({
    name: *John*,
    age: 22
});

const users = await User.find();

await User.findByIdAndUpdate(user._id, {
    age: 23
});

await User.findByIdAndDelete(user._id);

## Authentication and Authorization

Authentication verifies user identity. Authorization manages user permissions. **JWT** is a token format used to represent authentication claims. bcrypt can securely hash passwords. ## Testing and Debugging

Testing verifies application functionality.

Popular tools:

Jest Mocha Supertest Postman Node.js Test Runner

Debugging:

javascript console.log(*Debug message*); console.error(*Error message*);

## Learning Roadmap

Week	Topics
1	Node.js, npm and modules
2	File System and asynchronous programming
3	Event Loop and **HTTP** server
4	Express.js and **REST** APIs
5	MongoDB and **CRUD**
6	Authentication, testing and mini project
## Learning Resources
Node.js Documentation
npm Documentation
Express.js Documentation
MongoDB Documentation
**MDN** JavaScript Guide
### Practical Exercises

See Node.js Practical Exercises.

### Expected Outcome

Interns should be able to build, test and document a basic backend application using Node.js, Express.js and MongoDB.
