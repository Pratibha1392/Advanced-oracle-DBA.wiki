<img width="689" height="173" alt="image" src="https://github.com/user-attachments/assets/93b1da47-da4e-4733-82ee-f37f0199d2ca" />

<img width="735" height="316" alt="image" src="https://github.com/user-attachments/assets/d6849d97-c98e-49ca-b3fe-4b27a09fa789" />

<img width="940" height="208" alt="image" src="https://github.com/user-attachments/assets/74d11c11-c8e8-408c-b32f-68b567973469" />

If we fire a command show pdbs,it will not show any output. So we can type def and wil get to know in which database we are.
Now open another terminal and set the enviornment. 

To know the database is in multitenant and standalone.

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

USer Management:

Types: Comman User and Local User

Common User: The name itself suggests the user will work under cdb and pdb both. It will be created in cdb.

<img width="612" height="230" alt="image" src="https://github.com/user-attachments/assets/96b30bc7-c354-47e0-928c-561b52a2ca7f" />

in common_user_prefix we get valu as C##, so that we can say that we are in cdb.

To create a common user:

<img width="536" height="118" alt="image" src="https://github.com/user-attachments/assets/38a367f1-6108-4f64-97f3-bb6b3df385a0" />

We get above error as we are working in CDB and this command will work in PDB as it acts like a standalone system.

So we can say that working PDB acts as a local user.

<img width="512" height="155" alt="image" src="https://github.com/user-attachments/assets/7e8d76b5-b6c3-411e-af12-ae19e70beeab" />

and working in CDB acts as a common user.

<img width="459" height="65" alt="image" src="https://github.com/user-attachments/assets/a253eb70-f97b-443d-99e6-53f9c6ddc056" />

To check how many users in the database:

PDB:

<img width="722" height="368" alt="image" src="https://github.com/user-attachments/assets/a3655225-d49c-44e8-bfbe-f7d41d6c596d" />

<img width="715" height="373" alt="image" src="https://github.com/user-attachments/assets/eb7edd47-d58a-4811-b6e9-4fdcdb0c84cd" />

<img width="670" height="142" alt="image" src="https://github.com/user-attachments/assets/a2d88ab7-ad79-4a5c-b8a7-1e4cd7585e48" />

Here , C##U1 is also coming but we have created in cdb. So whenever we are creating a common user in CDB , it will be replicated in PDB.



Common user : access in both pdb and cdb but can be created in CDB only.

CDB: If We use the same view in CDB we are getting only C##U1 user. 

<img width="542" height="359" alt="image" src="https://github.com/user-attachments/assets/4a46709f-1121-4f2a-9533-89db8ba516ca" />

<img width="566" height="341" alt="image" src="https://github.com/user-attachments/assets/6141eb65-fcfd-4067-b9f1-e96e5ed2506f" />

So, we can use  below another view to know the multiple common users in cdb.

**`desc cdb_users`** 

<img width="953" height="309" alt="image" src="https://github.com/user-attachments/assets/7ebcd21b-6c89-494c-b969-96e1b36d2f0f" />

<img width="371" height="359" alt="image" src="https://github.com/user-attachments/assets/bbb9b7f6-aa67-4a46-909c-aa27386f588c" />

<img width="517" height="370" alt="image" src="https://github.com/user-attachments/assets/dabfe5af-a37b-451b-8bc6-b6906810fb0d" />

<img width="952" height="95" alt="image" src="https://github.com/user-attachments/assets/d6b9e7c9-26de-44db-8036-a8d0da14f7dc" />

<img width="782" height="128" alt="image" src="https://github.com/user-attachments/assets/712b9b8b-d51c-446e-9f52-a5f88608264e" />

<img width="685" height="105" alt="image" src="https://github.com/user-attachments/assets/ae2ca8bc-a913-4bb6-8c9e-186da1577f07" />

Purpose of creating Common User: 

🔹 Purpose of Common User
1️⃣ Centralized Administration

Manage multiple PDBs from one user.

2️⃣ Uniform Access

Same credentials work across all PDBs.

3️⃣ Common Roles & Privileges

Privileges can be granted commonly to manage all PDBs.

4️⃣ Useful for:

DBAs

Monitoring tools

Backup utilities

Enterprise applications

For Example: For an application team we can create a common user and give privileges to them.

`create user c##u3 identified by oracle account unlock container=ALL` This will create user 3 and it will be replicated in all CDBs and PDBs

<img width="530" height="62" alt="image" src="https://github.com/user-attachments/assets/679b42c3-a6b6-4c76-8797-429d683f7643" />

















