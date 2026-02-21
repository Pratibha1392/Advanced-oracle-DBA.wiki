# Introduction TO AMS

## ASM : ASM stands for Automatic Storage Management. It is a volume manager and file system provided by Oracle Database to manage database storage       
         automatically.

## Checking ASM Diskgroup Utilization : 

### Connect to ASM instance:

<img width="747" height="274" alt="image" src="https://github.com/user-attachments/assets/65b1d789-6bda-48c9-bb84-e645e9dbd6f7" />

### Disk group usage Query: 

<img width="832" height="118" alt="image" src="https://github.com/user-attachments/assets/f420126f-4736-4d13-9d8f-cff5f0259c5f" />

## * ASM Utilization Monitoring

**Purpose:**

* Monitoring disk group space usage

*  Checking disk health

*  Preventing disk group full situation

* Avoiding database outage

<img width="499" height="205" alt="image" src="https://github.com/user-attachments/assets/75328495-4d7b-433f-ab4c-924517b1f94a" />

## What Happens If ASM Diskgroup Is Full?

* ORA-15041

*  Archiver stuck

* Database hang

* Production outage

**ASM utilization is monitored using V$ASM_DISKGROUP and V$ASM_DISK views by checking TOTAL_MB, FREE_MB, and USABLE_FILE_MB to avoid disk group full situations.**

**If diskgroup reaches 100%:**

* Database hangs

* Cannot extend datafiles

* Archiver process stops

* Database may crash

*** Industry best practice:**

* Alert at 75%

* Critical at 80–85%

## Shell Script for ASM Monitoring:

<img width="391" height="69" alt="image" src="https://github.com/user-attachments/assets/71efb34c-1908-47c7-ad74-871bdb294bba" />

<img width="959" height="397" alt="image" src="https://github.com/user-attachments/assets/380f4ee1-091c-4097-b65f-569a09bc5461" />

Make it executable:

<img width="500" height="98" alt="image" src="https://github.com/user-attachments/assets/b5a93bb3-827f-45ce-9a9f-d9b8608f602b" />

**Test the Script:**

<img width="342" height="32" alt="image" src="https://github.com/user-attachments/assets/3bc798eb-484e-41bd-8be4-44f36f4be72d" />

If usage is 80% full then mail will be triggered.

## Cron Setup for Automated Monitoring:

**Run after every 30 min.:**

<img width="245" height="31" alt="image" src="https://github.com/user-attachments/assets/491a2a13-44bd-4388-bc37-54d60d057d65" />


<img width="730" height="409" alt="image" src="https://github.com/user-attachments/assets/c3a17549-acaa-4fe2-b4ee-012d2d2956b0" />

<img width="253" height="41" alt="image" src="https://github.com/user-attachments/assets/816f9858-785e-4e73-928d-16cef870dc42" />

**Run every 1 Hour**

<img width="496" height="397" alt="image" src="https://github.com/user-attachments/assets/584018bb-d508-4b86-a6e8-b6aadc5152ef" />

<img width="240" height="41" alt="image" src="https://github.com/user-attachments/assets/a815c434-d619-49d9-9669-6fc5575af72a" />



