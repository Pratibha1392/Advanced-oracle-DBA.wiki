**1. Install below packages:**

<img width="940" height="267" alt="image" src="https://github.com/user-attachments/assets/8b7fa85b-b1e6-437c-a4d2-3a323ce22f7a" />
<img width="940" height="363" alt="image" src="https://github.com/user-attachments/assets/0d764093-2a1f-4e32-b3ba-de5e2a1e91e6" />
<img width="940" height="380" alt="image" src="https://github.com/user-attachments/assets/00840e08-dc94-4dfb-a7e2-d5c74c7a64c7" />

**Add below OS groups:**

<img width="759" height="159" alt="image" src="https://github.com/user-attachments/assets/bdc14c30-27eb-41ec-8633-d5db13a5dc5f" />

**Add asmdba as secondary group to Oracle user:**

<img width="706" height="89" alt="image" src="https://github.com/user-attachments/assets/81ca3acd-3a2a-46cc-87e5-3494e26a0a8e" />

**Create Grid User**

<img width="940" height="46" alt="image" src="https://github.com/user-attachments/assets/67b83cbb-3962-4e53-b6d7-10ddaf8c3ff6" />

**Change the password for Oracle and Grid user:**

<img width="940" height="313" alt="image" src="https://github.com/user-attachments/assets/d448442e-9eda-4b9f-bff1-3736b2f4d904" />

**Create the Directories for Oracle Database installation:**

<img width="940" height="137" alt="image" src="https://github.com/user-attachments/assets/037a84a7-fa68-495a-ba60-78e7b76984e9" />

**Create the Directories for Oracle Grid installation:**

<img width="940" height="150" alt="image" src="https://github.com/user-attachments/assets/21cb19d8-58f5-475b-b476-f8664df889e1" />

**2. Configure Oracle ASM:**

**Let us configure Oracle ASM**:

<img width="940" height="301" alt="image" src="https://github.com/user-attachments/assets/51339ca9-48bc-40f0-b57b-2a63fe6e4bd7" />

**Load / initiate Oracle ASM**

<img width="841" height="160" alt="image" src="https://github.com/user-attachments/assets/d56471aa-2146-4113-a31b-52de879858d3" />

<img width="417" height="29" alt="image" src="https://github.com/user-attachments/assets/249a42df-a337-45ff-95ef-cc0de7629bad" />

**Add 30GB Hard disk:**

<img width="940" height="589" alt="image" src="https://github.com/user-attachments/assets/af172c85-160d-497e-bf66-08702872921d" />

<img width="940" height="571" alt="image" src="https://github.com/user-attachments/assets/da7fb845-81ce-451f-8618-0d44fe2e0415" />

**Start virtual machine and login as root user to format the newly added disk:** 

<img width="750" height="435" alt="image" src="https://github.com/user-attachments/assets/bad966e2-fb0e-4386-9cb3-749b22335487" />

**In the above output the/dev/sdb is not yet formatted. Let's create 2 partitions on sdb**

<img width="940" height="306" alt="image" src="https://github.com/user-attachments/assets/e53c4fe8-dd69-4261-8f4b-66469633d9e6" />

<img width="940" height="340" alt="image" src="https://github.com/user-attachments/assets/44731d74-05f9-42ff-bf6a-6add4d542200" />

**Create separate ASM Disk for each partition**

<img width="803" height="235" alt="image" src="https://github.com/user-attachments/assets/5401b407-d029-4ac1-ab0a-4963a6cf1eb4" />

**To check asm disks**

<img width="623" height="98" alt="image" src="https://github.com/user-attachments/assets/407d18ea-71f6-4393-86a2-4394b7b887a1" />

<img width="832" height="114" alt="image" src="https://github.com/user-attachments/assets/93c64ca3-22c1-467f-9e04-dec990dc525a" />

<img width="582" height="210" alt="image" src="https://github.com/user-attachments/assets/3c4d1956-f2de-42d9-8a61-66dc77f2c484" />

**4. Install Grid Software:**

