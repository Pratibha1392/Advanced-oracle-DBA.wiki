# Introduction to Multitenant Database :

The Multitenant architecture was introduced in Oracle Database 12c.

It allows multiple databases to run inside a single Oracle instance.

Instead of running one database per instance, Oracle introduced a new structure:

* One Container Database (CDB)

* Multiple Pluggable Databases (PDBs) inside it.

## Main Components:

### 1. CDB (Container Database)

The main database that holds everything together.

It contains:

* Root container (CDB$ROOT)

* Seed database (PDB$SEED)

* One or more PDBs

### 2. CDB$ROOT

* Stores Oracle system metadata

* Contains common users and common roles

* Used for overall administration

### 3. PDB$SEED

* Template database

* Used to create new PDBs

* Read-only

### 4. PDB (Pluggable Database)

* Contains user data and application objects

* Looks and behaves like a separate database

* Can be plugged in or unplugged

* Each PDB is logically isolated from others.

## Why Multitenant Architecture?

### Before 12c:

* One database = One instance

* More memory usage

* Harder maintenance

## With Multitenant:

* Better resource utilization

* Easier database consolidation

* Faster provisioning

* Easier patching (patch CDB once for all PDBs)

* Easy cloning and migration

## Simple Concept Diagram

Instance
→ CDB
→ CDB$ROOT
→ PDB$SEED
→ PDB1
→ PDB2

### One instance manages multiple PDBs.

<img width="689" height="173" alt="image" src="https://github.com/user-attachments/assets/93b1da47-da4e-4733-82ee-f37f0199d2ca" />

<img width="735" height="316" alt="image" src="https://github.com/user-attachments/assets/d6849d97-c98e-49ca-b3fe-4b27a09fa789" />

<img width="940" height="208" alt="image" src="https://github.com/user-attachments/assets/74d11c11-c8e8-408c-b32f-68b567973469" />

If we fire a command show pdbs,it will not show any output. So we can type def and wil get to know in which database we are.

Now open another terminal and set the enviornment. 

To know the database is in multitenant or standalone.

Method 1:

<img width="580" height="293" alt="image" src="https://github.com/user-attachments/assets/30946246-8d74-49f6-a51c-5a661cdbd5ec" />

<img width="548" height="118" alt="image" src="https://github.com/user-attachments/assets/437737da-ee1e-47d3-be89-a9afa0063459" />

method 2:

Terminal 1:

<img width="881" height="143" alt="image" src="https://github.com/user-attachments/assets/82a8e10b-020d-4faa-b395-e546b3e90139" />

Target_pdbs=0 standalone database

<img width="957" height="386" alt="image" src="https://github.com/user-attachments/assets/f18701b6-3c7f-4d5e-ba66-47c32df2b4d9" />

To login into multitenant database;

<img width="641" height="265" alt="image" src="https://github.com/user-attachments/assets/dcab1c09-8465-4058-a8fd-95de429d1304" />

<img width="691" height="344" alt="image" src="https://github.com/user-attachments/assets/85ba4f10-9fb7-4f22-beca-d1020fff5f32" />

Target pdbs=2 multitenant database

To know if we are in container database or in PDB:

if we fire a command :

**`show pdbs` it will show us con_id as 2 and 3 the 1 missing , it means we are in container database.**

<img width="691" height="344" alt="image" src="https://github.com/user-attachments/assets/c0cba3df-8285-4e60-8a06-c420186a3b69" />

login into pdb:

<img width="664" height="359" alt="image" src="https://github.com/user-attachments/assets/5ad83798-5439-4574-af0b-b514f7724390" />

Once we entered into pdb, we can perform all the operations that we are performing in standalone system.

<img width="385" height="97" alt="image" src="https://github.com/user-attachments/assets/8dde93c3-e0cf-40cd-a252-1de398b2255a" />

<img width="418" height="134" alt="image" src="https://github.com/user-attachments/assets/4c978d54-bdde-4f00-9987-a9821a14849e" />

above image, it is showing mounted.

To start the database:

<img width="614" height="231" alt="image" src="https://github.com/user-attachments/assets/94e037ff-051f-4bb4-afe6-1a90ea28fea1" />

If we want to go into cdb again then there are 2 ways.

Method 1: exit from the sql and relogin.

method 2: 

<img width="535" height="166" alt="image" src="https://github.com/user-attachments/assets/34a3ad74-979c-4529-9669-9ff97ff5e899" />

To check logfile location: v$diag_info

<img width="863" height="375" alt="image" src="https://github.com/user-attachments/assets/ee508de7-1051-4a58-8371-034d7bdc3a61" />

<img width="959" height="377" alt="image" src="https://github.com/user-attachments/assets/8bdcac02-9c2e-4866-9910-e2a0e3add6e8" />

## Startup Process in Multitenant:

## When a CDB starts:

* Instance starts (SGA allocated, background processes started)

* Control files are opened

* Datafiles of root container are opened

* CDB$ROOT is opened

*** Startup modes:**

* NOMOUNT

* MOUNT

* OPEN

Command:

<img width="662" height="394" alt="image" src="https://github.com/user-attachments/assets/551f957e-b559-4d3f-81f9-a3a11cc3a307" />

### This starts:

* CDB$ROOT

* PDB$SEED (in read-only mode)

* But PDBs may not automatically open

PDB Startup Behavior:

After CDB startup:

* PDBs may remain in MOUNTED state.

* They must be opened manually unless saved state is enabled.

*** Check PDB status:**

<img width="575" height="133" alt="image" src="https://github.com/user-attachments/assets/69998b00-e6d3-4e20-973a-4e6038104975" />

<img width="254" height="107" alt="image" src="https://github.com/user-attachments/assets/b788a3c5-cefc-46c6-805a-472a6367d4c3" />

*** To open PDB:**

<img width="302" height="82" alt="image" src="https://github.com/user-attachments/assets/dc4c0388-e242-402d-8936-07b0016780b6" />

* * To open all PDBs:

<img width="362" height="50" alt="image" src="https://github.com/user-attachments/assets/52f2d80f-102b-4622-a5d3-895828bc1e2c" />

*** Saving PDB Open State :**

<img width="373" height="82" alt="image" src="https://github.com/user-attachments/assets/e72f9cce-cf81-449c-b458-923d7788454a" />

## Shutdown in Multitenant:

### 1. Shutdown Entire CDB : 

**`SHUTDOWN IMMEDIATE;`**

When shutting down CDB:

* All PDBs are closed automatically.

* Instance stops.

* SGA is released.

* Background processes terminate.

## Closing Individual PDB :

Instead of shutting down entire CDB, DBA can close specific PDB: This allows maintenance on one PDB without affecting others.

<img width="385" height="80" alt="image" src="https://github.com/user-attachments/assets/6ee38b1c-9ca8-4610-96d7-cdd096c43274" />





 
