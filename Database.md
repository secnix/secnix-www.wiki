## MariaDB

The database in use is MariaDB, which is a community fork of MySQL. 

In order to access the database, one needs to have the MariaDB 10.1 client. You can install this via the [RedHat Software Collections](https://developers.redhat.com/blog/2015/06/29/maintain-software-collections-easily-on-thousands-of-machines-using-scl-register/). 

```
$ sudo yum install rh-mariadb101
```

```
$ scl enable rh-mariadb101 bash
$ mysql -u secnix -h 192.168.33.10 --port=3306 -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 4
Server version: 10.1.21-MariaDB-1~jessie mariadb.org binary distribution

Copyright (c) 2000, 2016, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| secnix             |
+--------------------+
2 rows in set (0.00 sec)

```