1. Create schema ISM_admin:

<img width="356" height="49" alt="image" src="https://github.com/user-attachments/assets/42063294-14eb-4c23-94be-91f299d42e38" />

2. Grant Create session to ISM_admin:

<img width="294" height="64" alt="image" src="https://github.com/user-attachments/assets/2feff563-83c6-4d68-afaf-ad6ee9315722" />

3.Create some Objects(tables- EMP, Orders , HR)

For creating objects under ISM_admin, we need to connect with ISM_admin and then we will create the objects.

<img width="698" height="151" alt="image" src="https://github.com/user-attachments/assets/1208588a-467a-44cb-bbb4-9a82fb95fb5a" />

Here, create table grant is not given. Hence, with sys dba we will grant create table to ISM_admin. And after login into ISM_admin we will create a table.

<img width="309" height="57" alt="image" src="https://github.com/user-attachments/assets/0f78715e-59fd-4e2e-beb3-16a970b6e244" />


<img width="713" height="220" alt="image" src="https://github.com/user-attachments/assets/d1ab3e1d-759f-4b04-b449-739d36809931" />

4. Create Schema SHA_admin:

Now connect as sys:

<img width="322" height="63" alt="cretae session sha_admin" src="https://github.com/user-attachments/assets/50bae727-e2b1-4284-bfe0-8268c0a94a17" />


5. Grant create session permission to SHA_admin:

<img width="368" height="98" alt="Screenshot 2026-08-18 161306" src="https://github.com/user-attachments/assets/9245aa5a-d18d-4711-b94b-3984d7196cdd" />

6.Connect to ISM_admin and generate grant command:

Connect to ISM_admin as the owner of the object is ISM_admin. We can do it with sys user as well but here we considered ISM_admin is our main schema.

<img width="950" height="274" alt="image" src="https://github.com/user-attachments/assets/e9f0e62b-2d08-4f21-b6ed-6be25dbd231f" />

<img width="953" height="358" alt="image" src="https://github.com/user-attachments/assets/5a7a1491-2508-410c-8cca-e87e8b1340fc" />


7. Now execute  the script:


<img width="956" height="334" alt="image" src="https://github.com/user-attachments/assets/16c6902a-4d6f-44a1-b7f8-96e420e2c8c2" />








