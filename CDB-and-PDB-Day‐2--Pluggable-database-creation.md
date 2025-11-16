Pluggable database creation : Plug and unplug Pluggable Database:

Terminal 1:

<img width="680" height="353" alt="image" src="https://github.com/user-attachments/assets/64c4c91e-d696-4a73-af3e-1ae544de1125" />

<img width="652" height="342" alt="image" src="https://github.com/user-attachments/assets/48483002-4571-4393-8a81-1c2546c07b6e" />

Terminal 2:

<img width="692" height="371" alt="image" src="https://github.com/user-attachments/assets/f4477483-4122-4c9e-a96d-a55cb0c33c94" />

<img width="956" height="221" alt="image" src="https://github.com/user-attachments/assets/aab90c27-c410-4ab4-bc05-b45ca5021c87" />

<img width="674" height="324" alt="image" src="https://github.com/user-attachments/assets/193dc95e-53c7-49cd-a7f8-b5e02007cd1d" />

<img width="611" height="168" alt="image" src="https://github.com/user-attachments/assets/ac86afa5-e472-48be-8314-856aab245f69" />

<img width="668" height="257" alt="image" src="https://github.com/user-attachments/assets/59f940b2-6f54-47b6-9f72-33feb46ba884" />

<img width="869" height="309" alt="image" src="https://github.com/user-attachments/assets/1e6716e5-0b62-4c16-8974-e407738e60b5" />

<img width="490" height="314" alt="image" src="https://github.com/user-attachments/assets/17d29e6c-7053-4a79-bd76-617ec3f41a4d" />

<img width="881" height="364" alt="image" src="https://github.com/user-attachments/assets/fe16719a-7f4e-4899-b82a-419554f3a695" />

<img width="878" height="385" alt="image" src="https://github.com/user-attachments/assets/4aa9c6c3-4293-484b-99c3-42ced9bd0333" />

<img width="936" height="473" alt="image" src="https://github.com/user-attachments/assets/128e00b4-4883-4d20-80e6-5dc04231ac15" />

<img width="917" height="467" alt="image" src="https://github.com/user-attachments/assets/4f489df6-866c-42b7-9101-aaf387df567b" />

<img width="959" height="388" alt="image" src="https://github.com/user-attachments/assets/f25937d0-39f2-4d95-88a3-8ace910d9a11" />

<img width="950" height="361" alt="image" src="https://github.com/user-attachments/assets/c7e7c2dc-d0e2-40bd-9752-6f5690cfb497" />


**To Create a common user in CDB:**

<img width="955" height="366" alt="image" src="https://github.com/user-attachments/assets/91a82b92-0b4b-42cc-8df8-ac16d6bf1727" />

<img width="807" height="360" alt="image" src="https://github.com/user-attachments/assets/15e826ae-326f-4873-ac6d-47cbdfe0a663" />

<img width="753" height="368" alt="image" src="https://github.com/user-attachments/assets/d9dd5959-2167-47d3-a298-aa202088b183" />

<img width="643" height="362" alt="image" src="https://github.com/user-attachments/assets/30c069ed-51c9-46dc-92df-c6f3968fb007" />

<img width="709" height="347" alt="image" src="https://github.com/user-attachments/assets/0455a1aa-7fd4-4ddc-8c9d-a20972725985" />

**Assignment : **

<img width="885" height="364" alt="image" src="https://github.com/user-attachments/assets/eaaf405e-ffda-4a48-8402-3a80a8c57deb" />


Script:

create table dept(
  deptno   number(2,0) not null,
  dname    varchar2(14),
  loc      varchar2(13));
create table emp(
  empno    number(4,0) not null,
  ename    varchar2(10),
  job      varchar2(9),
  mgr      number(4,0),
  hiredate date,
  sal      number(7,2),
  comm     number(7,2),  
  deptno   number(2,0) not null);
create table bonus(
  ename    varchar2(10),
  job      varchar2(9),
  sal      number,
  comm     number);
