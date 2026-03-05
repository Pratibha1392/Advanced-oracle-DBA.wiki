**1. Overview**

This document outlines the structured approach followed to upgrade an Oracle Database from 12c to 19c using the Oracle AutoUpgrade utility.

The upgrade was performed in a standalone environment under the following conditions:

Source database version: Oracle 12c

Target database version: Oracle 19c

Operating System: No change (same OS version)

Scope: Database software upgrade only (no hardware or OS modification)

The upgrade activity was planned and executed in a controlled manner to ensure minimal downtime and system stability.

The overall upgrade process was divided into three major phases:

Pre-Upgrade Checks

Upgrade Execution

Post-Upgrade Validation

Each phase includes specific validation steps and verification procedures to ensure a successful and stable upgrade.

I want to upgrade:

Source DB (12cR1 / 12.2) → zoho

Target Version (19c) → prod

19c ORACLE_HOME → /u01/app/oracle/product/19.0.0/dbhome_1

12c ORACLE_HOME → /u02/app/oracle/product/12.2.0/dbhome_1

I will use Auto Upgrade (recommended by Oracle).

**2. Prechecks:**

1.To check how many databases are running:

<img width="677" height="173" alt="image" src="https://github.com/user-attachments/assets/e1660913-28c4-425d-88f8-71f843c17514" />

<img width="487" height="38" alt="image" src="https://github.com/user-attachments/assets/5a648b2d-8758-4c59-b022-5364f7b1636a" />

2.Check current database version (12c)

 **`select banner from v$version`**

<img width="536" height="266" alt="image" src="https://github.com/user-attachments/assets/31b6b3b7-2645-40c4-a0ff-70d0d7e6505e" />

3. Make sure 19c home is properly installed

<img width="547" height="88" alt="image" src="https://github.com/user-attachments/assets/ef7615e5-13dc-40d2-98c4-1a7d48c3b0c0" />

4. Check for AutoUpgrade Tool (if not present, we need to download)

5. Lets make a table in u1 schema as we will check the table exists after upgradation.

<img width="724" height="278" alt="image" src="https://github.com/user-attachments/assets/aca5fcec-e261-4476-aed7-7c324361c415" />

6.Check the invalid objects

<img width="557" height="372" alt="image" src="https://github.com/user-attachments/assets/c0a34895-e3f3-467e-af70-ea5783ff3426" />

<img width="565" height="343" alt="image" src="https://github.com/user-attachments/assets/eb9aed8d-f7c2-4141-b397-b100ab3ba5ca" />

<img width="430" height="101" alt="image" src="https://github.com/user-attachments/assets/c945a9c3-dadc-4c4a-9c55-dab1ebd02cf5" />

7. Purge the Recycle bin:

In a production database, when objects such as tables are dropped, they are not immediately removed from the database. Instead, they are moved to the recycle bin, where they remain until they are either restored or permanently deleted.

During a database upgrade from Oracle 12c to Oracle 19c, Oracle upgrades all valid database objects. However, objects present in the recycle bin are not included in the upgrade process. If any dropped objects from the earlier version (12c) remain in the recycle bin, they may cause issues or inconsistencies during the upgrade.

Therefore, it is recommended to purge the recycle bin before starting the upgrade process to ensure that no obsolete objects remain. As a best practice, DBAs often execute the PURGE DBA_RECYCLEBIN command twice to confirm that the recycle bin is completely cleared before proceeding with the upgrade.

`**purge dba_recyclebin;**`

<img width="551" height="278" alt="image" src="https://github.com/user-attachments/assets/a19c9571-ce2a-4939-9a49-e1034547abcf" />

8. Check the datafiles of ZOHO database;

<img width="636" height="215" alt="image" src="https://github.com/user-attachments/assets/e99b9bbd-a072-44d4-b1c1-1b4fc9334706" />

9. Make sure 19c binaries(software) are present in the system.

10. Linux version should be 7.7 or above.

<img width="387" height="239" alt="image" src="https://github.com/user-attachments/assets/0366908e-3eba-4f0b-9e96-dd265437c874" />

11. Create a directory where all upgradation related logs will be captured.

<img width="617" height="237" alt="image" src="https://github.com/user-attachments/assets/f5d7a8c2-96da-4faa-a97c-d3f3e049ce3c" />

**Upgradation Steps:**

1. To find auto upgrade utility:

a. Check the java version(It should be 1.8 and above)

`**java -version**`

<img width="574" height="96" alt="image" src="https://github.com/user-attachments/assets/276eaf84-47fb-47bf-a472-9a627edbd2f6" />

b. check the auto upgrade utility

<img width="470" height="41" alt="image" src="https://github.com/user-attachments/assets/7b0bff0d-a101-432a-a66c-4bdb62f3e114" />

Here, we can see ,output is not showing. So, in upgradation (12C to 19c), auto upgrade utility is present in 19c software only. i.e. /u01 directory.

`**find /u01 -name autoupgr*.jar**`-- jar files only be run with the java script.

<img width="850" height="239" alt="image" src="https://github.com/user-attachments/assets/602826e4-ad01-43bb-9207-bf40bde6eb12" />

c.`**java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -create_sample_file config**`

<img width="934" height="82" alt="image" src="https://github.com/user-attachments/assets/a8076c89-1a84-477a-8ca6-65e3b6a04972" />

To run the autoupgradeutility.jar file we need to run the java -jar and oracle recommended to create a sample config file with the help of this auto upgrade utility.

d. To edit the sample configuration file:

first check whether the sample config file is created or not.

<img width="557" height="69" alt="image" src="https://github.com/user-attachments/assets/7dbf5dac-0fa3-4474-a496-dfb660e08d7c" />

Change the naming convention: To make it easier to identify which database the configuration file belongs to, we can change the file name according to a proper naming convention.

<img width="534" height="95" alt="image" src="https://github.com/user-attachments/assets/50cf91f5-fac6-487f-b47e-2e62f6d8b536" />

<img width="396" height="38" alt="image" src="https://github.com/user-attachments/assets/c99863db-387f-4dc7-8bee-69a49bc4fb98" />


<img width="959" height="371" alt="image" src="https://github.com/user-attachments/assets/6eadee81-ade9-4fc8-9445-c8cd3f5c9d2f" />


* Instance Name (SID):

`**show parameter name**`

<img width="482" height="224" alt="image" src="https://github.com/user-attachments/assets/64bc1d5a-1a0c-4dfd-95b9-13ec39bb42ee" />

* Source Home (ZOHO /u02) and Target Home (Prod /u01):

<img width="569" height="91" alt="image" src="https://github.com/user-attachments/assets/1cfa1ba0-90e7-4bc5-bd88-a2f55478c0ae" />

* Hostname(Upgrade Node):

<img width="199" height="62" alt="image" src="https://github.com/user-attachments/assets/9cb18184-aa26-4f41-8f73-b5ff1e30fe62" />

4 modes of upgradation:

1. Analyze :

**`java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho_config.cfg -mode ANALYZE`**

<img width="959" height="371" alt="image" src="https://github.com/user-attachments/assets/f06c45bd-8f46-488f-9ee7-6f3a72886102" />

<img width="958" height="368" alt="image" src="https://github.com/user-attachments/assets/d70f1079-cb48-4ff1-bb07-46408f738b9f" />

<img width="947" height="345" alt="image" src="https://github.com/user-attachments/assets/873b9bcd-e915-4590-9cc7-3837f2bde618" />

<img width="955" height="371" alt="image" src="https://github.com/user-attachments/assets/a9c76224-2897-4f12-8f98-518966044a6a" />

<img width="883" height="267" alt="image" src="https://github.com/user-attachments/assets/2048b5e3-1c80-4815-a748-090e9c2aa20d" />

<img width="607" height="367" alt="image" src="https://github.com/user-attachments/assets/1228cd99-cda7-4e43-909d-43522f26783f" />

<img width="735" height="204" alt="image" src="https://github.com/user-attachments/assets/93b6fee9-48d8-401d-bb00-93a65d777266" />

Here we are getting different job ids(100.101,102) after re-executing the command.

To check the logs:

<img width="659" height="314" alt="image" src="https://github.com/user-attachments/assets/2133f638-a44f-4a2e-b763-d140377f5827" />



2.Fixups

java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho_config.cfg -mode FIXUPS

<img width="958" height="207" alt="image" src="https://github.com/user-attachments/assets/f1f22157-c004-416b-968a-8ba4719a43af" />

<img width="799" height="325" alt="image" src="https://github.com/user-attachments/assets/21ac7bc3-f38c-444e-9a01-46f20ee56802" />

<img width="662" height="349" alt="image" src="https://github.com/user-attachments/assets/f9a2049b-a458-4136-ba17-0fcf7216308f" />

<img width="818" height="326" alt="image" src="https://github.com/user-attachments/assets/9d6a39a5-7549-42ea-9dc1-e75dabafec6f" />

<img width="700" height="157" alt="image" src="https://github.com/user-attachments/assets/5e1bc14a-f11e-4483-9085-46690e2a4c96" />

3.Deploy: 

4.Upgrade

Upgrade database in deploy mode:

<img width="335" height="37" alt="image" src="https://github.com/user-attachments/assets/65e78f7f-502e-435f-96d9-44e304da5a28" />

<img width="596" height="198" alt="image" src="https://github.com/user-attachments/assets/0260387f-c4f5-4bba-8b18-cd8d5b61ec0e" />


`**java -jar /u01/app/oracle/product/19.0.0/dbhome_1/rdbms/admin/autoupgrade.jar -config zoho_config.cfg -mode DEPLOY**`

<img width="958" height="326" alt="image" src="https://github.com/user-attachments/assets/9f0d7494-7418-445a-aabf-4f03ee26cd1f" />

