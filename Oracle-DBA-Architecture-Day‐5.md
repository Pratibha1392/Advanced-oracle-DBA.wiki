
* Logical and Physical Area:

<img width="461" height="297" alt="image" src="https://github.com/user-attachments/assets/b3fef947-9d73-41eb-ad42-ed3427f79b44" />

1. To see the view of tablespace:

<img width="940" height="245" alt="image" src="https://github.com/user-attachments/assets/5b7272b1-a732-4147-b563-d1cf12beb783" />

2.To know the tablespaces in our database:

<img width="794" height="331" alt="image" src="https://github.com/user-attachments/assets/1c1f3b7b-eb06-4ecd-9b58-17e3670d6229" />

3.To know which data file is present under which table:

<img width="940" height="408" alt="image" src="https://github.com/user-attachments/assets/b6fa83b2-5e9b-43c7-be5c-ba0971b225e4" />

<img width="971" height="448" alt="image" src="https://github.com/user-attachments/assets/fd95dee3-2a5f-4fc8-888f-2461f7688d64" />


* Data files:

Question 1: Can we have only one data file under one tablespace?

Answer:

• No, we can have multiple datafiles under one tablespace.

• Data files are of 2 types: Big data file and Small data files.

• If your tablespace is having big file then only one data file is allowed.

• If your tablespace is having small file then there will be multiple data files (max 1022 data files) inside one tablespace.

Question 2:  What is the size of data files?

Answer: 

• The size of data file depends on size of data blocks.
• Data block size --> 8KB
  1 data file size--> 32 GB Max.
This way we can have 1022 data files.

<img width="215" height="75" alt="image" src="https://github.com/user-attachments/assets/b80b78d7-baea-489e-9ba6-732f61b81894" />

4.To create our own tablespace and data file:

<img width="940" height="76" alt="image" src="https://github.com/user-attachments/assets/a7f43386-a080-4ee1-97e6-483695defd0a" />

<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/18818033-1c0f-4ec5-9c70-487eeab8d26b" />

To check above file dev01.dbf is crated or not

<img width="940" height="353" alt="image" src="https://github.com/user-attachments/assets/48efeb43-f759-48d7-9fa5-66bdbc143139" />

5.If the size of the above created data file is full then we can resize the datafile.

<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/b1815606-7c90-4a82-98da-0d35fd994e9f" />

<img width="702" height="333" alt="image" src="https://github.com/user-attachments/assets/8fd54704-b809-4497-8709-7419532deddf" />

6. As mentioned in the point no.5, if the size of data file full we have to resize it again and again, to minimise this work we can use auto extend.
In the below query we have auto extended the size up to 100M as the initial file size is 10MB. It means it will automatically created file size of 10MB till 100MB.

<img width="940" height="391" alt="image" src="https://github.com/user-attachments/assets/245c9fb3-6733-42e4-adb6-3ee88c4fc12e" />

<img width="909" height="332" alt="image" src="https://github.com/user-attachments/assets/d6d76640-824a-4337-84a6-aec3cbb83629" />

7. If we want to give a specific size when data file is extending after its original size.

<img width="940" height="416" alt="image" src="https://github.com/user-attachments/assets/4b06b69a-bf6d-4c2c-b5ca-bbfea37a33be" />

<img width="940" height="228" alt="image" src="https://github.com/user-attachments/assets/3483973a-8c58-4f5b-81ce-c9a8c552282f" />

We can drop (delete) any data file from tablespace and entire tablespace from database.

8. To drop the above dev03.dbf file from dev tablespace:

<img width="940" height="480" alt="image" src="https://github.com/user-attachments/assets/c932f1b5-0918-440b-9751-ad7454057c76" />

<img width="754" height="291" alt="image" src="https://github.com/user-attachments/assets/6f7e1* db1-198d-4aff-b210-8d102fd486fd" />

* 9. To know the status of tablespace:

<img width="940" height="428" alt="image" src="https://github.com/user-attachments/assets/669a579d-c10e-4c74-aa07-cb5039fe7542" />

<img width="779" height="158" alt="image" src="https://github.com/user-attachments/assets/e03dc9e8-cc81-4805-98fa-247f4fae9646" />

10. To offline the tablespace dev

<img width="940" height="396" alt="image" src="https://github.com/user-attachments/assets/cdd99013-c77d-493e-bca8-f4bee55e8a71" />

<img width="748" height="240" alt="image" src="https://github.com/user-attachments/assets/a4f5832d-f0d6-4c1a-b7aa-79e5a47c82c0" />

To make this tablespace again online:

<img width="940" height="415" alt="image" src="https://github.com/user-attachments/assets/0518bc1e-5f5a-4685-af94-7a62ce487dea" />

11. To check the which tablespace we can make offline and which is not(users, sysaux , system, temp, undo)  We can not make system and undo tablespace offline.

A. System Tablespace: We can not make this tablespace offline.

<img width="940" height="145" alt="image" src="https://github.com/user-attachments/assets/c3b78389-40d4-4ffd-8168-476d31efe99b" />

B. Sysaux Tablespace:  we can make this tablespace online and offline.

<img width="940" height="473" alt="image" src="https://github.com/user-attachments/assets/1312b02f-6d33-4400-b667-8f87d258da45" />

C. Users:  We can make this tablespace online and offline.

<img width="940" height="559" alt="image" src="https://github.com/user-attachments/assets/a0da93ce-ad01-4642-a4e9-96f2bd5b2d0a" />

<img width="695" height="469" alt="image" src="https://github.com/user-attachments/assets/277ce7e8-2f68-4261-863f-3d770d362766" />

D. Undotbs:  We can not make this table offline.

<img width="710" height="157" alt="image" src="https://github.com/user-attachments/assets/9eef8b07-3ec4-4e57-b6c3-9f7e01c05e47" />

E. To create big file tablespace:

<img width="940" height="327" alt="image" src="https://github.com/user-attachments/assets/6d69bbb5-49e4-40c8-9d55-3a88806521a3" />













