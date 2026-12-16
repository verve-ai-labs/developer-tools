
# Assessment – Database Fundamentals and SQL

## Objective

Evaluate your understanding of database concepts, SQL queries, relationships, constraints, joins and database operations.

## 1. Database Setup

Create a database named `verveai_db`.

Create the following three tables:

### Table 1: Employees

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key |
| name | VARCHAR(100) | NOT NULL |
| email | VARCHAR(150) | UNIQUE |
| department_id | INT | Foreign Key |
| salary | DECIMAL(10,2) | NOT NULL |

### Table 2: Departments

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key |
| department_name | VARCHAR(100) | UNIQUE, NOT NULL |

### Table 3: Projects

| Column | Data Type | Constraint |
|---|---|---|
| id | INT | Primary Key |
| project_name | VARCHAR(150) | NOT NULL |
| employee_id | INT | Foreign Key |
| status | VARCHAR(30) | DEFAULT 'Pending' |

## 2. SQL Operations

Perform the following tasks:

1. Create all three tables.
2. Insert at least 5 employees.
3. Insert at least 3 departments.
4. Insert at least 5 projects.
5. Retrieve all employees.
6. Retrieve employees belonging to a specific department.
7. Update an employee's salary.
8. Delete a project using its ID.
9. Retrieve employees earning more than 40,000.
10. Sort employees by salary in descending order.

## 3. SQL Joins and Aggregations

Write SQL queries to:

1. Display employee names with their department names using INNER JOIN.
2. Display all employees, including those without a department, using LEFT JOIN.
3. Count the number of employees in each department.
4. Calculate the average salary of employees.
5. Find the highest-paid employee.
6. Display departments having more than two employees.

## 4. Database Concepts

Answer the following questions:

1. What is a database and DBMS?
2. Difference between SQL and NoSQL.
3. What is a primary key?
4. What is a foreign key?
5. Explain one-to-one, one-to-many and many-to-many relationships.
6. What is database normalization?
7. Explain database indexing.
8. What are ACID properties?
9. Difference between DELETE, DROP and TRUNCATE.
10. What is the difference between WHERE and HAVING?

## 5. Advanced SQL Tasks

1. Create an index on the employee email column.
2. Add a CHECK constraint to ensure salary is greater than zero.
3. Use GROUP BY to count employees by department.
4. Use a transaction to update employee records.
5. Demonstrate COMMIT and ROLLBACK.
6. Write a query to retrieve the second-highest salary.

## 6. Expected Deliverables

Submit a GitHub repository containing:

```text
database-assessment/
│
├── DATABASE_ASSESSMENT.md
├── schema.sql
├── insert_data.sql
├── queries.sql
└── README.md
```

Your submission must include:

- Database creation scripts.
- Table creation queries.
- Sample records.
- SQL query solutions.
- Screenshots of query execution.
- Answers to database theory questions.


## Submission Instructions

- Use PostgreSQL for implementation.
- Write clean and properly formatted SQL queries.
- Test all queries before submission.
- Upload the completed work to GitHub.
- Include screenshots demonstrating successful execution.

