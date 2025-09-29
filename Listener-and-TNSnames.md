# Configure Listener

[oracle@localhost ~]$ netmgr

<img width="808" height="672" alt="image" src="https://github.com/user-attachments/assets/f610e699-3f47-48d5-9698-47b112cf5576" />

<img width="801" height="679" alt="image" src="https://github.com/user-attachments/assets/68f8d0db-c823-4606-8d15-d55ab9f91a75" />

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

# To check the status of Listener

Command : lsnrctl status (name of listener)

[oracle@localhost ~]$ lsnrctl status listener

LSNRCTL for Linux: Version 19.0.0.0.0 - Production on 28-SEP-2025 18:56:58

Copyright (c) 1991, 2019, Oracle.  All rights reserved.

Connecting to (DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=192.168.1.104)(PORT=1721)))
STATUS of the LISTENER
------------------------
Alias                     LISTENER
Version                   TNSLSNR for Linux: Version 19.0.0.0.0 - Production
Start Date                28-SEP-2025 18:44:13
Uptime                    0 days 0 hr. 12 min. 45 sec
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
The command completed successfully

# To stop the Listener:

Command: lsnrctl stop (listener Name)

<img width="608" height="242" alt="image" src="https://github.com/user-attachments/assets/a5df521f-ed47-4297-9864-da1d8ddffe1a" />

Another Way of login into listener:

<img width="645" height="376" alt="image" src="https://github.com/user-attachments/assets/dbe13597-929d-46e9-9d03-138b571e13cd" />

<img width="646" height="125" alt="image" src="https://github.com/user-attachments/assets/f429d26c-2aa8-451b-9806-25d65cc13b3c" />

<img width="555" height="118" alt="image" src="https://github.com/user-attachments/assets/78d81a12-50c7-48c4-9b0a-d13593424c13" />


<img width="862" height="407" alt="image" src="https://github.com/user-attachments/assets/4d6ddd20-96a8-4741-bb23-afe8c5ae6038" />

# To kill listener process: 

<img width="787" height="86" alt="image" src="https://github.com/user-attachments/assets/233f5bce-5c54-4f27-99a0-48a13cf5f659" />

Question: Can we have multiple listeners on a single Database?
Answer: Yes, we can have multiple listeners on a single database. In that we can change the listener name and port no. No 2 listeners have a single port no. IP address of the server is same. There is no change in the IP address. 

* TNS:

<img width="751" height="389" alt="image" src="https://github.com/user-attachments/assets/7ab844c5-aad5-4449-9505-9bad5f42a9dc" />

<img width="431" height="371" alt="image" src="https://github.com/user-attachments/assets/c8451e2b-f39c-4672-97f6-534fa136942b" />

<img width="410" height="330" alt="image" src="https://github.com/user-attachments/assets/b7d5390d-ba17-4c16-abdd-458474744510" />

<img width="386" height="320" alt="image" src="https://github.com/user-attachments/assets/3220ba6f-37b0-461e-b758-57b3e9e9550b" />

<img width="395" height="251" alt="image" src="https://github.com/user-attachments/assets/4e581d36-a864-4dc1-8dc2-16b967c3ec1d" />

<img width="386" height="328" alt="image" src="https://github.com/user-attachments/assets/0cfbeaaa-3823-4ef3-b353-c0eb7d582b11" />

After creating the TNSnames, we get tnsnames.ora file in network/admin location.

<img width="596" height="131" alt="image" src="https://github.com/user-attachments/assets/f9be4b1c-8f9f-46a0-a197-f5884e29638b" />

<img width="868" height="362" alt="image" src="https://github.com/user-attachments/assets/52dd5cb3-a9e0-4a49-9305-155177a335ff" />

Information stored in TNSnames.ora text file:

1. IP Address
2.Port No.
3.SID


<img width="956" height="164" alt="image" src="https://github.com/user-attachments/assets/182df24d-84aa-448d-b863-55d0888083f2" />

Scenarios:

A. When Listener is down:

<img width="940" height="551" alt="image" src="https://github.com/user-attachments/assets/d1e419fc-f32d-45bd-b60b-eded01d83d39" />

<img width="940" height="80" alt="image" src="https://github.com/user-attachments/assets/ada313fe-7196-4cba-8356-620755fda2c2" />

B. When Listener is up:

<img width="940" height="508" alt="image" src="https://github.com/user-attachments/assets/fb3980a4-025e-4c93-8623-c33f5166ed59" />

<img width="1986" height="491" alt="image" src="https://github.com/user-attachments/assets/1f02824b-4a8a-4286-af10-bdfd37935bb1" />




* Transfer File from source machine(Pratibha) to the client machine(Pratibha1):

1. Command: SCP tnsnames.ora(filename) oracle(machine name)@192.168.1.102(IP address of the client machine):/u01/app/oracle/product/19.0.0/dbhome_1/network/admin/(dirctory path of client machine where to send the file)

<img width="956" height="465" alt="image" src="https://github.com/user-attachments/assets/56bbf57c-320f-4158-be7e-e842bf280808" />

2. If we want to check whether the tns is still working on client machine or not:

Command(client Machine): tnsping oratns

<img width="950" height="467" alt="image" src="https://github.com/user-attachments/assets/3683caec-a10d-4192-9573-7a0864c5e66f" />

If there is some issue while running this command then use below command

Command: systemctl stop firewalld

after that put root password(oracle) and click on OK.

<img width="958" height="467" alt="image" src="https://github.com/user-attachments/assets/d0ada71e-e8cd-4598-ba7d-96023be82621" />

<img width="959" height="487" alt="image" src="https://github.com/user-attachments/assets/7d8da2c0-2022-4bb9-bff3-b1e94d2de83b" />

* Connect Source Database with client machine.

1.Set the environment in the client machine with the available database(Pratibha1 -- Orcl(database))

2. Then type command : sqlplus sys/oracle@oratns as sysdba

3. To check the connectivity fire one command:

select name,open_mode from v$database;

<img width="959" height="502" alt="image" src="https://github.com/user-attachments/assets/64db1331-4d73-4f9c-9993-437fed9169e7" />