create table salgrade(
  grade    number,
  losal    number,
  hisal    number);
create table dummy (
  dummy    number);
insert into dummy values (0);
insert into DEPT (DEPTNO, DNAME, LOC)
  select 10, 'ACCOUNTING', 'NEW YORK' from dummy union all
  select 20, 'RESEARCH',   'DALLAS'   from dummy union all
  select 30, 'SALES',      'CHICAGO'  from dummy union all
  select 40, 'OPERATIONS', 'BOSTON'   from dummy;
insert into emp (EMPNO, ENAME, JOB, MGR, HIREDATE, SAL, COMM, DEPTNO)
  select 7839, 'KING',   'PRESIDENT', null, to_date('17-11-1981','dd-mm-yyyy'),    5000, null, 10 from dummy union all
  select 7698, 'BLAKE',  'MANAGER',   7839, to_date('1-5-1981','dd-mm-yyyy'),      2850, null, 30 from dummy union all
  select 7782, 'CLARK',  'MANAGER',   7839, to_date('9-6-1981','dd-mm-yyyy'),      2450, null, 10 from dummy union all
  select 7566, 'JONES',  'MANAGER',   7839, to_date('2-4-1981','dd-mm-yyyy'),      2975, null, 20 from dummy union all
  select 7788, 'SCOTT',  'ANALYST',   7566, to_date('13-JUL-87','dd-mm-rr') - 85,  3000, null, 20 from dummy union all
  select 7902, 'FORD',   'ANALYST',   7566, to_date('3-12-1981','dd-mm-yyyy'),     3000, null, 20 from dummy union all
  select 7369, 'SMITH',  'CLERK',     7902, to_date('17-12-1980','dd-mm-yyyy'),     800, null, 20 from dummy union all
  select 7499, 'ALLEN',  'SALESMAN',  7698, to_date('20-2-1981','dd-mm-yyyy'),     1600,  300, 30 from dummy union all
  select 7521, 'WARD',   'SALESMAN',  7698, to_date('22-2-1981','dd-mm-yyyy'),     1250,  500, 30 from dummy union all
  select 7654, 'MARTIN', 'SALESMAN',  7698, to_date('28-9-1981','dd-mm-yyyy'),     1250, 1400, 30 from dummy union all
  select 7844, 'TURNER', 'SALESMAN',  7698, to_date('8-9-1981','dd-mm-yyyy'),      1500,    0, 30 from dummy union all
  select 7876, 'ADAMS',  'CLERK',     7788, to_date('13-JUL-87', 'dd-mm-rr') - 51, 1100, null, 20 from dummy union all
  select 7900, 'JAMES',  'CLERK',     7698, to_date('3-12-1981','dd-mm-yyyy'),      950, null, 30 from dummy union all
  select 7934, 'MILLER', 'CLERK',     7782, to_date('23-1-1982','dd-mm-yyyy'),     1300, null, 10 from dummy;
insert into salgrade
  select 1,  700, 1200 from dummy union all
  select 2, 1201, 1400 from dummy union all
  select 3, 1401, 2000 from dummy union all
  select 4, 2001, 3000 from dummy union all
  select 5, 3001, 9999 from dummy;
commit;

<img width="767" height="364" alt="image" src="https://github.com/user-attachments/assets/df5a4c1a-8283-4b88-87d9-1b397649520b" />

<img width="659" height="367" alt="image" src="https://github.com/user-attachments/assets/03ec4f70-6383-4afc-9078-d58a217add3d" />

<img width="761" height="356" alt="image" src="https://github.com/user-attachments/assets/fc5f7ec7-dc8a-44b6-aefa-232956f30a9d" />

<img width="749" height="368" alt="image" src="https://github.com/user-attachments/assets/e74ef732-e734-462f-ba06-a365b90cca60" />

<img width="818" height="371" alt="image" src="https://github.com/user-attachments/assets/78a0d42d-be9e-4258-88c2-a1c520c5a4f5" />











