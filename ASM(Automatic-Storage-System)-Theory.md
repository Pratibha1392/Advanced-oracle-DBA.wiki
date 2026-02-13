**ASM (Automatic Storage Management)**

ASM is Oracle’s storage management layer that manages all database files (datafiles, redo logs, control files, temp files) automatically.

* ASM comes with:

Oracle Grid Infrastructure

Oracle RAC and Single Instance DB

* ASM Terms:

1. Disk: Physical disk / LUN / partition.

2. ASM Disk: A disk that is stamped with ASM metadata.

3. Disk Group: A collection of ASM disks.

* Examples:

DATA

FRA

4. ASM Instance : Special instance that manages storage (uses SGA, background processes).

**Where are Oracle files stored in ASM?**

ASM stores all important files in disk groups:

File Type	Location Example

Datafiles	+DATA/ORCL/DATAFILE/system.256.9872123

Control files	+DATA/ORCL/CONTROLFILE/current.258.9872131

Redo Logs	+DATA/ORCL/ONLINELOG/group_1.260.9872140

SPFILE	        +DATA/ORCL/PARAMETERFILE/spfile.123456.9872000

Temp files	+DATA/ORCL/TEMPFILE/temp.265.9872148

ASM replaces filesystem paths like:

/u01/app/oracle/oradata/ORCL/

with ASM format:

+DATA/ORCL/



**Why ASM is used?**

   1. Automatically manages storage : No need to manually create directories or manage file sizes.

   2. Automatic Mirroring 
[ASM-Introduction.pdf](https://github.com/user-attachments/files/23659131/ASM-Introduction.pdf)
[ASM  and Grid Installation.docx](https://github.com/user-attachments/files/23659132/ASM.and.Grid.Installation.docx)
: 

Automatic Mirroring = ASM keeps multiple copies of your data across different disks, so that your database never goes down even if a disk fails.

ASM provides 3 types of redundancy:

A. External Redundancy (No Mirroring)

⦁	ASM does NOT create any copy.

⦁	Storage system (SAN/NAS) handles mirroring.

Storage System : A storage system is an external device that provides large shared storage to servers. Databases like Oracle store their data files on these 

storage systems for performance, reliability, redundancy, and scalability.
      
      SAN(Storage Area Network) : Hard disk directly connected through high-speed cable. Used for high-performance Oracle databases

      NAS(Network Attached Storage): Google Drive shared folder. Used for files and backups

⦁	Lowest protection, lowest space usage.

Use when:

Your storage already has RAID protection.

RAID (Redundant Array of Independent Disks): It is a technology that combines multiple physical disks into a single logical storage unit to provide:

✔ Data protection (redundancy)

✔ High performance

✔ High availability

RAID = Mirroring + Striping + Parity (Storage-level protection)

🔹 B. Normal Redundancy (Two-way Mirroring)

ASM makes 2 copies of every file.

If 1 disk fails → data is still accessible.

Example:

If Datafile = 10GB → ASM stores:

Copy 1 on Disk1

Copy 2 on Disk2

So total storage used = 20GB

🔹 C. High Redundancy (Three-way Mirroring)

ASM makes 3 copies of every file.

Even if 2 disks fail → database still works.

Example:
Datafile = 10GB → ASM stores

Copy on Disk1

Copy on Disk2

Copy on Disk3

Total storage used = 30GB.


   3. Automatic striping: ASM spreads data evenly across all disks to improve performance.

ASM breaks data into small chunks ("extents") and distributes:

   4. Easy disk addition and Removal(Online):
   
   5. Best for RAC : Sharing storage becomes easier.