<img width="725" height="214" alt="image" src="https://github.com/user-attachments/assets/e46832bf-8b3c-4ba1-abcf-b78b56341c65" />

<img width="638" height="197" alt="image" src="https://github.com/user-attachments/assets/3f836b51-01fa-46b4-a2f7-eb8e23b4341c" />

<img width="551" height="199" alt="image" src="https://github.com/user-attachments/assets/1cfb5452-f7ff-4b05-89d7-1e72b451c1ec" />

<img width="569" height="202" alt="image" src="https://github.com/user-attachments/assets/c4cbd748-b323-4ecc-ac2e-db3599ecfa0d" />

<img width="639" height="308" alt="image" src="https://github.com/user-attachments/assets/96f23d2c-1840-4848-9181-03497dedf0ea" />

Post Upgrade Steps:

### 1. To check the version set the environment and login into the database. We can see the database is upgraded to 19c.

<img width="652" height="226" alt="image" src="https://github.com/user-attachments/assets/8a3c6bf0-a014-4fbf-8dcf-70840633bfa0" />

<img width="626" height="121" alt="image" src="https://github.com/user-attachments/assets/4edd05de-54af-4d1f-88b8-3623869df850" />

### 2. Let us check the timezone:

`**SELECT VERSION FROM V$TIMEZONE_FILE;**`

<img width="739" height="177" alt="image" src="https://github.com/user-attachments/assets/d070c504-3aea-4442-bee0-4948ac5216a8" />

Here, Time zone is not matching.

We have to perform manual operation as below:

If time zone is different:

1.Check the current timezone file version

<img width="317" height="65" alt="image" src="https://github.com/user-attachments/assets/f2a6452f-bf01-47f9-95d9-f15699e85417" />

2. Startup database in upgrade mode:

SQL> shutdown immediate;

SQL> startup upgrade;

<img width="436" height="193" alt="image" src="https://github.com/user-attachments/assets/488e4bc1-038e-4bbf-bcec-06de7e3b3421" />

3. Start upgrade window:

SET SERVEROUTPUT ON

DECLARE

l_tz_version PLS_INTEGER;

BEGIN

l_tz_version := DBMS_DST.get_latest_timezone_version;

DBMS_OUTPUT.put_line('l_tz_version=' || l_tz_version);

DBMS_DST.begin_upgrade(l_tz_version);

END;

/

<img width="533" height="191" alt="image" src="https://github.com/user-attachments/assets/b7da26f5-ff1e-4cb6-9368-bfd46b5a7a92" />

4. Check primary and secondary time zone versions:

SQL> SELECT PROPERTY_NAME, SUBSTR(property_value, 1, 30) value

FROM DATABASE_PROPERTIES

WHERE PROPERTY_NAME LIKE 'DST_%'

ORDER BY PROPERTY_NAME;

<img width="479" height="217" alt="image" src="https://github.com/user-attachments/assets/9d92eb90-fc83-4117-afc2-7644c89a1e93" />

5. Startup database in normal mode:

SQL> shut immediate;

SQL> startup;

<img width="317" height="199" alt="image" src="https://github.com/user-attachments/assets/ea5e6a9c-bd94-420b-8ba5-99981a252916" />

6. Perform the upgrade:

SQL> SET SERVEROUTPUT ON

SQL> DECLARE

  l_failures   PLS_INTEGER;

BEGIN

  DBMS_DST.upgrade_database(l_failures);

  DBMS_OUTPUT.put_line('DBMS_DST.upgrade_database : l_failures=' || l_failures);

  DBMS_DST.end_upgrade(l_failures);

  DBMS_OUTPUT.put_line('DBMS_DST.end_upgrade : l_failures=' || l_failures);

END;

/

<img width="548" height="328" alt="image" src="https://github.com/user-attachments/assets/8bf8bd35-4a92-45c3-8c76-23b71e8db555" />

7. Check new settings:

<img width="440" height="80" alt="image" src="https://github.com/user-attachments/assets/49a6cae5-dfeb-4bb0-8520-1df2585ba823" />

**3.Now check the database version and mode:**

<img width="632" height="332" alt="image" src="https://github.com/user-attachments/assets/301d88d9-6320-435b-b3f0-7df887087a44" />

### 4.If we get permission from client to set new compatibility of 19.0.0 we need to delete the restore point first and set the compatibility parameter to spfile and bounce the database to set compatibility:

<img width="959" height="325" alt="image" src="https://github.com/user-attachments/assets/d0b936a6-f412-40c6-9248-c809c81f23bb" />

<img width="559" height="158" alt="image" src="https://github.com/user-attachments/assets/02a52533-56e9-478d-b5f0-ce6335fa81d5" />

<img width="704" height="296" alt="image" src="https://github.com/user-attachments/assets/0a28ad20-97ee-49de-8f99-10f90cbd07b8" />

## Database is upgraded successfully.




























