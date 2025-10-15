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

* Index view: dba_indexes

<img width="596" height="363" alt="image" src="https://github.com/user-attachments/assets/a56c6068-4cac-4a09-9772-4a7c18441d26" />

<img width="299" height="49" alt="image" src="https://github.com/user-attachments/assets/b5249b97-87c0-4eca-8c33-d4dfeb3c8c93" />

<img width="598" height="104" alt="image" src="https://github.com/user-attachments/assets/e6addad1-a25f-4611-b8e0-4b7f279e60f9" />


* If we want to see the CPU utilization:

<img width="579" height="377" alt="image" src="https://github.com/user-attachments/assets/b15d08b8-b927-423b-9440-387f40865032" />

<img width="542" height="205" alt="image" src="https://github.com/user-attachments/assets/5d478f8c-c0bf-464c-baf7-e24cd7c0769f" />

As we can see from above, there is no index on ename (we have applied index on emp no.) Smith hence it shows us parse hash value and it scanned complete table not index. Hence , CPU uses 3% memory to execute only one row.

Now we will see the utilization with the help of emp no. as index is applied on the emp.no.

<img width="644" height="377" alt="image" src="https://github.com/user-attachments/assets/6be07b83-d947-4a6a-9279-055629e7ca0b" />

<img width="695" height="386" alt="image" src="https://github.com/user-attachments/assets/7da67e60-928a-4bd5-b4ac-cc50d690b314" />








