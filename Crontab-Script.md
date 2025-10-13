Crontab=utility and pseudo link.


<img width="657" height="233" alt="image" src="https://github.com/user-attachments/assets/db254197-1008-4a80-8a26-ec3b2dbca2b4" />

[oracle@localhost ~]$ cd /u02
[oracle@localhost u02]$ ll
total 4
drwxrwxr-x. 2 oracle oinstall 4096 Sep 18 22:32 expdp_bkp
[oracle@localhost u02]$ vi rmanbackup.sh
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin
rman target / << EOF
run
{
backup database plus archivelog;
}
EOF

[oracle@localhost u02]$ chmod 775 rmanbackup.sh
[oracle@localhost u02]$ ./rmanbackup.sh

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 13 21:35:35 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=617854511)

RMAN> 2> 3> 4> 

Starting backup at 13-OCT-25
current log archived
using target database control file instead of recovery catalog
allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=51 device type=DISK
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=5 RECID=1 STAMP=1206089054
input archived log thread=1 sequence=6 RECID=2 STAMP=1206136649
input archived log thread=1 sequence=7 RECID=3 STAMP=1206398097
input archived log thread=1 sequence=8 RECID=4 STAMP=1206617607
input archived log thread=1 sequence=9 RECID=5 STAMP=1206635707
input archived log thread=1 sequence=10 RECID=6 STAMP=1207218329
input archived log thread=1 sequence=11 RECID=7 STAMP=1208991194
input archived log thread=1 sequence=12 RECID=8 STAMP=1208991221
input archived log thread=1 sequence=13 RECID=9 STAMP=1209120474
input archived log thread=1 sequence=14 RECID=10 STAMP=1209392085
input archived log thread=1 sequence=15 RECID=11 STAMP=1209549223
input archived log thread=1 sequence=16 RECID=12 STAMP=1209891014
input archived log thread=1 sequence=17 RECID=13 STAMP=1211839447
input archived log thread=1 sequence=18 RECID=14 STAMP=1211840886
input archived log thread=1 sequence=19 RECID=15 STAMP=1211840905
input archived log thread=1 sequence=20 RECID=16 STAMP=1211871779
input archived log thread=1 sequence=21 RECID=17 STAMP=1212184608
input archived log thread=1 sequence=22 RECID=18 STAMP=1212575896
input archived log thread=1 sequence=23 RECID=19 STAMP=1212576028
input archived log thread=1 sequence=24 RECID=20 STAMP=1212579880
input archived log thread=1 sequence=25 RECID=21 STAMP=1212742668
input archived log thread=1 sequence=26 RECID=22 STAMP=1213010841
input archived log thread=1 sequence=27 RECID=23 STAMP=1213069093
input archived log thread=1 sequence=28 RECID=24 STAMP=1213094726
input archived log thread=1 sequence=29 RECID=25 STAMP=1213178064
input archived log thread=1 sequence=30 RECID=26 STAMP=1213827890
input archived log thread=1 sequence=31 RECID=27 STAMP=1214429737
channel ORA_DISK_1: starting piece 1 at 13-OCT-25
channel ORA_DISK_1: finished piece 1 at 13-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213538_ngt8tlbp_.bkp tag=TAG20251013T213538 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:07
Finished backup at 13-OCT-25

Starting backup at 13-OCT-25
using channel ORA_DISK_1
channel ORA_DISK_1: starting full datafile backup set
channel ORA_DISK_1: specifying datafile(s) in backup set
input datafile file number=00011 name=/u01/app/oracle/oradata/PROD/undotbs03.dbf
input datafile file number=00001 name=/u01/app/oracle/oradata/PROD/system01.dbf
input datafile file number=00003 name=/u01/app/oracle/oradata/PROD/sysaux01.dbf
input datafile file number=00004 name=/u01/app/oracle/oradata/PROD/undotbs01.dbf
input datafile file number=00010 name=/u01/app/oracle/oradata/PROD/sha_temp01.dbf
input datafile file number=00009 name=/u01/app/oracle/oradata/PROD/stoxk01.dbf
input datafile file number=00002 name=/u01/app/oracle/oradata/prod/dev01.dbf
input datafile file number=00005 name=/u01/app/oracle/oradata/PROD/sha01.dbf
input datafile file number=00008 name=/u01/app/oracle/oradata/prod/dev02.dbf
input datafile file number=00012 name=/u01/app/oracle/oradata/prod/sha101.dbf
input datafile file number=00007 name=/u01/app/oracle/oradata/PROD/users01.dbf
channel ORA_DISK_1: starting piece 1 at 13-OCT-25
channel ORA_DISK_1: finished piece 1 at 13-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T213545_ngt8tsvs_.bkp tag=TAG20251013T213545 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:25
Finished backup at 13-OCT-25

