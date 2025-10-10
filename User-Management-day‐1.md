# Command to check temp tablespace utilization (% free, %used)

<img width="1010" height="245" alt="image" src="https://github.com/user-attachments/assets/5a9c57ec-6253-4d2b-9ca7-94c20ea35fb4" />

<img width="1019" height="205" alt="image" src="https://github.com/user-attachments/assets/83539c1d-f588-4b0a-9385-f247b0d25613" />

# Create User:

A. Create a tablespace:

<img width="676" height="167" alt="image" src="https://github.com/user-attachments/assets/9dc0401e-c994-4611-97d6-331f6f40fb7a" />

<img width="769" height="394" alt="image" src="https://github.com/user-attachments/assets/cddb911b-c12a-4b0c-87d8-cb8755c2f798" />

<img width="652" height="146" alt="image" src="https://github.com/user-attachments/assets/87c48014-0a63-43ff-afc9-0588c42b093f" />

<img width="546" height="384" alt="image" src="https://github.com/user-attachments/assets/06e1c4a5-ef0c-4bbc-b429-807232361cc4" />

<img width="443" height="380" alt="image" src="https://github.com/user-attachments/assets/0035aad2-a767-435d-bcdd-d3afeb19a663" />

<img width="346" height="173" alt="image" src="https://github.com/user-attachments/assets/d0a462cc-173f-485b-aa7b-5ab27953f91a" />

B. Privileges:

If we want to login into created user i.e galaxy then we are unable to login with theb help of username galaxy and password:oracle.

Because, we don't have login (create session permission).

<img width="603" height="260" alt="image" src="https://github.com/user-attachments/assets/1cbace12-540a-4b13-abf3-5ca2ebcf0e1d" />

So here, we have to grant the permission of session creation. And the privileges are given by sys users only or any person who has admin privileges can assign the privileges to the user.

Privileges Types(DCL statements):

There are 2 types of privileges:

1.system Privileges : directly given to the user to access system(create table, create view etc.)

2.Object Privileges

<img width="514" height="58" alt="image" src="https://github.com/user-attachments/assets/45c98e36-b2fb-4bba-83cd-2d674bfe0614" />

<img width="631" height="314" alt="image" src="https://github.com/user-attachments/assets/2af020e4-078f-499f-baf2-78195f922e31" />








