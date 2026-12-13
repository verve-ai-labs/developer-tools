# Python Programming 

## Learning Objective

Learn Python programming fundamentals and understand how Python is used in software development, backend development, automation and artificial intelligence.

---

## 1. INTRODUCTION TO PYTHON

### 1.1 What is Python?

Python is a general-purpose programming language known for its simple syntax and wide range of applications.

Common uses include:
- Web and backend development.
- Artificial intelligence.
- Data analysis.
- Task automation.
- Software development.

### 1.2 Setting Up Python

Learn how to:
- Download and install Python.
- Configure Python in Visual Studio Code.
- Install the Python extension in VS Code.
- Create Python files using `.py`.
- Run Python programs.
- Use the integrated terminal.

Verify installation:

```bash
python --version
```

**Key Concepts:**
- **Python Interpreter:** Software that executes Python code.
- **VS Code:** A code editor used to write and manage Python programs.
- **Python Extension:** Provides Python language support in VS Code.
- **Integrated Terminal:** A command-line interface used to execute programs.
- **Python Files:** Files with the `.py` extension containing Python source code.

### 1.3 Your First Python Program

```python
print("Welcome to VerveAI!")
```

- **print():** Displays information or output on the screen.
- **Program Execution:** The process of running instructions written in Python.

---

## 2. PYTHON PROGRAMMING FUNDAMENTALS

### 2.1 Variables and Data Types

- **Variables:** Named containers used to store information that can be used throughout a program.
- **Strings:** Data types used to represent text.
- **Integers:** Whole numbers without decimal points.
- **Floats:** Numbers containing decimal points.
- **Booleans:** Values representing `True` or `False`.

Example:

```python
name = "John"
age = 22
height = 1.75
is_student = True

print(name, age)
```

### 2.2 Input and Output

Learn how to receive information from users and display results.

```python
name = input("Enter your name: ")
print("Welcome", name)
```

**Key Concepts:**
- **input():** Collects information entered by a user.
- **print():** Displays information or results to the user.

### 2.3 Operators

Operators allow developers to perform calculations, comparisons and logical operations.

- **Arithmetic Operators:** Perform mathematical calculations such as `+`, `-`, `*`, `/` and `%`.
- **Comparison Operators:** Compare values using `==`, `!=`, `>`, `<`, `>=` and `<=`.
- **Logical Operators:** Combine or reverse conditions using `and`, `or` and `not`.
- **Assignment Operators:** Assign or update variable values using `=`, `+=` and `-=`.

### 2.4 Conditional Statements

Conditions allow programs to make decisions based on specified requirements.

- **if:** Executes code when a condition is true.
- **elif:** Checks another condition when previous conditions are false.
- **else:** Executes code when none of the preceding conditions are true.

Example:

```python
age = 20

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

### 2.5 Loops

Loops allow programs to repeat instructions without writing the same code multiple times.

- **for Loop:** Repeats instructions for each item in a sequence.
- **while Loop:** Repeats instructions while a condition remains true.
- **break:** Immediately terminates a loop.
- **continue:** Skips the current iteration and proceeds to the next one.

Example:

```python
for number in range(1, 6):
    print(number)
```

### 2.6 Functions

Functions are reusable blocks of code designed to perform specific tasks.

- **def:** Keyword used to define a function.
- **Parameters:** Variables that receive values when a function is called.
- **Arguments:** Actual values passed to a function.
- **Return Values:** Results a function sends back to the calling code.
- **Local Variables:** Variables accessible within their defined function or scope.
- **Global Variables:** Variables defined outside functions and accessible throughout their applicable scope.

Example:

```python
def calculate_average(a, b):
    return (a + b) / 2

print(calculate_average(10, 20))
```

---

## 3. PYTHON DATA STRUCTURES

Data structures are ways of organising and storing information for efficient access and manipulation.

### 3.1 Lists

Lists store multiple items in an ordered, changeable collection.

```python
employees = ["John", "Sarah", "David"]

employees.append("Mary")
print(employees)
```

Learn:
- **Indexing:** Accessing individual elements using their positions.
- **append():** Adds an item to the end of a list.
- **remove():** Removes a specified item.
- **pop():** Removes and returns an item.

### 3.2 Tuples

Tuples store multiple items in an ordered, unchangeable collection.

```python
coordinates = (10, 20)
print(coordinates[0])
```

- **Tuples:** Collections used to store items that should not be changed after creation.

### 3.3 Dictionaries

Dictionaries store information as key-value pairs.

```python
employee = {
    "name": "John",
    "position": "Developer",
    "age": 25
}

print(employee["name"])
```

- **Dictionaries:** Collections that organise information using key-value pairs.
- **Keys:** Identifiers used to access dictionary values.
- **Values:** Information associated with dictionary keys.

Understand how to add, retrieve, update and remove values.

### 3.4 Sets

Sets store unique values and automatically remove duplicates.

```python
numbers = {1, 2, 3, 3}

