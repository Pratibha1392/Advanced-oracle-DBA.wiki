# Data Files and Control Files

* Data Files:

Data Files: 

<img width="362" height="215" alt="image" src="https://github.com/user-attachments/assets/bc1fd35f-1f1d-4dff-b73a-439cbfc0613b" />


1.sytem01.dbf:  It keeps all the system related data files. (system version, system related supporting files).

2.sysaux01.dbf: It keeps snapshot of every 1 hour of our database. This 1hr timeline depends on industry standards. Standard times used by industries are 30 min., 1 hr, 4hrs.

3.users01.dbf:  Whenever we are creating any table or view, by default it will store it inside users 01.dbf file.

4.undotbs01.dbf: Whenever we roll back the data then the data stored in undotbs01.dbf file gives the data to user which was previously stored.

For example, in the previous DML statement 

update employees set salary = 15000 where employee_id =101;

Previously the employee salary was 5000 now and we make it as 15000. So, the previous salary value i.e.5000 is stored into undotbs01.dbf and when we roll back the data, it gives us 5000 value. 

If we commit the query of salary 15000 then the 5000 value gets replaced by 15000.

5.temp01.dbf:  Whenever there is a limited space of database buffer cache then for sorting the data, we need some extra space. So that, we can save the database area and this extra space is nothing but temp01.dbs and this file is used for sorting or calculation or any mathematical operational work.


There are three more physical files P file, SP file and password file

<img width="509" height="189" alt="image" src="https://github.com/user-attachments/assets/df90a68f-a97a-4557-8a78-4dd54a019b9a" />


3.Password File: It keeps password of only sys users or whoever user got DBA role.

Now the question is why only dba users information stored in password file? 

•	only dba users can login into database even in shut down state and other users information is stored inside the database.

•	only dba user information is stored in password file.

•	Naming Convention: [orapw(database name)- orapwprod].

•	There are multiple databases running, so looking at the naming convention we can understand the files from which database is coming.

* Control Files:

•	It is the heart of our database.

•	Whenever we are creating a database that time, we are having two control files.

control01. ctl and control02.ctl

•	Content of control file: 

1.	Name of database 

2.	Date and time of database creation
 
3.	Meta data of all the data files and objects

4.	Check point information 

5.	Physical backup repository.

* Database startup Process: Whenever we are connecting to a database basically, we start up three processes.

1.	Startup nomount State: 
 
            startup nomount; 

<img width="266" height="106" alt="image" src="https://github.com/user-attachments/assets/dc7215cf-3154-4733-8471-e66720f4fda3" />


      
o	Here, system will read the SP file and P file. It will read sp file and if SP file is not present then system will read the P file. System reads these files and creates a blank structure (SGA and BG) in our memory. If we don't have both the files then system will not start. So, either of the above two files should be present at the time of starting the database.

o	To know with which file the database has started

                                                show parameter spfile;
<img width="457" height="103" alt="image" src="https://github.com/user-attachments/assets/e944a42b-8e7e-4b20-87c9-f1642a6184c5" />


 
o	If database started with spfile, as a result it will show us location of this file and if database is not starting with the spfile it will show null value.

o	If we don't have P file then we can create P file from SP file.

                    create pfile from spfile; 

o	If both the files P file and SP file are not present then also we can create the file from memory.

                      Create P file from memory;

2.	Mount State: 

o	Whenever we are mounting the database then it will start reading the control files.
 
             alter database mount; 
<img width="234" height="62" alt="image" src="https://github.com/user-attachments/assets/e07e82fb-1577-455a-b7fa-12da72985b87" />



If control file is not present then it will give you error. 

o	No other user can use any file or open file in this state as a database is not yet opened.

3.	Open State :

o	If the metadata a data of all data is present that time in control file or system is able to read all the data from control file then database gets started.
 
              alter database open; 

<img width="229" height="57" alt="image" src="https://github.com/user-attachments/assets/ea7e1643-9742-4bfe-82fa-8c70a69b8ce3" />



 * Views of Database: To manage the database, oracle has provided many views. There are   
around 4000 views are present. Basically, there are two types of use dynamic view.

<img width="393" height="121" alt="image" src="https://github.com/user-attachments/assets/13d65cd9-0281-42a1-a6cc-4925e7e757ee" />
	


* Some Commands:

1.	To see how many views are there on the server:
           
     select table_name from dict;

<img width="272" height="199" alt="image" src="https://github.com/user-attachments/assets/1e03520a-c589-4a96-9d86-b320b2a00b99" />

 

2.	To know the name and open mode of our database:
      
      select name, open_mode from v$database;

 
<img width="297" height="92" alt="image" src="https://github.com/user-attachments/assets/eeaf4390-529d-4885-9c42-6e680160a527" />



3.	To know the location:

a.	Static View:
select file_name from dba_data_files;
 
<img width="268" height="145" alt="image" src="https://github.com/user-attachments/assets/e81f578f-ad20-4b4d-b747-8a1d6d6c97e2" />


b.	Dynamic View:

                 select name from v$datafile;                        
             
 
<img width="306" height="114" alt="image" src="https://github.com/user-attachments/assets/5be00fb7-790a-4b88-b851-914c116d4f16" />

								
