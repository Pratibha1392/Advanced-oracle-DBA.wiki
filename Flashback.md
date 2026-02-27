* What is Flashback in Oracle?

Flashback is an Oracle Database feature that allows you to view or restore data to a previous state without using backups or performing point-in-time recovery.
It helps recover from user errors (like accidental drop or updates) quickly and easily.

It uses information stored in Undo segments, Flashback logs, and Data Dictionary metadata.

* Purpose of Flashback

Flashback is mainly used for:

Recovering from accidental data changes (Drop, UPDATE).

Viewing data as it existed at a specific time or SCN (System Change Number).

Undoing incorrect transactions.

Restoring dropped tables quickly.

Database-level recovery without full restore.

* Prerequisites: 

1. ARCHIVELOG mode : Must be enabled.

2. UNDO_RETENTION :  Should be large enough to cover required flashback window.

3. Row Movement :  Must be enabled for Flashback Table.

4. FRA (Fast Recovery Area) : Required for Flashback Database.


* Types of Flashback:

**1. Table Level Flashback :** Flashback Table is an Oracle feature that allows you to restore one or more tables to a previous point in time without restoring the entire database.

It’s like pressing a “rewind” button for a specific table instead of the whole database.

Purpose of Flashback Table

Used when:

1. A table’s data was accidentally deleted or updated.

2. You want to undo unwanted changes made by a DML operation (DELETE, UPDATE, INSERT).

3. You don’t want to perform a full database recovery.

**2. Database level Flashback( flashback database) :** 

Flashback Database allows you to rewind the entire database (not just a table) to a previous point in time or SCN (System Change Number) — without 

restoring backups.

It’s like a time machine for your whole database


Steps to Enable Flashback Database:

1. Check ARCHIVELOG mode:

ARCHIVE LOG LIST;


If not enabled:

SHUTDOWN IMMEDIATE;

STARTUP MOUNT;

ALTER DATABASE ARCHIVELOG;

ALTER DATABASE OPEN;

2. Configure Fast Recovery Area (FRA):

ALTER SYSTEM SET DB_RECOVERY_FILE_DEST_SIZE = 10G;

ALTER SYSTEM SET DB_RECOVERY_FILE_DEST = '/u01/app/oracle/flash_recovery_area';


3. Enable Flashback Database:

SHUTDOWN IMMEDIATE;

STARTUP MOUNT;

ALTER DATABASE FLASHBACK ON;

ALTER DATABASE OPEN;

**3. Transactional level Flashback : **

Flashback Transaction allows you to undo a specific transaction (or a set of transactions) without affecting other transactions in the database.

In simple words — If a particular transaction made a mistake (for example, deleted or updated wrong data), you can roll back only that transaction, not 

the whole table or database.

Purpose:

1.To undo unwanted changes made by a particular transaction.

2.To reverse human errors at transaction level instead of table or database level.

3. To avoid downtime caused by restore and recovery operations.

⚙️ How It Works

Oracle tracks all committed transactions in the UNDO tablespace.

When you use Flashback Transaction, Oracle:

1. Identifies the transaction using its XID (Transaction ID).

2. Generates compensating (undo) SQL statements for that transaction.

3. Executes those statements to reverse the effect of the original transaction.

**RVWR(Recovery Writer):** 

This is the primary background process that works for Flashback operations.

It writes Flashback Database logs to the Fast Recovery Area (FRA) when Flashback Database is enabled

File type written : .flb (Flashback log files)

**Practical:**

1. Table Level Flashback(Flashback Table)

[oracle@localhost ~]$ . oraenv

ORACLE_SID = [oracle] ? prod

The Oracle base has been set to /u01/app/oracle

