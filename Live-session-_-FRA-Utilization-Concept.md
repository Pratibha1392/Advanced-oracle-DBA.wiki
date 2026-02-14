**1. What is FRA (Fast Recovery Area)?**

FRA (Fast Recovery Area) is a special disk location in Oracle where all recovery-related files are stored automatically.

**Files Stored in FRA:**

1.Archived Redo Logs

2. Flashback Logs

3. RMAN Backups

4. Control File Auto backups

5. Online Redo Log Copies

It helps in backup and recovery management.

2. What is ASM?

ASM (Automatic Storage Management) is Oracle’s storage management system that manages disks and disk groups automatically instead of OS file systems.

When FRA is configured on ASM, the FRA location is usually an ASM Disk Group like:

+FRA

+RECO

+DATA

**3. FRA Utilization Concept**

FRA Utilization means: How much space is used vs how much space is allocated in the Fast Recovery Area.Oracle continuously monitors FRA usage.If FRA becomes full, database operations like archiving or backups can stop.

While starting ASM , got below error:

<img width="665" height="297" alt="image" src="https://github.com/user-attachments/assets/2a51a963-350b-4275-bf75-8585a4c71e35" />

Error Resolution:

open grid user and run below command:

`crsctl start has`

<img width="565" height="280" alt="image" src="https://github.com/user-attachments/assets/8398c2de-7e09-44dc-9da1-f7867e6cf9e7" />

then, login with oracle user,

<img width="698" height="363" alt="image" src="https://github.com/user-attachments/assets/eeeec915-8e9b-4da5-aa1b-2eaf4bee64f6" />

**How to check FRA location?**

`show parameter db_recovery_file_dest;`

<img width="602" height="104" alt="image" src="https://github.com/user-attachments/assets/0d87d0eb-d771-48d7-8626-ac77a5aee471" />

**What is FRA Utilization?**

FRA Utilization means: How much space is used vs how much space is allocated in the Fast Recovery Area.

Oracle continuously monitors FRA usage.If FRA becomes full, database operations like archiving or backups can stop.

Example:

FRA size = 100 GB
Used space = 65 GB
FRA utilization = 65%

**How to check FRA Utilization:**

**Step 1:** Check Alert Log

As a DBA, first place to check is the alert log to understand:

* Which process is failed.

* Why it is failed (space exhausted)

**Step 2:** Check FRA Usage

Using v$recovery_file_dest and v$flash_recovery_area_usage.

`SQL> SELECT name,
       space_limit/1024/1024/1024 AS total_gb,
       space_used/1024/1024/1024 AS used_gb,
       space_reclaimable/1024/1024/1024 AS reclaimable_gb,
       number_of_files
FROM v$recovery_file_dest;`

`SELECT file_type,
       percent_space_used,
       percent_space_reclaimable,
       number_of_files
FROM v$flash_recovery_area_usage;`

This tells:

* Which file type is using most space

* How much can be reclaimed

<img width="650" height="407" alt="image" src="https://github.com/user-attachments/assets/e3ab36e8-02fe-49bd-89be-fa7c4ab3d043" />

<img width="598" height="391" alt="image" src="https://github.com/user-attachments/assets/92928f4c-d49a-43a6-b606-07500e1c782c" />

<img width="731" height="275" alt="image" src="https://github.com/user-attachments/assets/196e7053-31df-4ac7-8b63-532055e8ec24" />

<img width="703" height="278" alt="image" src="https://github.com/user-attachments/assets/e6019665-74d1-40e0-abca-38cadf4d1899" />

<img width="766" height="265" alt="image" src="https://github.com/user-attachments/assets/8fd369e3-f63d-4162-a306-701ee7ee55f7" />


**Step 3:** Free Space Using RMAN

`rman target /`

`delete archivelog until time 'SYSDATE - 7';`

This deletes old archive logs safely.

**Step 4:** Re-check FRA Usage

Run those SQL queries again to confirm space is free.

**Other Possible DBA Actions:**

* Increase archive destination size

* Add new disk to ASM diskgroup (via Storage team)

**How to Set FRA Size**

`ALTER SYSTEM SET db_recovery_file_dest_size=100G;`

`ALTER SYSTEM SET db_recovery_file_dest='/u01/app/oracle/FRA';`








