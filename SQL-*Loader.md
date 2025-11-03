SQL*Loader is an Oracle utility/ application (like dbca, netmgr, rman, expdp, impdp, adrci )used to load data from external files (like CSV, text, or 

fixed-width files) into Oracle database tables quickly and efficiently.

It is especially useful for bulk data loading (millions of rows) from flat files into Oracle tables.

🔹 Key Components

1. Control File (.ctl): Defines how the data should be read and inserted — includes the file path, field separators, target table, column mappings etc.

2. Data File: The actual input file containing data (CSV, text, etc.).
3. Log File: Records detailed information about the load — total records, successful loads, rejected records, etc.
4. Bad File: Contains records that failed due to format or conversion errors.(mismatch data)
5. Discard File: Contains records that didn’t meet specific WHEN conditions in the control file.

**Practical:** 

1. Prepare one Excel:

<img width="619" height="455" alt="image" src="https://github.com/user-attachments/assets/75fe97ba-ce6a-482b-8624-41c5e8e33fec" />

2. Remove header of the excel sheet(Roll,Name, Course, Loc): We are deleting heading here so that it will take the data as an input easily.

<img width="643" height="485" alt="image" src="https://github.com/user-attachments/assets/795d5888-5f26-41a1-8b7b-7940d8e70daa" />


3. Save the excel file with extension .CSV(deliminated).

4. 

<img width="655" height="384" alt="image" src="https://github.com/user-attachments/assets/602a37f6-9bb3-44e6-b796-8cdad548f0bd" />

5. 

<img width="476" height="29" alt="image" src="https://github.com/user-attachments/assets/15addf50-ec08-4c88-a817-3aa7dc1022f8" />

6. 

<img width="419" height="25" alt="image" src="https://github.com/user-attachments/assets/c72e7e56-4dd8-4316-8e10-c86e49dbf183" />

7. 

<img width="613" height="350" alt="image" src="https://github.com/user-attachments/assets/1ae0be03-e868-4b1d-8960-1ec9712b5888" />

Terminal 2: 

8.

<img width="707" height="365" alt="image" src="https://github.com/user-attachments/assets/aa1ba25f-a469-442a-9f10-6b2c1ee60251" />

9.

<img width="642" height="345" alt="image" src="https://github.com/user-attachments/assets/3e330b0c-cfa3-4bb9-aac6-78ae7ddf07d6" />



Terminal 1:

10. Create control file.

<img width="350" height="19" alt="image" src="https://github.com/user-attachments/assets/b201ea05-e214-4199-a36e-639fbe1cf3b7" />

<img width="896" height="244" alt="image" src="https://github.com/user-attachments/assets/e4f6c6b8-237f-4309-8b7c-789a2c7a400f" />

<img width="686" height="194" alt="image" src="https://github.com/user-attachments/assets/366c1bd1-d1bd-4bb4-aa15-97b2dcbe8e72" />

Terminal 2:

<img width="625" height="264" alt="image" src="https://github.com/user-attachments/assets/03f747b3-4b2d-4a34-8b2b-2a15e8d90634" />

<img width="577" height="353" alt="image" src="https://github.com/user-attachments/assets/0e861860-23a8-42d9-8536-81a6100b18a3" />

<img width="908" height="207" alt="image" src="https://github.com/user-attachments/assets/b82af700-1c8f-4008-bd92-0e50f652f40d" />

<img width="368" height="329" alt="image" src="https://github.com/user-attachments/assets/d8d13ff3-d8d7-4d5e-b325-9e46df23381a" />









