# Part 3 – Frontend Development - Intro to JavaScript

## 3.1 What is JavaScript?

JavaScript (JS) is a programming language used to make websites interactive, dynamic and functional. It allows websites to respond to user actions, update content and communicate with servers.

JavaScript is one of the three main technologies used in frontend development:

- **HTML:** Defines the structure and content of a webpage.
- **CSS:** Controls the appearance, colours, fonts and layout.
- **JavaScript:** Adds functionality and interactivity to a webpage.

## 3.2 Why Do We Use JavaScript?

JavaScript allows developers to create interactive websites and web applications.

Common uses include:

- Opening and closing navigation menus.
- Validating forms and user inputs.
- Displaying alerts and notifications.
- Responding to button clicks.
- Updating webpage content without reloading.
- Creating image sliders and interactive elements.
- Communicating with APIs and retrieving information from servers.

## 3.3 How Do HTML, CSS and JavaScript Work Together?

Think of a website as a human body:

- **HTML is the skeleton:** Provides the structure.
- **CSS is the appearance:** Makes the website attractive.
- **JavaScript is the brain:** Makes the website respond to actions.

**Example – Login Page:**

- HTML creates the username, password and login fields.
- CSS styles the login page.
- JavaScript validates the entered information and responds when the user clicks the login button.

## 3.4 Where Can JavaScript Be Used?

JavaScript is used in different areas of software development:

- **Frontend Development:** Creating interactive user interfaces.
- **Backend Development:** Building server-side applications using Node.js.
- **Mobile Development:** Creating mobile applications using frameworks such as React Native.
- **Web Applications:** Developing dashboards, booking systems and management platforms.
- **API Integration:** Connecting applications with external services.

## 3.5 How Does JavaScript Run?

JavaScript runs through a component called a **JavaScript Engine**, which reads and executes JavaScript instructions.

Examples:

- V8 – Used by Google Chrome.
- SpiderMonkey – Used by Firefox.
- JavaScriptCore – Used by Safari.

JavaScript can be included in HTML in two ways:

### 1. Internal JavaScript

Written directly inside an HTML file using the `<script>` tag.

```html
<script>
    alert("Welcome to JavaScript!");
</script>
```

<img width="334" height="77" alt="image" src="https://github.com/user-attachments/assets/1d08bb24-242e-4a13-8c3b-d5119b83a383" />


### 2. External JavaScript

Written in a separate `.js` file and connected to HTML using the `src` attribute.

**HTML:**

```html
<button id="myButton">Click Me</button>
<script src="script.js"></script>
```

<img width="231" height="80" alt="image" src="https://github.com/user-attachments/assets/7840ed6a-5ce6-4beb-8962-c4b8e89f1a9a" />

**JavaScript (`script.js`):**

```javascript
document.getElementById("myButton").addEventListener("click", function() {
    alert("You clicked the button!");
});
```

<img width="231" height="80" alt="image" src="https://github.com/user-attachments/assets/7840ed6a-5ce6-4beb-8962-c4b8e89f1a9a" />

**Note:** External JavaScript files make projects easier to organise, maintain and update.

## 3.6 Learning Resource

* JavaScript Tutorial - [JavaScript Tutorial W3School](https://www.w3schools.com/js/default.asp) 

