**•	Step 1: Set Environment Variables (Oracle User):**

1.	export ORACLE_SID=Galaxy

2.	export ORACLE_BASE=/u01/app/oracle

3.	export ORACLE_HOME=/u02/app/oracle/product/19.0.0/dbhome_1

4.	export PATH=$ORACLE_HOME/bin:$PATH

<img width="919" height="54" alt="image" src="https://github.com/user-attachments/assets/3629487b-5776-4710-bc4d-6184f06fd271" />

<img width="940" height="92" alt="image" src="https://github.com/user-attachments/assets/cde1a51e-9bc9-4498-a806-936aaeb32a57" />

**Verify:**

**`echo $ORACLE_SID`**

<img width="753" height="82" alt="image" src="https://github.com/user-attachments/assets/b4cdf279-2fbf-48c3-b2d9-b20941647f3d" />

**•	Step 2: Create Required Directories:**

1.	mkdir -p /u02/oradata/ Galaxy /controlfile

2.	mkdir -p /u02/oradata/ Galaxy /datafile

3.	mkdir -p /u02/oradata/ Galaxy /redolog

4.	mkdir -p /u02/oradata/ Galaxy /tempfile

5.	mkdir -p /u01/app/oracle/admin/Galaxy/adump

<img width="940" height="157" alt="image" src="https://github.com/user-attachments/assets/b5ee1aba-ec08-4351-bdcb-90f99856188f" />

**Set ownership:** 

**`chown -R oracle:oinstall /u02/oradata`**

**`chmod -R 775 /u02`**

<img width="879" height="107" alt="image" src="https://github.com/user-attachments/assets/9f8363f9-dcda-4bac-b424-6ed4d5032982" />

<img width="738" height="42" alt="image" src="https://github.com/user-attachments/assets/7f864a1a-d305-450a-ae4a-cf8256b7e894" />

**•	Step 3: Create Password File:**

**`orapwd file=$ORACLE_HOME/dbs/orapwGalaxy password=SetFire@19c entries=10`**

<img width="940" height="28" alt="image" src="https://github.com/user-attachments/assets/7b3d5f63-8579-4d5a-a0b4-555ffe74d2e2" />

*** Step 4 : Create Parameter File:**

[oracle@localhost dbs]$ cat initGalaxy.ora

db_name='Galaxy'

memory_target=1G

processes = 150

audit_file_dest='/u02/app/oracle/admin/Galaxy/adump' 

audit_trail ='db'

db_block_size=8192

db_domain='Galaxy'

db_recovery_file_dest='/u02/app/oracle/fast_recovery_area'

db_recovery_file_dest_size=4G

diagnostic_dest='/u02/app/oracle'

dispatchers='(PROTOCOL=TCP) (SERVICE=ORCLXDB)'

open_cursors=300

remote_login_passwordfile='EXCLUSIVE'

undo_tablespace='UNDOTBS1'

control_files='/u02/app/oracle/oradata/ZOHO/control01.ctl','/u02/app/oracle/fast_recovery_area/ZOHO/control02.ctl'

compatible ='19.0.0'

*** Step 5 : Create database script: **

CREATE DATABASE Galaxy

USER SYS IDENTIFIED BY oracle

USER SYSTEM IDENTIFIED BY oracle

LOGFILE

GROUP 1 ('/u02/oradata/Galaxy/redolog/redo01.log') SIZE 200M,

GROUP 2 ('/u02/oradata/Galaxy/redolog/redo02.log') SIZE 200M,

GROUP 3 ('/u02/oradata/Galaxy/redolog/redo03.log') SIZE 200M

MAXLOGFILES 16

MAXLOGMEMBERS 3

MAXDATAFILES 200

CHARACTER SET AL32UTF8

NATIONAL CHARACTER SET AL16UTF16

DATAFILE '/u02/oradata/Galaxy/datafile/system01.dbf' SIZE 1G AUTOEXTEND ON

SYSAUX DATAFILE '/u02/oradata/Galaxy/datafile/sysaux01.dbf' SIZE 600M AUTOEXTEND ON

DEFAULT TABLESPACE users

DATAFILE '/u02/oradata/Galaxy/datafile/users01.dbf' SIZE 200M AUTOEXTEND ON

UNDO TABLESPACE undotbs1

DATAFILE '/u02/oradata/Galaxy/datafile/undotbs01.dbf' SIZE 500M AUTOEXTEND ON

DEFAULT TEMPORARY TABLESPACE temp

TEMPFILE '/u02/oradata/Galaxy/tempfile/temp01.dbf' SIZE 500M AUTOEXTEND ON;

<img width="898" height="64" alt="image" src="https://github.com/user-attachments/assets/051e28af-8001-4f4b-b2aa-df12450658c7" />

<img width="940" height="459" alt="image" src="https://github.com/user-attachments/assets/7651d935-67f6-45e5-ba5d-9a98b212fbde" />

**OR**

**Create Database directly in sql prompt in startup nomount stage and wait for command “database created.”**

<img width="940" height="326" alt="image" src="https://github.com/user-attachments/assets/8f65c054-6bd9-47b6-81eb-1475b6ef6e13" />

*** Step 6: Start Instance in NOMOUNT**

<img width="940" height="406" alt="image" src="https://github.com/user-attachments/assets/3a940fa7-4b0d-4c6e-be9f-20c0a0c57fb6" />

**`@?/dbs/create_db.sql`** 

<img width="939" height="32" alt="image" src="https://github.com/user-attachments/assets/fb43d56c-3a1f-4085-9f10-d79608240ec6" />

**Run Data Dictionary Scripts:**

**`@?/rdbms/admin/catalog.sql`**

**`@?/rdbms/admin/catproc.sql`**

**`@?/rdbms/admin/utlrp.sql`**

**Now, at last running optional script, for that we must be in SYSTEM user**.

**`@?/sqlplus/admin/pupbld.sql`**

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/1ce42169-83be-45f2-9214-ebeef04eea30" />

*** Step 7: Create SPFile from pfile**

<img width="873" height="107" alt="image" src="https://github.com/user-attachments/assets/92e2d60c-4ab4-4b96-8997-8df5bdd757c6" />

*** Step 8 : Shutdown the database**

<img width="751" height="125" alt="image" src="https://github.com/user-attachments/assets/756d4e37-f6c3-468e-b4e2-d268cfa8a182" />

**Step 9: Enable ARCHIVELOG Mode:**

<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/b160b2f9-26ef-41f1-bb4b-c62910e7f48b" />

**Step 10: Verify Database:**

<img width="940" height="487" alt="image" src="https://github.com/user-attachments/assets/5b832902-786b-4f51-b3c2-eb9010974417" />

Interview Questions:

1.High level steps to create manual database.

2.What is the use of catalog.sql and catproc.sql

catalog.sql  it creates data dictionary views.

Examples:

•	DBA_TABLES

•	DBA_USERS

•	USER_OBJECTS

•	ALL_INDEXES

•	V$ views synonyms

•	Public synonyms

catproc.sql  It creates PL/SQL packages and procedures.

Examples:
•	DBMS_STATS

•	DBMS_OUTPUT

•	UTL_FILE

•	DBMS_JOB

•	DBMS_SCHEDULER

•	DBMS_METADATA

•	STANDARD package

DBMS packages are built-in PL/SQL packages provided by Oracle to perform administrative and system tasks







