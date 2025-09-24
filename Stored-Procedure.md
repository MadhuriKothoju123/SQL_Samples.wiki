## Why we have to use stored procedure
* A stored procedure is like a predefined script stored inside the database
### Reusability (Write once, use many times)
* Instead of writing the same SQL queries again and again, you save them in a procedure.
### Encapsulation of Business Logic
* Business rules (like checking if an employee is already assigned to a project) are kept inside the procedure.
### Security
* Users can be given permission to execute a procedure without giving direct access to underlying tables.
### Performance Optimization
* Procedures are precompiled and stored in the database.

* The database engine already knows the execution plan, so repeated calls are faster.
### Maintainability
* If business logic changes, you update the procedure in one place.

* Applications calling it don’t need code changes.
### Reduced Network Traffic
* Instead of sending multiple SQL queries from the app to the database, you send just one call to a procedure that does all the work.

* Especially useful in microservices or large-scale apps.