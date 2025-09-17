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