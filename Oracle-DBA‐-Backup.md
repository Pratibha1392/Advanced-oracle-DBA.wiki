Terminal 1 :

[oracle@vbox ~]$ mkdir -p /u02/hot_bkp
mkdir: cannot create directory ‘/u02’: Permission denied
[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Sun Sep 14 21:06:24 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database (not started)

RMAN> startup

Oracle instance started
database mounted
database opened

Total System Global Area    1107295376 bytes

Fixed Size                     8895632 bytes
Variable Size                805306368 bytes
Database Buffers             285212672 bytes
Redo Buffers                   7880704 bytes

RMAN> backup database;

Starting backup at 14-SEP-25
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=83 device type=DISK
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs03.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/sha_temp01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/stoxk01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/sha01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T220804_ndfvvfbg_.bkp tag=TAG20250914T220804 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211839700_ndfvvxxn_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> backup spfile;

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current SPFILE in backup set
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnsnf_TAG20250914T221622_ndfwby2l_.bkp tag=TAG20250914T221622 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840183_ndfwbz9g_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> backup current controlfile;

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
including current control file in backup set
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_ncnnf_TAG20250914T221724_ndfwdy32_.bkp tag=TAG20250914T221724 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840247_ndfwdzb9_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> backup datafile'/u01/app/oracle/oradata/PROD/users01.dbf';

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222452_ndfwtwhy_.bkp tag=TAG20250914T222452 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840693_ndfwtxo9_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> backup datafile  7;

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222530_ndfww24f_.bkp tag=TAG20250914T222530 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840731_ndfww3c9_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> 

RMAN> 

RMAN> 

RMAN> backup database plus archivelog;


Starting backup at 14-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1206089054
input archived log thread=1 sequence=6 RECID=2 STAMP=1206136649
input archived log thread=1 sequence=7 RECID=3 STAMP=1206398097
input archived log thread=1 sequence=8 RECID=4 STAMP=1206617607
input archived log thread=1 sequence=9 RECID=5 STAMP=1206635707
input archived log thread=1 sequence=10 RECID=6 STAMP=1207218329
input archived log thread=1 sequence=11 RECID=7 STAMP=1208991194
input archived log thread=1 sequence=12 RECID=8 STAMP=1208991221
input archived log thread=1 sequence=13 RECID=9 STAMP=1209120474
input archived log thread=1 sequence=14 RECID=10 STAMP=1209392085
input archived log thread=1 sequence=15 RECID=11 STAMP=1209549223
input archived log thread=1 sequence=16 RECID=12 STAMP=1209891014
input archived log thread=1 sequence=17 RECID=13 STAMP=1211839447
input archived log thread=1 sequence=18 RECID=14 STAMP=1211840886
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T222806_ndfx0yyw_.bkp tag=TAG20250914T222806 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:04
Finished backup at 14-SEP-25

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs03.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/sha_temp01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/stoxk01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/sha01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222810_ndfx12db_.bkp tag=TAG20250914T222810 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:15
Finished backup at 14-SEP-25

Starting backup at 14-SEP-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=19 RECID=15 STAMP=1211840905
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T222826_ndfx1l94_.bkp tag=TAG20250914T222826 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840907_ndfx1mw5_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> backup archivelog sequence 17;

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=17 RECID=13 STAMP=1211839447
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T223027_ndfx5cv7_.bkp tag=TAG20250914T223027 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841028_ndfx5f1d_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25

RMAN> 

RMAN> backup incremental level 0 database;

Starting backup at 14-SEP-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting incremental level 0 datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs03.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/sha_temp01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/stoxk01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/PROD/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/sha01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/PROD/dev02.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 14-SEP-25
channel ORA_DISK_1: finished piece 1 at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnnd0_TAG20250914T223718_ndfxl6b3_.bkp tag=TAG20250914T223718 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 14-SEP-25

Starting Control File and SPFILE Autobackup at 14-SEP-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841445_ndfxlff3_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 14-SEP-25




Terminal 2:

[oracle@vbox ~]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@vbox ~]$ sqlplus as / sysdba

SQL*Plus: Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.

Use SQL*Plus to execute SQL, PL/SQL and SQL*Plus statements.

Usage 1: sqlplus -H | -V

    -H		   Displays the SQL*Plus version and the
		   usage help.
    -V		   Displays the SQL*Plus version.

