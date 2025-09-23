 ## inner join

* An INNER JOIN in SQL returns only the rows where there is a match in both tables.
* If an employee belongs to a department, they appear in the result.

* If an employee’s department doesn’t exist, or if a department has no employees → they are excluded.
```sql
SELECT e.name, d.dept_name
FROM employees e
INNER JOIN departments d
  ON e.dept_id = d.dept_id;

```
<img width="905" height="533" alt="image" src="https://github.com/user-attachments/assets/4334d085-08bd-43bd-b223-3546f99ee527" />
<img width="705" height="257" alt="image" src="https://github.com/user-attachments/assets/418a52ae-f8e5-42d4-a239-533b2c2d45c7" />


## Left JOin
* A LEFT JOIN returns:

* All rows from the left table (first one you mention).

* Matching rows from the right table (if they exist).

* If no match exists → the right side columns will be NULL.

```sql
SELECT e.name, d.dept_name
FROM employees e
LEFT JOIN departments d
  ON e.dept_id = d.dept_id;
```
<img width="1023" height="483" alt="image" src="https://github.com/user-attachments/assets/e9aaa8b9-7fcc-4ff3-a19b-682b7724e799" />
<img width="729" height="544" alt="image" src="https://github.com/user-attachments/assets/c5265d24-e4f8-49e5-99e9-d2c40c2ae890" />
## Right join
* A RIGHT JOIN returns:

* All rows from the right table (the second one you mention).

* Matching rows from the left table (if they exist).

* If no match exists → the left side columns will be NULL.

``` sql
SELECT e.name, d.dept_name
FROM employees e
RIGHT JOIN departments d
  ON e.dept_id = d.dept_id;
```
<img width="738" height="516" alt="image" src="https://github.com/user-attachments/assets/64dc1401-4b03-4ebb-ae2d-1ef12de28564" />


<img width="890" height="521" alt="image" src="https://github.com/user-attachments/assets/272d7a35-894c-46c6-88fd-691b2cc63d63" />

## FULL OUTER JOIN (FULL JOIN)
* Returns all rows from both tables.

* Non-matching rows from either table appear as NULL.

``` sql
SELECT e.employee_id, e.name, d.department_name
FROM employees e
FULL OUTER JOIN departments d
ON e.department_id = d.department_id;
```
<img width="703" height="554" alt="image" src="https://github.com/user-attachments/assets/f77ef35f-5579-4e96-8be6-a58c740c4ef6" />
<img width="872" height="306" alt="image" src="https://github.com/user-attachments/assets/3087ed59-3b2f-4736-b3da-71c89fabe87e" />

