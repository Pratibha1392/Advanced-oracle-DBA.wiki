# **1. What is Multitenant Database?**

Multitenant architecture allows multiple databases inside one database instance.

### Components

* CDB (Container Database) → Main database

* PDB (Pluggable Database) → User/application databases

* Each PDB behaves like an independent database but shares memory and background processes.

### 2. What is ASM?

* ASM (Automatic Storage Management) is Oracle’s disk management system that:

* Manages disk groups

* Provides redundancy

* Handles rebalancing

* Improves performance

### 3. Multitenant + ASM Together

When Multitenant DB uses ASM:

* CDB datafiles stored in ASM disk groups

* PDB datafiles also stored in ASM

* FRA (Fast Recovery Area) stored in ASM

* Redo logs stored in ASM

###  4. Advantages of Using ASM with Multitenant

* Centralized Storage: All PDBs share disk groups.

* High Availability: ASM redundancy protects all PDBs.

* Easy Expansion: Add disks without downtime.

* Performance: Automatic striping.

* Backup Efficiency: FRA managed automatically.

### 5. Practical Concept

* One CDB may contain 10 PDBs.

* All their datafiles live inside +DATA diskgroup.

* If disk fails → ASM redundancy protects all PDBs.

* If storage fills → Add disk → ASM rebalances automatically.

# Configuration of Multitenant Database:

<img width="816" height="389" alt="image" src="https://github.com/user-attachments/assets/f94b7a5f-6333-4456-9022-c985a01fa9a1" />

**Lets create new db with name CDB and pluggable db name as cdbpdb1**

**First move to bin location and run dbca command**

<img width="497" height="119" alt="image" src="https://github.com/user-attachments/assets/4e488ff2-c754-4e9f-af60-f1c95b3b8e9b" />

<img width="584" height="308" alt="image" src="https://github.com/user-attachments/assets/3d6bd548-755c-45f3-be0d-6efc6f117ce9" />

<img width="480" height="16" alt="image" src="https://github.com/user-attachments/assets/cc53dc95-132f-46b7-a336-b846b8821a1f" />

<img width="395" height="302" alt="image" src="https://github.com/user-attachments/assets/8da5a165-6ada-4872-9f72-3ef5589ea71a" />

<img width="400" height="303" alt="image" src="https://github.com/user-attachments/assets/eab88edb-154b-4dda-9002-1e9edcb2288d" />

<img width="405" height="308" alt="image" src="https://github.com/user-attachments/assets/0b8224e2-3d84-4e62-a033-423e379b9bb1" />


Here , given name cdb1 and PDB as cdbpdb1(unable to take proper screen shot):

<img width="398" height="305" alt="image" src="https://github.com/user-attachments/assets/4f16e96a-cc3c-4853-8121-0120387c5db8" />

<img width="400" height="302" alt="image" src="https://github.com/user-attachments/assets/5b894634-580e-483a-91de-318febf65483" />

<img width="397" height="305" alt="image" src="https://github.com/user-attachments/assets/96d39e47-70f0-48b0-bd86-ecfeb986a1cc" />

<img width="399" height="305" alt="image" src="https://github.com/user-attachments/assets/c21d2f26-94ae-4063-8509-86b1bdef20c2" />

<img width="398" height="303" alt="image" src="https://github.com/user-attachments/assets/2151f3d6-bd04-47c6-ab56-2bb8d62aef1b" />

<img width="399" height="304" alt="image" src="https://github.com/user-attachments/assets/79418f42-5f94-48fe-918b-7856f1b3b4ed" />

<img width="399" height="302" alt="image" src="https://github.com/user-attachments/assets/642f3138-7663-4c37-b155-cd6276f81e04" />

<img width="400" height="304" alt="image" src="https://github.com/user-attachments/assets/024faa57-14f6-472d-8548-e20902966a16" />

<img width="401" height="302" alt="image" src="https://github.com/user-attachments/assets/18a9e853-729c-4cce-8e98-e6980be726a6" />

<img width="405" height="310" alt="image" src="https://github.com/user-attachments/assets/33b82e39-61b7-40d5-802d-969ab19f6ef2" />

<img width="399" height="305" alt="image" src="https://github.com/user-attachments/assets/45c6a593-6b5c-4266-bef7-9c56a57d0015" />

**After Creation verify Multitenent:**

<img width="698" height="390" alt="image" src="https://github.com/user-attachments/assets/198ee7ed-576f-4903-968c-581840322464" />

<img width="638" height="284" alt="image" src="https://github.com/user-attachments/assets/09996454-8111-414f-84b9-33dcc647c10d" />

<img width="644" height="110" alt="image" src="https://github.com/user-attachments/assets/8d85b279-66b5-4333-9ef0-bf39acb18bf2" />








