Index 

An Index in Oracle is a database object that helps speed up the retrieval of data from a table.
In simple terms:
👉 When you run a query with a WHERE condition, Oracle normally has to scan the entire table to find matching rows.
But if an index exists on that column, Oracle can directly locate the data through the index — making the query much faster.

🔹 Purpose of an Index

To improve query performance

To reduce full table scans

To make sorting and filtering operations faster and more efficient

🔹 How Index Works

Oracle typically uses a B-tree (Balanced Tree) structure to store index data in sorted order.

Example:

SELECT * FROM employees WHERE employee_id = 105;


If there is an index on the employee_id column, Oracle will search the index (which is ordered and much smaller than the table) to quickly find where that record is stored — instead of scanning the entire employees table.

🔹 Types of Indexes in Oracle

1. B-tree Index (Default)

Most commonly used type.

Good for both equality (=) and range searches (BETWEEN, <, >).

2. Bitmap Index

Used for low-cardinality columns (few distinct values, e.g. Gender = M/F).

Common in data warehouses.

