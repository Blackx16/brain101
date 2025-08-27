## Short Questions
##### Q1.What is the difference between a CHECK constraint and a DEFAULT constraint?
- **CHECK constraint**: Validates if data meets specific conditions before insertion
- **DEFAULT constraint**: Provides a default value when no value is specified 
- Example:
	`-- CHECK CHECK (salary > 0) -- DEFAULT DEFAULT 'Active'`

##### Q2.How do scalar functions differ from aggregate functions in SQL? Provide an example for each.
- **Scalar**: Operates on single row, returns single value per row
- **Aggregate**: Operates on multiple rows, returns single value for group
	`-- Scalar`
	`SELECT UPPER(first_name) FROM employees;`
	`-- Aggregate`
	`SELECT AVG(salary) FROM employees;`
##### Q3.What is a Natural Join , and how does it handle column naming conflicts in SQL?
- Automatically joins tables based on columns with same name
- If column naming conflicts exist, it combines matching column names into one
	`SELECT * FROM employees NATURAL JOIN departments;`
##### Q4.Explain the concept of a pseudo-column in SQL. Name two pseudo-
columns and describe their use.
- System-generated columns not physically stored Two examples:
- **ROWNUM**: Sequential number assigned to rows in query result
- **ROWID**: Unique identifier for each row's physical address
##### Q5.What is the purpose of the NVL function in SQL? How does it handle NULL values?
- Replaces NULL with specified value
	`SELECT NVL(commission, 0) FROM employees;`
##### Q6.What are the advantages of using views in SQL?
- Data security (restricting access)
- Data abstraction
- Query simplification
- Data independence
##### Q7.How does the MOD function work in SQL? Provide an example.
- Returns remainder of division
	`SELECT MOD(10, 3); -- Result: 1`
##### Q8.What is the difference between Cross Join and Equijoin ?
- **Cross Join**: Produces a Cartesian product.
- **Equijoin:** Joins based on equality condition
##### Q9.Why are foreign keys important in relational databases?
- Maintains referential integrity
- Ensures data consistency
- Prevents orphan records
- Establishes relationships between tables
##### Q10.How does the LIKE operator work with pattern matching in SQL? Provide an example.
- Matches patterns with `%` (any sequence) or `_` (single character).
	`SELECT * FROM employees` 
	`WHERE last_name LIKE 'S%'; -- Names starting with S`

## Long Questions

##### Q1.Write an SQL query to create a table named Orders with the following:
fields: OrderID (Primary Key), CustomerID (Foreign Key), OrderDate , and
OrderAmount . 
Include constraints to ensure OrderAmount cannot be negative.
Write queries to:
Insert a sample row into the table.
Retrieve orders placed within the last 30 days.

`CREATE TABLE Orders (`
    `OrderID NUMBER PRIMARY KEY,`
    `CustomerID NUMBER,`
    `OrderDate DATE,`
    `OrderAmount NUMBER CHECK (OrderAmount >= 0),`
    `FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)`
	`);`

`-- Insert sample row`
`INSERT INTO Orders VALUES (1, 101, SYSDATE, 500);`

`-- Last 30 days orders`
`SELECT * FROM Orders` 
`WHERE OrderDate >= SYSDATE - 30;`

##### Q2.Discuss the role of transaction control commands (COMMIT, ROLLBACK, and SAVEPOINT) in SQL. Provide scenarios where each would be used.
**Transaction Control Commands**:
- **COMMIT**: Finalizes changes.
- **ROLLBACK**: Reverts changes.
- **SAVEPOINT**: Creates a rollback marker.  
    **Scenarios**:
    - COMMIT after a successful update.
    - ROLLBACK on encountering errors.
    - SAVEPOINT for partial rollbacks.
    `-- Begin transaction`
	`INSERT INTO Orders VALUES (1, 101, SYSDATE, 500);`
	`SAVEPOINT sv1;`
	`UPDATE Orders SET OrderAmount = 600 WHERE OrderID = 1;`
	`ROLLBACK TO sv1;  -- Rolls back to savepoint`
	`COMMIT;  -- Permanently saves changes`

