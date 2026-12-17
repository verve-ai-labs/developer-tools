# Database Fundamentals

## 1. Introduction to Databases

A database is an organized collection of data that allows applications to store, retrieve, update and delete information efficiently.

Almost every modern application uses a database.

### Examples

- Instagram stores user accounts, posts and comments.
- Amazon stores products, customers and orders.
- Banking applications store accounts and transactions.
- AI applications store user information, conversations and generated responses.

### Why Do We Need Databases?

- Store large amounts of information.
- Retrieve information quickly.
- Maintain data consistency.
- Manage multiple users simultaneously.
- Protect sensitive information.
- Establish relationships between different types of data.

---

## 2. What is a DBMS?

DBMS stands for **Database Management System**.

It is software that allows users and applications to interact with databases.

A DBMS provides functionality to:

- Create databases.
- Store and retrieve data.
- Update and delete records.
- Manage users and permissions.
- Maintain data integrity.
- Handle concurrent access.

### Popular DBMS Software

| DBMS | Description |
|---|---|
| PostgreSQL | Open-source relational database |
| MySQL | Popular relational database |
| SQLite | Lightweight file-based database |
| MongoDB | Document-oriented NoSQL database |
| Microsoft SQL Server | Relational database by Microsoft |
| Oracle Database | Enterprise relational database |

---

## 3. Types of Databases

### 3.1 Relational Databases (SQL)

Relational databases organize information into tables consisting of rows and columns.

**Examples:**
- PostgreSQL
- MySQL
- SQLite
- Oracle

Example: Users table.

| id | name | email |
|---|---|---|
| 1 | Alice | alice@example.com |
| 2 | Bob | bob@example.com |
| 3 | John | john@example.com |

Each row represents a record, and each column represents an attribute.

Relational databases use SQL (Structured Query Language) to interact with data.

### 3.2 Non-Relational Databases (NoSQL)

NoSQL databases store data using structures other than traditional relational tables.

Common structures include:

- Documents
- Key-value pairs
- Graphs
- Wide-column data

Example of a MongoDB document:

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "skills": ["Python", "FastAPI", "SQL"]
}
```

NoSQL databases are useful for applications with flexible or varied data structures.

---

## 4. Basic Database Terminology

| Concept | Meaning |
|---|---|
| Database | Organized collection of data |
| Table | Collection of related records |
| Row | A single record in a table |
| Column | An attribute of a record |
| Schema | Structure and definition of database objects |
| Primary Key | Uniquely identifies a record |
| Foreign Key | References a record in another table |
| Constraint | Rule applied to database data |
| Query | Request to retrieve or manipulate data |
| Index | Helps speed up data retrieval |

### Example

Consider a students table:

| student_id | name | age | department |
|---|---|---|---|
| 101 | Alice | 21 | Computer Science |
| 102 | Bob | 22 | Information Technology |
| 103 | John | 20 | Electronics |

Here:

- Table: `students`
- Columns: `student_id`, `name`, `age`, `department`
- First row: Alice's record
- Primary key: `student_id`

---

## 5. Primary Key and Foreign Key

### Primary Key

A primary key uniquely identifies each record in a table.

```sql
CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT
);
```

A primary key:

- Must be unique.
- Cannot contain NULL.
- Identifies individual records.

### Foreign Key

A foreign key creates a relationship between two tables.

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE students (
    student_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

The `department_id` in `students` references the `departments` table.

---

## 6. Relationships in Databases

There are three fundamental types of relationships.

### One-to-One (1:1)

One record in a table corresponds to one record in another table.

**Example:** One user has one profile.

### One-to-Many (1:N)

One record in a table can correspond to multiple records in another table.

**Example:** One customer can place multiple orders.

### Many-to-Many (M:N)

Multiple records in one table can relate to multiple records in another table.

**Example:** Multiple students can enroll in multiple courses.

A junction table is generally used to implement many-to-many relationships.
