Redo Log Files and Control Files

Redo Log Files:

•Redo Log file Contents: It contains DDL, DML and DCL statements.

•whenever we create a database it has three groups group 1, group 2 and group 3.

•By default, it has 2 groups and each group has 1 member.
 
•We can create more members.

•Whenever user is writing any DML, DDL and DCL statements, it comes to redo log buffer cache and after every 3 seconds LGWr writes these statements into redo log files.

•When LGWr writes these statements into redo log file, it writes all the statements into group 1 member 1 and if there are two members LGWr writes the same content in member 2 like member 1.

•Why do we need to create members? when database crashes and when we start the database it will restore the database in previous state.

•Supposes group 1 is of 10 MB and if it is full. It will start writing into group 2, the moment it will switch it is called Log switch. Log switch happens automatically and even we can make it manual.

•And if group 3 gets full, again it will start writing in group 1 and the content in group 1 is overwriting.

•When LGWr writes the content in group 1 then it is in current state, once it gets full and move to group 2 then group 2 becomes in current state and group 1 is in active state.

•Whenever group 1 is in active state, it will start archiving all the details.
(archive: keeping that information in another folder (zip file). When it gets archived all the details it gets inactive.

•If group 2 gets full then it becomes in active state and group 3 in current state. Whenever this log switch happens, it generates SCN and this SCN number along with log switch and archive switch stores into control files and header of the data file.

Commands: 

1. To know how many groups and members are there on the server:

           select group#, members, sequence#, status, archived from v$log;
<img width="845" height="197" alt="image" src="https://github.com/user-attachments/assets/803f9a30-a7dc-4b64-9bbe-08b99e291faf" />
2. To do manual log switch:

alter system switch logfile;

<img width="547" height="120" alt="image" src="https://github.com/user-attachments/assets/e5a9a286-b5b7-4e72-87f3-8cf9078e56d4" />


3.To know the path and file name:

<img width="901" height="396" alt="image" src="https://github.com/user-attachments/assets/2864bf59-0667-4b83-bc8c-ef73f496e500" />


 4.To create log member 3 under group 1:

<img width="886" height="376" alt="image" src="https://github.com/user-attachments/assets/c642af76-dd3f-4a2c-ae36-0ae097141a34" />


 5.To know the size of these members:
 
<img width="918" height="313" alt="image" src="https://github.com/user-attachments/assets/dc0c1019-c986-4be2-8a5a-9e208481a871" />


6. To create a group/log group and 2 members:

<img width="940" height="386" alt="image" src="https://github.com/user-attachments/assets/aeadc6fa-8de2-43fe-ba9e-4d0418c70290" />


 
7. To check whether the database is in archived mode or not:

 
<img width="825" height="372" alt="image" src="https://github.com/user-attachments/assets/f02c1c78-3112-4b1d-84e4-eb901b33f6a9" />



8.If we want to disabled the archive mode, first we have to shutdown the database and open it in mount state.

a. shut immediate
b. startup mount
c. alter database noarchivelog;
d. archive log list
e. select log_mode from v$database;

Control Files:

1.To know how many control files on the server:

<img width="940" height="168" alt="image" src="https://github.com/user-attachments/assets/7e692965-a588-41d7-af9b-9f2f8c54b3c8" />

 

2.To create a new control file inside log dictionary:



