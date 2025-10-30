**Audit Trail:**

An Audit Trail is a record of all actions and changes that happen inside the Oracle database.

It keeps track of who did what, when, and from where.

For example:

Who logged into the database

What commands were executed (like INSERT, DELETE, UPDATE, etc.)

When the action happened

Which data or object was affected

**Purpose of an Audit Trail**

The main goals of auditing are:

Security : Detect unauthorized or suspicious activity.

Accountability: Identify which user performed which action.

Monitoring: Track user activity and database usage.

Compliance: Meet legal or company security requirements (like GDPR, HIPAA, etc.)

Troubleshooting: Find the reason for data changes or errors.

**How It Works**

When auditing is enabled, Oracle records every audited action.

These audit records are stored in special files or tables called the audit trail.

DBAs can later query or review these records to see what happened.

**Where Are Audit Trails Stored?**

Audit trails can be stored in:

1. Database tables (like SYS.AUD$ or UNIFIED_AUDIT_TRAIL)

2. Operating System files (in /adump directory)

3. XML files

**Types Of Audit : **

**1. Standards Audit :**

Standard Audit (also called Traditional Audit) means auditing the basic user actions in the database such as logins, logouts, table access, or SQL 

commands like SELECT, INSERT, UPDATE, or DELETE.

It is the oldest and simplest form of auditing in Oracle.

* Purpose of Standard Audit : 

It helps the DBA to track who did what and when in the database.
For example:

* Who logged in to the database

* Which table they accessed

* What kind of operation they performed

* When the operation happened


**2. Value Based Audit: **

* Value-Based Auditing (VBA) means auditing or recording changes in a table based on the actual values of the data that is, when a specific column or 

value is modified.

* Example : Let’s say you have an EMPLOYEES table with a column called SALARY.

You don’t want to audit all updates —you only want to audit when someone changes the salary.

You can set up a Value-Based Audit so that it records only those updates.

So, if a user updates the name or department, it won’t record anything.

But if they update the salary, it will record that action.

So instead of auditing every action, Oracle audits only when the data changes in a certain way.

* Value-Based Auditing is usually done by:

1. Creating a database trigger on the table

2. The trigger checks the old and new values of the column

3. If a specific value changes, it writes an entry to an audit table



**3. Fine- Grained Auditing (FGA):**

Fine-Grained Auditing (FGA) means auditing specific rows and columns of a table —not the entire table or every user action.

It allows you to audit only when certain conditions are met — for example, when a user views or changes sensitive data like salary or account number.

Purpose of FGA

Regular (standard) auditing records every SELECT, INSERT, UPDATE, or DELETE.

But sometimes, you only want to know when someone accesses confidential data.

That’s where FGA helps — it’s “smart auditing”, triggered only under specific conditions.

Example to Understand : 

Suppose you have a table:

HR.EMPLOYEES (EMP_ID, NAME, DEPT, SALARY)


You want to audit only when someone selects the SALARY column.

You can create an FGA policy that captures this activity.


**Practical:**
1. 

<img width="581" height="272" alt="image" src="https://github.com/user-attachments/assets/68a5fc19-e6c1-49b0-925a-6db462151c31" />

DB means Database Auditing.

When **audit_trail = DB**, Oracle keeps a record of all audited actions (like logins, SELECTs, DELETEs, etc.) inside the database tables, not in the

operating system files.

If You Change **audit_trail = DB to audit_trail = DB,EXTENDED**

It means Oracle will still store audit records in the database (like before) but with extra details — such as:

* The exact SQL statement executed

* The values of bind variables used in the SQL

* DB,EXTENDED = “Store audit data in the database with full SQL details.”

So compared to normal DB, this gives you more complete information about what exactly the user did.

🔹 Example

Suppose you enable auditing for DELETEs:

AUDIT DELETE TABLE BY HR;

If audit_trail = DB

Oracle stores:

Username

Object name

Action (DELETE)

Timestamp

If audit_trail = DB,EXTENDED

Oracle stores everything above, plus:

The SQL text → e.g., DELETE FROM EMPLOYEES WHERE EMP_ID = :B1

The bind value used → e.g., :B1 = 105

✅ So now you can see exactly which row was deleted and what query was executed.

2. To check the audit trail destination:

<img width="594" height="77" alt="image" src="https://github.com/user-attachments/assets/a82db629-cbec-46d3-adfe-f394b0e89533" />

3.

<img width="650" height="281" alt="image" src="https://github.com/user-attachments/assets/7383ebaa-723b-4d48-afef-dc7f601a30af" />

<img width="676" height="208" alt="image" src="https://github.com/user-attachments/assets/ea4f612c-bc15-4f29-a7ea-bb006775dbde" />

<img width="873" height="341" alt="image" src="https://github.com/user-attachments/assets/d4d35e8b-1a2f-40c2-b6f7-eec07d915148" />

<img width="959" height="231" alt="image" src="https://github.com/user-attachments/assets/dfc3ccf6-44e5-4f70-b6c6-e8756d2daa38" />

<img width="578" height="314" alt="image" src="https://github.com/user-attachments/assets/274b4e71-d43e-41c4-b803-4a827411caee" />

<img width="507" height="278" alt="image" src="https://github.com/user-attachments/assets/153dc92b-e0d5-438a-a724-48cf28673f99" />

Terminal 3:

<img width="788" height="333" alt="image" src="https://github.com/user-attachments/assets/80a80db6-853d-4c6d-bf00-7f5b681efaa7" />

Terminal 1:

<img width="752" height="235" alt="image" src="https://github.com/user-attachments/assets/8d69f4d7-4440-4583-976c-21b66edad17b" />

Terminal 3:

<img width="411" height="112" alt="image" src="https://github.com/user-attachments/assets/423a832e-7aa3-4005-b2f4-38076df09edb" />

Terminal 1:

<img width="758" height="71" alt="image" src="https://github.com/user-attachments/assets/3703033b-2cc6-4023-b846-1e87623fd875" />


Terminal 3: 

<img width="688" height="317" alt="image" src="https://github.com/user-attachments/assets/70b0a501-dfd7-44db-83ed-b1eb35e42f97" />