Starting backup at 13-OCT-25
current log archived
using channel ORA_DISK_1
channel ORA_DISK_1: starting archived log backup set
channel ORA_DISK_1: specifying archived log(s) in backup set
input archived log thread=1 sequence=32 RECID=28 STAMP=1214429770
channel ORA_DISK_1: starting piece 1 at 13-OCT-25
channel ORA_DISK_1: finished piece 1 at 13-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213610_ngt8vm1q_.bkp tag=TAG20251013T213610 comment=NONE
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 13-OCT-25

Starting Control File and SPFILE Autobackup at 13-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214429772_ngt8vnbj_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 13-OCT-25

RMAN> 

Recovery Manager complete.

[oracle@localhost u02]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost u02]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 13 21:38:48 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=617854511)

RMAN> list backup
2> ;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
25      Full    1.24G      DISK        00:00:06     14-SEP-25      
        BP Key: 25   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T222810
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222810_ndfx12db_.bkp
  List of Datafiles in backup set 25
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  2       Full 3374725    14-SEP-25              NO    
  3       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sha01.dbf
  7       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf
  8       Full 3374725    14-SEP-25              NO    
  9       Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/stoxk01.dbf
  10      Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sha_temp01.dbf
  11      Full 3374725    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs03.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
26      4.50K      DISK        00:00:00     14-SEP-25      
        BP Key: 26   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T222826
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T222826_ndfx1l94_.bkp

  List of Archived Logs in backup set 26
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    19      3374709    14-SEP-25 3374736    14-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
27      Full    10.20M     DISK        00:00:00     14-SEP-25      
        BP Key: 27   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T222827
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840907_ndfx1mw5_.bkp
  SPFILE Included: Modification time: 14-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3374749      Ckp time: 14-SEP-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
28      103.51M    DISK        00:00:01     14-SEP-25      
        BP Key: 28   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T223027
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T223027_ndfx5cv7_.bkp

  List of Archived Logs in backup set 28
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    17      3233540    23-AUG-25 3371345    14-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
29      Full    10.20M     DISK        00:00:01     14-SEP-25      
        BP Key: 29   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T223028
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841028_ndfx5f1d_.bkp
  SPFILE Included: Modification time: 14-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3374836      Ckp time: 14-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
30      Incr 0  1.25G      DISK        00:00:05     14-SEP-25      
        BP Key: 30   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T223718
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnnd0_TAG20250914T223718_ndfxl6b3_.bkp
  List of Datafiles in backup set 30
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  2    0  Incr 3375739    14-SEP-25              NO    
  3    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sha01.dbf
  7    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf
  8    0  Incr 3375739    14-SEP-25              NO    
  9    0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/stoxk01.dbf
  10   0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/sha_temp01.dbf
  11   0  Incr 3375739    14-SEP-25              NO    /u01/app/oracle/oradata/PROD/undotbs03.dbf

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
31      Full    10.20M     DISK        00:00:00     14-SEP-25      
        BP Key: 31   Status: AVAILABLE  Compressed: NO  Tag: TAG20250914T223725
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841445_ndfxlff3_.bkp
  SPFILE Included: Modification time: 14-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 3375749      Ckp time: 14-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
32      Full    10.20M     DISK        00:00:01     30-SEP-25      
        BP Key: 32   Status: AVAILABLE  Compressed: NO  Tag: TAG20250930T103932
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213180772_nfpsjf19_.bkp
  SPFILE Included: Modification time: 30-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4257292      Ckp time: 30-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
