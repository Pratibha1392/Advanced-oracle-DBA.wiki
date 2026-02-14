**Disk Redundancy**

Disk redundancy means: How many copies of data ASM keeps to protect the database from disk failure.

If a disk crashes, will your database still run?

`Redundancy decides the answer.`

**Why Redundancy is Needed?**

1. Prevent Data Loss

If one disk crashes, another copy of the data is available.

2. High Availability

Database does not go down when a single disk fails.

3. Business Continuity

Applications and users can continue working without interruption.

4. Automatic Recovery

ASM automatically reads from the mirror copy — no manual restore needed immediately.

5. Protection from Hardware Failure

Hard disks are physical devices and can fail anytime.

`Hard disks can fail anytime.`

`If database files exist on only one disk → data loss + database down`

ASM solves this by:

* Mirroring data

* Keeping extra copies

* Automatically reading from surviving disks

**Types of ASM Disk Redundancy**

There are 3 Types of ASM Disk Redundancy:

**1. EXTERNAL Redundancy**

Meaning: No mirroring done by ASM.

* ASM keeps only 1 copy of data.

* Data protection is handled by Storage RAID / SAN.

* Requires only 1 disk.

Risky if storage has no RAID.

Use Case

When company storage already provides RAID protection.

**2. NORMAL Redundancy (Most Common)**

Meaning: 2-Way Mirroring.

ASM keeps 2 copies of each data extent.

Requires minimum 2 disks.

If 1 disk fails → database still runs.

Balanced safety + storage cost.

Use Case

Production databases in most organizations.

**3. HIGH Redundancy**

Meaning: 3-Way Mirroring.

ASM keeps 3 copies of each data extent.

Requires minimum 3 disks.

Even if 2 disks fail → database still runs.

Very high safety, but more storage needed.

Use Case

Banking, telecom, mission-critical systems

**Disk Addition and Rebalancing :**

In ASM (Automatic Storage Management) of Oracle Corporation Oracle Database, Rebalancing and Disk Addition are storage management operations.

**1. Disk Addition**

* Disk Addition = Increasing Storage Capacity

* When your ASM diskgroup is getting full, you add a new disk to increase space.

**What Happens: **

* DBA adds a new physical disk to the diskgroup.

* Total storage size increases.

* No database downtime required.

`Command:` 

`ALTER DISKGROUP DATA ADD DISK '/dev/sdd1';`

**2. Rebalancing**

* Rebalancing = Automatic Data Redistribution

* After adding or removing a disk, ASM automatically spreads data evenly across all disks so that:

* No disk is overloaded

* Performance remains balanced

* Storage is used efficiently

* You do not manually move data — ASM does it automatically.

* Rebalance Power (Speed Control)

`ALTER DISKGROUP DATA REBALANCE POWER 5;`

**How They Work Together**

* Diskgroup becomes 90% full

* DBA performs Disk Addition

* ASM automatically starts Rebalancing

* Data spreads equally

* Performance improves

**In short:**

* Disk Addition = More Space

* Rebalancing = Even Distribution of Data Automatically

