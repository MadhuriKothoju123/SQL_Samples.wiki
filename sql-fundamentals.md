## Data types
* A data type tells the database what kind of values a column can store — numbers, text, dates, etc.

```java script
Every column must have a data type:

INT → whole numbers

VARCHAR(n) → text (up to n characters)

DATE → dates

BOOLEAN → true/false
```
<img width="709" height="578" alt="image" src="https://github.com/user-attachments/assets/30e05c0e-f9f9-478a-9ee2-3f1dca5b01e7" />

```java script
Keeping Department and Role in separate tables is the best practice (Normalization).

Keeping both in one table is easier in small cases, but it causes data redundancy and maintenance problems when the system grows.

```
## What are Keys in SQL?

``` sql
Primary Key (PK)

Uniquely identifies each row in a table.

Only one primary key per table.

Cannot be NULL.

2. Foreign Key (FK)

Creates a relationship between two tables.

Ensures that a value must exist in the parent table.


CREATE TABLE courses (
    course_id SERIAL PRIMARY KEY,
    course_name VARCHAR(100)
);

CREATE TABLE enrollments (
    enrollment_id SERIAL PRIMARY KEY,
    student_id INT REFERENCES students(student_id),
    course_id INT REFERENCES courses(course_id)
);


. Unique Key

Ensures all values in a column are unique (but can have one NULL).

Unlike Primary Key, a table can have multiple UNIQUE constraints.|


CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    email VARCHAR(100## ) UNIQUE
);


Composite Key

A primary key made of two or more columns.

Useful for many-to-many relationships.


CREATE TABLE employee_project_assignment (
    employee_id INT,
    project_id INT,
    PRIMARY KEY (employee_id, project_id)
);

```
## SQL Clauses

``` sql
-- SELECT → FROM → JOIN → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT(Execution Flow)

SELECT
     m.employee_id AS manager_id,
    m.full_name AS manager_name,
    COUNT(e.employee_id) AS team_size,
    SUM(s.net_salary) AS total_team_salary,
    AVG(s.net_salary) AS avg_salary
FROM
    employees e
JOIN
    salaries s ON e.employee_id = s.employee_id
	JOIN
    employees m ON e.reporting_to_id = m.employee_id
WHERE
    s.net_salary > 50000           -- only employees earning more than 50k
GROUP BY
    m.employee_id, m.full_name
HAVING
    SUM(s.net_salary) > 150000     -- only managers whose team total salary > 150k
ORDER BY
    total_team_salary DESC
LIMIT 5;  

```

