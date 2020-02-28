# ICP5 (Hadoop and SQL Transfer Tool -Sqoop)
## Introduction
Sqoop is used to transfer bulk data from Hadoop to relational databases. In this ICP, we are going to use sqoop to transfer data from Hive to MySQL. I performed several sqoop imports and exports to move data between hive and MySQL as well as performed queries on the table.  
### Input
Part 1
* I created a MySql table "acad" and inserted some values.
 ![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_1.PNG)
* I used sqoop import to transfer the mysql table into HDFS.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_2.PNG)
* After that, I imported the same mysql table into different folder queryResult. I have created a different mysql table employee1. Then I used sqoop export command to transfer data from hdfs to mysql new table (employee1).
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_3.PNG)

Part 2
* `create table petrol(distributor_id string, distributor_name string, amt_in string, amy_out string, vol_in int, vol_out int, year int) row format delimited fields terminated by ',' stored as textfile;` creating petrol table in hive.
* `load data local inpath '/home/cloudera/Documents/Inclass/ICP5/petrol.txt' into table petrol;` Loading petrol data into the petrol table.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/2_1.PNG)
* `create database petroldb;` creating "petroldb" database in mysql
* `create table newPetrol(distributor_id VARCHAR(100), distributor_name VARCHAR(100), amt_int VARCHAR(100), amy_out VARCHAR(100), vol_in INT, vol_out INT, year INT);` creating a mysql table "newPetrol".
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/2_2.PNG)
* `sqoop export --connect jdbc:mysql://localhost/petroldb --username root -password cloudera --table newPetrol --export-dir /user/hive/warehouse/petrol -m 1` using sqoop export command transfer data from hive table to mysql table.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/2_3.PNG)


### Output
* Part1 output(After exported from hdfs to mysql)
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_4.PNG)
* Part2 (Shows sqoop export was successful and mysql table has data)
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/2_4.PNG)

## Limitation/Issues
## References
