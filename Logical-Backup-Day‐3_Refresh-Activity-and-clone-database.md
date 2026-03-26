### Refresh Activity with the help of EXPDP/IMPDP:

<img width="433" height="238" alt="image" src="https://github.com/user-attachments/assets/5f064796-de7d-4e3b-ab9d-b27e6dfa9ab0" />

### Server 1 : 

**`1. full =y `**

**`2. dumpfile = full_prod.dmp --- backup file`**

**`3. select count(*) from dba_objects; --- 4000`**

**`4. select count(*) from dba_objects where status='VALID';--- 4000`**

**`5. select count(*) from dba_objects where status='INVALID'--- 0`**

**`6. Check number of tablespaces:`**

   **`select count(*) from dba_data_files;----- 8 (hypothetically)`**

**`(system , sysaux, temp, users,undo,sha1,sha2,sha3)`**

### Server 2 :

**`1. Ask system administrator team to install Linux 7.9`**

**`2. set prerequisites for oracle 19C`**

**`3. Install oracle 19C`**

**`4. Create database prod`**

**`5. Create physical directory and change the ownership and mode of it.`**

**`# mkdir -p /u02/impdp`**

**`# chown -R oracle:oinstall /u02`**

**`# chmod -R 775 /u02`**

**`6. Create logical directory and give permissions:`**

**`.oraenv`**

**`prod`**

**`sqlplus / as sysdba`**

**`sql> startup`**

**`sql> create directory sha as '/u02/impdp';`**

**`sql> grant read, write on directory sha to system;`**

**`$impdp system/oracle directory=sha dumpfile=full_prod.dmp`**

Here , after importing the data if we check the no. of tablespaces then sometimes only 5 mandatory data files(system , sysaux, temp, users,undo) but in server 1 we have total 8 datafiles. So , 3 datafiles are missing.

So we can have another file sqlfile=ddl.log  and we can read cat ddl.log , so from this we can get to know which tablespaces are missing. 

So we can create directories of missing tablespaces and import it from backup.

**`$ create tablespace sha1,sha2,sha3`**

**`$ impdp system/oracle directory=sha dumpfile=full_prod.dmp`**

**`select count(*) from dba_objects; --- 4000`**

**`select count(*) from dba_objects where status='VALID';---3999`**

**`select count(*) from dba_objects where status='INVALID';---1`**

**`sql> @?/rdbms/admin/utlrp.sql`**