Usage 2: sqlplus [ [<option>] [{logon | /nolog}] [<start>] ]

  <option> is: [-AC] [-C <version>] [-F] [-L] [-M "<options>"] [-NOLOGINTIME]
	       [-R <level>] [-S]

    -AC 	   Enable Application Continuity.
    -C <version>   Sets the compatibility of affected commands to the
		   version specified by <version>.  The version has
		   the form "x.y[.z]".	For example, -C 10.2.0
    -F		   This option improves performance in general. It changes
		   the default values settings.
		   See SQL*Plus User's Guide for the detailed settings.
    -L		   Attempts to log on just once, instead of
		   reprompting on error.
    -M "<options>" Sets automatic HTML or CSV markup of output.  The options
		   have the form:
		   {HTML html_options|CSV csv_options}
		   See SQL*Plus User's Guide for detailed HTML and CSV options.
    -NOLOGINTIME   Don't display Last Successful Login Time.
    -R <level>	   Sets restricted mode to disable SQL*Plus commands
		   that interact with the file system.	The level can
		   be 1, 2 or 3.  The most restrictive is -R 3 which
		   disables all user commands interacting with the
		   file system.
    -S		   Sets silent mode which suppresses the display of
		   the SQL*Plus banner, prompts, and echoing of
		   commands.

  <logon> is: {<username>[/<password>][@<connect_identifier>] | / }
	      [AS {SYSDBA | SYSOPER | SYSASM | SYSBACKUP | SYSDG
	      | SYSKM | SYSRAC}] [EDITION=value]

    Specifies the database account username, password and connect
    identifier for the database connection.  Without a connect
    identifier, SQL*Plus connects to the default database.

    The AS SYSDBA, AS SYSOPER, AS SYSASM, AS SYSBACKUP, AS SYSDG,
    AS SYSKM and AS SYSRAC options are database administration privileges.

    <connect_identifier> can be in the form of Net Service Name
    or Easy Connect.

      @[<net_service_name> | [[//]Host[:Port]/<service_name>] |
	[[[protocol:]//]host1{,host12}[:port1]{,host2:port2}[/service_name]
	 [:server][/instance_name][?[parameter_name=value]
	 {&parameter_name=value}]]]

	<net_service_name> is a simple name for a service that resolves
	to a connect descriptor.

	Example: Connect to database using Net Service Name and the
		 database net service name is ORCL.

	   sqlplus myusername/mypassword@ORCL

	Host specifies the host name or IP address of the database
	server computer.

	Port specifies the listening port on the database server.

	<service_name> specifies the service name of the database you
	want to access.

	Example: Connect to database using Easy Connect and the
		 Service name is ORCL.

	   sqlplus myusername/mypassword@Host/ORCL

    The /NOLOG option starts SQL*Plus without connecting to a
    database.

    The EDITION specifies the value for Session Edition.


  <start> is: @<URL>|<filename>[.<ext>] [<parameter> ...]

    Runs the specified SQL*Plus script from a web server (URL) or the
    local file system (filename.ext) with specified parameters that
    will be assigned to substitution variables in the script.

When SQL*Plus starts, and after CONNECT commands, the site profile
(e.g. $ORACLE_HOME/sqlplus/admin/glogin.sql) and the user profile
(e.g. login.sql in the working directory) are run.  The files may
contain SQL*Plus commands.

Refer to the SQL*Plus User's Guide and Reference for more information.
[oracle@vbox ~]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Sun Sep 14 22:06:07 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> show user;
USER is "SYS"
SQL> archive loglist;
SP2-0734: unknown command beginning "archive lo..." - rest of line ignored.
SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     15
Next log sequence to archive   18
Current log sequence	       18
SQL> backup database;
SP2-0734: unknown command beginning "backup dat..." - rest of line ignored.
SQL> desc dba_data_files
 Name					   Null?    Type
 ----------------------------------------- -------- ----------------------------
 FILE_NAME					    VARCHAR2(513)
 FILE_ID					    NUMBER
 TABLESPACE_NAME				    VARCHAR2(30)
 BYTES						    NUMBER
 BLOCKS 					    NUMBER
 STATUS 					    VARCHAR2(9)
 RELATIVE_FNO					    NUMBER
 AUTOEXTENSIBLE 				    VARCHAR2(3)
 MAXBYTES					    NUMBER
 MAXBLOCKS					    NUMBER
 INCREMENT_BY					    NUMBER
 USER_BYTES					    NUMBER
 USER_BLOCKS					    NUMBER
 ONLINE_STATUS					    VARCHAR2(7)
 LOST_WRITE_PROTECT				    VARCHAR2(7)

SQL> col file name for a60
SP2-0158: unknown COLUMN option "name"
SQL> select col file_name for a60
  2  ;
select col file_name for a60
                     *
ERROR at line 1:
ORA-00923: FROM keyword not found where expected


SQL> col FILE_NAME for a60
SQL> select FILE_NAME,FILE_ID,TABLESPACE_NAME from dba_data_files;

FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf			      1
SYSTEM

/u01/app/oracle/oradata/PROD/sysaux01.dbf			      3
SYSAUX

/u01/app/oracle/oradata/PROD/sha01.dbf				      5
SHA


FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/users01.dbf			      7
USERS

/u01/app/oracle/oradata/PROD/dev01.dbf				      2
DEV

/u01/app/oracle/oradata/PROD/undotbs01.dbf			      4
UNDOTBS1


FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/dev02.dbf				      8
DEV

/u01/app/oracle/oradata/PROD/stoxk01.dbf			      9
STOCK

/u01/app/oracle/oradata/PROD/sha_temp01.dbf			     10
SHA_TEMP


FILE_NAME							FILE_ID
------------------------------------------------------------ ----------
TABLESPACE_NAME
------------------------------
/u01/app/oracle/oradata/PROD/undotbs03.dbf			     11
UNDOTBS1


10 rows selected.

SQL> set line 200 pages 200
SQL> /

FILE_NAME							FILE_ID TABLESPACE_NAME
------------------------------------------------------------ ---------- ------------------------------
/u01/app/oracle/oradata/PROD/system01.dbf			      1 SYSTEM
/u01/app/oracle/oradata/PROD/sysaux01.dbf			      3 SYSAUX
/u01/app/oracle/oradata/PROD/sha01.dbf				      5 SHA
/u01/app/oracle/oradata/PROD/users01.dbf			      7 USERS
/u01/app/oracle/oradata/PROD/dev01.dbf				      2 DEV
/u01/app/oracle/oradata/PROD/undotbs01.dbf			      4 UNDOTBS1
/u01/app/oracle/oradata/PROD/dev02.dbf				      8 DEV
/u01/app/oracle/oradata/PROD/stoxk01.dbf			      9 STOCK
/u01/app/oracle/oradata/PROD/sha_temp01.dbf			     10 SHA_TEMP
/u01/app/oracle/oradata/PROD/undotbs03.dbf			     11 UNDOTBS1

10 rows selected.

SQL> select FILE_ID,TABLESPACE_NAME,FILE_NAME from dba_data_files;

   FILE_ID TABLESPACE_NAME		  FILE_NAME
---------- ------------------------------ ------------------------------------------------------------
	 1 SYSTEM			  /u01/app/oracle/oradata/PROD/system01.dbf
	 3 SYSAUX			  /u01/app/oracle/oradata/PROD/sysaux01.dbf
	 5 SHA				  /u01/app/oracle/oradata/PROD/sha01.dbf
	 7 USERS			  /u01/app/oracle/oradata/PROD/users01.dbf
	 2 DEV				  /u01/app/oracle/oradata/PROD/dev01.dbf
	 4 UNDOTBS1			  /u01/app/oracle/oradata/PROD/undotbs01.dbf
	 8 DEV				  /u01/app/oracle/oradata/PROD/dev02.dbf
	 9 STOCK			  /u01/app/oracle/oradata/PROD/stoxk01.dbf
	10 SHA_TEMP			  /u01/app/oracle/oradata/PROD/sha_temp01.dbf
	11 UNDOTBS1			  /u01/app/oracle/oradata/PROD/undotbs03.dbf

10 rows selected.

SQL> archive log list;
Database log mode	       Archive Mode
Automatic archival	       Enabled
Archive destination	       USE_DB_RECOVERY_FILE_DEST
Oldest online log sequence     17
Next log sequence to archive   20
Current log sequence	       20





Terminal 3:

[oracle@vbox ~]$ cd /u01/app/oracle/fast_recovery_area/PROD
[oracle@vbox PROD]$ ll
total 10356
drwxr-x---. 12 oracle oinstall     4096 Sep 14 22:04 archivelog
drwxr-x---.  6 oracle oinstall       78 Sep 14 22:08 autobackup
drwxr-x---.  3 oracle oinstall       24 Sep 14 22:08 backupset
-rw-r-----.  1 oracle oinstall 10600448 Sep 14 22:10 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Jul  9 12:29 onlinelog
[oracle@vbox PROD]$ cd auto backup
bash: cd: auto: No such file or directory
[oracle@vbox PROD]$ cd autobackup
[oracle@vbox autobackup]$ ll
total 8
drwxr-x---. 2 oracle oinstall   46 Jul 10 09:53 2025_07_10
drwxr-x---. 2 oracle oinstall 4096 Jul 23 17:31 2025_07_23
drwxr-x---. 2 oracle oinstall 4096 Aug 23 12:46 2025_08_23
drwxr-x---. 2 oracle oinstall   46 Sep 14 22:08 2025_09_14
[oracle@vbox autobackup]$ cd 2025_09_14
[oracle@vbox 2025_09_14]$ ll
total 10464
-rw-r-----. 1 oracle oinstall 10715136 Sep 14 22:08 o1_mf_s_1211839700_ndfvvxxn_.bkp
[oracle@vbox 2025_09_14]$ cd ..
[oracle@vbox autobackup]$ cd ..
[oracle@vbox PROD]$ ll
total 10356
drwxr-x---. 12 oracle oinstall     4096 Sep 14 22:04 archivelog
drwxr-x---.  6 oracle oinstall       78 Sep 14 22:08 autobackup
drwxr-x---.  3 oracle oinstall       24 Sep 14 22:08 backupset
-rw-r-----.  1 oracle oinstall 10600448 Sep 14 22:12 control02.ctl
drwxr-x---.  2 oracle oinstall        6 Jul  9 12:29 onlinelog
[oracle@vbox PROD]$ cd backupset
[oracle@vbox backupset]$ ll
total 0
drwxr-x---. 2 oracle oinstall 58 Sep 14 22:08 2025_09_14
[oracle@vbox backupset]$ cd 2025_09_14
[oracle@vbox 2025_09_14]$ ll
total 1307584
-rw-r-----. 1 oracle oinstall 1338966016 Sep 14 22:08 o1_mf_nnndf_TAG20250914T220804_ndfvvfbg_.bkp
