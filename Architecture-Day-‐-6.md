* What is the reason to online and offline the tablespace?

In industry, there are multiple applications are running at the same time. If any data file is corrupted that time we can not shutdown the whole database to restore the corrupted data file. If we shut down the whole database to restore a single data file then entire transaction will be stucked. So, in that case we will offline the tablespace, restore the data file from backup and make it online. So, in that time period, whoever users are there under that particular tablespace are restricted for the transactions.




