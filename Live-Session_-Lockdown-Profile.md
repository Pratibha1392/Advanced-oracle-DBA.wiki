### # Lock Down Profile: In Multitenant database, we have lockdown profile whereas in standalone database we have normal profile with view dba_profiles.

<img width="958" height="220" alt="image" src="https://github.com/user-attachments/assets/300560b2-66e4-40cb-8913-ea07f8e8bbaa" />

<img width="938" height="368" alt="image" src="https://github.com/user-attachments/assets/2d382f4d-c6fd-44c0-ac12-21a2c648669c" />

## lockdown profile: It is an additional feature added in multitenant architecture. It is created in CDB and it helps us to restrict the activities in 

PDBs.

For example there are 3 PDBs and we want to restrict PDB 3 with create session means in that pdb user will not create more than 2 sessions.

<img width="959" height="357" alt="image" src="https://github.com/user-attachments/assets/58b82c01-88de-483c-ac67-692c5c081570" />

As above , by clause disable statement = ('ALTER SYSTEM') : It tells us that no user can perform the action or change the parameter  with this statement 

in PDBs except all kill sessions.

## Purpose of Lockdown profile: To monitor and restrict the activities at PDB layer.