print(numbers)
```

- **Sets:** Unordered collections that store unique elements.
- **Set Operations:** Union, intersection and difference are used to compare collections.

---

## 4. ADDITIONAL PYTHON CONCEPTS

### 4.1 Modules and Imports

Modules allow developers to reuse code from other Python files or libraries.

Example:

```python
import math

print(math.sqrt(25))
```

- **Built-in Modules:** Modules provided by Python for common programming tasks.
- **import:** Keyword used to access functionality from another module.
- **Custom Modules:** Python files created to organise reusable code.
- **pip:** Python's package installer used to install external libraries.

### 4.2 File Handling

File handling allows programs to read, create and modify information stored in files.

- **open():** Opens a file for reading or writing.
- **Reading:** Retrieves existing information from a file.
- **Writing:** Creates or replaces information in a file.
- **Appending:** Adds information without removing existing content.
- **with open():** Uses a context manager to automatically close a file after operations finish.

Example:

```python
with open("notes.txt", "w") as file:
    file.write("Learning Python at VerveAI")
```

### 4.3 Exception Handling

Exception handling allows programs to manage errors without unexpectedly terminating.

- **try:** Defines code that may produce an error.
- **except:** Handles errors raised inside a try block.
- **else:** Executes when no exception occurs.
- **finally:** Executes whether an exception occurs or not.
- **raise:** Manually generates an exception.

Example:

```python
try:
    number = int(input("Enter a number: "))
    print(10 / number)

except ValueError:
    print("Please enter a valid number.")

except ZeroDivisionError:
    print("Cannot divide by zero.")
```

### 4.4 Working with Dates

Python provides the `datetime` module for working with dates and times.

```python
from datetime import datetime

today = datetime.now()

print(today)
```

- **Date Retrieval:** Obtaining the current date or time.
- **Date Formatting:** Converting dates into readable formats.
- **Date Calculations:** Performing operations such as adding days or calculating date differences.

### 4.5 Basic Debugging

Debugging is the process of identifying, investigating and correcting errors in a program.

- **Syntax Errors:** Mistakes that violate Python programming rules.
- **Runtime Errors:** Errors that occur while a program executes.
- **Logical Errors:** Mistakes that cause incorrect program results.
- **Error Messages:** Information that helps identify the cause and location of problems.
- **Breakpoints:** Markers that pause execution to inspect program behaviour.
- **print Debugging:** Using print statements to inspect variables and program execution.

---

## 5. OBJECT-ORIENTED PROGRAMMING (OOP)

### 5.1 What is OOP?

Object-Oriented Programming is an approach that organises applications around objects containing data and related functionality.

OOP helps developers structure larger applications and reuse code.

### 5.2 Classes and Objects

A class is a blueprint used to create objects, while an object is an individual instance of a class.

Example:

```python
class Employee:
    def __init__(self, name, position):
        self.name = name
        self.position = position

    def introduce(self):
        print(self.name, self.position)


employee = Employee("John", "Developer")
employee.introduce()
```

Understand:
- **Classes:** Blueprints used to define the structure and behaviour of objects.
- **Objects:** Individual instances created from classes.
- **Attributes:** Variables that store information belonging to an object.
- **Methods:** Functions defined inside a class.
- **__init__():** A special method that initialises an object's attributes.
- **self:** A reference to the current object.

### 5.3 The Four Principles of OOP

Understand the following concepts:

- **Encapsulation:** Bundling data and related methods together while controlling access to internal information.
- **Inheritance:** Allowing one class to reuse and extend the functionality of another class.
- **Polymorphism:** Allowing different objects to implement the same method or interface in different ways.
- **Abstraction:** Hiding implementation details and exposing essential functionality.

### 5.4 Understanding Decorators

A decorator is a function that extends or modifies the behaviour of another function without changing its original source code.

Example:

```python
def my_decorator(func):
    def wrapper():
        print("Before function")
        func()
        print("After function")
    return wrapper


@my_decorator
def greet():
    print("Hello!")


greet()
```

Understand:
- **Functions as Arguments:** Passing functions as values to other functions.
- **Nested Functions:** Functions defined inside other functions.
- **Returning Functions:** Returning a function as the result of another function.
- **@Decorator Syntax:** A shorthand used to apply a decorator to a function.
- **Common Uses:** Logging, authentication, validation and execution tracking.


---

## 7. RECOMMENDED LEARNING RESOURCES

| Subject | Resource |
|---|---|
| Python fundamentals | https://docs.python.org/3/tutorial/ |
| Python exercises | https://www.w3schools.com/python/ |
| Python practice | https://www.freecodecamp.org/ |
| Object-oriented programming | https://docs.python.org/3/tutorial/classes.html |
| Python modules | https://docs.python.org/3/tutorial/modules.html |
| Python debugging | https://code.visualstudio.com/docs/python/debugging |

