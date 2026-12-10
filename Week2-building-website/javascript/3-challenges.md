

# 🎯 JavaScript Practical Challenges

**Topic:** JavaScript Fundamentals and Interactive Web Development  
**Difficulty:** Beginner to Intermediate

---

## 1. Assignment Overview

Complete the following five JavaScript challenges. They are designed to test your understanding of JavaScript fundamentals, functions, arrays, objects, DOM manipulation, events and basic browser storage.

Each challenge should be completed independently using HTML, CSS and JavaScript where necessary.

## CHALLENGE 1 – Learner`s Performance Calculator

<img width="619" height="411" alt="image" src="https://github.com/user-attachments/assets/33df75b4-6182-4bc5-8daf-5495409a58bd" />


**Difficulty:** Easy

**Concepts:** Variables, operators, functions, conditionals and DOM manipulation.

### Task

Create a simple Learner's performance calculator that accepts a Learner's name and scores in three modules.

### Requirements

1. Accept the Learner's name.
2. Accept marks for three modules.
3. Calculate the total marks.
4. Calculate the average score.
5. Determine the Learner's grade using the following scale:

| Average | Grade |
|---|---|
| 80–100 | A |
| 70–79 | B |
| 60–69 | C |
| 50–59 | D |
| Below 50 | F |

6. Display the Learner's name, total, average and grade on the webpage.
7. Prevent users from entering marks below 0 or above 100.
8. Display an appropriate error message when invalid information is entered.

## Expected Output

A Learner results summary displayed dynamically after clicking a Calculate button.

---

## CHALLENGE 2 – Interactive Employee Directory 

<img width="619" height="411" alt="image" src="https://github.com/user-attachments/assets/ed85b141-15b6-498f-ae14-e8d7b8ce174a" />



**Difficulty:** Easy

**Concepts:** Arrays, objects, loops, functions and DOM manipulation.

## Task

Create a simple employee directory for VerveAI.co using JavaScript.

Start with the following employee information:

```javascript
const employees = [
    {
        name: "John",
        department: "Engineering",
        position: "Frontend Developer"
    },
    {
        name: "Sarah",
        department: "Marketing",
        position: "Marketing Officer"
    },
    {
        name: "David",
        department: "Engineering",
        position: "Backend Developer"
    },
    {
        name: "Mary",
        department: "Human Resources",
        position: "HR Assistant"
    }
];
```

## Requirements

1. Display all employees on a webpage.
2. Display their names, departments and positions.
3. Add a search field to search for employees by name.
4. Add a department filter.
5. Display a message when no employee matches the search.
6. Display the total number of employees.

## Expected Output

An interactive employee directory that updates when users search or filter employees.

---

## CHALLENGE 3 – VERVEAI.CO Contact Form Validator

<img width="619" height="411" alt="image" src="https://github.com/user-attachments/assets/f74cd001-ba2e-42c9-b28a-6e6e179c55b6" />


**Difficulty:** Easy to Intermediate

**Concepts:** Events, DOM manipulation, conditionals and input validation.

## Task

Develop a contact form for the VerveAI.co website.

The form should contain:

- Full name
- Email address
- Phone number
- Subject
- Message

## Requirements

1. Ensure all fields are completed.
2. Check that the email address has a valid format.
3. Ensure the phone number contains only valid digits, allowing an optional leading `+`.
4. Ensure the message contains at least 10 characters.
5. Display appropriate error messages for invalid fields.
6. Display a success message when all inputs are valid.
7. Clear the form after successful submission.

**Important:** You do not need to connect the form to a real backend or send actual emails. Focus on frontend validation.

## Expected Output

A functional contact form that validates user information and provides feedback.

---

## CHALLENGE 4 – Agile Board : Personal Task Manager 

<img width="619" height="411" alt="image" src="https://github.com/user-attachments/assets/d1d5a5d3-b178-406d-9e87-380e23317e4a" />


**Difficulty:** Intermediate

**Concepts:** Arrays, objects, functions, events, DOM manipulation and Local Storage.

## Task

Build a simple task management application that allows users to organise their daily activities.

## Requirements

1. Add a new task.
2. Display all tasks.
3. Mark tasks as completed.
4. Delete tasks.
5. Edit existing tasks.
6. Filter tasks into:
   - All tasks
   - Completed tasks
   - Pending tasks
7. Display the total number of tasks.
8. Save tasks in browser Local Storage.
9. Restore saved tasks when the webpage is refreshed.

## Expected Output

A working task manager that retains its tasks even after the browser is refreshed.

## Additional Challenge (Optional)

Add task priority levels:

- High
- Medium
- Low

---

## CHALLENGE 5 – VERVEAI.CO AI News Tracker

<img width="619" height="411" alt="image" src="https://github.com/user-attachments/assets/cc3d3963-fa05-463d-9e33-f3facba5bb51" />


**Difficulty:** Intermediate

**Concepts:** JSON, APIs, Fetch API, Promises, async/await and error handling.

### Task

Develop an AI News Tracker for VerveAI.co that retrieves real-world news articles about Artificial Intelligence and emerging technologies using a public news API.

Use the GNews API:

https://gnews.io/

An API key is required.

### Requirements

1. Provide a search field for users to enter a technology-related topic.
2. Retrieve relevant news articles using the GNews API.
3. Display the following information for each article:
   - Article title.
   - Description.
   - Image.
   - Publication date.
   - News source.
   - Link to the original article.
4. Include category filters such as AI, Machine Learning, Robotics and Automation.
5. Display an appropriate loading message while fetching articles.
6. Handle searches that return no results.
7. Handle API errors using try/catch.
8. Use async/await when communicating with the API.
9. Process API responses using JSON.
10. Display articles dynamically using DOM manipulation.

### API Endpoint

```text
https://gnews.io/api/v4/search?q={SEARCH_QUERY}&lang=en&apikey={YOUR_API_KEY}
```

API Documentation:

https://gnews.io/docs/v4

### Expected Output

A functional AI news dashboard where users can search, filter and explore real-world AI and technology news articles.

---

## 2. Submission Requirements

For each challenge, Learners must submit:

- HTML source code.
- CSS source code.
- JavaScript source code.
- Screenshots showing the completed application.
- A short explanation of the JavaScript concepts used.

---

## 3. GitHub Requirements

1. Create a repository named `verveai-week3-javascript-challenges`.
2. Create a separate folder for each challenge.
3. Commit your work regularly.
4. Include a README.md file.
5. Submit your GitHub repository link.

---

## 4. General Instructions
1. Create Git Repo for all five challenges seperately.
2. Complete the challenge , commit the code and push the final code to remote repo.
3. Write your own JavaScript code.
4. Do not copy complete solutions from the internet.
5. Use meaningful , self explanatory variable & function names, follow the standard naming convention .
6. Keep your code properly indented, organised and readable.
7. Add relevant comment for functions and relevant code blocks.
8. Test all functionalities before submission.
9. Ensure your applications work on desktop and mobile devices.
10. Be prepared to explain your code during evaluation.

**Important:** The objective is to assess your understanding of JavaScript, not just your ability to produce a visually attractive webpage.

---

### HAPPY CODING!