33      Full    10.20M     DISK        00:00:00     30-SEP-25      
        BP Key: 33   Status: AVAILABLE  Compressed: NO  Tag: TAG20250930T104935
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213181375_nfpt37gt_.bkp
  SPFILE Included: Modification time: 30-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4257729      Ckp time: 30-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
34      Full    10.20M     DISK        00:00:00     30-SEP-25      
        BP Key: 34   Status: AVAILABLE  Compressed: NO  Tag: TAG20250930T110438
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213182278_nfptzgod_.bkp
  SPFILE Included: Modification time: 30-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4258201      Ckp time: 30-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
35      Full    10.20M     DISK        00:00:00     30-SEP-25      
        BP Key: 35   Status: AVAILABLE  Compressed: NO  Tag: TAG20250930T124921
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213188561_nfq13sfn_.bkp
  SPFILE Included: Modification time: 30-SEP-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4260700      Ckp time: 30-SEP-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
36      Full    10.20M     DISK        00:00:00     06-OCT-25      
        BP Key: 36   Status: AVAILABLE  Compressed: NO  Tag: TAG20251006T223449
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_06/o1_mf_s_1213828489_ng7xokwz_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4410194      Ckp time: 06-OCT-25

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
37      1.40G      DISK        00:00:04     13-OCT-25      
        BP Key: 37   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T213538
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213538_ngt8tlbp_.bkp

  List of Archived Logs in backup set 37
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    5       2013875    09-JUL-25 2138018    10-JUL-25
  1    6       2138018    10-JUL-25 2272892    10-JUL-25
  1    7       2272892    10-JUL-25 2417383    13-JUL-25
  1    8       2417383    13-JUL-25 2529717    16-JUL-25
  1    9       2529717    16-JUL-25 2536239    16-JUL-25
  1    10      2536239    16-JUL-25 2638997    23-JUL-25
  1    11      2638997    23-JUL-25 2780938    12-AUG-25
  1    12      2780938    12-AUG-25 2782295    12-AUG-25
  1    13      2782295    12-AUG-25 2887805    14-AUG-25
  1    14      2887805    14-AUG-25 2995716    17-AUG-25
  1    15      2995716    17-AUG-25 3131050    19-AUG-25
  1    16      3131050    19-AUG-25 3233540    23-AUG-25
  1    17      3233540    23-AUG-25 3371345    14-SEP-25
  1    18      3371345    14-SEP-25 3374709    14-SEP-25
  1    19      3374709    14-SEP-25 3374736    14-SEP-25
  1    20      3374736    14-SEP-25 3376764    15-SEP-25
  1    21      3376764    15-SEP-25 3492905    18-SEP-25
  1    22      3492905    18-SEP-25 3648592    23-SEP-25
  1    23      3648592    23-SEP-25 3749905    23-SEP-25
  1    24      3749905    23-SEP-25 3754572    23-SEP-25
  1    25      3754572    23-SEP-25 3865382    25-SEP-25
  1    26      3865382    25-SEP-25 3976164    28-SEP-25
  1    27      3976164    28-SEP-25 4030091    29-SEP-25
  1    28      4030091    29-SEP-25 4131631    29-SEP-25
  1    29      4131631    29-SEP-25 4254079    30-SEP-25
  1    30      4254079    30-SEP-25 4400106    06-OCT-25
  1    31      4400106    06-OCT-25 4434770    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
38      Full    1.28G      DISK        00:00:17     13-OCT-25      
        BP Key: 38   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T213545
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T213545_ngt8tsvs_.bkp
  List of Datafiles in backup set 38
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  2       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/prod/dev01.dbf
  3       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha01.dbf
  7       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf
  8       Full 4257904    30-SEP-25              NO    /u01/app/oracle/oradata/prod/dev02.dbf
  9       Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/stoxk01.dbf
  10      Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha_temp01.dbf
  11      Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs03.dbf
  12      Full 4434795    13-OCT-25              NO    /u01/app/oracle/oradata/prod/sha101.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
39      34.50K     DISK        00:00:00     13-OCT-25      
        BP Key: 39   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T213610
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213610_ngt8vm1q_.bkp

  List of Archived Logs in backup set 39
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    32      4434770    13-OCT-25 4434888    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
40      Full    10.20M     DISK        00:00:00     13-OCT-25      
        BP Key: 40   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T213612
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214429772_ngt8vnbj_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4434901      Ckp time: 13-OCT-25

RMAN> delete backup
2> ;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=111 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
25      25      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222810_ndfx12db_.bkp
26      26      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T222826_ndfx1l94_.bkp
27      27      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840907_ndfx1mw5_.bkp
28      28      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T223027_ndfx5cv7_.bkp
29      29      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841028_ndfx5f1d_.bkp
30      30      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnnd0_TAG20250914T223718_ndfxl6b3_.bkp
31      31      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841445_ndfxlff3_.bkp
32      32      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213180772_nfpsjf19_.bkp
33      33      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213181375_nfpt37gt_.bkp
34      34      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213182278_nfptzgod_.bkp
35      35      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213188561_nfq13sfn_.bkp
36      36      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_06/o1_mf_s_1213828489_ng7xokwz_.bkp
37      37      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213538_ngt8tlbp_.bkp
38      38      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T213545_ngt8tsvs_.bkp
39      39      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213610_ngt8vm1q_.bkp
40      40      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214429772_ngt8vnbj_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnndf_TAG20250914T222810_ndfx12db_.bkp RECID=25 STAMP=1211840890
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T222826_ndfx1l94_.bkp RECID=26 STAMP=1211840906
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211840907_ndfx1mw5_.bkp RECID=27 STAMP=1211840907
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_annnn_TAG20250914T223027_ndfx5cv7_.bkp RECID=28 STAMP=1211841027
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841028_ndfx5f1d_.bkp RECID=29 STAMP=1211841029
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_09_14/o1_mf_nnnd0_TAG20250914T223718_ndfxl6b3_.bkp RECID=30 STAMP=1211841438
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_14/o1_mf_s_1211841445_ndfxlff3_.bkp RECID=31 STAMP=1211841445
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213180772_nfpsjf19_.bkp RECID=32 STAMP=1213180773
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213181375_nfpt37gt_.bkp RECID=33 STAMP=1213181375
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213182278_nfptzgod_.bkp RECID=34 STAMP=1213182278
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_09_30/o1_mf_s_1213188561_nfq13sfn_.bkp RECID=35 STAMP=1213188561
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_06/o1_mf_s_1213828489_ng7xokwz_.bkp RECID=36 STAMP=1213828489
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213538_ngt8tlbp_.bkp RECID=37 STAMP=1214429738
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T213545_ngt8tsvs_.bkp RECID=38 STAMP=1214429745
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T213610_ngt8vm1q_.bkp RECID=39 STAMP=1214429771
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214429772_ngt8vnbj_.bkp RECID=40 STAMP=1214429772
Deleted 16 objects


RMAN> list backup
2> ;

specification does not match any backup in the repository

[oracle@localhost u02]$ crontab -l
no crontab for oracle
[oracle@localhost u02]$ crontab -e

50 21 * * * /u02/rmanbackup.sh > /u02/output.log

:wq!

[oracle@localhost u02]$ ll
total 12
drwxrwxr-x. 2 oracle oinstall 4096 Sep 18 22:32 expdp_bkp
-rw-r--r--. 1 oracle oinstall 2975 Oct 13 21:50 output.log
-rwxrwxr-x. 1 oracle oinstall  183 Oct 13 21:34 rmanbackup.sh
[oracle@localhost u02]$ tail -f output.log
channel ORA_DISK_1: backup set complete, elapsed time: 00:00:01
Finished backup at 13-OCT-25

Starting Control File and SPFILE Autobackup at 13-OCT-25
piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214430614_ngt9oz0j_.bkp comment=NONE
Finished Control File and SPFILE Autobackup at 13-OCT-25

[oracle@localhost u02]$ . oraenv
ORACLE_SID = [prod] ? prod
The Oracle base remains unchanged with value /u01/app/oracle
[oracle@localhost u02]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 13 21:51:35 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=617854511)

RMAN> list backup
2> ;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
41      693.58M    DISK        00:00:01     13-OCT-25      
        BP Key: 41   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215003
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215003_ngt9omky_.bkp

  List of Archived Logs in backup set 41
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    19      3374709    14-SEP-25 3374736    14-SEP-25
  1    20      3374736    14-SEP-25 3376764    15-SEP-25
  1    21      3376764    15-SEP-25 3492905    18-SEP-25
  1    22      3492905    18-SEP-25 3648592    23-SEP-25
  1    23      3648592    23-SEP-25 3749905    23-SEP-25
  1    24      3749905    23-SEP-25 3754572    23-SEP-25
  1    25      3754572    23-SEP-25 3865382    25-SEP-25
  1    26      3865382    25-SEP-25 3976164    28-SEP-25
  1    27      3976164    28-SEP-25 4030091    29-SEP-25
  1    28      4030091    29-SEP-25 4131631    29-SEP-25
  1    29      4131631    29-SEP-25 4254079    30-SEP-25
  1    30      4254079    30-SEP-25 4400106    06-OCT-25
  1    31      4400106    06-OCT-25 4434770    13-OCT-25
  1    32      4434770    13-OCT-25 4434888    13-OCT-25
  1    33      4434888    13-OCT-25 4435819    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
42      Full    1.28G      DISK        00:00:04     13-OCT-25      
        BP Key: 42   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215006
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T215006_ngt9opqv_.bkp
  List of Datafiles in backup set 42
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  2       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/prod/dev01.dbf
  3       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha01.dbf
  7       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf
  8       Full 4257904    30-SEP-25              NO    /u01/app/oracle/oradata/prod/dev02.dbf
  9       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/stoxk01.dbf
  10      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha_temp01.dbf
  11      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs03.dbf
  12      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/prod/sha101.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
43      6.00K      DISK        00:00:00     13-OCT-25      
        BP Key: 43   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215013
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215013_ngt9oxvc_.bkp

  List of Archived Logs in backup set 43
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    34      4435819    13-OCT-25 4435846    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
44      Full    10.20M     DISK        00:00:01     13-OCT-25      
        BP Key: 44   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215014
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214430614_ngt9oz0j_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4435859      Ckp time: 13-OCT-25


# Assignment : Schedule a task to take a backup on Tuesday morning 2 am. and output should be present in output.log file.

[oracle@localhost u02]$ rman target /

Recovery Manager: Release 19.0.0.0.0 - Production on Mon Oct 13 22:03:31 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

connected to target database: PROD (DBID=617854511)

RMAN> list backup;

using target database control file instead of recovery catalog

List of Backup Sets
===================


BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
41      693.58M    DISK        00:00:01     13-OCT-25      
        BP Key: 41   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215003
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215003_ngt9omky_.bkp

  List of Archived Logs in backup set 41
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    19      3374709    14-SEP-25 3374736    14-SEP-25
  1    20      3374736    14-SEP-25 3376764    15-SEP-25
  1    21      3376764    15-SEP-25 3492905    18-SEP-25
  1    22      3492905    18-SEP-25 3648592    23-SEP-25
  1    23      3648592    23-SEP-25 3749905    23-SEP-25
  1    24      3749905    23-SEP-25 3754572    23-SEP-25
  1    25      3754572    23-SEP-25 3865382    25-SEP-25
  1    26      3865382    25-SEP-25 3976164    28-SEP-25
  1    27      3976164    28-SEP-25 4030091    29-SEP-25
  1    28      4030091    29-SEP-25 4131631    29-SEP-25
  1    29      4131631    29-SEP-25 4254079    30-SEP-25
  1    30      4254079    30-SEP-25 4400106    06-OCT-25
  1    31      4400106    06-OCT-25 4434770    13-OCT-25
  1    32      4434770    13-OCT-25 4434888    13-OCT-25
  1    33      4434888    13-OCT-25 4435819    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
