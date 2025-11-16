**1. CDB – Container Database**

CDB (Container Database) is the main (root) database that holds the metadata, system data, and control information for all pluggable databases (PDBs).

It contains Oracle system files and common users that can access all PDBs.

Components inside a CDB:

Root container (CDB$ROOT):

Stores Oracle metadata (data dictionary, system users, system schemas like SYS, SYSTEM).

Contains: system, sysaux, undo, temp, users information.

You cannot store user data here.

Seed container (PDB$SEED):

A template PDB used to create new PDBs quickly.

User-created PDBs:

These are the actual user databases that store application data.

Contains: system,sysaux,undo and temp files. Always in a read only mode

*** 2. PDB – Pluggable Database**

A PDB (Pluggable Database) is a self-contained user database that can plug into or unplug from a CDB.

It contains its own schemas, tables, indexes, and application data — just like a non-CDB in older versions.

Think of it as a portable database that can be easily moved between CDBs.

Pdbs are always in a  mount mode.

*** Architecture Summary**
Component	Description	Contains

CDB (Container Database): The main Oracle database instance: Root container (CDB$ROOT), PDB$SEED, user PDBs

CDB$ROOT: System-level container: Oracle metadata, system users

PDB$SEED: Template database: Used to clone new PDBs

PDB (Pluggable Database): User/application database: User schemas, tables, data

***Example:**

-- Show all containers

SHOW CON_NAME;

-- List all PDBs

SHOW PDBS;

-- Switch to a specific PDB

ALTER SESSION SET CONTAINER = mypdb1;

* Analogy:

Imagine:

CDB = A large apartment building

PDBs = Individual flats (each one independent with its own furniture and residents)

CDB$ROOT = The main management office (handles electricity, water, and maintenance)

PDB$SEED = A model flat used to build new flats quickly

*** Advantages**

1. Easier database consolidation

2. Fast cloning and provisioning

3. Simplified patching and upgrading (done at CDB level)

4. Resource isolation between PDBs

5. Easy migration and backup of individual PDBs


**Common information in CDB and PDB is :**

1. spfile

2. control file

3. SGA

4. BG processes

5. Alert log

6. Redolog


**What is Metadata and Userdata**:

User data is the actual data stored by the end users or applications in the database.

It’s the information that you or your organization work with daily.

* Examples:

Example	Description

Employee records: Names, salaries, departments

Customer information: Customer ID, phone number, address

Sales data: Product, price, quantity, invoice number

Student data: Roll number, marks, courses

Stored in:

Tables (like EMP, DEPT, CUSTOMER, etc.)

Belongs to users or schemas (like HR, SCOTT, etc.)


2. What is Metadata?

* Metadata means data about data — it describes the structure and organization of the user data.

In simple words:

Metadata tells the database what kind of data is stored, where it’s stored, and how it’s related.

🔹 Examples:

Table definitions: Column names, data types, constraints

Indexes	: Which columns are indexed

Views: SQL queries that combine data from tables

Privileges: Which users can access which tables

Storage info: File names, block sizes, tablespaces

Data dictionary	All metadata stored in system tables (like USER_TABLES, USER_OBJECTS)

Stored in:

Data dictionary views such as DBA_TABLES, DBA_USERS, ALL_OBJECTS

* Example Metadata Query:

SELECT table_name, tablespace_name FROM user_tables;


This doesn’t show the data inside the tables — it shows information about the tables (metadata).

**Practical CDB and PDB**


<img width="630" height="467" alt="image" src="https://github.com/user-attachments/assets/a496df51-d28a-4d6d-b6b0-a4d24b14e28d" />

<img width="547" height="275" alt="image" src="https://github.com/user-attachments/assets/f9ac0fc5-77ca-43bf-9da4-f5ed564e5c5d" />

**To check PDBs:**

<img width="488" height="91" alt="image" src="https://github.com/user-attachments/assets/d67c49c2-568f-40ba-ac36-8c2a728608f0" />

To check common files in cdb and pdb (we are already logged in into CDB):

<img width="569" height="226" alt="image" src="https://github.com/user-attachments/assets/dc9af0a3-1447-436f-81cf-ec87ba8c0024" />

**To check parameter and control files:**

<img width="539" height="94" alt="image" src="https://github.com/user-attachments/assets/7db4cded-fdc5-4a83-a977-0cbfa8d075c2" />

**To check SPfile:**

<img width="544" height="101" alt="image" src="https://github.com/user-attachments/assets/a177c000-730e-4581-b205-73bf9a461403" />

**To check logfile:**

<img width="692" height="257" alt="image" src="https://github.com/user-attachments/assets/0177cb13-fdf9-4e5e-8dac-a415e785b7d3" />

<img width="460" height="194" alt="image" src="https://github.com/user-attachments/assets/005b7cf7-1f98-4840-a1f7-218aee2e4369" />

**2 ways to open PDBs:**

**1st Way :**

<img width="545" height="247" alt="image" src="https://github.com/user-attachments/assets/073e6399-7109-40f2-94f5-192246cc893b" />

**2nd Way:**

<img width="481" height="135" alt="image" src="https://github.com/user-attachments/assets/ecf3bc89-1584-436c-82f5-1e213f415cc8" />


**To check commonfiles present in CDB as well as PDB:**

