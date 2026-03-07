### Performance Tuning: Performance Tuning in Oracle means improving the speed and efficiency of database operations so that queries, transactions, and applications run faster and use system resources efficiently.

### What DBA Tunes:

### 1. Server : CPU/memory/IO/swap/disk/network

### 2. Instance: SGA/PGA/Shared pool/large pool/Java pool/ Buffer Cache/ Redo log buffer cache/  Redo log files / BG process

### 3. DB Objects: Tables/views/Indexes(bitmap , b-tree),partitioning, purging, capacity planning, segmentation(FRA tablespace     monitoring),fragmentation,      stale stats, rebuilding

4. SQL Tuning : Inefficient SQL queries.

### So in Performance Tuning ,we will check reports(AWR,ASH,ADDM reports).

### How To Tune?

### 1. Basic Dignostics:

* Dynamic Performance View (example : v$session, long running query: v$session_longops)

* statistics

* Metrics

* Enterprise Manager pages

### 2. AWR/Statspack

### 3.Automatic Database Dignostic Monitor(ADDM)

### 4. DBA Scripts

### Comparison of real life example with DBA work of Performance Tuning:

<img width="383" height="367" alt="image" src="https://github.com/user-attachments/assets/2ff755f2-a7d2-44dd-8d38-b6fd822fca03" />