42      Full    1.28G      DISK        00:00:04     13-OCT-25      
        BP Key: 42   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215006
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T215006_ngt9opqv_.bkp
  List of Datafiles in backup set 42
  File LV Type Ckp SCN    Ckp Time  Abs Fuz SCN Sparse Name
  ---- -- ---- ---------- --------- ----------- ------ ----
  1       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/system01.dbf
  2       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/prod/dev01.dbf
  3       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sysaux01.dbf
  4       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs01.dbf
  5       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha01.dbf
  7       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/users01.dbf
  8       Full 4257904    30-SEP-25              NO    /u01/app/oracle/oradata/prod/dev02.dbf
  9       Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/stoxk01.dbf
  10      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/sha_temp01.dbf
  11      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/PROD/undotbs03.dbf
  12      Full 4435838    13-OCT-25              NO    /u01/app/oracle/oradata/prod/sha101.dbf

BS Key  Size       Device Type Elapsed Time Completion Time
------- ---------- ----------- ------------ ---------------
43      6.00K      DISK        00:00:00     13-OCT-25      
        BP Key: 43   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215013
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215013_ngt9oxvc_.bkp

  List of Archived Logs in backup set 43
  Thrd Seq     Low SCN    Low Time  Next SCN   Next Time
  ---- ------- ---------- --------- ---------- ---------
  1    34      4435819    13-OCT-25 4435846    13-OCT-25

BS Key  Type LV Size       Device Type Elapsed Time Completion Time
------- ---- -- ---------- ----------- ------------ ---------------
44      Full    10.20M     DISK        00:00:01     13-OCT-25      
        BP Key: 44   Status: AVAILABLE  Compressed: NO  Tag: TAG20251013T215014
        Piece Name: /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214430614_ngt9oz0j_.bkp
  SPFILE Included: Modification time: 06-OCT-25
  SPFILE db_unique_name: PROD
  Control File Included: Ckp SCN: 4435859      Ckp time: 13-OCT-25

RMAN> delete backup;

allocated channel: ORA_DISK_1
channel ORA_DISK_1: SID=111 device type=DISK

List of Backup Pieces
BP Key  BS Key  Pc# Cp# Status      Device Type Piece Name
------- ------- --- --- ----------- ----------- ----------
41      41      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215003_ngt9omky_.bkp
42      42      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T215006_ngt9opqv_.bkp
43      43      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215013_ngt9oxvc_.bkp
44      44      1   1   AVAILABLE   DISK        /u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214430614_ngt9oz0j_.bkp

Do you really want to delete the above objects (enter YES or NO)? yes
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215003_ngt9omky_.bkp RECID=41 STAMP=1214430603
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_nnndf_TAG20251013T215006_ngt9opqv_.bkp RECID=42 STAMP=1214430606
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/backupset/2025_10_13/o1_mf_annnn_TAG20251013T215013_ngt9oxvc_.bkp RECID=43 STAMP=1214430613
deleted backup piece
backup piece handle=/u01/app/oracle/fast_recovery_area/PROD/autobackup/2025_10_13/o1_mf_s_1214430614_ngt9oz0j_.bkp RECID=44 STAMP=1214430615
Deleted 4 objects


RMAN> list backup;

specification does not match any backup in the repository

[oracle@localhost u02]$ crontab -l
50 21 * * * /u02/rmanbackup.sh > /u02/output.log

[oracle@localhost u02]$ crontab -e
#50 21 * * * /u02/rmanbackup.sh > /u02/output.log
00 02 14 10 * /u01/rmanbackup.sh > /u02/output.log



If We want to take a backup on daily basis at the same time i.e on 50 21 * * *, then we have to put / before time.

[oracle@localhost u02]$ crontab -e
/50 21 * * * /u02/rmanbackup.sh > /u02/output.log

:wq!

_**Logical Backup:**_

_**Terminal 1:**_


