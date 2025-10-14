Welcome to the Advanced-oracle-DBA wiki!

<img width="940" height="530" alt="image" src="https://github.com/user-attachments/assets/aeb2a5ca-3bd1-4269-ad2b-f22020d7cac9">

This is the basic structure of Oracle database It is divided into three parts we call it as compartments.
 A. Logical area or SGA (Shared Global Area)
 B. BG (Background process)
 C. Physical area 
These are the major components of database.
A. Logical area or SGA (Shared Global Area):
Now logical part is divided into many other parts and we can say the components of SGA are nothing but 
1.	Shared pool:
•	Library Cache
•	Data Dictionary
•	Optimizer
2.	Database buffer cache
3.	Large pool, Java Pool, Stream Pool, Redo Log buffer Cache

B. BG (Background Process): 

There are many background processes running in the database major background processes are SMON, PMON, DBWn, CKPT,LGWR(Log Write).

C. Physical process:

It consists of Data file, control File, Redo Log File.

	Instance:  
•	The combination of SGA and background process (BG) is called instance.
•	Whenever we are saying any user connecting to a database basically it is connected to the instance of the database, we never connected to the physical data files of a database.
 Let's see how this architecture actually works for DQL, DML and DDL statements.

	DQL Statement workflow:
                        Query:              Select * from employees;
•	Whenever user connects to a database, basically it connects to an instance of the database and it is nothing but user process.
•	Whenever user process connects to the instance, it generates server process. If there are n number of users then each user will have individual server process.
•	So user process connects to server process and server process follows below steps:




1.	Parsing: It Breaks down the query.
                     
                    select        *          from      employees;
                     part 1   part2      part 3           part 4 

 Again, it Breaks down character wise like 

                            S      e        l      e      c       t  
                             1      2       3     4        5       6
2.	Hash Value:  
•	After parsing, it generates a hash value.
•	Every query has a hash value.
3.	Syntax Check: 
•	After generating a hash value, server process sends a query to Library Cache and syntax error will check in a Library Cache.
•	If we write 
select from * employees; or 
select *from employees 
it will show syntax error.
•	Then server process gives this error to user process.
4.	Symentic Check: 
•	Once the syntax check is through, it comes to Data Dictionary. 
•	In data dictionary, all metadata and object files are stored.
•	Metadata: It is the nothing but the information of the data. If we have employees table then where it is located (physical address: traks and sectors of the hard disk) ,what are the fields etc.
•	In Data dictionary, symentic check performs.
•	For example:
                 select * from employees ;
 it will check, whether this employees table is present in the database or not.
5.	Optimizer : 
•	Once the symentic check is through, server process sends the query to optimizer. Optimizer has several execution plans. i.e. one query has multiple execution plan.
•	Here, server process decides with which plan it will execute the query. It means here, server process checks which execution plan has less resources and time. So, it will go with optimum execution plan.









6.	Data Files:
•	With the optimum execution plan server process comes to data files and in data files, data is stored into data blocks.


<img width="435" height="274" alt="image" src="https://github.com/user-attachments/assets/e0dc5b1b-6bef-4f77-a712-f91c86c7f6e9" />


                                                 







•	we are deciding data block sizes at the time of database creation. 
•	Data block sizes are 2 KB ,4kb ,8 KB ,32 KB .
•	There will be a fixed size of data block at the time of database creation.
•	The standard size used as 8 KB.
•	It never happens, one data block is of 2 KB other 4 KB and so on. So, every data block is of same size.
7.	Data Buffer Cache:  
•	After creating the database, server process takes the copy of this data blocks from Data files to database buffer cache and then output returns to user process from database buffer cache.