##### Q3.Explain the use of the ROWNUM and ROWID pseudo-columns in SQL. Write queries to:
Retrieve the first three rows of a table.
Fetch details of rows based on their physical location (ROWID).
**Common Use Cases OF ROWID**:
- Direct row access
- Identifying duplicates
- Performance optimization
**Common Use Cases OF ROWNUM**:
- Limiting result sets
- Pagination
- Top-N queries
Retrieve the first three rows of a table.
Fetch details of rows based on their physical location (ROWID).
	`-- First three rows`
	`SELECT * FROM Orders` 
	`WHERE ROWNUM <= 3;`
	`-- Using ROWID`
	`SELECT * FROM Orders` 
	`WHERE ROWID = 'AAASuZAABAAALB6AAA';`

##### Q4.What are the differences between correlated and non-correlated
subqueries? Write an example query for each type and explain their
execution process.

| **ASPECT**     | **CORRELATED SUBQUERY**                    | NON-CORRELATED SUBQUERY                    |
| -------------- | ------------------------------------------ | ------------------------------------------ |
| **Dependency** | Depends on the outer query for its values. | Executes independently of the outer query. |

|               |                                                                |                                                                |
| ------------- | -------------------------------------------------------------- | -------------------------------------------------------------- |
| **Execution** | Executes repeatedly for each row processed by the outer query. | Executes only once, and the result is used by the outer query. |

|   |   |   |
|---|---|---|
|**Performance**|Can be slower due to multiple executions.|Generally faster as it executes only once.|

|   |   |   |
|---|---|---|
|**Use Case**|Used when the inner query requires information from the outer query.|Used for static or pre-determined data retrieval.|

|   |   |   |
|---|---|---|
|**Example Use**|Filtering rows dynamically based on outer query rows.|Comparing values with a pre-calculated list or value.|

1. Use Non-Correlated When:
- Need to compare against aggregate values
- Filtering based on static conditions
- Performance is critical

2. Use Correlated When:
- Need row-by-row comparison
- Implementing complex business rules
- Checking for related data existence

**Correlated vs Non-correlated Subqueries:**
	`-- Non-correlated`
	`SELECT * FROM Orders` 
	`WHERE OrderAmount > (SELECT AVG(OrderAmount) FROM Orders);`
	`-- Correlated`
	`SELECT * FROM Orders o` 
	`WHERE OrderAmount > (`
    `SELECT AVG(OrderAmount)` 
    `FROM Orders` 
    `WHERE CustomerID = o.CustomerID`
	`);`

##### Q5.Write an SQL query using aggregate functions ( AVG , COUNT , MAX , MIN , and SUM ) along with the GROUP BY and HAVING clauses to analyze sales data from a hypothetical Sales table.
`SELECT` 
    `PRODUCTID,`
    `COUNT(*) as TotalOrders,`
    `AVG(OrderAmount) as AvgAmount,`
    `MAX(OrderAmount) as MaxAmount,`
    `MIN(OrderAmount) as MinAmount,`
    `SUM(OrderAmount) as TotalAmount`
`FROM Orders`
`GROUP BY CustomerID`
`HAVING COUNT(*) > 5;`

##### Q6.Describe the concept of data normalization. Why is it important in
database design? Use examples to explain how normalization helps reduce redundancy and anomalies.
**Normalization** is the process of organizing data in a database to reduce redundancy and improve data integrity. It’s achieved by dividing a database into smaller tables and defining relationships between them. Each normal form (NF) builds on the previous one by introducing stricter rules for table design.
1. **First Normal Form (1NF):** Eliminate Repeating Groups Rule:
	1. Each column must contain atomic (indivisible) values. No lists or arrays in a single column.
	2. Each row must be unique, identifiable by a primary key.
	3. Each cell must contain a single value.
2. **Second Normal Form (2NF)**: Eliminate Partial Dependencies Rule:
	1. Table must be in 1NF.
	2. Every non-key column must depend on the entire primary key, not just a part of it.
	(This applies to tables with composite primary keys, i.e., a key made up of more than one column.)