[oracle@localhost u02]$ ll
total 16
drwxrwxr-x. 2 oracle oinstall 4096 Sep 18 22:32 expdp_bkp
-rw-r--r--. 1 oracle oinstall 4149 Oct 13 21:50 output.log
-rwxrwxr-x. 1 oracle oinstall  183 Oct 13 21:34 rmanbackup.sh
[oracle@localhost u02]$ cd expdp_bkp
[oracle@localhost expdp_bkp]$ ll
total 10404
-rw-r-----. 1 oracle oinstall  221184 Sep 18 22:26 emp_scott__prod.dmp
-rw-r--r--. 1 oracle oinstall    1643 Sep 18 22:33 export.log
-rw-r-----. 1 oracle oinstall 4829184 Sep 18 22:20 full1_prod.dmp
-rw-r-----. 1 oracle oinstall 4829184 Sep 18 22:07 full_prod.dmp
-rw-r--r--. 1 oracle oinstall   11910 Sep 18 22:20 full_prod.log
-rw-r-----. 1 oracle oinstall  450560 Sep 18 22:31 scott_prod.dmp
-rw-r-----. 1 oracle oinstall  290816 Sep 18 22:33 users__prod.dmp
[oracle@localhost expdp_bkp]$ rm *
[oracle@localhost expdp_bkp]$ pwd
/u02/expdp_bkp
[oracle@localhost expdp_bkp]$ ll
total 0

**_Terminal 2_**

[oracle@localhost expdp_bkp]$ . oraenv
ORACLE_SID = [oracle] ? prod
The Oracle base has been set to /u01/app/oracle
[oracle@localhost expdp_bkp]$ sqlplus / as sysdba

SQL*Plus: Release 19.0.0.0.0 - Production on Mon Oct 13 22:25:08 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle.  All rights reserved.


Connected to:
Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Version 19.3.0.0.0

SQL> create or replace directory sha as'/u02/expdp_bkp';           

Directory created.

SQL> grant read,write on sha to system;
grant read,write on sha to system
                    *
ERROR at line 1:
ORA-00942: table or view does not exist


SQL> grant read, write on directory sha as '/u02/expdp_bkp';
grant read, write on directory sha as '/u02/expdp_bkp'
                                   *
ERROR at line 1:
ORA-00905: missing keyword


SQL> grant read, write on directory sha to system;

Grant succeeded.

_**Terminal 1**_:

[oracle@localhost expdp_bkp]$ pwd
/u02/expdp_bkp
[oracle@localhost expdp_bkp]$ ll
total 0
[oracle@localhost expdp_bkp]$ vi schema_scott.sh

[oracle@localhost expdp_bkp]$ cat  schema_scott.sh
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin

expdp system/oracle directory=sha dumpfile=schema_scott.dmp schemas=scott

oracle@localhost expdp_bkp]$ chmod 775 schema_scott.sh
[oracle@localhost expdp_bkp]$ ll
total 4
-rwxrwxr-x. 1 oracle oinstall 193 Oct 13 22:39 schema_scott.sh

[oracle@localhost expdp_bkp]$ ./schema_scott.sh

