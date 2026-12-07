
# WEEK 2 – Frontend Development - HTML5 & CSS3

## PART 1: HTML5

### 1. What is HTML?

HTML stands for **HyperText Markup Language**. It is used to create the structure of webpages.

#### Why do we use HTML?
- To display text, images and links.
- To create forms and buttons.
- To organise webpage content.
- To build website structures.

### 2. Basic HTML Structure

Every HTML webpage follows a basic structure.

#### Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>My First Website</title>
</head>
<body>
    <h1>Welcome!</h1>
    <p>This is my first webpage.</p>
</body>
</html>
```
<img width="372" height="224" alt="image" src="https://github.com/user-attachments/assets/26943741-5fd0-420e-a761-dc9a67b2d0c7" />

### 3. Key HTML Elements

| Element | Purpose |
|---|---|
| `<h1>` – `<h6>` | Headings |
| `<p>` | Paragraph |
| `<a>` | Links |
| `<img>` | Images |
| `<ul>`, `<ol>`, `<li>` | Lists |
| `<table>` | Tables |
| `<form>` | Forms |
| `<input>` | User input |
| `<button>` | Buttons |
| `<div>` | Container |
| `<header>` | Header section |
| `<nav>` | Navigation |
| `<main>` | Main content |
| `<section>` | Content section |
| `<footer>` | Footer section |

### 4. HTML Forms

Forms collect information from users.

#### Example

```html
<form>
    <label>Name:</label>
    <input type="text" placeholder="Enter name">
    <br>
	<br>
    <label>Email:</label>
    <input type="email">
	<br>
    <br>
    <button type="submit">Submit</button>
</form>
```
<img width="367" height="218" alt="image" src="https://github.com/user-attachments/assets/d3a33488-50d3-4031-ba47-9fcbb9e1f766" />


**Where do we use forms?**
- Student registration.
- Login pages.
- Contact forms.
- Feedback collection.

### 5. Semantic HTML

Semantic elements describe the purpose of webpage content.

#### Example

```html
<header>
    <h1>My Website</h1>
</header>

<nav>
    Home | About | Contact
</nav>

<main>
    <section>
        <h2>About Me</h2>
        <p>Welcome to my portfolio.</p>
    </section>
</main>

<footer>
    Copyright 2026
</footer>
```
<img width="368" height="227" alt="image" src="https://github.com/user-attachments/assets/a5b9686f-d1f6-445f-9c86-1e6b1567ca03" />

**Why do we use semantic HTML?**
- Improve accessibility.
- Makes code easier to understand.
- Improves website structure.
- Helps search engines understand content.

---

# PART 2: CSS3

### 1. What is CSS?

CSS stands for **Cascading Style Sheets**. It is used to style HTML elements.

#### Why do we use CSS?
- Add colours and backgrounds.
- Change fonts and text sizes.
- Control spacing and layouts.
- Create responsive websites.
- Add animations and hover effects.

### 2. Types of CSS

There are three ways to apply CSS.

<img width="370" height="164" alt="image" src="https://github.com/user-attachments/assets/36bddd85-2b0d-4ccc-8063-201f0fb31ca4" />


#### A. Inline CSS

CSS is written directly inside an HTML element.

```html
<h1 style="color: blue;">Hello</h1>
```

#### B. Internal CSS

CSS is written inside the `<style>` element.

```html
<style>
    h1 {
        color: red;
    }
</style>
```

#### C. External CSS (Recommended)

CSS is maintained in a separate file.

**HTML:**

```html
<link rel="stylesheet" href="style.css">
```

**CSS – style.css:**

```css
h1 {
    color: blue;
}
```

External CSS is recommended because it keeps HTML and styling separate and makes projects easier to maintain.

### 3. CSS Selectors

Selectors identify which HTML elements should be styled.

```css
/* Element selector */
h1 {
    color: blue;
}

/* Class selector */
.title {
    font-size: 30px;
}

/* ID selector */
#header {
    background: black;
}
```

- Element selector: Selects HTML elements.
- Class selector: Selects elements using a class.
- ID selector: Selects an element using an ID.

### 4. Key CSS Properties

| Property | Purpose |
|---|---|
| `color` | Text colour |
| `background` | Background styling |
| `font-size` | Text size |
| `margin` | Outside spacing |
| `padding` | Inside spacing |
| `border` | Element border |
| `width` | Element width |
| `height` | Element height |
| `border-radius` | Rounded corners |
| `box-shadow` | Shadow effect |

### 5. Flexbox

Flexbox arranges elements in rows or columns.

<img width="150" height="100" alt="image" src="https://github.com/user-attachments/assets/8d687a43-5607-4512-9c49-3bf678dea1f5" />

**Why use it?**

To align elements and create flexible layouts.

#### Example

```css
.container {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 20px;
}
```

### 6. CSS Grid

Grid helps arrange elements into rows and columns.

**Why use it?**

To create dashboards, card layouts and image galleries.

<img width="200" height="175" alt="image" src="https://github.com/user-attachments/assets/11f59d67-374d-44b8-b09f-3ee783825b1e" />


#### Example

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
```

### 7. Responsive Design

Responsive design makes websites work on mobile, tablet and desktop.

#### Example

```css
.container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
}

@media (max-width: 600px) {
    .container {
        grid-template-columns: 1fr;
    }
}
```
Checkout this [Responsive webpage](https://www.w3schools.com/css/tryit.asp?filename=trycss_mediaqueries_website)

Simulate The Web Page :
>You can simulate a mobile device in Google Chrome using its built-in [Chrome DevTools](https://developer.chrome.com/docs/devtools/device-mode) device mode.

>1. Open your portfolio website in Google Chrome.
> 2. Right-click anywhere on the page and select **Inspect**, or press **F12** / **Ctrl + Shift + I**.
> 3. Click the **Toggle Device Toolbar** (📱💻) in the DevTools toolbar.
> 4. Open the **Dimensions** dropdown and select a phone or tablet preset.
>5. Verify that your navigation menu, images, text, project cards, and contact form display correctly on different screen sizes.

### 8. Hover Effects

Hover effects change an element's appearance when the user moves the mouse over it.

#### Example

```css
button {
    background: blue;
    color: white;
    padding: 12px;
    border: none;
    cursor: pointer;
}

button:hover {
    background: purple;
}
```

---

## PART 3: 📚 Recommended Learning Resources

| Topic | Learning Resource |
|:---|:---|
| HTML | [HTML Tutorial](https://www.w3schools.com/html/) |
| CSS | [CSS Tutorial](https://www.w3schools.com/css/) |

> **Learning Note:** Interns are encouraged to explore additional resources and conduct independent research to strengthen their understanding.

---

## PART 4: LEARNING OUTCOME

By the end of this module, students should be able to:

- Understand webpage structure using HTML5.
- Create forms, tables, links and images.
- Use semantic HTML elements.
- Style webpages using CSS3.
- Understand CSS selectors and properties.
- Create layouts using Flexbox and Grid.
- Build responsive websites for mobile and desktop.

## PART 5: 🚀  Next Steps

After studying this guide, proceed to the practical coursework.

**[➡️Debugging-Challenge](./2-challenge-debugging.md)**

Ensure you understand the commands and their purposes before completing the practical exercises.