3. **Third Normal Form (3NF)**: Eliminate Transitive Dependencies Rule:
	1. Table must be in 2NF.
	2. No non-key column should depend on another non-key column. All non-key columns must depend only on the primary key.

| **Normal Form** | **Key role**                                    | **Fix Method**                                     |
| --------------- | ----------------------------------------------- | -------------------------------------------------- |
| 1NF             | Eliminate repeating groups and ensure atomicity | Split columns with multiple values.                |
| 2NF             | Eliminate partial dependencies.                 | Move columns dependent on part of a composite key. |
| 3NF             | Eliminate transitive dependencies.              | Move columns that depend on other non-key columns. |

##### Q7.Explain how INNER JOIN and OUTER JOIN work in SQL. Write queries demonstrating a use case for each type of join.
**INNER JOIN**:
- Returns only matching records from both tables
- Most common join type
- Excludes unmatched records
	Basic Syntax:
	`SELECT columns FROM table1 INNER JOIN table2 ON table1.column = table2.column;`

**OUTER JOIN Types:**
	**A. LEFT OUTER JOIN:**
	- Returns all records from left table
	- Matching records from right table
	- NULL for unmatched right table records.
	- 
	**B. RIGHT OUTER JOIN:**
	- Returns all records from right table
	- Matching records from left table
	- NULL for unmatched left table records
	-
	**C. FULL OUTER JOIN:**
	- Returns all records from both tables
	- NULL for unmatched records on either side
	`-- INNER JOIN`
	`SELECT o.OrderID, c.CustomerName`
	`FROM Orders o`
	`INNER JOIN Customers c ON o.CustomerID = c.CustomerID;`
	
	`-- LEFT OUTER JOIN`
	`SELECT o.OrderID, c.CustomerName`
	`FROM Orders o`
	`LEFT OUTER JOIN Customers c ON o.CustomerID = c.CustomerID;`

##### Q8.What is an updateable view? Discuss the limitations of updateable views and how they differ from non-updateable views. Provide an example.

- A view through which you can perform DML operations (INSERT, UPDATE, DELETE)
- Changes in view reflect in base tables
- Must follow specific rules to be updateable

**Limitations of Updateable Views:**
	A. Cannot Update Views With
	B. Join Limitations

**Differences Between Updateable and Non-Updateable Views**

|**Aspect**|**Updateable View**|**Non-Updateable View**|
|---|---|---|
|**DML Operations**|Allows `INSERT`, `UPDATE`, `DELETE` if conditions are met.|Does not allow DML operations.|
|**Underlying Data**|Changes directly affect the underlying table(s).|Used only for displaying data; underlying tables remain unchanged.|
|**Definition**|Must adhere to strict conditions (e.g., single table).|Can involve complex queries (e.g., joins, aggregation).|
**Example**:
	`CREATE VIEW ActiveOrders AS`
	`SELECT * FROM Orders`
	`WHERE OrderDate >= SYSDATE - 30`
	`WITH CHECK OPTION;`

##### Q9.How do ANY and ALL operators differ when used in SQL queries? Write example queries demonstrating their usage.



| Aspect        | **ANY Operator**                                                       | **ALL Op**erator                                                  |
| ------------- | ---------------------------------------------------------------------- | ----------------------------------------------------------------- |
| **Condition** | Evaluates to `TRUE` if at least **one value** satisfies the condition. | Evaluates to `TRUE` only if **all values** satisfy the condition. |

|   |   |   |
|---|---|---|
|**Logical Behavior**|Works like an **OR** condition.|Works like an **AND** condition.|

|   |   |   |
|---|---|---|
|**Comparison**|Compares a value against the **smallest value** in the set.|Compares a value against the **largest value** in the set.|

|              |                                                        |                                              |
| ------------ | ------------------------------------------------------ | -------------------------------------------- |
| **Use Case** | Used when any value in the list can satisfy the query. | Used when all values must satisfy the query. |

