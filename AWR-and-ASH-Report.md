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

<img width="956" height="332" alt="image" src="https://github.com/user-attachments/assets/84ef2316-6596-4835-86e4-1fe7391938a0" />

<img width="763" height="410" alt="image" src="https://github.com/user-attachments/assets/15803535-361b-4ba7-b93b-f3db46891249" />

<img width="959" height="490" alt="image" src="https://github.com/user-attachments/assets/396f97e4-28e9-4b31-bee9-018cadbca064" />



<img width="602" height="380" alt="image" src="https://github.com/user-attachments/assets/523e5733-b94f-4299-8297-283910975bf1" />

<img width="907" height="383" alt="image" src="https://github.com/user-attachments/assets/1a244977-1faf-46ae-b4be-e47840206798" />

<img width="698" height="385" alt="image" src="https://github.com/user-attachments/assets/5a252a85-e409-4018-8bbc-bfdf218403dc" />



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

Practical of ASH Report:

Terminal 1:

<img width="667" height="364" alt="image" src="https://github.com/user-attachments/assets/0a5f7b66-582d-4126-a400-78e7bdcefbeb" />

<img width="658" height="377" alt="image" src="https://github.com/user-attachments/assets/8aea5498-27f0-40f0-97ff-8d544d47d09a" />

<img width="953" height="388" alt="image" src="https://github.com/user-attachments/assets/d473f124-1499-431c-bddd-3a85ee54088f" />

<img width="959" height="383" alt="image" src="https://github.com/user-attachments/assets/eb6c1bca-c435-413d-b47d-106a104497fa" />

Terminal 2:

<img width="584" height="220" alt="image" src="https://github.com/user-attachments/assets/ffab59ae-945c-4a48-89a3-9da1ac7cc54d" />

Desktop:

<img width="697" height="412" alt="image" src="https://github.com/user-attachments/assets/3121beb1-48d9-45cf-8d16-d69d6e9a8b99" />

<img width="953" height="496" alt="image" src="https://github.com/user-attachments/assets/8dbed5bf-d2ea-4414-a315-630840b249db" />

<img width="773" height="496" alt="image" src="https://github.com/user-attachments/assets/ab5b7bf4-4ae1-4ebf-8044-c7a9920c311b" />

<img width="859" height="503" alt="image" src="https://github.com/user-attachments/assets/1c6b42db-db61-4dd8-8e81-2563de1841ab" />

**_*Difference between AWR and ASH Report:_**

<img width="572" height="307" alt="image" src="https://github.com/user-attachments/assets/e0067bef-ce80-4190-9c37-51a8a1974b63" />

* AWR = Big Picture (Historical + Entire Database)

It tells:

1. Which SQL used most CPU

2. System-level waits

3. I/O slowdowns

4. Instance efficiency

5. Performance trend for hours/days

* ASH = Zoomed-In Picture (Real-Time + Active Sessions Only)

It tells:

1. What sessions were doing each second

2. What they were waiting on

3. Which SQL was running

4. Who was blocking whom

5. How the spike happened in last few minutes

* Example Use Cases

*  When to use AWR:

1. “DB was slow from 3 PM to 4 PM” → take AWR between those snapshots

2. Long-running SQL analysis

3. IO bottleneck identification

4. Historical tuning

* When to use ASH:

1. “Application was slow for only 5 minutes”

2. “Suddenly CPU went to 100%”

3. “Users complained for 2–3 minutes but now normal”

4. “Who was blocking whom?”

*** Interview Answer (2 lines)**

**AWR Report provides historical performance data of the whole database collected at hourly intervals.**
**ASH Report captures real-time active session data every second and is used to analyze short performance spikes.**






