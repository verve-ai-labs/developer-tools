# JavaScript Fundamentals

Before working on real projects, interns should understand the following ten fundamental concepts.

## 1. Variables and Data Types

**Variables** are containers used to store information in a program.

JavaScript uses three main variable declaration keywords:

- `let` – Declares a variable whose value can change.
- `const` – Declares a variable that cannot be reassigned.
- `var` – An older way of declaring variables.

**Data Types** describe the type of information stored in a variable.

| Data Type | Explanation | Example |
|---|---|---|
| String | Stores text. | `"Alex"` |
| Number | Stores numbers. | `20` |
| Boolean | Stores true or false. | `true` |
| Null | Represents an intentionally empty value. | `null` |
| Undefined | A variable without an assigned value. | `let x;` |
| Object | Stores related information as key-value pairs. | `{name: "Alex"}` |

**Example:**

```javascript
let studentName = "Alex";
let age = 20;
const isStudent = true;

console.log(studentName);
console.log(age);
console.log(isStudent);
```

<img width="368" height="54" alt="image" src="https://github.com/user-attachments/assets/b05465b3-871b-4236-9b97-ae25c37442c1" />


**Why is it important?** 

Variables allow developers to store and manage information such as names, ages, prices and user details.

## 2. Operators

**Operators** are symbols used to perform calculations, comparisons and logical operations.

| Type | Operators | Purpose |
|---|---|---|
| Arithmetic | `+`, `-`, `*`, `/`, `%`, `**` | Perform calculations. --> `**`=Exponentiation | 
| Assignment | `=`, `+=`, `-=`, `*=`, `/=` | Assign or update values. |
| Comparison | `==`, `===`, `!=`, `!==`, `>`, `<`, `>=`, `<=` | Compare values. `==` --> Equal to , `===` --> equal value and equal type |
| Logical | `&&`, `ll`, `!` | Combine or reverse conditions. |

**Example:**

```javascript
let price = 100;
let discount = 20;

let finalPrice = price - discount;

console.log(finalPrice); // 80

console.log(price >= 50); // true
```

<img width="367" height="44" alt="image" src="https://github.com/user-attachments/assets/a421f839-9f68-48a7-b5fb-a38be416157c" />



**Why is it important?** 

Operators are used for calculations, discounts, comparisons, login validation and decision-making.

## 3. Conditional Statements

**Conditional statements** allow a program to make decisions depending on whether a condition is true or false.

Main types:

- `if` – Executes code when a condition is true.
- `else` – Executes code when the condition is false.
- `else if` – Checks additional conditions.
- `switch` – Selects code based on different possible values.

**Example:**

```javascript
let mark = 75;

if (mark >= 80) {
    console.log("Grade A");
} else if (mark >= 60) {
    console.log("Grade B");
} else if (mark >= 40) {
    console.log("Grade C");
} else {
    console.log("Fail");
}
```

<img width="365" height="29" alt="image" src="https://github.com/user-attachments/assets/cdf0e826-d151-456d-b28f-d144234efe80" />


**Why is it important?** 

Conditional statements are used in login systems, form validation, grading systems and payment applications.

## 4. Loops

**Loops** are programming structures used to repeat a block of code multiple times.

Main types:

- `for` – Repeats code a specific number of times.
- `while` – Repeats code while a condition is true.
- `do...while` – Executes code at least once before checking the condition.
- `for...of` – Iterates through values in an array or another iterable.

**Example:**

```javascript
let students = ["Alex", "John", "Sarah"];

for (let student of students) {
    console.log(student);
}
```

**Output:**

<img width="356" height="57" alt="image" src="https://github.com/user-attachments/assets/60f13f3c-2aa1-4ba6-9aa5-db3485e02fd4" />


```text
Alex
John
Sarah
```

**Why is it important?** 

Loops help developers process lists, display records and repeat tasks without writing the same code repeatedly.

## 5. Functions

**Functions** are reusable blocks of code designed to perform specific tasks.

Important concepts:

- **Function Declaration:** Creates a function using the `function` keyword.
- **Parameters:** Variables that receive information.
- **Arguments:** Actual values passed to a function.
- **Return:** Sends a result back from a function.
- **Arrow Function:** A shorter way of writing a function using `=>`.

**Example:**

```javascript
function addNumbers(a, b) {
    return a + b;
}

console.log(addNumbers(10, 20)); // 30
```

<img width="365" height="29" alt="image" src="https://github.com/user-attachments/assets/5450d8df-fd7b-415e-a1f2-58ab20508f20" />


**Arrow Function:**

```javascript
const multiply = (a, b) => a * b;

console.log(multiply(5, 4)); // 20
```

<img width="373" height="30" alt="image" src="https://github.com/user-attachments/assets/27e404b3-059b-42cf-9ffb-35feaa124775" />


**Why is it important?** 

Functions reduce code repetition and make applications easier to organise and maintain.

## 6. Arrays and Objects

**Arrays** store multiple values in an ordered list.

**Example:**

```javascript
let students = ["Alex", "John", "Sarah"];

console.log(students[0]); // Alex
```

<img width="373" height="30" alt="image" src="https://github.com/user-attachments/assets/6dec4ac1-03f1-4216-aacf-336be989956c" />

Array indexes start from zero.

### Common Array Methods

| Method | Purpose |
|---|---|
| `push()` | Adds an element at the end. |
| `pop()` | Removes the last element. |
| `shift()` | Removes the first element. |
| `unshift()` | Adds an element at the beginning. |
| `map()` | Creates a new array by transforming elements. |
| `filter()` | Selects elements that match a condition. |
| `forEach()` | Executes a function for each element. |
| `find()` | Finds the first matching element. |

**Objects** store related information using key-value pairs.

**Example:**

