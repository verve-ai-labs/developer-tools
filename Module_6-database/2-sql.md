## 1. Introduction to SQL

SQL stands for **Structured Query Language**.

It is used to communicate with relational databases.

SQL allows us to:

- Create tables.
- Insert records.
- Retrieve information.
- Update existing information.
- Delete records.
- Control database permissions.

### 1. DDL – Data Definition Language

DDL is used to define database structures.

| Command | Purpose |
|---|---|
| CREATE | Create database objects |
| ALTER | Modify database structures |
| DROP | Delete database objects |
| TRUNCATE | Remove all rows from a table |

Example:

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

### 2. DML – Data Manipulation Language

DML is used to manipulate data.

| Command | Purpose |
|---|---|
| INSERT | Add new records |
| UPDATE | Modify existing records |
| DELETE | Remove records |

Examples:

```sql
INSERT INTO employees
VALUES (1, 'Alice', 50000);
```

```sql
UPDATE employees
SET salary = 55000
WHERE id = 1;
```

```sql
DELETE FROM employees
WHERE id = 1;
```

### 3. DQL – Data Query Language

DQL is used to retrieve information.

The main command is `SELECT`.

```sql
SELECT * FROM employees;
```

Retrieve specific columns:

```sql
SELECT name, salary
FROM employees;
```

Filter records:

```sql
SELECT *
FROM employees
WHERE salary > 40000;
```

### 4. DCL – Data Control Language

DCL manages database access and permissions.

Important commands:

- GRANT
- REVOKE

### 5. TCL – Transaction Control Language

TCL manages database transactions.

Important commands:

- COMMIT
- ROLLBACK
- SAVEPOINT

---

## 2. Important SQL Concepts

### WHERE

Filters records based on a condition.

```sql
SELECT *
FROM employees
WHERE salary > 30000;
```

### ORDER BY

Sorts the result.

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

### GROUP BY

Groups records with matching values.

```sql
SELECT department, COUNT(*)
FROM employees
GROUP BY department;
```

### HAVING

Filters grouped results.

```sql
SELECT department, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 40000;
```

### DISTINCT

Returns unique values.

```sql
SELECT DISTINCT department
FROM employees;
```

### LIMIT

Restricts the number of returned records.

```sql
SELECT *
FROM employees
LIMIT 5;
```

---

## 3. SQL Joins

Joins allow us to retrieve related information from multiple tables.

Four commonly used joins:

- **INNER JOIN:** Returns matching records from both tables.
- **LEFT JOIN:** Returns all records from the left table and matching records from the right.
- **RIGHT JOIN:** Returns all records from the right table and matching records from the left.
- **FULL OUTER JOIN:** Returns matching and non-matching records from both tables.

Example:

```sql
SELECT
    students.name,
    departments.department_name
FROM students
INNER JOIN departments
ON students.department_id = departments.department_id;
```

---

## 4. Aggregate Functions

Aggregate functions perform calculations on multiple records.

| Function | Purpose |
|---|---|
| COUNT() | Counts records |
| SUM() | Calculates total |
| AVG() | Calculates average |
| MIN() | Finds minimum |
| MAX() | Finds maximum |

Example:

```sql
SELECT
    COUNT(*) AS total_employees,
    AVG(salary) AS average_salary,
    MAX(salary) AS highest_salary
FROM employees;
```

---

## 5. Database Constraints

Constraints enforce rules on database data.

| Constraint | Purpose |
|---|---|
| PRIMARY KEY | Uniquely identifies records |
| FOREIGN KEY | Maintains relationships |
| NOT NULL | Prevents NULL values |
| UNIQUE | Prevents duplicate values |
| CHECK | Enforces a condition |
| DEFAULT | Provides a default value |

Example:

```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) CHECK (price > 0),
    status VARCHAR(20) DEFAULT 'available'
);
```

---

## 6. Database Normalization

Normalization is the process of organizing database tables to reduce unnecessary duplication and improve data integrity.

### First Normal Form (1NF)

- Each column contains atomic values.
- No repeating groups.
- Each record can be uniquely identified.

### Second Normal Form (2NF)

- Must satisfy 1NF.
- Every non-key attribute must depend on the entire candidate key, not just part of a composite key.

### Third Normal Form (3NF)

- Must satisfy 2NF.
- Non-key attributes must not depend transitively on candidate keys.

Normalization helps maintain consistent and reliable data.

---

## 7. Database Indexing

An index is a database structure that helps retrieve records faster.

Example:

```sql
CREATE INDEX idx_employee_name
ON employees(name);
```

### Advantages

- Improves search performance.
- Helps optimize filtering and joins.
- Can improve sorting operations.

### Disadvantages

- Requires additional storage.
- Can slow down INSERT, UPDATE and DELETE operations because indexes may need updating.

Indexes should be created based on actual query patterns.

---

## 8. Database Transactions and ACID Properties

A transaction is a group of database operations treated as one logical unit.

ACID stands for:

- **Atomicity:** Either all operations succeed or none are applied.
- **Consistency:** Transactions preserve database rules and integrity.
- **Isolation:** Concurrent transactions should not interfere in ways that produce invalid results.
- **Durability:** Committed changes survive system failures according to the database's durability guarantees.

Example:

```sql
BEGIN;

UPDATE accounts
SET balance = balance - 100
WHERE id = 1;

UPDATE accounts
SET balance = balance + 100
WHERE id = 2;

COMMIT;
```

If an error occurs before committing:

```sql
ROLLBACK;
```

---

## 9. SQL vs NoSQL

| Feature | SQL | NoSQL |
|---|---|---|
| Structure | Tables | Documents, key-value, etc. |
| Schema | Generally predefined | Often flexible |
| Relationships | Foreign keys and joins | Varies by database |
| Query language | SQL | Database-specific |
| Examples | PostgreSQL, MySQL | MongoDB, Redis |

The choice depends on application requirements, consistency needs, data structure and workload.

---

## 10. How Databases Work with Backend APIs

A backend application acts as an intermediary between the client and the database.

### Typical Request Flow

```text
CLIENT
   |
   | HTTP Request
   v
FASTAPI BACKEND
   |
   | Validation
   v
BUSINESS LOGIC
   |
   | SQL Query / ORM
   v
DATABASE
   |
   | Query Result
   v
FASTAPI BACKEND
   |
   | JSON Response
   v
CLIENT
```

### Example

A client sends:

```http
GET /users/1
```

FastAPI:

1. Receives the request.
2. Extracts the user ID.
3. Queries the database.
4. Retrieves the matching user.
5. Returns a JSON response.

Example response:

```json
{
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com"
}
```

---

## 11. Database Integration with FastAPI

FastAPI can interact with relational databases using SQLAlchemy.

Important concepts:

- Database connection.
- Database session.
- SQLAlchemy models.
- Pydantic schemas.
- CRUD operations.
- Dependency injection.
- Database migrations.

**SQLAlchemy** is an ORM (Object Relational Mapper) that allows developers to interact with relational databases using Python objects and queries.

**Alembic** is commonly used to manage database schema migrations.

---

## 12. Best Practices

- Use meaningful table and column names.
- Define primary and foreign keys correctly.
- Use appropriate data types.
- Avoid storing duplicate information unnecessarily.
- Use indexes where beneficial.
- Validate data before inserting it.
- Use transactions for related database operations.
- Protect database credentials.
- Apply least-privilege access controls.
- Back up important data.
- Use migrations to manage schema changes.
- Avoid exposing sensitive database information through APIs.