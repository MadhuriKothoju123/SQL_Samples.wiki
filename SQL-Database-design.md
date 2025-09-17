``` java script
What is Database Design?

 Database design is the process of organizing data into a structured format so that it can be stored, managed, and retrieved efficiently.

It’s like creating a blueprint (plan) for how your data will look in the database.
```
``` java script
Why is Database Design Important?

Avoids data duplication (redundancy)

Ensures data consistency & accuracy

Makes queries faster

Improves scalability & maintainability
```

``` java script
Requirement Analysis

Understand what the application needs.

Example: A school system needs to store Students, Courses, Teachers, Enrollments.

Identify Entities

Entities = main objects you want to store.

Example: Student, Course, Teacher.

Identify Attributes

Properties of entities.

Example: Student → (StudentID, Name, DateOfBirth, Email).

Identify Relationships

How entities are connected.

Example: A Student enrolls in many Courses.

Define Keys

Choose Primary Keys (unique identifiers).

Example: StudentID, CourseID.

Apply Normalization

Remove redundancy (duplicate data).

Split into multiple related tables if needed (1NF → 3NF).

Create Physical Schema

Convert into actual tables with columns, datatypes, constraints.

```