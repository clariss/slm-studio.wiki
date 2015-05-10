Fix MySQL ibdata1 default config, changing from 1 database file to 1 file per table.

```vi /etc/mysql/my.cnf```

Add MySQL configuration so a tablespace file is created for each table. 

Find ```mysqld``` in the file and add ```innodb_file_per_table = 1``` at the first line of [mysqld] block. 

File should look as below.

    [mysqld]
    #
    # * Basic Settings
    #
    innodb_file_per_table = 1
    

Restart MySQL server

```/etc/init.d/mysql restart```