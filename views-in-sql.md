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

