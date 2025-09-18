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
    email VARCHAR(100) UNIQUE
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
