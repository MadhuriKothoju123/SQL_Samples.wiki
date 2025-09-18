## what if we don't use views:
* Users must write complex queries again and again
* Without views → Users or developers must repeat big JOIN queries.
* In a large system, this causes duplication of effort and increases chances of mistakes.
* In an Employee Project Management app, to get employee name + project name, you must always write:

``` sql
SELECT e.full_name, p.name AS project
FROM employees e
JOIN projects p ON e.project_id = p.id;


If you need this in 10 reports, you’ll have to repeat this query 10 times.

With a view:

CREATE VIEW employee_projects AS
SELECT e.full_name, p.name AS project
FROM employees e
JOIN projects p ON e.project_id = p.id;

Now, you just query:

SELECT * FROM employee_projects;

```



## No abstraction layer to hide sensitive fields
* Without views → Anyone who queries the table can see all columns (like salary, password hash, etc.).

* With views → You can expose only safe fields.

 * Your employees table might have:
``` sql
id | full_name | email         | salary | password_hash
---+-----------+---------------+--------+---------------
1  | Alice     | alice@x.com   | 80000  | 9ajd92jd92...


If you create a view for HR reporting:
CREATE VIEW employee_public AS
SELECT full_name, email, salary
FROM employees;

Now HR can query:

SELECT * FROM employee_public;

They cannot see password_hash, even though it’s in the base table.
```

## 3. If the table structure changes → every query must be updated

* Without views → Suppose column full_name changes to first_name + last_name.
* Every query across reports, applications, and dashboards must be rewritten.

* With views → You update the view definition once, and all queries using the view still work.

``` sql
If your employee_projects view was:

CREATE VIEW employee_projects AS
SELECT e.full_name, p.name AS project
FROM employees e
JOIN projects p ON e.project_id = p.id;

And later you split full_name → first_name + last_name,
you just change the view:

CREATE OR REPLACE VIEW employee_projects AS
SELECT e.first_name || ' ' || e.last_name AS full_name, 
       p.name AS project
FROM employees e
JOIN projects p ON e.project_id = p.id;


Now all existing reports and queries using employee_projects still work — no code changes required in the app.
```
