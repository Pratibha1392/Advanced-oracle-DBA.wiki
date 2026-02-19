# **Prechecks , Patching & Post steps for Patching 19.15 RU**

### High Level patching steps:

### 19.30 RU patch.

* Ticket created and park in queue(for example: server 22 is the server where you have top apply 19.30 patch// 22nd Feb// downtime 20PM IST to 23PM IST).

## Prepatch Activity

## 1. Download patch 19.30 RU. Check README.html file and download OPatch utility, then place in the server.

## 2. Check backup(success)

## 3. Purge Recycle bin

## 4. Check invalid Objects

## 5. Upgrade OPatch utility

  ### Create bash profile:

<img width="940" height="519" alt="image" src="https://github.com/user-attachments/assets/8e3e4058-fc99-4c5c-94c4-4ee090941112" />

### It is not showing bash profile.

`ls -ltrha` -- ----### Shows hidden files.

<img width="940" height="352" alt="image" src="https://github.com/user-attachments/assets/0248ab41-f151-4fd8-8b4d-f209297a39bd" />

<img width="940" height="626" alt="image" src="https://github.com/user-attachments/assets/ad3eec29-f89e-4900-bffe-8f8fac37d322" />

### Take a backup of bash profile.

<img width="940" height="104" alt="image" src="https://github.com/user-attachments/assets/5404826a-86d9-467e-a4f5-4e5a589021e1" />

### Create new bash profile:

<img width="485" height="32" alt="image" src="https://github.com/user-attachments/assets/d6fe2a55-5fef-42bc-9adf-504045f53ed8" />

<img width="940" height="739" alt="image" src="https://github.com/user-attachments/assets/e61e0a58-9128-4e4f-877c-7f25c1451c1d" />

### check whether the bash profile created or not: If ORACLE_HOME and SID shows the value then bash profile is created successfully.

<img width="725" height="216" alt="image" src="https://github.com/user-attachments/assets/e6a4a3f3-e282-49e0-87be-6849d9d50eba" />

<img width="940" height="304" alt="image" src="https://github.com/user-attachments/assets/5058aa21-bb6a-421f-8b03-73051217cda6" />

### 6. Check system space /u01

<img width="940" height="304" alt="image" src="https://github.com/user-attachments/assets/c94b73f4-2187-47b1-9b97-5047d24c53fe" />

<img width="940" height="430" alt="image" src="https://github.com/user-attachments/assets/bece4724-cabe-4ec8-8710-fda1097e18df" />

## Upgrade OPatch utility:

<img width="940" height="558" alt="image" src="https://github.com/user-attachments/assets/5d5e8b44-e54f-4946-a18a-e85fc7582312" />

### Unzip patch first and check side by side in /u01 in oracle user whether the patch is coming or not.

<img width="940" height="264" alt="image" src="https://github.com/user-attachments/assets/11abbc7b-471c-45ff-9aaa-a403296143f8" />

<img width="940" height="287" alt="image" src="https://github.com/user-attachments/assets/b8db259b-5154-47bb-b249-d6ecd67ff801" />

### Now take the backup of OPatch utility:

<img width="940" height="597" alt="image" src="https://github.com/user-attachments/assets/71951407-dac0-47f4-adc8-1396a96201bf" />

### The patch is unzipped successfully:

<img width="940" height="54" alt="image" src="https://github.com/user-attachments/assets/2a71555e-fb4c-45ef-9098-0f607e8cde31" />

### Now unzip opatch utility:

<img width="940" height="48" alt="image" src="https://github.com/user-attachments/assets/bda306da-ff34-4322-af81-0609948c64f5" />

### To check whether the patch is in the desired location :

<img width="940" height="257" alt="image" src="https://github.com/user-attachments/assets/8e061045-d728-422c-a314-5ef316889d6a" />

### Now change the ownership as it is root. So for that we have to go into root user and change the ownership.

<img width="940" height="222" alt="image" src="https://github.com/user-attachments/assets/9c4aed78-67b3-4af3-947f-44bd053a3933" />

### Revalidate in oracle user:

<img width="895" height="182" alt="image" src="https://github.com/user-attachments/assets/819925d9-b15b-4d2d-b999-e86489099986" />

### Now check the version:

<img width="940" height="621" alt="image" src="https://github.com/user-attachments/assets/1e1e0dcb-05cd-4d23-a4b5-5172671cc47e" />

<img width="884" height="164" alt="image" src="https://github.com/user-attachments/assets/4b82c7c9-f563-455b-a1c0-cd92109479c8" />

### To check what is inside the patch, log in as the root user, go to /u01, then navigate to the patch directory and review its contents. You will notice that a single patch may contain multiple sub-patches. That is the advantage of applying a single patch— all the included sub-patches are applied automatically.

One important file inside the patch directory is README.html, which contains detailed instructions and important information about the patch.

<img width="940" height="598" alt="image" src="https://github.com/user-attachments/assets/53b3c736-ad7b-4611-8c3c-c1d067e3cfd4" />

### Now with oracle user ,check the patch and ownership it is root, so we have to change the ownership to oracle.

### Root user: change the ownership

<img width="940" height="160" alt="image" src="https://github.com/user-attachments/assets/fc9681e8-e34a-4a83-b105-d77f46b0dea4" />

<img width="940" height="94" alt="image" src="https://github.com/user-attachments/assets/b69d3f9d-60ec-4a83-835c-7502d6def66a" />

### Now revalidate the ownership using oracle user:

<img width="940" height="212" alt="image" src="https://github.com/user-attachments/assets/93a24f0e-42b8-4cd2-982b-a12512be14f2" />

### Now run the optach( the location is mentioned in the README.html file)

<img width="940" height="433" alt="image" src="https://github.com/user-attachments/assets/952976fa-e9d8-4fb5-ac09-d416821d5e08" />

<img width="940" height="271" alt="image" src="https://github.com/user-attachments/assets/d5a71e16-f0c0-4203-8ea6-ee6b0f953214" />

### Now run the sub opatch:

<img width="940" height="297" alt="image" src="https://github.com/user-attachments/assets/24169616-754b-49f5-9799-da017605b154" />

### Run OPatch System Space Check:

### •	For Oracle home, as home user:

1.	Create file /tmp/patch_list_dbhome.txt with the following content:

2.	% cat /tmp/patch_list_dbhome.txt

3.	<UNZIPPED_PATCH_LOCATION>/33803476/33806152

4.	<UNZIPPED_PATCH_LOCATION>/33803476/33815596

5.	Run OPatch command to check if enough free space is available in the Oracle home:

6.	% $ORACLE_HOME/OPatch/opatch prereq CheckSystemSpace -phBaseFile /tmp/patch_list_dbhome.txt

### The command output reports pass and fail messages as per the system space availability:

•	If OPatch reports Prereq "checkSystemSpace" failed., then cleanup the system space as the required amount of space is not available.

•	If OPatch reports Prereq "checkSystemSpace" passed., then no action is needed. Proceed with patch installation.

<img width="782" height="79" alt="image" src="https://github.com/user-attachments/assets/7afd6fa1-9c3c-4532-a358-cc6a5dedff3a" />

<img width="940" height="585" alt="image" src="https://github.com/user-attachments/assets/937bcf93-25fa-47ec-86ad-280c61f4dc09" />

<img width="940" height="329" alt="image" src="https://github.com/user-attachments/assets/cfb714f7-c1b0-4803-9d99-75c6979dde88" />

7. Prerequisites

## Patching at 20 PM

1.  Ask app team to stop application.

2. Stop listener and DB.

### Now apply the patch. After applying the patch, we get below error:

<img width="940" height="179" alt="image" src="https://github.com/user-attachments/assets/9184d3fb-8eb2-4d8c-8616-ba4b38160382" />

### For this ,

### Grid user: 

### We will fire a command : 

### `crsctl stat res -t` : this will give us cluster resgistery so that we will understand which database should we make down as we are applying patch on the database.

<img width="940" height="279" alt="image" src="https://github.com/user-attachments/assets/244c261b-9d09-4ac0-8c78-dac54973c2c8" />

<img width="940" height="453" alt="image" src="https://github.com/user-attachments/assets/68b3a325-cd56-4e63-bf44-c18d521fede8" />

### Now in oracle user:

### Fire command srvctl (it is the command line utility which help us to start and stop the database if the database is configured with ASM.)

### `srvctl config database`: It will give you the list of databases present on ASM.

<img width="779" height="179" alt="image" src="https://github.com/user-attachments/assets/c1847e97-e1a2-4458-8627-cb6907271408" />

### `srvctl config database -d db name`: this will give you the complete information of the database.

<img width="940" height="457" alt="image" src="https://github.com/user-attachments/assets/6e21fa8c-6da1-46e0-8f33-5a63d2dfca9c" />

### Now stop the database prod,cdb and cdb1 one by one :

<img width="940" height="220" alt="image" src="https://github.com/user-attachments/assets/fab5c101-740d-4613-9c3d-7fbc50e17f5d" />

### Now check the listener status:

### Oracle user: `ps -ef | grep tns`

<img width="940" height="81" alt="image" src="https://github.com/user-attachments/assets/b392359a-febe-4f22-a6ab-14a9044b7c59" />

### Now stop the listner:

### Grid: `lsnrctl stop`

<img width="940" height="219" alt="image" src="https://github.com/user-attachments/assets/c81a1898-3825-4a91-8400-14845daec5a6" />





3. Apply Opatch.

### Now apply the patch :

<img width="940" height="395" alt="image" src="https://github.com/user-attachments/assets/0dff3a0a-4c38-4644-a2f9-5b19555a6041" />

<img width="940" height="348" alt="image" src="https://github.com/user-attachments/assets/04e4cfb0-338e-44e8-9372-d7f733933ab7" />

<img width="940" height="460" alt="image" src="https://github.com/user-attachments/assets/68f499aa-7bbf-4e7a-8793-a3424eb0e0f8" />

<img width="940" height="121" alt="image" src="https://github.com/user-attachments/assets/dac3fab3-88dd-4498-bf3a-013727eef3d5" />


## Post patch Activity

### 1. Start listener and DB.

### Now start the listener:

<img width="940" height="430" alt="image" src="https://github.com/user-attachments/assets/0f5fea26-45f2-4457-99c2-3e88b5d3c847" />

### Now start the databases

<img width="940" height="182" alt="image" src="https://github.com/user-attachments/assets/280008b3-1189-48d6-97cf-c76504c50cbd" />

### 2. validate patch applied or not.

<img width="940" height="285" alt="image" src="https://github.com/user-attachments/assets/b2aedae1-5a90-431c-9eba-c6bc08b86330" />

<img width="940" height="321" alt="image" src="https://github.com/user-attachments/assets/ff0cc280-b6ce-4c60-9218-a73a43e81ef2" />

<img width="940" height="211" alt="image" src="https://github.com/user-attachments/assets/0022e335-cc1a-44b3-b6c4-81e248b2d320" />

### With above we can see that the latest patch is not updated at the database layer.

### 3. Datapatch verbose:

### To update this patch at database, we need to run the database verbose

<img width="940" height="416" alt="image" src="https://github.com/user-attachments/assets/b269f7aa-a968-4ce3-bdbd-02890cb109aa" />

<img width="940" height="421" alt="image" src="https://github.com/user-attachments/assets/6ef80ab4-7096-4dac-abcf-531633328a44" />

Side by side check whether the patch is updated in the database or not.

<img width="940" height="187" alt="image" src="https://github.com/user-attachments/assets/bbc63197-b883-4d16-b322-a57b3fc8b984" />

<img width="940" height="190" alt="image" src="https://github.com/user-attachments/assets/f0791499-7094-4f96-99c0-6eb41503352a" />

<img width="940" height="426" alt="image" src="https://github.com/user-attachments/assets/92b1f249-1ed9-4d1a-88e8-223b37e34a5c" />

<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/2e3d0553-9d39-4ce6-8995-c8a809ceb624" />


### 4. Ask application team to start application.

### 5. Run the script utlrp.sql







