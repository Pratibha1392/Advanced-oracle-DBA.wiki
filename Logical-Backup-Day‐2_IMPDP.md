### IMPDP(Import Datapump):

* Full backup

* Tablespace backup

* schema backup

* table backup

Steps :

1. Create a Physical directory : 

**`mkdir -p /u02/impdp_bkp`**

Change the ownership and mode:

**`chown -R oracle:oinstall /u02`**

**`chmod -R 775 /u02`**

2. Create a logical directory and give permissions to user 

**`SQL > create or replace directory sha as '/u02/impdp_bkp';`**

**`SQL > grant read, write on directory sha to system;`**

3. Import data : 

**`$ impdp system/oracle directory=sha dumpfile=scott.dmp logfile=scott.log`**

4. Connect with scott user:

**`SQL> Conn scott/tiger`**

If password is not known then first change the password.

**`SQL>alter user scott identifed by tiger;`**

To know the directories and owner of it : **`dba_directories`**


Another way of taking backup:

Parfile : We have to write a script inside it.

EXPDP--- backup

Terminal 1:

1. 

**`mkdir -p /u03/expdp`**

**`chown -R oracle:oinstall /u03`**

**`chmod -R 775 /u03`**

2. 

**`SQL> create directory sha as '/u03/expdp';`**
  
**`SQL> grant read, write on directory sha to system;`**

Terminal 2 : 

**`$ cd /u03/expdp`**

**`expdp > vi exp_scott.par`**

**`directory=sha`**

**`dumpfile= scott_prod1.dmp`**

**`logfile=scott_prod1.log`**

**`job_name=scott01`**

**`:wq!`**

**`chmod -R 775 /u03`**

**`.oraenv`**

**`prod`**

**`$expdp system/oracle parfile='/u03/expdp/exp_scott.par'`**

Nohup : nohup (no hang up) is a Unix/Linux command used to run a process in the background so it continues even after you log out or close the terminal.

In real-time work, operations like:

RMAN backups
Data Pump (expdp/impdp)
Long scripts

**`$ nohup expdp system/oracle parfile='/u03/expdp/exp_scott.par'`**

Purpose: 

* Runs job in background

* Prevents job from stopping on logout

* Used for long-running DBA tasks

* Always prefer using LOGFILE for tracking

To know the Jobnames : 

**`dba_datapump_jobs;`**

If we want to stop the job remotely

**`$expdp system attach=job_name and hit enter after that put password of system user(here user may be anyone)`**

then we will get **Export** terminal:

**`EXPORT > stop`**

If we want to start it again then we have to follow the above process similarly.

**`EXPORT > start`**














