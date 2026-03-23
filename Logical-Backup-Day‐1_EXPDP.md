### Logical Backup: backup of data in the form of SQL/statements, not actual datafiles.

### How it Works

Data is extracted from database objects

Stored as:

Dump files (.dmp)

Can be restored using import utilities

Tools Used

1. Export (exp) – old utility

2. Data Pump (expdp) – modern and faster --- Export data pump----Backup

3. Import DataPump(IMPDP)---restore

We can take backup of following:

1. Full Backup

2. Tablespace Backup

3. Schema Backup

4. Table Backup

5. Specific ROW

6. Specific Department

We can take backup with the help of :

1. SCN Number

2. Network link(db link)

3. Timestamp

Steps to take backup:

1. Create a physical Directory

**`root: mkdir -p /u02/expdp_bkp`**

a. Give Ownership and permission:

**`chown oracle:oinstall /u02`**

**`chmod -R 775 /u02`**

2. Create Logical directory:

**`SQL> create directory directory name as '/u02/expdp_bkp';`**

**`SQL> create or replace directory directory name as'/u02/expdp_bkp';`**

**`SQL > create directory sha as '/u02/expdp';`**

Give permissions to this : 

**`SQL > grant read , write on directory sha to system/public/specific user/scott`**

Here, public user, scott user or hr user will not take full backup until and unless we grant permissions to them.

3. Take Backup : 

**`$ . oraenv`**

**`$ prod`**

**`expdp user/password directory=directory name dumpfile=dumpfile name.dmp(full_prod.dmp) logfile=full_prod.log full=y or tablespaces=users or table=scott.emp schemas=HR`**

To know different parameters:

**`$expdp help=y`**

**`$impdp help=y`**

backup stores in dumpfile and in physical directory /u02/expdp_bkp.

Use of Dumpfile:

A dump file is the actual backup file created during logical backup.

It contains:
Table data
Indexes
Procedures, functions
Users, roles (metadata)

📌 In short:
➡️ This file is used to restore or import the database

✔️ Without the dump file, you cannot recover data

2. Log File (.log) – 

👉 A log file is a report of the backup process

It contains:
Status (success or failure)
Exported objects details
Errors and warnings
Number of records processed

📌 In short:
➡️ This file is used for monitoring and troubleshooting

✔️ It helps DBA understand what happened during backup

Scenario: While taking logical backup , if the load on databases increases and suddenly, it is requested to stop taking the backup. Then, there is a view to know the jobname and with the help of that job name we can stop taking the backup and restart the backup where it was stopped previously.

**`View: dba_datapumps_jobs`**

To know the directories:

**`View : dba_directories`**

The user who is having access of taking logical backup is able to take the backup. For that we have to grant the user with the help of following.

**`grant datapump_exp_database to abc;`**

**`grant datapump_imp_database to abc;`**



 








# Terminal 1:


[oracle@vbox ~]$ cat /etc/oratab
#



# This file is used by ORACLE utilities.  It is created by root.sh
# and updated by either Database Configuration Assistant while creating
# a database or ASM Configuration Assistant while creating ASM instance.

