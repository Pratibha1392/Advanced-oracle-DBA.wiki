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

<img width="923" height="365" alt="image" src="https://github.com/user-attachments/assets/37c62967-124e-4ed1-bf3e-081cb77d215e" />

<img width="800" height="124" alt="image" src="https://github.com/user-attachments/assets/bc396810-39a6-4eb1-aff5-a42ffc2d1d99" />

## SYSTEM and SYSAUX Tablespaces:

**To check SYSTEM tablespace files:**

<img width="694" height="202" alt="image" src="https://github.com/user-attachments/assets/e7769348-f0e9-425a-ba05-b34cef3c6251" />

**To check SYSAUX:**

<img width="559" height="111" alt="image" src="https://github.com/user-attachments/assets/b3dd4098-e0b6-4644-87a2-aa2f70d5dd25" />

## UNDO Tablespace in Multitenant:

**Shared Undo (Older Model)**

<img width="551" height="113" alt="image" src="https://github.com/user-attachments/assets/b6b0395a-f075-4c00-b3ba-b92821dc531f" />

**Local Undo(Recommended):**

PDB:

<img width="842" height="163" alt="image" src="https://github.com/user-attachments/assets/48a68d32-0e55-4816-a64d-190cf377d325" />

## TEMP Tablespace in Multitenant:

Each container has its own temporary segments.

**To check : **

<img width="628" height="112" alt="image" src="https://github.com/user-attachments/assets/4b6660f2-e539-487b-b52d-dc98c0190f6a" />

**To create temp tablespace in PDB:**

<img width="875" height="257" alt="image" src="https://github.com/user-attachments/assets/84b184fe-0217-4ed5-afba-9fe07be8b171" />

<img width="573" height="136" alt="image" src="https://github.com/user-attachments/assets/2feff908-c9b5-4bc9-a1f3-e7fe8be77e52" />

<img width="427" height="82" alt="image" src="https://github.com/user-attachments/assets/0d4bf607-0745-4b1a-b0c4-ee48f5b9f4fe" />

## Default Tablespace in PDB

**To check default tablespace:**

<img width="764" height="277" alt="image" src="https://github.com/user-attachments/assets/c236a5fc-1d96-48a2-bf70-47d4a2c3306b" />

**PDB:**

<img width="865" height="365" alt="image" src="https://github.com/user-attachments/assets/9bea2bf7-f412-41e3-a748-8784efdcde78" />

<img width="500" height="158" alt="image" src="https://github.com/user-attachments/assets/fcffd4f9-886b-49bd-b7bf-e6dfc2b3632f" />

## Viewing Tablespace Usage in Multitenant:

**To check space usage in PDB:**

<img width="706" height="124" alt="image" src="https://github.com/user-attachments/assets/0473a2d2-002d-462e-a019-42afc9dd1d72" />

**To check free space:**

<img width="720" height="144" alt="image" src="https://github.com/user-attachments/assets/696390ae-08f8-4897-a3ca-77f539c36984" />

**To check across all containers (from root):**

<img width="665" height="347" alt="image" src="https://github.com/user-attachments/assets/8b6372bd-92fe-43ca-a909-6bcdda408798" />

## Dropping Tablespace in PDB

<img width="760" height="137" alt="image" src="https://github.com/user-attachments/assets/94450e77-0229-4cd4-8bdc-84e60e8ca241" />











