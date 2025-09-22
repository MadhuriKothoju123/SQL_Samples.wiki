# DDL (Data Definition Language)
* Used to define or change the structure of database objects (tables, views, indexes, etc.).* 
```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    full_name VARCHAR(100),
    email VARCHAR(100) UNIQUE
);

ALTER TABLE employees ADD COLUMN salary NUMERIC;

DROP TABLE employees;
TRUNCATE TABLE employees;

```
``` text
CREATE → create objects

ALTER → modify objects

DROP → delete objects

TRUNCATE → delete all rows quickly
```


<img width="1050" height="608" alt="image" src="https://github.com/user-attachments/assets/6c9e9733-65d6-41e6-8015-dd82abb0be1d" />