Edit Grid user Bash_Profile but take .bash_profile backup before editing it.

<img width="904" height="167" alt="image" src="https://github.com/user-attachments/assets/5593187d-3256-41ec-8930-f6b8b7e36cb5" />

<img width="563" height="50" alt="image" src="https://github.com/user-attachments/assets/30a12b18-1458-48c0-8347-f776056f8cb9" />

<img width="940" height="346" alt="image" src="https://github.com/user-attachments/assets/eba070bf-e933-4608-9ca8-dcf4ac40c5f8" />

**Save and close vi editor. Execute the bash profile and check the environment variables**

<img width="807" height="184" alt="image" src="https://github.com/user-attachments/assets/3e95adfc-02cb-4f55-be55-f9150924ed93" />

**From Root user:**

<img width="940" height="267" alt="image" src="https://github.com/user-attachments/assets/984442f8-db00-4c5f-9d65-dd303abd3582" />

**Unzip 19c grid software under grid home:**

<img width="940" height="136" alt="image" src="https://github.com/user-attachments/assets/d5fcd52d-3b88-4628-9be5-0465e5bdfa11" />

<img width="940" height="85" alt="image" src="https://github.com/user-attachments/assets/73c1b9a6-0f69-4873-927c-92948714908e" />

<img width="940" height="197" alt="image" src="https://github.com/user-attachments/assets/9aa035be-38ea-4457-8aee-b5b6649180f2" />

<img width="910" height="60" alt="image" src="https://github.com/user-attachments/assets/03f76c0a-0d4a-4fb1-9da7-ba9f89c4a24e" />

<img width="873" height="651" alt="image" src="https://github.com/user-attachments/assets/b10d76b2-c8e3-48a2-a21c-0fa8ff8a3264" />

<img width="832" height="632" alt="image" src="https://github.com/user-attachments/assets/93bb078c-9a31-4f81-b78d-50b5a0523a6f" />

<img width="831" height="632" alt="image" src="https://github.com/user-attachments/assets/2e782ba0-e39d-4a7b-affb-a27768a41ba9" />

<img width="841" height="638" alt="image" src="https://github.com/user-attachments/assets/9e692698-91d3-429c-8ba8-8291957c547a" />

<img width="831" height="628" alt="image" src="https://github.com/user-attachments/assets/55005a3d-37d6-4be1-aeac-69132d9e0460" />

<img width="835" height="632" alt="image" src="https://github.com/user-attachments/assets/1b2be090-c364-4035-a18b-4a252faa982e" />

<img width="831" height="629" alt="image" src="https://github.com/user-attachments/assets/5a9aa563-d636-46b2-9fe6-59a4864c2b06" />

<img width="826" height="629" alt="image" src="https://github.com/user-attachments/assets/7846e8cc-4300-45f6-975d-f8b77016c5fc" />

<img width="835" height="626" alt="image" src="https://github.com/user-attachments/assets/84fd467b-8e6e-4636-a96c-8239211a8513" />

<img width="831" height="632" alt="image" src="https://github.com/user-attachments/assets/0b33457f-8c3c-4bb7-b14c-29d1354e3032" />

<img width="829" height="632" alt="image" src="https://github.com/user-attachments/assets/9eb61c3f-62df-4cff-ac50-53c1e72c5b0a" />

<img width="940" height="476" alt="image" src="https://github.com/user-attachments/assets/ac6dcd1d-9ea5-4e7a-b848-ddca167803b0" />

<img width="940" height="597" alt="image" src="https://github.com/user-attachments/assets/6eaac365-188f-4309-93e3-b588a1fbf5ec" />

<img width="940" height="593" alt="image" src="https://github.com/user-attachments/assets/9d5ce779-1a89-4574-9a96-d46006c099d5" />

**Edit Oracle user bash profile and put below**

**From Oracle user:**

<img width="917" height="75" alt="image" src="https://github.com/user-attachments/assets/bc34f24b-0753-4208-8dc5-9ea2bf44c3fc" />

