## upgradation: Moving database software from an older version to a newer version.

Types:

1.Hardware Upgradation

2.Software Upgradation

### 1. Hardware Upgradation: Hardware upgradation means improving or replacing physical components of a server to increase performance or capacity.

🔹 Examples:

1. Increase RAM (e.g., 16GB → 64GB)

2. Add more CPU cores

3. Add SSD storage

4. Replace old server with new high-performance server

5. Upgrade network card

It is dealed by other teams like OS team, storage team ,application team even the DBA help is also required.

### 2. Software Upgradation: Software upgradation means updating or changing software version to a newer version.

1. Oracle 12c → Oracle 19c

2. OS upgrade (RHEL 7 → RHEL 8)

3. Application version upgrade

4. Patch installation

### Versions:

8i , 9i - internet

11g 12g - grid

12c,18,19c,21c - cloud

23ai, 26ai- artificial intelligence

11g ---> Grid/GI(Grid Infrastructure)--->Software ASM

19c----> Oracle DB---> Software DB

### Oracle asked to upgrade in 11g to 19C

### Purpose:

1. To get new features.

2. We will get cloud services.

3. Security

4. Improved performance.

5.oracle Support

6.Cost Effective

**If database is working fine then why upgradation is important?**

**Answer:** `**To get Oracle Support and stability.**`

### Oracle Support:

Suppose we have a database of 20 TB.

Due to some patching activity, upgradation there is a space issue and if any junior has deleted the control file/data file and we don't have backup then how are we restoring the data.

after doing R&D dba fails to restore the database then we have to check the product. and product is oracle. 

Here oracle sends engineer to resolve the issue. 

If the database version is out of support, Oracle may not provide fixes or patches. Company has to pay to oracle in this case.

So before support expiry, companies plan upgrades.

### Example:

If 12c support ends in 2026, then before 2026 we must move to 19c.

(website to get support: Metalink , Myoracle home, via contact no.)

### Migration: Hardware upgradation + software upgradation

### Difference Between upgradation and Migration:

           ### Upgradation                                           Migration

### 1.  OS (7.1 Linux)  ----> Same        ----->                 1. Linux 7.1 ----> ubunth / Redhat 9.5 

### 2.  DB(12C--> /u01) ----> /u01 19c    ----->                 2. Oracle 19C----> postgreeSQL

### 3.  storage(HDD/SDD)----> same        ----->                 3. Storage  ----> advanced SDD

### 4.  Server(server 1)----> same        ----->                 4. Server 1 ----> Server 2

### So, We can say that upgradation happens on homogeneous platform and migration happens on heterogeneous platform.




