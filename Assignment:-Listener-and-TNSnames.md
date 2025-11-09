**1. Create listener with port 1721 via netmgr.**

<img width="808" height="672" alt="image" src="https://github.com/user-attachments/assets/7a8decc1-706d-4a01-af99-7e7dadc6840a" />

<img width="808" height="672" alt="image" src="https://github.com/user-attachments/assets/3a2edb45-a5cf-4d63-8187-a704e3a7a2a7" />

[oracle@localhost ~]$ netmgr
[oracle@localhost ~]$ lsnrctl start

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 28-SEP-2025 18:44:13

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Starting /u01/app/oracle/product/19.0.0/dbhome_1/bin/tnslsnr: please wait...

TNSLSNR for Linux: Version 19.0.0.0.0 - Production

System parameter file is /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora

Log messages written to /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml

Listening on: (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.1.104)(PORT=1721)))

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.1.104)(PORT=1721)))

STATUS of the LISTENER
------------------------
Alias                     LISTENER

Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production

Start Date                28-SEP-2025 18:44:13

Uptime                    0 days 0 hr. 0 min. 0 sec

Trace Level               off

Security                  ON: Local OS Authentication

SNMP                      OFF

Listener Parameter File   /u01/app/oracle/product/19.0.0/dbhome_1/network/admin/listener.ora


Listener Log File         /u01/app/oracle/diag/tnslsnr/localhost/listener/alert/log.xml
Listening Endpoints Summary...

  (DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=192.168.1.104)(PORT=1721)))

Services Summary...

Service "prod" has 1 instance(s).

  Instance "prod", status UNKNOWN, has 1 handler(s) for this service...

The command completed successfully.

**2. Create TNSnames files with manual method.**

<img width="940" height="261" alt="image" src="https://github.com/user-attachments/assets/c5d104db-c381-4b48-a757-564052e842c8" />

<img width="940" height="730" alt="image" src="https://github.com/user-attachments/assets/f6dd6e3b-82a0-4d0d-a071-14bd5879ee29" />

<img width="1023" height="198" alt="image" src="https://github.com/user-attachments/assets/87f1161a-3e02-4ba7-abb8-d9bbe5bdcd2b" />

**3. Perform DB connectivity using service name.**

*** When listener is down**

<img width="940" height="80" alt="image" src="https://github.com/user-attachments/assets/41ace25c-5672-41f1-b1af-f86b563aedcb" />

<img width="940" height="551" alt="image" src="https://github.com/user-attachments/assets/5aab4d6f-83f2-4797-b294-087d90ee5ebc" />

*** When listener is up:**

<img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/d907e9d0-8e4d-450a-a8b2-35f12ca1506d" />

<img width="1986" height="491" alt="image" src="https://github.com/user-attachments/assets/c6f281c6-3e3b-431d-95b2-68c7a8da514a" />

**4.List out some ORA errors if user is not able to do connectivity using service name due to listener issues?**

* TNS-12541: TNS: no listener

* TNS-12560: TNS: protocol adapter error

* TNS-00511: No listener

* Linux Error: 111: Connection refused

**5.How to stop, start the listener process?**

<img width="940" height="376" alt="image" src="https://github.com/user-attachments/assets/4d1e7acd-b9cd-42c2-9b1c-3a9d56c4c6a5" />

<img width="940" height="535" alt="image" src="https://github.com/user-attachments/assets/6ef61e17-e691-4c3a-92d0-115c7cd5762b" />

<img width="940" height="541" alt="image" src="https://github.com/user-attachments/assets/40596c7c-934d-4689-8030-1d1c6e0ad6e1" />

**6.How to check status of listener?**

<img width="940" height="379" alt="image" src="https://github.com/user-attachments/assets/f03c67fa-9757-4b37-8cee-0eccae388b71" />

**7. What command you will use to reload listener?**

<img width="940" height="170" alt="image" src="https://github.com/user-attachments/assets/b2c21c33-2f00-444b-86a9-7d4190f67d60" />

**8. How to check listener status from OS prompt?**

<img width="940" height="77" alt="image" src="https://github.com/user-attachments/assets/ee3cd7d5-2fa5-4f45-9a53-62bb79807775" />

**9. How to kill listener process(PID) from OS prompt?**

<img width="940" height="103" alt="image" src="https://github.com/user-attachments/assets/f641ff08-126c-4276-ac04-fedb50554ee1" />

**10. How to check listener logs?**

<img width="940" height="387" alt="image" src="https://github.com/user-attachments/assets/624486b0-1058-4f46-9fde-ceca3434db72" />