<img width="940" height="645" alt="image" src="https://github.com/user-attachments/assets/d5dd0d27-9fa2-4bb5-93fe-6a6bb25160d3" />

<img width="940" height="311" alt="image" src="https://github.com/user-attachments/assets/97743f84-b7cd-46ce-8830-ca6e6cfbf4ad" />

<img width="940" height="61" alt="image" src="https://github.com/user-attachments/assets/bba98554-d030-4509-a3b9-c7f4bb2d0e23" />

<img width="832" height="628" alt="image" src="https://github.com/user-attachments/assets/c2e4da7f-21b7-47fe-acb8-13ff4c9a99d2" />

<img width="834" height="632" alt="image" src="https://github.com/user-attachments/assets/63abf06a-78cb-4ca2-b48a-c2bbc39a6950" />

<img width="829" height="629" alt="image" src="https://github.com/user-attachments/assets/714b888d-bdab-4b15-b4aa-a331fccc84e8" />

<img width="829" height="631" alt="image" src="https://github.com/user-attachments/assets/2dc6dac8-7d65-4fe3-9ad0-34b820f0a864" />

<img width="841" height="623" alt="image" src="https://github.com/user-attachments/assets/b89b723d-4de4-410f-90fc-f663d1c56bfe" />

<img width="826" height="628" alt="image" src="https://github.com/user-attachments/assets/b44e8af2-d348-495e-b9c6-9d9b0b7aad15" />

<img width="835" height="635" alt="image" src="https://github.com/user-attachments/assets/c9cf9db8-0f28-4a45-a544-124bf2d03243" />

<img width="826" height="629" alt="image" src="https://github.com/user-attachments/assets/0fb444d7-67cf-473c-891e-f41d88e1cebc" />

<img width="829" height="629" alt="image" src="https://github.com/user-attachments/assets/7ff0f62d-fdf6-4ef1-9931-861fe6d1f6bd" />

<img width="832" height="629" alt="image" src="https://github.com/user-attachments/assets/e4d571a9-fbcd-48e1-97c2-238b99820622" />

<img width="831" height="629" alt="image" src="https://github.com/user-attachments/assets/7a8fa4ac-390e-4c09-88aa-00be39c4ece3" />

<img width="826" height="638" alt="image" src="https://github.com/user-attachments/assets/44f3e4a9-77c2-4116-abd1-7b69116aca04" />

<img width="831" height="631" alt="image" src="https://github.com/user-attachments/assets/2ae74e85-3dbc-47c6-8908-fe860c9d0ee3" />

<img width="828" height="631" alt="image" src="https://github.com/user-attachments/assets/52ac5c91-4c7a-4a2f-a9bb-625cb37e7294" />

<img width="823" height="632" alt="image" src="https://github.com/user-attachments/assets/d45390e4-d91f-4fa4-ab9e-8db7208570e0" />

<img width="829" height="626" alt="image" src="https://github.com/user-attachments/assets/8e43ec2a-8725-44b9-907c-b1693c8e9dfa" />

<img width="839" height="632" alt="image" src="https://github.com/user-attachments/assets/b2313622-88bf-4b1f-b3a5-eab1da527472" />

<img width="826" height="631" alt="image" src="https://github.com/user-attachments/assets/f94552a3-3797-44d2-915d-f5808f6bd047" />

<img width="831" height="634" alt="image" src="https://github.com/user-attachments/assets/05dd33f0-9eee-4494-b75d-c31c2a717e5f" />

<img width="829" height="632" alt="image" src="https://github.com/user-attachments/assets/19373400-42ca-4b34-af6a-a041e420f203" />

<img width="831" height="629" alt="image" src="https://github.com/user-attachments/assets/02c1aa62-c949-40dd-88cf-b52ab198b85f" />

<img width="838" height="634" alt="image" src="https://github.com/user-attachments/assets/ef46e29d-d554-4a52-8ac5-7ea8e8068380" />

<img width="831" height="622" alt="image" src="https://github.com/user-attachments/assets/f5ae18cc-169b-4741-aa5b-ee303240638e" />