Export: Release 19.0.0.0.0 - Production on Mon Oct 13 22:42:57 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
Starting "SYSTEM"."SYS_EXPORT_SCHEMA_01":  system/******** directory=sha dumpfile=schema_scott.dmp schemas=scott 
Processing object type SCHEMA_EXPORT/TABLE/TABLE_DATA
Processing object type SCHEMA_EXPORT/TABLE/INDEX/STATISTICS/INDEX_STATISTICS
Processing object type SCHEMA_EXPORT/TABLE/STATISTICS/TABLE_STATISTICS
Processing object type SCHEMA_EXPORT/STATISTICS/MARKER
Processing object type SCHEMA_EXPORT/USER
Processing object type SCHEMA_EXPORT/SYSTEM_GRANT
Processing object type SCHEMA_EXPORT/ROLE_GRANT
Processing object type SCHEMA_EXPORT/DEFAULT_ROLE
Processing object type SCHEMA_EXPORT/PRE_SCHEMA/PROCACT_SCHEMA
Processing object type SCHEMA_EXPORT/TABLE/TABLE
Processing object type SCHEMA_EXPORT/TABLE/GRANT/OWNER_GRANT/OBJECT_GRANT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/CONSTRAINT
Processing object type SCHEMA_EXPORT/TABLE/CONSTRAINT/REF_CONSTRAINT
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
  /u02/expdp_bkp/schema_scott.dmp
Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed at Mon Oct 13 22:43:26 2025 elapsed 0 00:00:27

[oracle@localhost expdp_bkp]$ crontab -e

#50 21 * * * /u02/rmanbackup.sh > /u02/output.log
00 02 14 10 * /u02/rmanbackup.sh > /u02/output.log

51 22  * * * /u02/expdp_bkp/schema_scott.sh > /u02/expdp_bkp/output.log 2>&1

[oracle@localhost expdp_bkp]$ ll
total 456
-rw-r--r--. 1 oracle oinstall    437 Oct 13 22:51 export.log
-rw-r--r--. 1 oracle oinstall    465 Oct 13 22:51 output.log
-rw-r-----. 1 oracle oinstall 450560 Oct 13 22:43 schema_scott.dmp
-rwxrwxr-x. 1 oracle oinstall    193 Oct 13 22:39 schema_scott.sh
[oracle@localhost expdp_bkp]$ tail -f output.log
Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.

Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
ORA-39001: invalid argument value
ORA-39000: bad dump file specification
ORA-31641: unable to create dump file "/u02/expdp_bkp/schema_scott.dmp"
ORA-27038: created file already exists
Additional information: 1


^Z
[2]+  Stopped                 tail -f output.log
[oracle@localhost expdp_bkp]$ tail -f export.log
Export: Release 19.0.0.0.0 - Production on Mon Oct 13 22:51:02 2025
Version 19.3.0.0.0

Copyright (c) 1982, 2019, Oracle and/or its affiliates.  All rights reserved.
;;; 
Connected to: Oracle Database 19c Enterprise Edition Release 19.0.0.0.0 - Production
ORA-39000: bad dump file specification
ORA-31641: unable to create dump file "/u02/expdp_bkp/schema_scott.dmp"
ORA-27038: created file already exists
Additional information: 1
^Z
[3]+  Stopped                 tail -f export.log
[oracle@localhost expdp_bkp]$ cat  schema_scott.sh
export ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
export ORACLE_SID=prod
export PATH=$PATH:$ORACLE_HOME/bin

expdp system/oracle directory=sha dumpfile=schema_scott.dmp schemas=scott

[oracle@localhost expdp_bkp]$ vi schema_scott.sh
[oracle@localhost expdp_bkp]$ crontab -e
crontab: installing new crontab
[oracle@localhost expdp_bkp]$ ll
total 456
-rw-r--r--. 1 oracle oinstall    437 Oct 13 22:51 export.log
-rw-r--r--. 1 oracle oinstall    465 Oct 13 22:51 output.log
-rw-r-----. 1 oracle oinstall 450560 Oct 13 22:43 schema_scott.dmp
-rwxrwxr-x. 1 oracle oinstall    193 Oct 13 22:57 schema_scott.sh
[oracle@localhost expdp_bkp]$ rm export.log
[oracle@localhost expdp_bkp]$ rm schema_scott.dmp
[oracle@localhost expdp_bkp]$ ll
total 8
-rw-r--r--. 1 oracle oinstall 465 Oct 13 22:51 output.log
-rwxrwxr-x. 1 oracle oinstall 193 Oct 13 22:57 schema_scott.sh
[oracle@localhost expdp_bkp]$ ll
total 52
-rw-r--r--. 1 oracle oinstall     0 Oct 13 22:59 export.log
-rw-r--r--. 1 oracle oinstall   877 Oct 13 22:59 output1.log
-rw-r--r--. 1 oracle oinstall   465 Oct 13 22:51 output.log
-rw-r-----. 1 oracle oinstall 40960 Oct 13 22:59 schema_scott.dmp
-rwxrwxr-x. 1 oracle oinstall   193 Oct 13 22:57 schema_scott.sh
[oracle@localhost expdp_bkp]$ tail -f output1.log
. . exported "SCOTT"."EMP"                               8.773 KB      14 rows
. . exported "SCOTT"."DEPT"                              6.023 KB       4 rows
. . exported "SCOTT"."SALGRADE"                          5.953 KB       5 rows
. . exported "SCOTT"."BONUS"                                 0 KB       0 rows
Master table "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully loaded/unloaded
******************************************************************************
Dump file set for SYSTEM.SYS_EXPORT_SCHEMA_01 is:
  /u02/expdp_bkp/schema_scott.dmp
Job "SYSTEM"."SYS_EXPORT_SCHEMA_01" successfully completed at Mon Oct 13 22:59:20 2025 elapsed 0 00:00:18











