#Locks

#created user 1 SHA_1 and SHA_2:

[oracle@vbox ~]$ . oraenv

ORACLE_SID = [oracle] ? prod

The Oracle base has been set to /u01/app/oracle

[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Aug 14 10:47:42 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup

ORACLE instance started.

Total System Global Area 1107295376 bytes
Fixed Size		    8895632 bytes
Variable Size		  788529152 bytes
Database Buffers	  301989888 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> @?/rdbms/admin/utlsampl.sql

Disconnected from Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Aug 14 10:48:56 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> select * from scott.emp
  2  ;


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800
	20

      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300
	30

      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7566 JONES      MANAGER	      7839 02-APR-81	   2975
	20

      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400
	30

      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450
	10

      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000
	20

      7839 KING       PRESIDENT 	   17-NOV-81	   5000
	10


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0
	30

      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100
	20

      7900 JAMES      CLERK	      7698 03-DEC-81	    950
	30


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM
---------- ---------- --------- ---------- --------- ---------- ----------
    DEPTNO
----------
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000
	20

      7934 MILLER     CLERK	      7782 23-JAN-82	   1300
	10


14 rows selected.

SQL> set line 200 pages 200

SQL> r

  1  select * from scott.emp
  2*

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> create user sha_10 identified by sha
  2  ;

create user sha_10 identified by sha
            *
ERROR at line 1:

ORA-01920: user name 'SHA_10' conflicts with another user or role name


SQL> create user sha_1 identified by sha;

User created.

SQL> grant create session to sha_1;

Grant succeeded.

SQL> grant select,update on scott.emp to sha_1;

Grant succeeded.

SQL> set line 200 pages 200

SQL> select * from scott.emp
  2  ;


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> show user

USER is "SYS"

SQL> create user sha_2 identified by sha;

User created.

SQL> grant create session to sha_2;

Grant succeeded.

SQL> grant select,update on scott.emp to sha_2
  2  ;

Grant succeeded.

SQL> desc v$session
 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 SADDR															    RAW(8)
 SID															    NUMBER
 SERIAL#														    NUMBER
 AUDSID 														    NUMBER
 PADDR															    RAW(8)
 USER#															    NUMBER
 USERNAME														    VARCHAR2(128)
 COMMAND														    NUMBER
 OWNERID														    NUMBER
 TADDR															    VARCHAR2(16)
 LOCKWAIT														    VARCHAR2(16)
 STATUS 														    VARCHAR2(8)
 SERVER 														    VARCHAR2(9)
 SCHEMA#														    NUMBER
 SCHEMANAME														    VARCHAR2(128)
 OSUSER 														    VARCHAR2(128)
 PROCESS														    VARCHAR2(24)
 MACHINE														    VARCHAR2(64)
 PORT															    NUMBER
 TERMINAL														    VARCHAR2(30)
 PROGRAM														    VARCHAR2(48)
 TYPE															    VARCHAR2(10)
 SQL_ADDRESS														    RAW(8)
 SQL_HASH_VALUE 													    NUMBER
 SQL_ID 														    VARCHAR2(13)
 SQL_CHILD_NUMBER													    NUMBER
 SQL_EXEC_START 													    DATE
 SQL_EXEC_ID														    NUMBER
 PREV_SQL_ADDR														    RAW(8)
 PREV_HASH_VALUE													    NUMBER
 PREV_SQL_ID														    VARCHAR2(13)
 PREV_CHILD_NUMBER													    NUMBER
 PREV_EXEC_START													    DATE
 PREV_EXEC_ID														    NUMBER
 PLSQL_ENTRY_OBJECT_ID													    NUMBER
 PLSQL_ENTRY_SUBPROGRAM_ID												    NUMBER
 PLSQL_OBJECT_ID													    NUMBER
 PLSQL_SUBPROGRAM_ID													    NUMBER
 MODULE 														    VARCHAR2(64)
 MODULE_HASH														    NUMBER
 ACTION 														    VARCHAR2(64)
 ACTION_HASH														    NUMBER
 CLIENT_INFO														    VARCHAR2(64)
 FIXED_TABLE_SEQUENCE													    NUMBER
 ROW_WAIT_OBJ#														    NUMBER
 ROW_WAIT_FILE# 													    NUMBER
 ROW_WAIT_BLOCK#													    NUMBER
 ROW_WAIT_ROW#														    NUMBER
 TOP_LEVEL_CALL#													    NUMBER
 LOGON_TIME														    DATE
 LAST_CALL_ET														    NUMBER
 PDML_ENABLED														    VARCHAR2(3)
 FAILOVER_TYPE														    VARCHAR2(13)
 FAILOVER_METHOD													    VARCHAR2(10)
 FAILED_OVER														    VARCHAR2(3)
 RESOURCE_CONSUMER_GROUP												    VARCHAR2(32)
 PDML_STATUS														    VARCHAR2(8)
 PDDL_STATUS														    VARCHAR2(8)
 PQ_STATUS														    VARCHAR2(8)
 CURRENT_QUEUE_DURATION 												    NUMBER
 CLIENT_IDENTIFIER													    VARCHAR2(64)
 BLOCKING_SESSION_STATUS												    VARCHAR2(11)
 BLOCKING_INSTANCE													    NUMBER
 BLOCKING_SESSION													    NUMBER
 FINAL_BLOCKING_SESSION_STATUS												    VARCHAR2(11)
 FINAL_BLOCKING_INSTANCE												    NUMBER
 FINAL_BLOCKING_SESSION 												    NUMBER
 SEQ#															    NUMBER
 EVENT# 														    NUMBER
 EVENT															    VARCHAR2(64)
 P1TEXT 														    VARCHAR2(64)
 P1															    NUMBER
 P1RAW															    RAW(8)
 P2TEXT 														    VARCHAR2(64)
 P2															    NUMBER
 P2RAW															    RAW(8)
 P3TEXT 														    VARCHAR2(64)
 P3															    NUMBER
 P3RAW															    RAW(8)
 WAIT_CLASS_ID														    NUMBER
 WAIT_CLASS#														    NUMBER
 WAIT_CLASS														    VARCHAR2(64)
 WAIT_TIME														    NUMBER
 SECONDS_IN_WAIT													    NUMBER
 STATE															    VARCHAR2(19)
 WAIT_TIME_MICRO													    NUMBER
 TIME_REMAINING_MICRO													    NUMBER
 TIME_SINCE_LAST_WAIT_MICRO												    NUMBER
 SERVICE_NAME														    VARCHAR2(64)
 SQL_TRACE														    VARCHAR2(8)
 SQL_TRACE_WAITS													    VARCHAR2(5)
 SQL_TRACE_BINDS													    VARCHAR2(5)
 SQL_TRACE_PLAN_STATS													    VARCHAR2(10)
 SESSION_EDITION_ID													    NUMBER
 CREATOR_ADDR														    RAW(8)
 CREATOR_SERIAL#													    NUMBER
 ECID															    VARCHAR2(64)
 SQL_TRANSLATION_PROFILE_ID												    NUMBER
 PGA_TUNABLE_MEM													    NUMBER
 SHARD_DDL_STATUS													    VARCHAR2(8)
 CON_ID 														    NUMBER
 EXTERNAL_NAME														    VARCHAR2(1024)
 PLSQL_DEBUGGER_CONNECTED												    VARCHAR2(5)

SQL> set line 200 pages 200

SQL> r

  1  grant select,update on scott.emp to sha_2
  2*

Grant succeeded.

SQL> desc v$session

 Name														   Null?    Type
 ----------------------------------------------------------------------------------------------------------------- -------- ----------------------------------------------------------------------------
 SADDR															    RAW(8)
 SID															    NUMBER
 SERIAL#														    NUMBER
 AUDSID 														    NUMBER
 PADDR															    RAW(8)
 USER#															    NUMBER
 USERNAME														    VARCHAR2(128)
 COMMAND														    NUMBER
 OWNERID														    NUMBER
 TADDR															    VARCHAR2(16)
 LOCKWAIT														    VARCHAR2(16)
 STATUS 														    VARCHAR2(8)
 SERVER 														    VARCHAR2(9)
 SCHEMA#														    NUMBER
 SCHEMANAME														    VARCHAR2(128)
 OSUSER 														    VARCHAR2(128)
 PROCESS														    VARCHAR2(24)
 MACHINE														    VARCHAR2(64)
 PORT															    NUMBER
 TERMINAL														    VARCHAR2(30)
 PROGRAM														    VARCHAR2(48)
 TYPE															    VARCHAR2(10)
 SQL_ADDRESS														    RAW(8)
 SQL_HASH_VALUE 													    NUMBER
 SQL_ID 														    VARCHAR2(13)
 SQL_CHILD_NUMBER													    NUMBER
 SQL_EXEC_START 													    DATE
 SQL_EXEC_ID														    NUMBER
 PREV_SQL_ADDR														    RAW(8)
 PREV_HASH_VALUE													    NUMBER
 PREV_SQL_ID														    VARCHAR2(13)
 PREV_CHILD_NUMBER													    NUMBER
 PREV_EXEC_START													    DATE
 PREV_EXEC_ID														    NUMBER
 PLSQL_ENTRY_OBJECT_ID													    NUMBER
 PLSQL_ENTRY_SUBPROGRAM_ID												    NUMBER
 PLSQL_OBJECT_ID													    NUMBER
 PLSQL_SUBPROGRAM_ID													    NUMBER
 MODULE 														    VARCHAR2(64)
 MODULE_HASH														    NUMBER
 ACTION 														    VARCHAR2(64)
 ACTION_HASH														    NUMBER
 CLIENT_INFO														    VARCHAR2(64)
 FIXED_TABLE_SEQUENCE													    NUMBER
 ROW_WAIT_OBJ#														    NUMBER
 ROW_WAIT_FILE# 													    NUMBER
 ROW_WAIT_BLOCK#													    NUMBER
 ROW_WAIT_ROW#														    NUMBER
 TOP_LEVEL_CALL#													    NUMBER
 LOGON_TIME														    DATE
 LAST_CALL_ET														    NUMBER
 PDML_ENABLED														    VARCHAR2(3)
 FAILOVER_TYPE														    VARCHAR2(13)
 FAILOVER_METHOD													    VARCHAR2(10)
 FAILED_OVER														    VARCHAR2(3)
 RESOURCE_CONSUMER_GROUP												    VARCHAR2(32)
 PDML_STATUS														    VARCHAR2(8)
 PDDL_STATUS														    VARCHAR2(8)
 PQ_STATUS														    VARCHAR2(8)
 CURRENT_QUEUE_DURATION 												    NUMBER
 CLIENT_IDENTIFIER													    VARCHAR2(64)
 BLOCKING_SESSION_STATUS												    VARCHAR2(11)
 BLOCKING_INSTANCE													    NUMBER
 BLOCKING_SESSION													    NUMBER
 FINAL_BLOCKING_SESSION_STATUS												    VARCHAR2(11)
 FINAL_BLOCKING_INSTANCE												    NUMBER
 FINAL_BLOCKING_SESSION 												    NUMBER
 SEQ#															    NUMBER
 EVENT# 														    NUMBER
 EVENT															    VARCHAR2(64)
 P1TEXT 														    VARCHAR2(64)
 P1															    NUMBER
 P1RAW															    RAW(8)
 P2TEXT 														    VARCHAR2(64)
 P2															    NUMBER
 P2RAW															    RAW(8)
 P3TEXT 														    VARCHAR2(64)
 P3															    NUMBER
 P3RAW															    RAW(8)
 WAIT_CLASS_ID														    NUMBER
 WAIT_CLASS#														    NUMBER
 WAIT_CLASS														    VARCHAR2(64)
 WAIT_TIME														    NUMBER
 SECONDS_IN_WAIT													    NUMBER
 STATE															    VARCHAR2(19)
 WAIT_TIME_MICRO													    NUMBER
 TIME_REMAINING_MICRO													    NUMBER
 TIME_SINCE_LAST_WAIT_MICRO												    NUMBER
 SERVICE_NAME														    VARCHAR2(64)
 SQL_TRACE														    VARCHAR2(8)
 SQL_TRACE_WAITS													    VARCHAR2(5)
 SQL_TRACE_BINDS													    VARCHAR2(5)
 SQL_TRACE_PLAN_STATS													    VARCHAR2(10)
 SESSION_EDITION_ID													    NUMBER
 CREATOR_ADDR														    RAW(8)
 CREATOR_SERIAL#													    NUMBER
 ECID															    VARCHAR2(64)
 SQL_TRANSLATION_PROFILE_ID												    NUMBER
 PGA_TUNABLE_MEM													    NUMBER
 SHARD_DDL_STATUS													    VARCHAR2(8)
 CON_ID 														    NUMBER
 EXTERNAL_NAME														    VARCHAR2(1024)
 PLSQL_DEBUGGER_CONNECTED												    VARCHAR2(5)

SQL> select SID,SERIAL#,USERNAME from v$session where username='SHA_1';

       SID    SERIAL# USERNAME
---------- ---------- --------------------------------------------------------------------------------------------------------------------------------
	72	52796 SHA_1

SQL> set line 100

SQL> r

  1* select SID,SERIAL#,USERNAME from v$session where username='SHA_1'

       SID    SERIAL#
---------- ----------
USERNAME
----------------------------------------------------------------------------------------------------
	72	52796
SHA_1


SQL> set line 150
SQL> r
  1* select SID,SERIAL#,USERNAME from v$session where username='SHA_1'

       SID    SERIAL# USERNAME
---------- ---------- --------------------------------------------------------------------------------------------------------------------------------
	72	52796 SHA_1

SQL> col username for a20

SQL> r

  1* select SID,SERIAL#,USERNAME from v$session where username='SHA_1'

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	72	52796 SHA_1

SQL> select SID,SERIAL#,USERNAME from v$session where username='SHA_2';

       SID    SERIAL# USERNAME
---------- ---------- --------------------
	89	32617 SHA_2

# User 1 updated the name SMITH to SMITH1 but not commited/roll back:

ORACLE_SID = [oracle] ? prod

The Oracle base has been set to /u01/app/oracle

[oracle@vbox ~]$ sqlplus sha_1/sha

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Aug 14 10:55:13 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:

Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production

Version 19.3.0.0.0

SQL> show user

USER is "SHA_1"

SQL> set line 200 pages 200

SQL> select* from scott.emp;


     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> update scott.emp set ename='SMITH1' where empno=7369;

1 row updated.

#User 2 updated the salary of SMITH but unable to do it as user 1 is not yet commited the query:

[oracle@vbox ~]$ . oraenv

ORACLE_SID = [oracle] ? prod

The Oracle base has been set to /u01/app/oracle

[oracle@vbox ~]$ sqlplus sha_2/sha

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Aug 14 11:03:46 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:

Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user

USER is "SHA_2"

SQL> set line 200 pages 200

SQL> select * from scott.emp;

     EMPNO ENAME      JOB	       MGR HIREDATE	    SAL       COMM     DEPTNO
---------- ---------- --------- ---------- --------- ---------- ---------- ----------
      7369 SMITH      CLERK	      7902 17-DEC-80	    800 		   20
      7499 ALLEN      SALESMAN	      7698 20-FEB-81	   1600        300	   30
      7521 WARD       SALESMAN	      7698 22-FEB-81	   1250        500	   30
      7566 JONES      MANAGER	      7839 02-APR-81	   2975 		   20
      7654 MARTIN     SALESMAN	      7698 28-SEP-81	   1250       1400	   30
      7698 BLAKE      MANAGER	      7839 01-MAY-81	   2850 		   30
      7782 CLARK      MANAGER	      7839 09-JUN-81	   2450 		   10
      7788 SCOTT      ANALYST	      7566 19-APR-87	   3000 		   20
      7839 KING       PRESIDENT 	   17-NOV-81	   5000 		   10
      7844 TURNER     SALESMAN	      7698 08-SEP-81	   1500 	 0	   30
      7876 ADAMS      CLERK	      7788 23-MAY-87	   1100 		   20
      7900 JAMES      CLERK	      7698 03-DEC-81	    950 		   30
      7902 FORD       ANALYST	      7566 03-DEC-81	   3000 		   20
      7934 MILLER     CLERK	      7782 23-JAN-82	   1300 		   10

14 rows selected.

SQL> update scott.emp set sal=1000 where empno=7369;




It is in still in waiting phase.

# User 2 is able to update the query as user 1 commited his query:

User 1 :

SQL> commit
  2  ;

Commit complete.


User 2 :

SQL> update scott.emp set sal=1000 where empno=7369;

1 row updated.

SQL> commit
  2  ;    

#Script for identifying the seesion id:

USer 1: SQL> update scott.emp set ename='SMITH2' where empno=7369;

1 row updated.

 Not commited

User 2:

SQL> update scott.emp set sal=2000 where empno=7369;



Script to identify the session id(sys user) 


SQL> col object_type for a20

SQL> r

  1  select c.owner,c.object_name,c.object_type,

  2  b.sid,b.serial#,b.status,b.osuser,b.machine

  3  from v$locked_object a, v$session b ,dba_objects c

  4* where b.sid=a.session_id and a.object_id=c.object_id

OWNER
--------------------------------------------------------------------------------------------------------------------------------
OBJECT_NAME															 OBJECT_TYPE
-------------------------------------------------------------------------------------------------------------------------------- --------------------
       SID    SERIAL# STATUS   OSUSER		    MACHINE
---------- ---------- -------- -------------------- --------------------
SCOTT
EMP																 TABLE
	89	32617 ACTIVE   oracle		    vbox

SCOTT
EMP																 TABLE
	72	52796 INACTIVE oracle		    vbox


SQL> col object_name for a20

SQL> r
  1  select c.owner,c.object_name,c.object_type,

  2  b.sid,b.serial#,b.status,b.osuser,b.machine

  3  from v$locked_object a, v$session b ,dba_objects c

  4* where b.sid=a.session_id and a.object_id=c.object_id


OWNER																 OBJECT_NAME
-------------------------------------------------------------------------------------------------------------------------------- --------------------
OBJECT_TYPE		    SID    SERIAL# STATUS   OSUSER		 MACHINE
-------------------- ---------- ---------- -------- -------------------- --------------------
SCOTT																 EMP
TABLE			     89      32617 ACTIVE   oracle		 vbox

SCOTT																 EMP
TABLE			     72      52796 INACTIVE oracle		 vbox


SQL> set line 100

SQL> r

  1  select c.owner,c.object_name,c.object_type,

  2  b.sid,b.serial#,b.status,b.osuser,b.machine

  3  from v$locked_object a, v$session b ,dba_objects c

  4* where b.sid=a.session_id and a.object_id=c.object_id


OWNER
----------------------------------------------------------------------------------------------------
OBJECT_NAME	     OBJECT_TYPE		 SID	SERIAL# STATUS	 OSUSER
-------------------- -------------------- ---------- ---------- -------- --------------------
MACHINE
--------------------
SCOTT
EMP		     TABLE			  89	  32617 ACTIVE	 oracle
vbox

SCOTT
EMP		     TABLE			  72	  52796 INACTIVE oracle
vbox


SQL> col owner for a20


SQL> r

  1  select c.owner,c.object_name,c.object_type,

  2  b.sid,b.serial#,b.status,b.osuser,b.machine

  3  from v$locked_object a, v$session b ,dba_objects c

  4* where b.sid=a.session_id and a.object_id=c.object_id


OWNER		     OBJECT_NAME	  OBJECT_TYPE		      SID    SERIAL# STATUS
-------------------- -------------------- -------------------- ---------- ---------- --------
OSUSER		     MACHINE
-------------------- --------------------
SCOTT		     EMP		  TABLE 		       89      32617 ACTIVE
oracle		     vbox

SCOTT		     EMP		  TABLE 		       72      52796 INACTIVE
oracle		     vbox


SQL> set line for 200

SP2-0268: linesize option not a valid number

SQL> set line 200

SQL> r

  1  select c.owner,c.object_name,c.object_type,

  2  b.sid,b.serial#,b.status,b.osuser,b.machine

  3  from v$locked_object a, v$session b ,dba_objects c

  4* where b.sid=a.session_id and a.object_id=c.object_id


OWNER		     OBJECT_NAME	  OBJECT_TYPE		      SID    SERIAL# STATUS   OSUSER		   MACHINE
-------------------- -------------------- -------------------- ---------- ---------- -------- -------------------- --------------------
SCOTT		     EMP		  TABLE 		       89      32617 ACTIVE   oracle		   vbox
SCOTT		     EMP		  TABLE 		       72      52796 INACTIVE oracle		   vbox

to kill the inactive member:

ALTER SYSTEM KILL SESSION 'SID,serial#';

SQL> alter system kill session '72,52796';

System altered.

#user 2 output:

SQL> update scott.emp set sal=2000 where empno=7369;

1 row updated.





## Suppose we want to enter a name having character length more than 10 character. Then we have to change the character length in scott.emp table.

SQL> desc scott.emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME						    VARCHAR2(10)
 JOB						    VARCHAR2(9)
 MGR						    NUMBER(4)
 HIREDATE					    DATE
 SAL						    NUMBER(7,2)
 COMM						    NUMBER(7,2)
 DEPTNO 					    NUMBER(2)

SQL> alter table scott.emp modify ename varchar2(20);

Table altered.

SQL> desc scott.emp
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 EMPNO					   NOT NULL NUMBER(4)
 ENAME						    VARCHAR2(20)
 JOB						    VARCHAR2(9)
 MGR						    NUMBER(4)
 HIREDATE					    DATE
 SAL						    NUMBER(7,2)
 COMM						    NUMBER(7,2)
 DEPTNO 					    NUMBER(2)

SQL> 






==============================================================================================================================================================================================================================================================================================================




# Latch

Locks: Applicable on data level(data files) or physical level.

Latch: Latch is applicable on memory level and oracle is taking care of this. It happens for microseconds.

Read Consistency: Suppose user 1 made changes in the salary of employee xyz(20,000) and not commit the query that time the previous salary value(10,000) is stored into the undo table and except user 1 all users are able to read the unchanged value i.e. 10000 through undo table. Only the user 1 who made the changes in the salary  and not committed will be able to read the modified value i.e. 20000.
So, in this way, read consistency is provided by undo table for rest of the users. 