<img width="671" height="377" alt="image" src="https://github.com/user-attachments/assets/202dfc74-4c31-4b04-815e-52d06aae1b66" />

<img width="598" height="124" alt="image" src="https://github.com/user-attachments/assets/c831593e-f84d-47e9-be93-be50e548276c" />

**To switch from PDB to CDB:**

**1st Way:**

<img width="493" height="169" alt="image" src="https://github.com/user-attachments/assets/34c3b7dd-a8e5-4945-a36a-8fc6f153e532" />

**To create a tablespace:**

1.go to pluggable  database.
2.create tablespace

<img width="707" height="278" alt="image" src="https://github.com/user-attachments/assets/2064ee0c-cff9-4d83-ae12-1bbadbb876e3" />

<img width="583" height="124" alt="image" src="https://github.com/user-attachments/assets/c1e80552-1b21-4b48-ad12-0d2ff6ed4f3e" />

**To move from CDB to PDB and vice-versa by listener and tnsnames:**

<img width="728" height="371" alt="image" src="https://github.com/user-attachments/assets/3b4b32c7-d750-45a3-9f3c-6a0b24ba891c" />

<img width="767" height="380" alt="image" src="https://github.com/user-attachments/assets/002c990e-60fb-482e-8819-a8f16a4782e3" />

<img width="783" height="383" alt="image" src="https://github.com/user-attachments/assets/e943f563-0927-4973-a63c-52daf4e26e9a" />

<img width="661" height="362" alt="image" src="https://github.com/user-attachments/assets/4e0cb712-808e-44b8-892b-35d82d0338d4" />

<img width="522" height="71" alt="image" src="https://github.com/user-attachments/assets/323c1cc0-f47a-4dd5-9603-53fe229d11f9" />

<img width="554" height="365" alt="image" src="https://github.com/user-attachments/assets/1e34d2af-d3d6-41cb-9dd4-580d33f1028f" />

<img width="463" height="364" alt="image" src="https://github.com/user-attachments/assets/b1d3db7f-54b2-473a-b1f0-6da3645d3f98" />

<img width="616" height="369" alt="image" src="https://github.com/user-attachments/assets/42214a91-c177-4f01-8a54-42a45fed8f3c" />

<img width="952" height="272" alt="image" src="https://github.com/user-attachments/assets/8843cf6a-4baf-442d-a800-d3e1605ba421" />

<img width="959" height="244" alt="image" src="https://github.com/user-attachments/assets/e5d9f7af-01a7-4498-92c8-83218df454b5" />

**Backup**

**1. Physical Backup:**

<img width="601" height="230" alt="image" src="https://github.com/user-attachments/assets/f519edd5-0f34-47fa-91b5-dd9465ebb181" />

<img width="541" height="110" alt="image" src="https://github.com/user-attachments/assets/88fea4ef-85d5-4460-99a7-d926bbc5454b" />

<img width="956" height="322" alt="image" src="https://github.com/user-attachments/assets/cffb47b9-9c6a-434f-be56-5f864864ccd2" />

<img width="959" height="367" alt="image" src="https://github.com/user-attachments/assets/4cc252f7-2b9e-44ee-9da4-e41dbbd97749" />

<img width="631" height="134" alt="image" src="https://github.com/user-attachments/assets/8145e6b2-06ff-4c39-8c63-dbcffe0a5c6f" />

<img width="956" height="360" alt="image" src="https://github.com/user-attachments/assets/138b2d1b-d549-4e05-b538-b006e7a275ad" />

<img width="406" height="85" alt="image" src="https://github.com/user-attachments/assets/d957f37d-8b72-47f5-9944-102d5b3c0797" />

**2. Logical Backup:**

<img width="330" height="44" alt="image" src="https://github.com/user-attachments/assets/3fa359f5-2658-4396-af31-04a6039bd722" />

<img width="452" height="290" alt="image" src="https://github.com/user-attachments/assets/93331f50-6f36-45f0-b802-a791a0b2b59a" />

<img width="608" height="367" alt="image" src="https://github.com/user-attachments/assets/b31521ad-d7b7-4789-9f25-c9afabf093c1" />

<img width="868" height="371" alt="image" src="https://github.com/user-attachments/assets/93c29e8c-67a2-4c12-b25d-2f957e5047c1" />

<img width="677" height="368" alt="image" src="https://github.com/user-attachments/assets/f7b9ef55-e3c3-41b1-af08-964a1dd844b4" />

<img width="759" height="365" alt="image" src="https://github.com/user-attachments/assets/2cc0a5fb-21a2-41ef-98c5-2b341039d7a5" />

<img width="950" height="365" alt="image" src="https://github.com/user-attachments/assets/e7e24f3e-65a6-4ffb-9deb-1b033d1cbf90" />


**Close the PDB**

<img width="619" height="223" alt="image" src="https://github.com/user-attachments/assets/fb441c7d-77bd-4ad9-82d2-5d4d1250d2d6" />

<img width="625" height="179" alt="image" src="https://github.com/user-attachments/assets/d9d320ec-0c32-4566-b1ff-f714f765ccf9" />

<img width="527" height="200" alt="image" src="https://github.com/user-attachments/assets/a4c19cce-94da-4150-9d72-ebb26a458f43" />









