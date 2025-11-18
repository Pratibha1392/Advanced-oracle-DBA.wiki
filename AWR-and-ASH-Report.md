**AWR (Automatic Workload Repository):**

AWR (Automatic Workload Repository) is a built-in Oracle database repository that stores historical performance statistics.

**Oracle collects this data automatically every 1 hour and keeps multiple snapshots.**

* AWR contains:

1. CPU usage

2. Memory usage

3. Wait events

4. SQL execution statistics

5. I/O statistics

6. Top SQL (by CPU, elapsed time, I/O)

7. Instance efficiency statistics

8. Latch and lock information

9. Buffer cache and shared pool performance

* Why do we generate an AWR report?

To understand database-wide performance over a time period.

Use it when:

1. Database is slow

2. CPU usage is high

3. I/O bottleneck

4. Query taking more time

5. Performance issues occurred some hours ago

6. Long-term analysis is needed

**AWR = Historical performance analysis of entire DB**

**AWR Practical**

Terminal 2:

<img width="500" height="228" alt="image" src="https://github.com/user-attachments/assets/7973da92-e0a5-4454-b06d-02e6829950a0" />

<img width="887" height="350" alt="image" src="https://github.com/user-attachments/assets/cb316040-5648-4b32-aea7-192d902e9ea5" />

<img width="625" height="367" alt="image" src="https://github.com/user-attachments/assets/45acd72f-d10b-407c-b5d6-4e3ba59c196c" />

<img width="815" height="366" alt="image" src="https://github.com/user-attachments/assets/3192e218-a592-4880-93cf-7921c2aed4cf" />

<img width="950" height="362" alt="image" src="https://github.com/user-attachments/assets/7c7d0c78-2e74-427b-a95a-a31d38ecd7bf" />

<img width="800" height="368" alt="image" src="https://github.com/user-attachments/assets/ed52756a-fc90-4662-a3b1-3df9c42b0bbd" />

<img width="865" height="370" alt="image" src="https://github.com/user-attachments/assets/c17b7954-8d4e-4c8b-9c21-cd6a69e30966" />

<img width="774" height="367" alt="image" src="https://github.com/user-attachments/assets/15d274f3-8392-4e62-96bb-0dbd6c8cf1b3" />



**ASH (Active Session History) : **

ASH (Active Session History) collects information about active sessions every 1 second.

It tells:

1. What each session was doing at that time

2. SQL ID running

3. Wait events

4. Blocking sessions

5. CPU vs I/O waits

6. Top sessions & top SQL

**Why do we generate an ASH report?**

Use ASH when issues are:

1. Short-lived

2. Sudden performance spike

3. Application hang for 2–3 minutes

4. Locking problems

5. Want to see real-time session activity

**ASH = Real-time troubleshooting of active sessions**






