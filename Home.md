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

Part 3
* Statistic - `select distributor_name, sum(vol_out) from newPetrol where distributor_name='shell';` getting total volume out for shell distributor.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/3_1.PNG)
*WordCount - `select distributor_name,count(distributor_name) from newPetrol where distributor_name= 'reliance';` getting the count of reliance distributor. 
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/3_2.PNG)
* Identifying pattern - `select distributor_name from newPetrol where distributor_name like '%e';` getting all the distributor name where it ends with e. It basically gave me all the reliance distributor. `select distributor_name,count(distributor_name) from newPetrol where distributor_name like '%e';` got the count of that to match with my previous query. Both produced the same result.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/3_3.PNG)
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/3_4.PNG)

### Output
* Part1 output(After exported from hdfs to mysql)
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_4.PNG)
* Part2 (Shows sqoop export was successful and mysql table has data)
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/2_4.PNG)

## Limitation/Issues
I did have trouble transferring hive's complex types into mysql. I ended up going with a different dataset that did not have complex datatype. I did not encounter any issues with that.
## References
https://www.tutorialspoint.com/sqoop/index.htm
