# Patching
* It is nothing but updates(bugs gets fixed and bugs are nothing but issue or problem.

Real time Exapmle:

<img width="575" height="275" alt="image" src="https://github.com/user-attachments/assets/0f3bb97b-cab9-48c9-ad36-b7baad4287cf" />

If we get any bug and the solution on that bug is known as patch.
Here a Samsung team will use network as a mediator and put all the patches on this network in terms of updates and we individuals will get this update on our screen and we applied so that the issue gets fixed.

<img width="617" height="101" alt="image" src="https://github.com/user-attachments/assets/5fd3c519-f7d9-43ff-b4dc-0a8cd4ddabb4" />

Let's say we have oracle database and oracle team detected security bugs and Oracle and provided patch to fix this bug and after applying the patch performance is improved. 
While apply patch there is a utility tool in between called as OPatch.

For Example:

<img width="284" height="138" alt="image" src="https://github.com/user-attachments/assets/9cb8a7c9-1489-45d9-805d-18fb38c77f9a" />

Without MS Office we are unable to work on Microsoft Microsoft Excel. 
So, OPatch is the Utility tool with which we can apply patch.

OPatch : OPatch is a command-line utility provided by Oracle used to:

👉 Apply patches

👉 Rollback patches

👉 Check patch inventory

**Location of OPatch :** $ORACLE_HOME/OPatch 

**Patching:** Process of applying patch to the database using utility tool OPatch is known as patching.

Oracle releasing regular patches like:

1. RU (Release Update)

2. One-off Patch

3. OJVM Patch

4. Grid Infrastructure Patch

* Oracle releases patch quaterly (Jan'25--->Apr'25--->Jul'25---->Oct'25--->Jan'26--)

whenever we are logging as sysdba,

`sqlplus / as sysdba`

<img width="940" height="450" alt="image" src="https://github.com/user-attachments/assets/67547ce2-64e2-4a36-b6b4-440276f70e48" />

here , 19.3.0.0.0 it states the version as

<img width="361" height="104" alt="image" src="https://github.com/user-attachments/assets/08b30d68-5503-4627-9b7c-b2df545bb358" />

<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/3bf970d3-d2dc-4d96-8472-3670bdeb38a7" />

* **To know the patch details:**

`cd $ORACLE_HOME`

`ls -ltrh`

<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/b93702cc-8349-4a3a-995e-e7aaf3e2f2d4" />

<img width="940" height="478" alt="image" src="https://github.com/user-attachments/assets/c2927e40-2653-481e-86cd-28dc2d6a1a7d" />

`ls -ltrh | grep OPat` --- utility tool

<img width="917" height="64" alt="image" src="https://github.com/user-attachments/assets/15813acc-aa29-474b-93a5-73c7088e98f6" />

<img width="940" height="646" alt="image" src="https://github.com/user-attachments/assets/a65b69ad-6caa-4019-a658-9945f353138f" />

*** To check the opatch version:**

<img width="720" height="164" alt="image" src="https://github.com/user-attachments/assets/e4e49b83-e9ef-4368-bb73-fb8b059692da" />


`./opatch lsinventory`

This command shows the list of inventory like when the last patch is applied, how many bugs got fixed , where is the patch log file etc. Each and every detail is tracked in this lsinventory.

<img width="940" height="354" alt="image" src="https://github.com/user-attachments/assets/b54e6782-aec5-4383-b545-40d0d74f72e6" />

<img width="940" height="558" alt="image" src="https://github.com/user-attachments/assets/2c48a994-2990-4a50-ad54-d6d732705a2e" />

<img width="940" height="594" alt="image" src="https://github.com/user-attachments/assets/e6b0ae91-aab8-465e-a33d-6239b483647f" />

<img width="940" height="692" alt="image" src="https://github.com/user-attachments/assets/7096c86a-374f-4dcf-8f7e-01ea32be0e36" />


## Interview Questions:

### 1. How can you check patch applied at DB from sql and os?

OS : ./opatch lsinventory

sql : dba_registry_sqlpatch : with this we can check whether patch is applied at db layer or not.

The patch is applied on database or registry with the help of datapatch verbose.

## `./datapatch -verbose`

## 2. What are the issues you faced while patching?

* Patch applied when database is up. So, down the database and restructured the patch.

* Make invalid objects valid

* System space is full. So, prerequisites failed. So, we increase the space.
