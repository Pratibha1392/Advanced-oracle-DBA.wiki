## Tablespace concept in  Multitenant DB:

**Types:**

**1. Local Tablespace (Most Common)**

* Created inside a specific PDB
* Visible only in that PDB
* Data stored in that PDB only

**2. Common Tablespace**

* Created in CDB root
* Can be used across multiple PDBs (depending on settings)
* Rarely used for application data

**3. SYSTEM and SYSAUX Tablespaces :**

Each container (CDB + every PDB) has its own:

* SYSTEM tablespace

* SYSAUX tablespace

* UNDO (local or shared depending on configuration)

* TEMP tablespace

So:

* Every PDB is logically isolated

* Each PDB has its own data dictionary

**4. Undo in Multitenant**

Two modes:

1. Shared Undo (Older versions)

One UNDO tablespace for entire CDB.

2. Local Undo (Default in newer versions)

Each PDB has its own UNDO.

## To Check Tablespaces in Multitenant:

To view tablespaces across all containers:

<img width="458" height="248" alt="image" src="https://github.com/user-attachments/assets/2787d1e1-c9b1-4c39-8cf9-b7bd9329f20e" />

To view tablespaces inside a PDB:

<img width="421" height="152" alt="image" src="https://github.com/user-attachments/assets/1c15fdbb-fc6c-4229-ad07-e677ea87b13f" />

## Creating Tablespace in Multitenant:

**Create Tablespace in root(CDB):**

<img width="658" height="113" alt="image" src="https://github.com/user-attachments/assets/7654ecf4-c8e0-416a-9a44-36cb1a7a053c" />

<img width="609" height="216" alt="image" src="https://github.com/user-attachments/assets/69038152-c89b-4c5b-b055-f69bdb183c64" />

<img width="728" height="272" alt="image" src="https://github.com/user-attachments/assets/3d95e059-3be7-488d-88f8-9d381ee84453" />

**Create Tablespace in PDB:**


