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


* Working of Query with Index:

<img width="311" height="19" alt="image" src="https://github.com/user-attachments/assets/cb348e87-e6da-4b42-957f-fddadcf6a145" />

<img width="1661" height="587" alt="image" src="https://github.com/user-attachments/assets/c1c35df8-24ea-464e-b9b7-d2f66ee437b1" />

Let's take an example , if we fire a command : Select * from emp where empno=7369.

So, first server process identifies the employee table and in its index it identifies the row against the emp no and then with the help of that row id it will shows the complete row output to the user as below:

<img width="1041" height="461" alt="image" src="https://github.com/user-attachments/assets/00aad05e-a159-479b-92b1-8fc964d199cc" />

Create Index:

Create index_t1_empno from t1(empno);

<img width="915" height="229" alt="image" src="https://github.com/user-attachments/assets/e6da46ec-78b1-4b01-8ccc-090669440c46" />


<img width="659" height="89" alt="image" src="https://github.com/user-attachments/assets/cdd7d5ab-97bd-49e0-aae7-a65a5df918cc" />


<img width="494" height="326" alt="image" src="https://github.com/user-attachments/assets/3fff4293-7d9f-4542-86a3-1aebe36d942e" />

<img width="402" height="275" alt="image" src="https://github.com/user-attachments/assets/6ee9b99b-899a-4d10-94b1-0e3399e3b0e3" />

<img width="278" height="130" alt="image" src="https://github.com/user-attachments/assets/d85247a9-d230-4676-80ec-20ba4fe0d5c2" />

Now here we have created one table and no index has been created. Now we will check is it a full scan or not.

Login into sys user and check :

<img width="525" height="334" alt="image" src="https://github.com/user-attachments/assets/8f2ca065-a94b-444e-989d-904cacc3dce3" />

<img width="548" height="362" alt="image" src="https://github.com/user-attachments/assets/a4c17575-d7b5-4bc6-aa8c-25bfdde14298" />

<img width="579" height="362" alt="image" src="https://github.com/user-attachments/assets/675ebb97-6f1b-4dbb-885f-437556775049" />

B-Tree Index:

<img width="402" height="336" alt="image" src="https://github.com/user-attachments/assets/4998e373-ef26-4fb2-a9f9-c3b699a817d0" />

Now we will check the utilization with name and ID:

<img width="590" height="293" alt="image" src="https://github.com/user-attachments/assets/6e30e0c7-0cfc-46ba-846f-999bd9abbe5c" />

<img width="658" height="356" alt="image" src="https://github.com/user-attachments/assets/9a4a5725-547f-4877-9ccb-6cc5eef50666" />