```javascript
let student = {
    name: "Alex",
    age: 20,
    course: "Web Development"
};

console.log(student.name); // Alex
```

<img width="370" height="29" alt="image" src="https://github.com/user-attachments/assets/52451078-fd50-445c-b983-0f1b27e3376f" />

**Array of Objects:** 

Stores multiple records, with each record containing different properties.

```javascript
let students = [
    { name: "Alex", age: 20 },
    { name: "John", age: 22 }
];

console.log(students[0].name); // Alex
```

<img width="370" height="29" alt="image" src="https://github.com/user-attachments/assets/0944b31f-c79c-42ed-ba16-ad9a7252e73e" />


**Why is it important?** 

Arrays and objects help organise student records, product information, user details and other application data.

## 7. DOM Manipulation

**DOM (Document Object Model)** is the browser's structured representation of an HTML webpage.

**DOM Manipulation** means using JavaScript to access, change, add or remove webpage elements.

### Important DOM Methods and Properties

| Method / Property | Purpose |
|---|---|
| `getElementById()` | Selects an element by ID. |
| `querySelector()` | Selects the first matching element. |
| `querySelectorAll()` | Selects all matching elements. |
| `textContent` | Gets or changes text. |
| `innerHTML` | Gets or changes HTML content. |
| `style` | Changes CSS styles. |
| `classList` | Adds, removes or toggles CSS classes. |
| `createElement()` | Creates a new HTML element. |
| `appendChild()` | Adds an element inside another element. |
| `remove()` | Removes an element. |

**Example:**

```html
<h1 id="heading">Welcome</h1>
```

```javascript
document.getElementById("heading").textContent =
    "Welcome to JavaScript";
```

**Why is it important?** 

DOM manipulation allows developers to update webpage content and create interactive user interfaces.

## 8. Events and Event Listeners

**Events** are actions that happen on a webpage, such as clicking a button, typing text or submitting a form.

**Event Listeners** allow JavaScript to detect these actions and execute code in response.

### Common Events

| Event | Purpose |
|---|---|
| `click` | Detects a mouse click. |
| `submit` | Detects form submission. |
| `input` | Detects changes to input values. |
| `change` | Detects committed input changes. |
| `keydown` | Detects a key press. |
| `keyup` | Detects a key release. |
| `mouseover` | Detects when the mouse moves over an element. |
| `mouseout` | Detects when the mouse leaves an element. |

**Example:**

```javascript
document.getElementById("myButton").addEventListener("click", function() {
    alert("Button clicked!");
});
```

**Why is it important?** 

Events make websites interactive by allowing them to respond to user actions.

## 9. JSON and APIs

**JSON (JavaScript Object Notation)** is a lightweight text format used to store and exchange information between applications.

**Example:**

```json
{
    "name": "Alex",
    "age": 20,
    "course": "Web Development"
}
```

### Important JSON Methods

- `JSON.stringify()` – Converts a JavaScript value into a JSON string.
- `JSON.parse()` – Converts a JSON string into a JavaScript value.

**API (Application Programming Interface)** allows different applications to communicate and exchange information.

For example, a weather application can retrieve weather information from an external service through an API.

### HTTP Methods

- `GET` – Retrieves information from a server.
- `POST` – Sends information to a server.

**Fetch API** allows JavaScript to send HTTP requests and retrieve information.

**Example:**

```javascript
fetch("https://jsonplaceholder.typicode.com/users")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.log("Error:", error));
```

**Why is it important?** 

JSON and APIs allow applications to retrieve, send and exchange information with servers and external services.

## 10. Asynchronous JavaScript

**Asynchronous JavaScript** allows certain operations to take time to complete without blocking other tasks.

For example, when retrieving information from an API, JavaScript can continue executing other instructions while waiting for the server's response.

- **Synchronous Execution:** Instructions execute one after another in order.
- **Asynchronous Execution:** Certain operations can complete later while other instructions continue executing.

### Important Concepts

| Concept | Explanation |
|---|---|
| Callback | A function passed to another function to be executed later. |
| Promise | Represents the eventual success or failure of an asynchronous operation. |
| `async` | Declares an asynchronous function that returns a Promise. |
| `await` | Waits for a Promise to settle inside an async function. |
| `try` | Contains code that may produce an error. |
| `catch` | Handles errors. |
| `throw` | Creates an error. |

**Example:**

```javascript
async function getUsers() {
    try {
        let response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("Unable to retrieve users");
        }

        let data = await response.json();

        console.log(data);

    } catch (error) {
        console.log("Error:", error.message);
    }
}

getUsers();
```

**Why is it important?** 

Asynchronous JavaScript is essential for API requests, server communication and operations that take time.

---

# Summary of JavaScript Fundamentals

| No. | Concept | Main Purpose |
|---|---|---|
| 1 | Variables and Data Types | Store and manage information. |
| 2 | Operators | Perform calculations and comparisons. |
| 3 | Conditional Statements | Make decisions. |
| 4 | Loops | Repeat instructions. |
| 5 | Functions | Create reusable code. |
| 6 | Arrays and Objects | Organise information. |
| 7 | DOM Manipulation | Access and modify webpage elements. |
| 8 | Events and Event Listeners | Respond to user interactions. |
| 9 | JSON and APIs | Exchange information between applications. |
| 10 | Asynchronous JavaScript | Handle operations that take time. |


## Learning Objectives

By the end of this training, interns should be able to:

- Understand JavaScript fundamentals.
- Write basic JavaScript programs.
- Interact with HTML elements.
- Handle user events.
- Retrieve information from APIs.
- Understand asynchronous JavaScript.

**Learning Advice:** Focus on understanding each concept and practising it with small examples rather than memorising code. These fundamentals provide the foundation for developing real-world web applications.