# A colon, ':', is used as the field terminator.  A new line terminates
# the entry.  Lines beginning with a pound sign, '#', are comments.
#
# Entries are of the form:
#   $ORACLE_SID:$ORACLE_HOME:<N|Y>:
#
# The first and second fields are the system identifier and home
# directory of the database respectively.  The third field indicates
# to the dbstart utility that the database should , "Y", or should not,
# "N", be brought up at system boot time.
#
# Multiple entries with the same $ORACLE_SID are not allowed.
#
#
prod:/u01/app/oracle/product/19.0.0/dbhome_1:N
orcl:/u01/app/oracle/product/19.0.0/dbhome_1:N
[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Thu Sep 18 21:56:36 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Connected to an idle instance.

SQL> startup
ORACLE instance started.

Total System Global Area 1107295376 bytes
Fixed Size		    8895632 bytes
Variable Size		  805306368 bytes
Database Buffers	  285212672 bytes
Redo Buffers		    7880704 bytes
Database mounted.
Database opened.
SQL> create directory sha as '/u02/expdp_bkp';

Directory created.

SQL> grant read,write on directory sha to system;

Grant succeeded.

SQL> !expdp help=y

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:05:19 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.


The Data Pump export utility provides a mechanism for transferring data objects
between Oracle databases. The utility is invoked with the following command:

   Example: expdp scott/tiger DIRECTORY=dmpdir DUMPFILE=scott.dmp

You can control how Export runs by entering the 'expdp' command followed
by various parameters. To specify parameters, you use keywords:

   Format:  expdp KEYWORD=value or KEYWORD=(value1,value2,...,valueN)
   Example: expdp scott/tiger DUMPFILE=scott.dmp DIRECTORY=dmpdir SCHEMAS=scott
               or TABLES=(T1:P1,T1:P2), if T1 is partitioned table

USERID must be the first parameter on the command line.

------------------------------------------------------------------------------

The available keywords and their descriptions follow. Default values are listed within square brackets.

ABORT_STEP
Stop the job after it is initialized or at the indicated object.
Valid values are -1 or N where N is zero or greater.
N corresponds to the object's process order number in the master table.

ACCESS_METHOD
Instructs Export to use a particular method to unload data.
Valid keyword values are: [AUTOMATIC], DIRECT_PATH and EXTERNAL_TABLE.

ATTACH
Attach to an existing job.
For example, ATTACH=job_name.

CLUSTER
Utilize cluster resources and distribute workers across the Oracle RAC [YES].

COMPRESSION
Reduce the size of a dump file.
Valid keyword values are: ALL, DATA_ONLY, [METADATA_ONLY] and NONE.

COMPRESSION_ALGORITHM
Specify the compression algorithm that should be used.
Valid keyword values are: [BASIC], LOW, MEDIUM and HIGH.

CONTENT
Specifies data to unload.
Valid keyword values are: [ALL], DATA_ONLY and METADATA_ONLY.

DATA_OPTIONS
Data layer option flags.
Valid keyword values are: GROUP_PARTITION_TABLE_DATA, VERIFY_STREAM_FORMAT and XML_CLOBS.

DIRECTORY
Directory object to be used for dump and log files.

DUMPFILE
Specify list of destination dump file names [expdat.dmp].
For example, DUMPFILE=scott1.dmp, scott2.dmp, dmpdir:scott3.dmp.

ENCRYPTION
Encrypt part or all of a dump file.
Valid keyword values are: ALL, DATA_ONLY, ENCRYPTED_COLUMNS_ONLY, METADATA_ONLY and NONE.

ENCRYPTION_ALGORITHM
Specify how encryption should be done.
Valid keyword values are: [AES128], AES192 and AES256.

ENCRYPTION_MODE
Method of generating encryption key.
Valid keyword values are: DUAL, PASSWORD and [TRANSPARENT].

ENCRYPTION_PASSWORD
Password key for creating encrypted data within a dump file.

ENCRYPTION_PWD_PROMPT
Specifies whether to prompt for the encryption password [NO].
Terminal echo will be suppressed while standard input is read.

ESTIMATE
Calculate job estimates.
Valid keyword values are: [BLOCKS] and STATISTICS.

ESTIMATE_ONLY
Calculate job estimates without performing the export [NO].

EXCLUDE
Exclude specific object types.
For example, EXCLUDE=SCHEMA:"='HR'".

FILESIZE
Specify the size of each dump file in units of bytes.

FLASHBACK_SCN
SCN used to reset session snapshot.

FLASHBACK_TIME
Time used to find the closest corresponding SCN value.

FULL
Export entire database [NO].

HELP
Display Help messages [NO].

INCLUDE
Include specific object types.
For example, INCLUDE=TABLE_DATA.

JOB_NAME
Name of export job to create.

KEEP_MASTER
Retain the master table after an export job that completes successfully [NO].

LOGFILE
Specify log file name [export.log].

LOGTIME
Specifies that messages displayed during export operations be timestamped.
Valid keyword values are: ALL, [NONE], LOGFILE and STATUS.

METRICS
Report additional job information to the export log file [NO].

NETWORK_LINK
Name of remote database link to the source system.

NOLOGFILE
Do not write log file [NO].

PARALLEL
Change the number of active workers for current job.

PARFILE
Specify parameter file name.

QUERY
Predicate clause used to export a subset of a table.
For example, QUERY=employees:"WHERE department_id > 10".

REMAP_DATA
Specify a data conversion function.
For example, REMAP_DATA=EMP.EMPNO:REMAPPKG.EMPNO.

REUSE_DUMPFILES
Overwrite destination dump file if it exists [NO].

SAMPLE
Percentage of data to be exported. 

SCHEMAS
List of schemas to export [login schema].

SERVICE_NAME
Name of an active Service and associated resource group to constrain Oracle RAC resources.

SOURCE_EDITION
Edition to be used for extracting metadata.

STATUS
Frequency (secs) job status is to be monitored where
the default [0] will show new status when available.

TABLES
Identifies a list of tables to export.
For example, TABLES=HR.EMPLOYEES,SH.SALES:SALES_1995.

TABLESPACES
Identifies a list of tablespaces to export.

TRANSPORTABLE
Specify whether transportable method can be used.
Valid keyword values are: ALWAYS and [NEVER].

TRANSPORT_FULL_CHECK
Verify storage segments of all tables [NO].

TRANSPORT_TABLESPACES
List of tablespaces from which metadata will be unloaded.

VERSION
Version of objects to export.
Valid keyword values are: [COMPATIBLE], LATEST or any valid database version.

VIEWS_AS_TABLES
Identifies one or more views to be exported as tables.
For example, VIEWS_AS_TABLES=HR.EMP_DETAILS_VIEW.

------------------------------------------------------------------------------

The following commands are valid while in interactive mode.
Note: abbreviations are allowed.

ADD_FILE
Add dumpfile to dumpfile set.

CONTINUE_CLIENT
Return to logging mode. Job will be restarted if idle.

EXIT_CLIENT
Quit client session and leave job running.

FILESIZE
Default filesize (bytes) for subsequent ADD_FILE commands.

HELP
Summarize interactive commands.

KILL_JOB
Detach and delete job.

PARALLEL
Change the number of active workers for current job.

REUSE_DUMPFILES
Overwrite destination dump file if it exists [NO]. 

START_JOB
Start or resume current job.
Valid keyword values are: SKIP_CURRENT.

STATUS
Frequency (secs) job status is to be monitored where
the default [0] will show new status when available.

STOP_JOB
Orderly shutdown of job execution and exits the client.
Valid keyword values are: IMMEDIATE.

STOP_WORKER
Stops a hung or stuck worker.

TRACE
Set trace/debug flags for the current job.


SQL> desc dba_datapump_jobs;
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 OWNER_NAME					    VARCHAR2(128)
 JOB_NAME					    VARCHAR2(128)
 OPERATION					    VARCHAR2(128)
 JOB_MODE					    VARCHAR2(128)
 STATE						    VARCHAR2(128)
 DEGREE 					    NUMBER
 ATTACHED_SESSIONS				    NUMBER
 DATAPUMP_SESSIONS				    NUMBER

SQL> col OWNER_NAME for a20
SQL> col JOB_NAME for a20
SQL> col OPERATION for a20
SQL> col JOB_MODE for a20
SQL> col STATE for a20
SQL> select OWNER_NAME,JOB_NAME,OPERATION,JOB_MODE,STATE from dba_datapump_jobs;

no rows selected

SQL> /

no rows selected

SQL> /

no rows selected

SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION
-------------------- -------------------- --------------------
JOB_MODE	     STATE
-------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT
FULL		     EXECUTING


SQL> set line 200 pages 200
SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION	       JOB_MODE 	    STATE
-------------------- -------------------- -------------------- -------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT	       FULL		    EXECUTING

SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION	       JOB_MODE 	    STATE
-------------------- -------------------- -------------------- -------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT	       FULL		    STOP PENDING

SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION	       JOB_MODE 	    STATE
-------------------- -------------------- -------------------- -------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT	       FULL		    IDLING

SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION	       JOB_MODE 	    STATE
-------------------- -------------------- -------------------- -------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT	       FULL		    EXECUTING

SQL> /

OWNER_NAME	     JOB_NAME		  OPERATION	       JOB_MODE 	    STATE
-------------------- -------------------- -------------------- -------------------- --------------------
SYSTEM		     SYS_EXPORT_FULL_01   EXPORT	       FULL		    EXECUTING

SQL> /

no rows selected

SQL> 




#Terminal 2:

A. Make a directory(/u02)in root folder as only sys users can make the changes in original file not other users
[oracle@vbox ~]$ su root
Password: 
ABRT has detected 55 problem(s). For more info run: abrt-cli list --since 1752043997
[root@vbox oracle]# cd /
[root@vbox /]# pwd
/
[root@vbox /]# ll
total 36
lrwxrwxrwx.   1 root   root         7 Jul  9 11:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Jul  9 12:04 boot
drwxr-xr-x.  20 root   root      3360 Sep 18 21:54 dev
drwxr-xr-x. 178 root   root     12288 Sep 18 21:54 etc
drwxr-xr-x.   4 root   root        36 Jul  9 12:10 home
lrwxrwxrwx.   1 root   root         7 Jul  9 11:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Jul  9 11:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        26 Jul  9 12:06 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Jul  9 12:23 opt
dr-xr-xr-x. 315 root   root         0 Sep 18 21:54 proc
dr-xr-x---.  17 root   root      4096 Sep 18 21:57 root
drwxr-xr-x.  56 root   root      1640 Sep 18 21:56 run
lrwxrwxrwx.   1 root   root         8 Jul  9 11:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Sep 18 21:54 sys
drwxrwxrwt.  19 root   root      4096 Sep 18 21:57 tmp
drwxrwxr-x.   4 oracle oinstall    28 Jul 23 10:26 u01
drwxr-xr-x.  13 root   root      4096 Jul  9 11:41 usr
drwxr-xr-x.  24 root   root      4096 Jul  9 11:59 var
[root@vbox /]# mkdir -p /u02/expdp_bkp
[root@vbox /]# chown -R oracle:oinstall /u02
[root@vbox /]# chmod -R 775 /u02
[root@vbox /]# su oracle
[oracle@vbox /]$ ll
total 36
lrwxrwxrwx.   1 root   root         7 Jul  9 11:41 bin -> usr/bin
dr-xr-xr-x.   5 root   root      4096 Jul  9 12:04 boot
drwxr-xr-x.  20 root   root      3360 Sep 18 21:54 dev
drwxr-xr-x. 178 root   root     12288 Sep 18 21:54 etc
drwxr-xr-x.   4 root   root        36 Jul  9 12:10 home
lrwxrwxrwx.   1 root   root         7 Jul  9 11:41 lib -> usr/lib
lrwxrwxrwx.   1 root   root         9 Jul  9 11:41 lib64 -> usr/lib64
drwxr-xr-x.   3 root   root        26 Jul  9 12:06 media
drwxr-xr-x.   2 root   root         6 Apr 11  2018 mnt
drwxr-xr-x.   5 root   root        65 Jul  9 12:23 opt
dr-xr-xr-x. 320 root   root         0 Sep 18 21:54 proc
dr-xr-x---.  17 root   root      4096 Sep 18 21:57 root
drwxr-xr-x.  56 root   root      1640 Sep 18 21:56 run
lrwxrwxrwx.   1 root   root         8 Jul  9 11:41 sbin -> usr/sbin
drwxr-xr-x.   2 root   root         6 Apr 11  2018 srv
dr-xr-xr-x.  13 root   root         0 Sep 18 21:54 sys
drwxrwxrwt.  18 root   root      4096 Sep 18 21:57 tmp
drwxrwxr-x.   4 oracle oinstall    28 Jul 23 10:26 u01
drwxrwxr-x.   3 oracle oinstall    23 Sep 18 21:58 u02
drwxr-xr-x.  13 root   root      4096 Jul  9 11:41 usr
drwxr-xr-x.  24 root   root      4096 Jul  9 11:59 var
[oracle@vbox /]$ cd u02
[oracle@vbox u02]$ ll
total 0
drwxrwxr-x. 2 oracle oinstall 6 Sep 18 21:58 expdp_bkp
[oracle@vbox u02]$ cd expdp_bkp
[oracle@vbox expdp_bkp]$ ll
total 0
[oracle@vbox expdp_bkp]$ pwd
/u02/expdp_bkp
[oracle@vbox expdp_bkp]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle


B. Full Backup:

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=full_prod.dmp logfile=full_prod.log full=y

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:04:39 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_FULL_01":  system/******** directory=sha dumpfile=full_prod.dmp logfile=full_prod.log full=y 
Processing object type DATABASE_EXPORT/EARLY_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type DATABASE_EXPORT/STATISTICS/MARKER
Processing object type DATABASE_EXPORT/PRE_SYSTEM_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/PRE_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/TABLESPACE
Processing object type DATABASE_EXPORT/PROFILE
Processing object type DATABASE_EXPORT/SCHEMA/USER
Processing object type DATABASE_EXPORT/ROLE
Processing object type DATABASE_EXPORT/RADM_FPTM
Processing object type DATABASE_EXPORT/GRANT/SYSTEM_GRANT/PROC_SYSTEM_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/GRANT/SYSTEM_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/ROLE_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/DEFAULT_ROLE
Processing object type DATABASE_EXPORT/SCHEMA/ON_USER_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/TABLESPACE_QUOTA
Processing object type DATABASE_EXPORT/RESOURCE_COST
Processing object type DATABASE_EXPORT/TRUSTED_DB_LINK
Processing object type DATABASE_EXPORT/SCHEMA/SEQUENCE/SEQUENCE
Processing object type DATABASE_EXPORT/DIRECTORY/DIRECTORY
Processing object type DATABASE_EXPORT/DIRECTORY/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/PRE_SYSTEM_ACTIONS/PROCACT_SYSTEM
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/PROCOBJ
Processing object type DATABASE_EXPORT/SYSTEM_PROCOBJACT/POST_SYSTEM_ACTIONS/PROCACT_SYSTEM
Processing object type DATABASE_EXPORT/SCHEMA/PROCACT_SCHEMA
Processing object type DATABASE_EXPORT/EARLY_OPTIONS/VIEWS_AS_TABLES/TABLE
Processing object type DATABASE_EXPORT/EARLY_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/TABLE
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/VIEWS_AS_TABLES/TABLE
Processing object type DATABASE_EXPORT/NORMAL_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TABLE
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/COMMENT
Processing object type DATABASE_EXPORT/SCHEMA/PROCEDURE/PROCEDURE
Processing object type DATABASE_EXPORT/SCHEMA/PROCEDURE/ALTER_PROCEDURE
Processing object type DATABASE_EXPORT/SCHEMA/VIEW/VIEW
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/INDEX/INDEX
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/CONSTRAINT/CONSTRAINT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/CONSTRAINT/REF_CONSTRAINT
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TRIGGER
Processing object type DATABASE_EXPORT/FINAL_POST_INSTANCE_IMPCALLOUT/MARKER
Processing object type DATABASE_EXPORT/AUDIT_UNIFIED/AUDIT_POLICY_ENABLE
Processing object type DATABASE_EXPORT/POST_SYSTEM_IMPCALLOUT/MARKER
. . exported "SYS"."KU$_USER_MAPPING_VIEW"               6.179 KB      45 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P181"           132.2 KB     170 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P481"           52.85 KB       5 rows
. . exported "SYSTEM"."REDO_DB"                          25.59 KB       1 rows
. . exported "WMSYS"."WM$WORKSPACES_TABLE$"              12.10 KB       1 rows
. . exported "WMSYS"."WM$HINT_TABLE$"                    9.984 KB      97 rows
. . exported "LBACSYS"."OLS$INSTALLATIONS"               6.960 KB       2 rows
. . exported "WMSYS"."WM$WORKSPACE_PRIV_TABLE$"          7.078 KB      11 rows
. . exported "SYS"."DAM_CONFIG_PARAM$"                   6.531 KB      14 rows
. . exported "SYS"."TSDP_SUBPOL$"                        6.328 KB       1 rows
. . exported "WMSYS"."WM$NEXTVER_TABLE$"                 6.375 KB       1 rows
. . exported "LBACSYS"."OLS$PROPS"                       6.234 KB       5 rows
. . exported "WMSYS"."WM$ENV_VARS$"                      6.015 KB       3 rows
. . exported "SYS"."TSDP_PARAMETER$"                     5.953 KB       1 rows
. . exported "SYS"."TSDP_POLICY$"                        5.921 KB       1 rows
. . exported "WMSYS"."WM$VERSION_HIERARCHY_TABLE$"       5.984 KB       1 rows
. . exported "WMSYS"."WM$EVENTS_INFO$"                   5.812 KB      12 rows
. . exported "LBACSYS"."OLS$AUDIT_ACTIONS"               5.757 KB       8 rows
. . exported "LBACSYS"."OLS$DIP_EVENTS"                  5.539 KB       2 rows
. . exported "AUDSYS"."AUD$UNIFIED":"AUD_UNIFIED_P0"         0 KB       0 rows
. . exported "AUDSYS"."AUD$UNIFIED":"SYS_P646"           51.87 KB       2 rows
. . exported "LBACSYS"."OLS$AUDIT"                           0 KB       0 rows
. . exported "LBACSYS"."OLS$COMPARTMENTS"                    0 KB       0 rows
. . exported "LBACSYS"."OLS$DIP_DEBUG"                       0 KB       0 rows
. . exported "LBACSYS"."OLS$GROUPS"                          0 KB       0 rows
. . exported "LBACSYS"."OLS$LAB"                             0 KB       0 rows
. . exported "LBACSYS"."OLS$LEVELS"                          0 KB       0 rows
. . exported "LBACSYS"."OLS$POL"                             0 KB       0 rows
. . exported "LBACSYS"."OLS$POLICY_ADMIN"                    0 KB       0 rows
. . exported "LBACSYS"."OLS$POLS"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$POLT"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$PROFILE"                         0 KB       0 rows
. . exported "LBACSYS"."OLS$PROFILES"                        0 KB       0 rows
. . exported "LBACSYS"."OLS$PROG"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$SESSINFO"                        0 KB       0 rows
. . exported "LBACSYS"."OLS$USER"                            0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_COMPARTMENTS"               0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_GROUPS"                     0 KB       0 rows
. . exported "LBACSYS"."OLS$USER_LEVELS"                     0 KB       0 rows
. . exported "SYS"."AUD$"                                    0 KB       0 rows
. . exported "SYS"."DAM_CLEANUP_EVENTS$"                     0 KB       0 rows
. . exported "SYS"."DAM_CLEANUP_JOBS$"                       0 KB       0 rows
. . exported "SYS"."TSDP_ASSOCIATION$"                       0 KB       0 rows
. . exported "SYS"."TSDP_CONDITION$"                         0 KB       0 rows
. . exported "SYS"."TSDP_FEATURE_POLICY$"                    0 KB       0 rows
. . exported "SYS"."TSDP_PROTECTION$"                        0 KB       0 rows
. . exported "SYS"."TSDP_SENSITIVE_DATA$"                    0 KB       0 rows
. . exported "SYS"."TSDP_SENSITIVE_TYPE$"                    0 KB       0 rows
. . exported "SYS"."TSDP_SOURCE$"                            0 KB       0 rows
. . exported "SYSTEM"."REDO_LOG"                             0 KB       0 rows
. . exported "WMSYS"."WM$BATCH_COMPRESSIBLE_TABLES$"         0 KB       0 rows
. . exported "WMSYS"."WM$CONSTRAINTS_TABLE$"                 0 KB       0 rows
. . exported "WMSYS"."WM$CONS_COLUMNS$"                      0 KB       0 rows
. . exported "WMSYS"."WM$LOCKROWS_INFO$"                     0 KB       0 rows
. . exported "WMSYS"."WM$MODIFIED_TABLES$"                   0 KB       0 rows
. . exported "WMSYS"."WM$MP_GRAPH_WORKSPACES_TABLE$"         0 KB       0 rows
. . exported "WMSYS"."WM$MP_PARENT_WORKSPACES_TABLE$"        0 KB       0 rows
. . exported "WMSYS"."WM$NESTED_COLUMNS_TABLE$"              0 KB       0 rows
. . exported "WMSYS"."WM$RESOLVE_WORKSPACES_TABLE$"          0 KB       0 rows
. . exported "WMSYS"."WM$RIC_LOCKING_TABLE$"                 0 KB       0 rows
. . exported "WMSYS"."WM$RIC_TABLE$"                         0 KB       0 rows
. . exported "WMSYS"."WM$RIC_TRIGGERS_TABLE$"                0 KB       0 rows
. . exported "WMSYS"."WM$UDTRIG_DISPATCH_PROCS$"             0 KB       0 rows
. . exported "WMSYS"."WM$UDTRIG_INFO$"                       0 KB       0 rows
. . exported "WMSYS"."WM$VERSION_TABLE$"                     0 KB       0 rows
. . exported "WMSYS"."WM$VT_ERRORS_TABLE$"                   0 KB       0 rows
. . exported "WMSYS"."WM$WORKSPACE_SAVEPOINTS_TABLE$"        0 KB       0 rows
. . exported "MDSYS"."RDF_PARAM$"                        6.515 KB       3 rows
. . exported "SYS"."AUDTAB$TBS$FOR_EXPORT"               5.953 KB       2 rows
. . exported "SYS"."DBA_SENSITIVE_DATA"                      0 KB       0 rows
. . exported "SYS"."DBA_TSDP_POLICY_PROTECTION"              0 KB       0 rows
. . exported "SYS"."FGA_LOG$FOR_EXPORT"                      0 KB       0 rows
. . exported "SYS"."NACL$_ACE_EXP"                           0 KB       0 rows
. . exported "SYS"."NACL$_HOST_EXP"                      6.976 KB       2 rows
. . exported "SYS"."NACL$_WALLET_EXP"                        0 KB       0 rows
. . exported "SYS"."SQL$TEXT_DATAPUMP"                   42.03 KB      22 rows
. . exported "SYS"."SQL$_DATAPUMP"                       7.187 KB      22 rows
. . exported "SYS"."SQLOBJ$AUXDATA_DATAPUMP"             35.86 KB      29 rows
. . exported "SYS"."SQLOBJ$DATA_DATAPUMP"                    0 KB       0 rows
. . exported "SYS"."SQLOBJ$PLAN_DATAPUMP"                334.4 KB     511 rows
. . exported "SYS"."SQLOBJ$_DATAPUMP"                    10.39 KB      29 rows
. . exported "SYSTEM"."SCHEDULER_JOB_ARGS"                   0 KB       0 rows
. . exported "SYSTEM"."SCHEDULER_PROGRAM_ARGS"               0 KB       0 rows
. . exported "WMSYS"."WM$EXP_MAP"                        7.718 KB       3 rows
. . exported "WMSYS"."WM$METADATA_MAP"                       0 KB       0 rows
. . exported "HR"."EMPLOYEES"                            17.08 KB     107 rows
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "HR"."LOCATIONS"                            8.437 KB      23 rows
. . exported "HR"."JOB_HISTORY"                          7.195 KB      10 rows
. . exported "HR"."JOBS"                                 7.109 KB      19 rows
. . exported "HR"."DEPARTMENTS"                          7.148 KB      28 rows
. . exported "HR"."COUNTRIES"                            6.367 KB      25 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "HR"."REGIONS"                              5.546 KB       4 rows
. . exported "NISHAM"."T1"                               5.093 KB       1 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_FULL_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_FULL_01 is:
  /u02/expdp_bkp/full_prod.dmp
Job "SYSTEM"."SYS_EXPORT_FULL_01" successfully completed at Thu Sep 18 22:07:25 2025 elapsed 0 00:02:43

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=full_prod.dmp logfile=full_prod.log full=y

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:09:36 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
ORA-39001: invalid argument value
ORA-39000: bad dump file specification
ORA-31641: unable to create dump file "/u02/expdp_bkp/full_prod.dmp"
ORA-27038: created file already exists
Additional information: 1

C. Full backup aborted(ctl+C):

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=full1_prod.dmp logfile=full_prod.log full=y

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:12:27 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_FULL_01":  system/******** directory=sha dumpfile=full1_prod.dmp logfile=full_prod.log full=y 
Processing object type DATABASE_EXPORT/EARLY_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/TABLE_DATA
Processing object type DATABASE_EXPORT/NORMAL_OPTIONS/VIEWS_AS_TABLES/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/TABLE_DATA
Processing object type DATABASE_EXPORT/SCHEMA/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
^C
Export> stop
Are you sure you wish to stop this job ([yes]/no): yes

[oracle@vbox expdp_bkp]$ expdp attach=SYS_EXPORT_FULL_01

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:14:37 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Username: system
Password: 

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production

Job: SYS_EXPORT_FULL_01
  Owner: SYSTEM                         
  Operation: EXPORT                         
  Creator Privs: TRUE                           
  GUID: 3F1709E26A6E13E9E0659DB1F503C97D
  Start Time: Thursday, 18 September, 2025 22:14:49
  Mode: FULL                           
  Instance: prod
  Max Parallelism: 1
  Timezone: +00:00
  Timezone version: 32
  Endianness: LITTLE
  NLS character set: AL32UTF8
  NLS NCHAR character set: AL16UTF16
  EXPORT Job Parameters:
  Parameter Name      Parameter Value:
     CLIENT_COMMAND        system/******** directory=sha dumpfile=full1_prod.dmp logfile=full_prod.log full=y 
     TRACE                 0
  State: IDLING                         
  Bytes Processed: 0
  Current Parallelism: 1
  Job Error Count: 0
  Job heartbeat: 12
  Dump File: /u02/expdp_bkp/full1_prod.dmp
    bytes written: 122,880
  
Worker 1 Status:
  Instance ID: 1
  Instance name: prod
  Host name: vbox
  Object start time: Thursday, 18 September, 2025 22:13:15
  Object status at: Thursday, 18 September, 2025 22:13:34
  Process Name: DW00
  State: UNDEFINED  
                    
D. To resume the full database backup process:

Export> expdp system/oracle attach='SYS_EXPORT_FULL_01'
LRM-00108: invalid positional parameter value 'system/oracle'

Export> start

Export> exit

E. Tables backup:

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=emp_scott__prod.dmp tables=scott.emp

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:26:19 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_TABLE_01":  system/******** directory=sha dumpfile=emp_scott__prod.dmp tables=scott.emp 
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
Master table "SYSTEM"."SYS_EXPORT_TABLE_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_TABLE_01 is:
  /u02/expdp_bkp/emp_scott__prod.dmp
Job "SYSTEM"."SYS_EXPORT_TABLE_01" successfully completed at Thu Sep 18 22:26:45 2025 elapsed 0 00:00:23

F. Schema backup

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=scott_prod.dmp schemas=SCOTT

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:30:26 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_SCHEMA_01":  system/******** directory=sha dumpfile=scott_prod.dmp schemas=SCOTT 
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
  /u02/expdp_bkp/scott_prod.dmp
Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed at Thu Sep 18 22:31:23 2025 elapsed 0 00:00:53

G. Tablespace Backup:

[oracle@vbox expdp_bkp]$ expdp system/oracle directory=sha dumpfile=users__prod.dmp tablespaces=users

Export: Release 19.0.0.0.0 - Production on Thu Sep 18 22:32:47 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_TABLESPACE_01":  system/******** directory=sha dumpfile=users__prod.dmp tablespaces=users 
Processing object type TABLE_EXPORT/TABLE/TABLE_DATA
Processing object type TABLE_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type TABLE_EXPORT/TABLE/STATISTICS/MARKER
Processing object type TABLE_EXPORT/TABLE/TABLE
Processing object type TABLE_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type TABLE_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "NISHAM"."T1"                               5.093 KB       1 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_TABLESPACE_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_TABLESPACE_01 is:
  /u02/expdp_bkp/users__prod.dmp
Job "SYSTEM"."SYS_EXPORT_TABLESPACE_01" successfully completed at Thu Sep 18 22:33:14 2025 elapsed 0 00:00:24

[oracle@vbox expdp_bkp]$ 
