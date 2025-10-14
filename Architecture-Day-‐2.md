                                                  DDL and DML statements work slow
DML Query:
                        Update employees set salary = 15000 where employee_id=101;


when user fires above DML query then user connects to an instance and it generates server process then server process follows the states as 

1.Parsing: breaking down the query.

2.Hash value:  After parsing it generates a hash value.
 
3.After generating a hash value server processor search this hash value in library cache if it gets hash value in library cache then this query has been previously executed by someone. It means server processor takes optimum plan to execute the query and this process is called soft parsing. and if the hash code is not available in then it is called hard passing.

What is soft parse and hard parse?

•If execution hash code is available in SQL area (it is present in library cache) then server processor takes the previous optimum plan to execute the query is known as soft parsing.

•If the execution hash code is not available then server processor has to follow the process like passing, hash value generation then Syntax check ,symantic check then execute multiple execution plans and goes with the optimum execution plan and goes to data files where data is stored in data blocks then server processor takes the copy of those data blocks to database buffer cache and gives the output to user .This process is called hard parsing.

* Suppose, the above query record is present and previously employee ID =101, was having salary 5000 then server processor brings this data block  to database buffer cache.
* Initially, when this block comes to database buffer cache it is a clean block.

* As per query ,it will change the value from 5000 to 15000. The moment it changes the value it becomes dirty block.
 
* Whenever we are making any changes to data blocks inside database buffer cache it is known as dirty block. 

* DML and DDL statements are written into redo log buffer cache. 

* Redo Log Files: 

what are the scenarios where content of redo log buffer cache written into redo log files?

1.Every three seconds content of redo log buffer cache written into redo log files and the process which is writing the content is LGWR i.e. log write.

2.Whenever they redo log buffer cache size is almost one third of it then LGWR will write all statements into redo log files.

3.Whenever user fires commit statement LGWR will write all the processes to redo log files.

4.If the size of all content is 1 MB then also LGWR writes all the process to redo log files .

* Now the question arises what is the size of the query

            update employees set salary = 15000 where employee _id=101;

* The character length of the query is 55 then the size of the query is 55 bytes. One character is of 1 byte.

* If redo log buffer cache size is 30 MB then how many queries we can write into redo log file.
=30*1024(kb)*1024
=31457280/55(length of the above query)
= 5171950
When 1/3rd of this is full, LGWR writes the queries into redo log files.

•Importance of Redo log Files:

                                  
<img width="179" height="90" alt="image" src="https://github.com/user-attachments/assets/d99dcd1a-0760-45ac-b942-57c4f85bee2f" />





* If database crashes then redo log file performs roll forwarding. Here, redo log file fires committed and non-committed statements and noncommitted statements restructured into database buffer cache. 

* Here, how will system understand which statements are committed and which are not?

* DDL statements are auto committed but DML we have to commit.

* DQL is used for query and it is not required commit.

* Whenever we start our database ,one number starts generating after every nanoseconds and that number is called SCN(System Change Number), the moment any user starts firing the query and committed it ,that moment it picks up the SCN no. and it treated those statements as committed statements.


•Checkpoint:
                       
<img width="499" height="101" alt="image" src="https://github.com/user-attachments/assets/ae7d788b-0466-4cf2-9679-7eece9c8505a" />

	
* Incremental Checkpoint: Incremental Check Point comes after every 3 seconds and checks whether any new SCN number is there or not. Whenever it finds new SCN number, immediately it writes the statement into control file and updates the header of data file with new SCN number. So that, at any point of time the 3 files (data file, control file and redo log) should be in sync.

* Full Checkpoint: Full checkpoint performs all the activity of incremental check point but along with that, it instructs DBWn (database writer) to write all the dirty blocks into a data file from database buffer cache.

* DBWn is a lazy writer and it will not write anything by itself. Whenever, Check Point instructs ,it will write and if database buffer cache reached at its threshold value .
(For example: size of database buffer cache is 100 MB and threshold is 80MB).
 
•Cache Hit: I f one user fire one command, after that same command fired by other user if that data block is already present in database buffer cache then it is called as cache hit.

•Cache Miss: If data block is not present in database buffer cache then we call it as cache miss. Here, server processor brings the data bolck from Data files to database buffer cache.

•DBWn: The number of users it has, the number of writers are present.



