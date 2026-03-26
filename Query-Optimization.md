Agenda:

1. Introduction to Query optimizer.

2. How query optimizer works?

3. Optimizer components and operations.

4. Who influences optimizer?

5. Adaptive Query Optimization

6. Optimizer Limitation Vs Improvements

7. New Optimization Techniques

1. Introduction To Query Optimizer: 

To communicate with Database we are using SQL / Splunk i.e. structured Query Language.

Types of Query : 

1. DQL(Data Query Language) : Select 

2. DDL (Data Definition Language)(auto commit): create, alter, drop ,truncate

3. DML(Data Manipulation Language): Insert, update, Delete 

4. DCL(Data Control Language): Grant, Revoke

5. TCL(Transaction Control Language): Commit, Rollback, Savepoint

Optimizer(Brain of a Database) : It is a program or procedural language made up of PLSQL commands which helps to find the best plan. It is a program/procedure that interacts with the Oracle database during installation. The optimizer is built into it, which helps in choosing the best execution plan and improving query performance and efficiency. 

Which qury takes how much time
Whhich plan should be executed , how to execute the query everything is hardcoded and written in the form of program inside the optimizer.
BAD Plan:  


Oracle charges huge amount because of optimizer.

1. Select the best plan

2. Improves the query performance.

3. Improves the efficiency of the database.

Bad Plan : for a  Select query optimizer chooses best plan. and it will take 2 to 3 seconds to execute the query . If the query takes long time to execute it then after looking at the stats we can say that the optimizer is misguided and not updated with the current data and gives bad plan for execution.


Introduction to query optimizer:

I am asked to tune a Query:

1. I do generate explain plan

2. Checking if there is a full table scan or not

3. If yes, looking why index not used.

4. checking if cost is optional

5. Looking for better plan

10 Steps to Tune any query:

Interview Question : How to avoid hard parsing : By creating bind variables.

How Optimizer Works:

<img width="644" height="296" alt="image" src="https://github.com/user-attachments/assets/54a817c3-2e78-48e4-abe2-366e8e16b612" />

1. Query Transformer : 

A. OR Expansion

<img width="500" height="196" alt="image" src="https://github.com/user-attachments/assets/7e72fc28-a49f-4aca-9d41-5c07f9eb4c1e" />

B. Subquery un-nesting:

<img width="535" height="225" alt="image" src="https://github.com/user-attachments/assets/009c3290-368d-449d-bd59-3a1db7f2335b" />

2. Estimator:

<img width="399" height="151" alt="image" src="https://github.com/user-attachments/assets/72803f1b-3a9c-461d-bc7f-db02f9f7cf48" />

Depending on selectivity, cardinality and cost optimizer gives a best plan.

Selectivity: How much data we have , which table , row number and row ID.

Cardinality: Duplicate value (Groups . For example: gender, salary ) or a unique value(primary key - 0 and 1for example employee id , email ID etc.)

Cost: 

Plan Generator: best on above 3 factors plan generator gives best plan to execute the query.

after doing this still optimizer performs low.

Who influences optimizer(Misguided):

1. statistics(Data) calculation : optimizer is not aware how much data is currently available and due to this it gives bad plans.

2. Init parameters : sga,pga,shared pool ,DB cache

Init parameters are the one who control optimizer behavior

* Optimizer mode

* cursor sharing

* Optimizer dynamic sampling

* Optimizer Features enable

* Optimizer Index Caching

* Optimizer Index Adj

* Db file multiblock read count

* Star Transformation Enabled

* Optimizer use pending statistics

* Optimizer use sql plan baseline

3. Plan management:

4. Hints:

5. SQL Profiles:

6. Sessions and Users

* Introduction to Optimizer statistics: Information to related topic/area-- related to database or database related objects like tables, indexes, synonyms etc.