`-- ANY`
`SELECT * FROM Orders`
`WHERE OrderAmount > ANY (SELECT OrderAmount FROM Orders WHERE CustomerID = 101);`
`-- ALL`
`SELECT * FROM Orders`
`WHERE OrderAmount > ALL (SELECT OrderAmount FROM Orders WHERE CustomerID = 101);`

##### Q10. What is the role of built-in date functions like LAST_DAY , ADD_MONTHS , and MONTHS_BETWEEN in SQL? Write example queries using each function to manipulate and analyze date data.

1. **LAST_DAY Function**:
- Returns the last day of the month for a given date
- Useful for month-end reporting and calculations
	`-- Get last day of current month`
	`SELECT LAST_DAY(SYSDATE) FROM dual;`

	`-- Find employees hired at month-end`
	`SELECT employee_name, hire_date`
	`FROM employees`
	`WHERE hire_date = LAST_DAY(hire_date);`

	`-- Calculate days remaining in month`
	`SELECT` 
    `hire_date,`
    `LAST_DAY(hire_date) - hire_date as days_remaining`
	`FROM employees;`

	`-- Month-end reporting`
	`SELECT` 
    `department_id,`
    `SUM(salary) as total_salary,`
    `LAST_DAY(hire_date) as month_end`
	`FROM employees`
	`GROUP BY department_id, LAST_DAY(hire_date);`

2. **ADD_MONTHS Function:**
- Adds or subtracts specified number of months from a date
- Handles month-end dates appropriately

	`-- Add 3 months to current date`
	`SELECT ADD_MONTHS(SYSDATE, 3) FROM dual;`

	`-- Find anniversary dates`
	`SELECT` 
    `employee_name,`
    `hire_date,`
    `ADD_MONTHS(hire_date, 12) as first_anniversary`
	`FROM employees;`

	`-- Calculate probation end dates`
	`SELECT` 
    `employee_name,`
    `hire_date,`
    `ADD_MONTHS(hire_date, 6) as probation_end`
	`FROM employees;`

	`-- Create date ranges`
	`SELECT` 
    `ADD_MONTHS(SYSDATE, -3) as three_months_ago,`
    `ADD_MONTHS(SYSDATE, 3) as three_months_ahead`
	`FROM dual;`

3. **MONTHS_BETWEEN Function:**
- Calculates number of months between two dates
- Returns fractional months if dates aren't exact month boundaries

	`-- Calculate employee tenure`
	`SELECT` 
    `employee_name,`
    `hire_date,`
    `ROUND(MONTHS_BETWEEN(SYSDATE, hire_date), 2) as months_employed`
	`FROM employees;`

	`-- Find employees with more than 5 years service`
	`SELECT employee_name, hire_date`
	`FROM employees`
	`WHERE MONTHS_BETWEEN(SYSDATE, hire_date) > 60;`

	`-- Calculate contract duration`
	`SELECT` 
    `contract_id,`
    `start_date,`
    `end_date,`
    `ROUND(MONTHS_BETWEEN(end_date, start_date), 1) as contract_months`
	`FROM contracts;`

Example Combining all:
	`-- Probation Period Tracking`
	`SELECT` 
    `employee_name,`
    `hire_date,`
    `ADD_MONTHS(hire_date, 3) as probation_end,`
    `CASE` 
        `WHEN SYSDATE > ADD_MONTHS(hire_date, 3) THEN 'Completed'`
        `ELSE 'In Progress'`
    `END as probation_status,`
    `ROUND(MONTHS_BETWEEN(SYSDATE, hire_date), 1) as months_employed`
	`FROM employees;`
	`-- Leave Eligibility`
	`SELECT` 
    `employee_name,`
    `hire_date,`
    `CASE` 
        `WHEN MONTHS_BETWEEN(SYSDATE, hire_date) >= 12` 
        `THEN 'Eligible'`
        `ELSE 'Not Eligible'`
    `END as leave_status,`
    `ADD_MONTHS(hire_date, 12) as eligibility_date`
	`FROM employees;`