[oracle@localhost ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 27 22:17:14 2025

Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
^[[6~

^ZORACLE instance started.

Total System Global Area 1107295376 bytes

Fixed Size		    8895632 bytes

Variable Size		  872415232 bytes

Database Buffers	  218103808 bytes

Redo Buffers		    7880704 bytes

Database mounted.

Database opened.

SQL> desc v$database;

 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 DBID						    NUMBER

 NAME						    VARCHAR2(9)

 CREATED					    DATE

 RESETLOGS_CHANGE#				    NUMBER

 RESETLOGS_TIME 				    DATE

 PRIOR_RESETLOGS_CHANGE#			    NUMBER

 PRIOR_RESETLOGS_TIME				    DATE
 LOG_MODE					    VARCHAR2(12)
 CHECKPOINT_CHANGE#				    NUMBER
 ARCHIVE_CHANGE#				    NUMBER
 CONTROLFILE_TYPE				    VARCHAR2(7)
 CONTROLFILE_CREATED				    DATE
 CONTROLFILE_SEQUENCE#				    NUMBER
 CONTROLFILE_CHANGE#				    NUMBER
 CONTROLFILE_TIME				    DATE
 OPEN_RESETLOGS 				    VARCHAR2(11)
 VERSION_TIME					    DATE
 OPEN_MODE					    VARCHAR2(20)
 PROTECTION_MODE				    VARCHAR2(20)
 PROTECTION_LEVEL				    VARCHAR2(20)
 REMOTE_ARCHIVE 				    VARCHAR2(8)
 ACTIVATION#					    NUMBER
 SWITCHOVER#					    NUMBER
 DATABASE_ROLE					    VARCHAR2(16)
 ARCHIVELOG_CHANGE#				    NUMBER
 ARCHIVELOG_COMPRESSION 			    VARCHAR2(8)
 SWITCHOVER_STATUS				    VARCHAR2(20)
 DATAGUARD_BROKER				    VARCHAR2(8)
 GUARD_STATUS					    VARCHAR2(7)
 SUPPLEMENTAL_LOG_DATA_MIN			    VARCHAR2(8)
 SUPPLEMENTAL_LOG_DATA_PK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_UI			    VARCHAR2(3)
 FORCE_LOGGING					    VARCHAR2(39)
 PLATFORM_ID					    NUMBER
 PLATFORM_NAME					    VARCHAR2(101)
 RECOVERY_TARGET_INCARNATION#			    NUMBER
 LAST_OPEN_INCARNATION# 			    NUMBER
 CURRENT_SCN					    NUMBER
 FLASHBACK_ON					    VARCHAR2(18)
 SUPPLEMENTAL_LOG_DATA_FK			    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_ALL			    VARCHAR2(3)
 DB_UNIQUE_NAME 				    VARCHAR2(30)
 STANDBY_BECAME_PRIMARY_SCN			    NUMBER
 FS_FAILOVER_MODE				    VARCHAR2(19)
 FS_FAILOVER_STATUS				    VARCHAR2(22)
 FS_FAILOVER_CURRENT_TARGET			    VARCHAR2(30)
 FS_FAILOVER_THRESHOLD				    NUMBER
 FS_FAILOVER_OBSERVER_PRESENT			    VARCHAR2(7)
 FS_FAILOVER_OBSERVER_HOST			    VARCHAR2(512)
 CONTROLFILE_CONVERTED				    VARCHAR2(3)
 PRIMARY_DB_UNIQUE_NAME 			    VARCHAR2(30)
 SUPPLEMENTAL_LOG_DATA_PL			    VARCHAR2(3)
 MIN_REQUIRED_CAPTURE_CHANGE#			    NUMBER
 CDB						    VARCHAR2(3)
 CON_ID 					    NUMBER
 PENDING_ROLE_CHANGE_TASKS			    VARCHAR2(512)
 CON_DBID					    NUMBER
 FORCE_FULL_DB_CACHING				    VARCHAR2(3)
 SUPPLEMENTAL_LOG_DATA_SR			    VARCHAR2(3)

SQL> select name, FLASHBACK_ON from v$database;

NAME	  FLASHBACK_ON
--------- ------------------
PROD	  NO

SQL> show parameter reco;

NAME				     TYPE	 VALUE
------------------------------------ ----------- ------------------------------
control_file_record_keep_time	     integer	 7
db_recovery_file_dest		     string	 /u01/app/oracle/fast_recovery_
						 area
db_recovery_file_dest_size	     big integer 8256M
db_unrecoverable_scn_tracking	     boolean	 TRUE
recovery_parallelism		     integer	 0
remote_recovery_file_dest	     string
SQL> shut immediate;
Database closed.
Database dismounted.
ORACLE instance shut down.
SQL> startup mount;
ORACLE instance started.

Total System Global Area 1107295376 bytes
Fixed Size		    8895632 bytes
Variable Size		  872415232 bytes
Database Buffers	  218103808 bytes
Redo Buffers		    7880704 bytes
Database mounted.
SQL> 
SQL> 
SQL> alter database flashback on;

Database altered.

SQL> 
SQL> 
SQL> alter database open;

Database altered.

SQL> select name,flashback_on from v$database;

NAME	  FLASHBACK_ON
--------- ------------------
PROD	  YES

SQL> conn scott/tiger

Connected.

SQL> 
SQL> set line 200 pages 200

SQL> select * from tab;

TNAME																 TABTYPE	CLUSTERID
-------------------------------------------------------------------------------------------------------------------------------- ------------- ----------
T1																 TABLE
DEPT																 TABLE
EMP																 TABLE
BONUS																 TABLE
SALGRADE															 TABLE

SQL> select * from t1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    2000
	 2 B		    3000
	 3 C		    4000
	 4 D		    3000
	 5 E		    4000

SQL> drop table t1;

Table dropped.

SQL> select * from t1;
select * from t1
              *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> desc t1;

ERROR:
ORA-04043: object t1 does not exist


SQL> show recyclebin;

ORIGINAL NAME	 RECYCLEBIN NAME		OBJECT TYPE  DROP TIME

---------------- ------------------------------ ------------ -------------------
T1		 BIN$Qie8PHETVjjgZQAAAAAAAQ==$0 TABLE	     2025-10-27:22:23:14

SQL> 

SQL> 

SQL> flashback table "BIN$Qie8PHETVjjgZQAAAAAAAQ==$0" to before drop;

Flashback complete.

SQL> select * from t1;

	ID NAME 	     SAL
---------- ---------- ----------
	 1 A		    2000
	 2 B		    3000
	 3 C		    4000
	 4 D		    3000
	 5 E		    4000

SQL> show user;

USER is "SCOTT"




=========================================================================

2. Database Level Flashback( Database Flashback):

SQL> conn / as sysdba

Connected.

SQL> show user;

USER is "SYS"

SQL> select current_scn from v$database;

CURRENT_SCN
-----------
    4807268

SQL> select count(*) from dba_users;

  COUNT(*)
----------
	47

SQL> create restore point mon_4807268;

Restore point created.

SQL> create user sha identified by sha;

User created.

SQL> select count(*) from dba_users;

  COUNT(*)
----------
	48

SQL> shut immediate;

Database closed.

Database dismounted.

ORACLE instance shut down.

SQL> 
SQL> 
SQL> startup mount;

ORACLE instance started.

Total System Global Area 1107295376 bytes
Fixed Size		    8895632 bytes
Variable Size		  872415232 bytes
Database Buffers	  218103808 bytes
Redo Buffers		    7880704 bytes
Database mounted.
SQL> 
SQL> 
SQL> desc v$restore_point;

 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 SCN															    NUMBER
 DATABASE_INCARNATION#													    NUMBER
 GUARANTEE_FLASHBACK_DATABASE												    VARCHAR2(3)
 STORAGE_SIZE														    NUMBER
 TIME															    TIMESTAMP(9)
 RESTORE_POINT_TIME													    TIMESTAMP(9)
 PRESERVED														    VARCHAR2(3)
 NAME															    VARCHAR2(128)
 PDB_RESTORE_POINT													    VARCHAR2(3)
 CLEAN_PDB_RESTORE_POINT												    VARCHAR2(3)
 PDB_INCARNATION#													    NUMBER
 REPLICATED														    VARCHAR2(3)
 CON_ID 														    NUMBER

SQL> 
SQL> 
SQL> col name for a50

SQL> select name,scn from v$restore_point;

NAME							  SCN
-------------------------------------------------- ----------
MON_4807268					      4807307

SQL> flashback database to restore point MON_4807268;

Flashback complete.

SQL>  
SQL> 
SQL> alter database open reset logs;

alter database open reset logs
                    *
ERROR at line 1:
ORA-02288: invalid OPEN mode


SQL> alter database open resetlogs;

Database altered.

SQL> select count(*) from dba_users;

  COUNT(*)
----------
	47

SQL> 


=======================================================


3. Transactional Level Flashback(Transaction Flashback) : 


SQL> conn scott/tiger
Connected.
SQL> show user
USER is "SCOTT"
SQL> 
SQL> 
SQL> select * from emp;

     EMPNO ENAME		JOB		 MGR HIREDATE	      SAL	COMM	 DEPTNO
---------- -------------------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1		CLERK		7902 17-DEC-80	     1000		     20
      7499 ALLEN		SALESMAN	7698 20-FEB-81	     1600	 300	     30
      7521 WARD 		SALESMAN	7698 22-FEB-81	     1250	 500	     30
      7566 JONES		MANAGER 	7839 02-APR-81	     2975		     20
      7654 MARTIN		SALESMAN	7698 28-SEP-81	     1250	1400	     30
      7698 BLAKE		MANAGER 	7839 01-MAY-81	     2850		     30
      7782 CLARK		MANAGER 	7839 09-JUN-81	     2450		     10
      7788 SCOTT		ANALYST 	7566 19-APR-87	     3000		     20
      7839 KING 		PRESIDENT	     17-NOV-81	     5000		     10
      7844 TURNER		SALESMAN	7698 08-SEP-81	     1500	   0	     30
      7876 ADAMS		CLERK		7788 23-MAY-87	     1100		     20
      7900 JAMES		CLERK		7698 03-DEC-81	      950		     30
      7902 FORD 		ANALYST 	7566 03-DEC-81	     3000		     20
      7934 MILLER		CLERK		7782 23-JAN-82	     1300		     10

14 rows selected.

SQL> select current timestamp from dual
  2  ;
select current timestamp from dual
       *
ERROR at line 1:
ORA-00936: missing expression


SQL> select current_timestamp from dual;

CURRENT_TIMESTAMP
---------------------------------------------------------------------------
27-OCT-25 10.42.34.022925 PM +05:30

SQL> update emp set sal=1000;

14 rows updated.

SQL> commit;

Commit complete.

SQL> select current_timestamp from dual;

CURRENT_TIMESTAMP
---------------------------------------------------------------------------
27-OCT-25 10.43.35.840459 PM +05:30

SQL> 
SQL> 
SQL> select * from emp;

     EMPNO ENAME		JOB		 MGR HIREDATE	      SAL	COMM	 DEPTNO
---------- -------------------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1		CLERK		7902 17-DEC-80	     1000		     20
      7499 ALLEN		SALESMAN	7698 20-FEB-81	     1000	 300	     30
      7521 WARD 		SALESMAN	7698 22-FEB-81	     1000	 500	     30
      7566 JONES		MANAGER 	7839 02-APR-81	     1000		     20
      7654 MARTIN		SALESMAN	7698 28-SEP-81	     1000	1400	     30
      7698 BLAKE		MANAGER 	7839 01-MAY-81	     1000		     30
      7782 CLARK		MANAGER 	7839 09-JUN-81	     1000		     10
      7788 SCOTT		ANALYST 	7566 19-APR-87	     1000		     20
      7839 KING 		PRESIDENT	     17-NOV-81	     1000		     10
      7844 TURNER		SALESMAN	7698 08-SEP-81	     1000	   0	     30
      7876 ADAMS		CLERK		7788 23-MAY-87	     1000		     20
      7900 JAMES		CLERK		7698 03-DEC-81	     1000		     30
      7902 FORD 		ANALYST 	7566 03-DEC-81	     1000		     20
      7934 MILLER		CLERK		7782 23-JAN-82	     1000		     10

14 rows selected.

SQL> select to_char(sysdate,'DD-mon-yyyy HH24:mi:ss') from dual;

TO_CHAR(SYSDATE,'DD-MON-YYYYH
-----------------------------
27-oct-2025 22:46:32

SQL> select * from emp as  OF TIMESTAMP TO_TIMESTAMP ('27-OCT-25 22:41:47','DD-MON-YY HH24:MI:SS');   

     EMPNO ENAME		JOB		 MGR HIREDATE	      SAL	COMM	 DEPTNO
---------- -------------------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1		CLERK		7902 17-DEC-80	     1000		     20
      7499 ALLEN		SALESMAN	7698 20-FEB-81	     1600	 300	     30
      7521 WARD 		SALESMAN	7698 22-FEB-81	     1250	 500	     30
      7566 JONES		MANAGER 	7839 02-APR-81	     2975		     20
      7654 MARTIN		SALESMAN	7698 28-SEP-81	     1250	1400	     30
      7698 BLAKE		MANAGER 	7839 01-MAY-81	     2850		     30
      7782 CLARK		MANAGER 	7839 09-JUN-81	     2450		     10
      7788 SCOTT		ANALYST 	7566 19-APR-87	     3000		     20
      7839 KING 		PRESIDENT	     17-NOV-81	     5000		     10
      7844 TURNER		SALESMAN	7698 08-SEP-81	     1500	   0	     30
      7876 ADAMS		CLERK		7788 23-MAY-87	     1100		     20
      7900 JAMES		CLERK		7698 03-DEC-81	      950		     30
      7902 FORD 		ANALYST 	7566 03-DEC-81	     3000		     20
      7934 MILLER		CLERK		7782 23-JAN-82	     1300		     10

14 rows selected.

SQL> create table emp_27_oct_25_8_12 as  select * from emp as  OF TIMESTAMP TO_TIMESTAMP('27-OCT-25 22:41:47','DD-MON-YY HH24:MI:SS');

Table created.

SQL> select * from emp_27_oct_25_8_12;

     EMPNO ENAME		JOB		 MGR HIREDATE	      SAL	COMM	 DEPTNO
---------- -------------------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH1		CLERK		7902 17-DEC-80	     1000		     20
      7499 ALLEN		SALESMAN	7698 20-FEB-81	     1600	 300	     30
      7521 WARD 		SALESMAN	7698 22-FEB-81	     1250	 500	     30
      7566 JONES		MANAGER 	7839 02-APR-81	     2975		     20
      7654 MARTIN		SALESMAN	7698 28-SEP-81	     1250	1400	     30
      7698 BLAKE		MANAGER 	7839 01-MAY-81	     2850		     30
      7782 CLARK		MANAGER 	7839 09-JUN-81	     2450		     10
      7788 SCOTT		ANALYST 	7566 19-APR-87	     3000		     20
      7839 KING 		PRESIDENT	     17-NOV-81	     5000		     10
      7844 TURNER		SALESMAN	7698 08-SEP-81	     1500	   0	     30
      7876 ADAMS		CLERK		7788 23-MAY-87	     1100		     20
      7900 JAMES		CLERK		7698 03-DEC-81	      950		     30
      7902 FORD 		ANALYST 	7566 03-DEC-81	     3000		     20
      7934 MILLER		CLERK		7782 23-JAN-82	     1300		     10

14 rows selected.






