Types of Shutdown 
Oracle Database provides four main types of shutdown modes.

Each mode defines how the database closes, how active sessions are handled, and how long it takes to complete the process.

**1. SHUTDOWN NORMAL**

This is the default and safest shutdown mode.

No new connections are allowed after issuing the command.

Oracle waits for all connected users to disconnect manually before shutting down.

Also, waits for transactions to complete.(all type of transactions---DDL, DML, DCL, DQL statements)

Command:

SHUTDOWN NORMAL;


Characteristics:

No data loss.

No instance recovery required on next startup.

Slowest, because it waits for all sessions to log off.

**2. SHUTDOWN TRANSACTIONAL**

Waits for current transactions to complete.

After all transactions are finished, it disconnects users automatically.

It waits for those user who wants to commit or rollback the transaction(DML, DCL, DDL statements).

It waits only for those users to complete the transactions.

No new connections are allowed.

Command:

SHUTDOWN TRANSACTIONAL;


Characteristics:

No data loss.

Clean shutdown — no recovery required.

Used when you want to stop the database but let current transactions finish.

**3. SHUTDOWN IMMEDIATE**

Most commonly used shutdown mode in production.

No new connections allowed.

Active transactions are rolled back immediately.

Users are disconnected automatically.

Command:

SHUTDOWN IMMEDIATE;


Characteristics:

No data loss.

Instance recovery not required.

Fast and safe — ideal for daily maintenance or backups.

**4. SHUTDOWN ABORT**

Forceful shutdown — immediately terminates all sessions and background processes.

Doesn’t wait for transactions or checkpoints to complete.

Command:

SHUTDOWN ABORT;


Characteristics:

Instance recovery required at next startup.

Fastest but not graceful.

Use only in emergencies (e.g., database hang, unresponsive instance).

![WhatsApp Image 2025-10-31 at 16 44 01](https://github.com/user-attachments/assets/33cf7034-6388-4759-8d12-3c4e6a96bc47)

If we want to shut the database then follow below steps : 

**> alter system switch logfile;**

**> alter system checkpoint;**

**> shutdown immediate;**

**Practical**


