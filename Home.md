# ICP5 (Hadoop and SQL Transfer Tool -Sqoop)
## Introduction
Sqoop is used to transfer bulk data from Hadoop to relational databases. In this ICP, we are going to use sqoop to transfer data from Hive to MySQL. I performed several sqoop imports and exports to move data between hive and MySQL as well as performed queries on the table.  
### Input
part 1
* I created a MySql table "acad" and inserted some values.
 ![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_1.PNG)
* I used sqoop import to transfer the mysql table into HDFS.
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_2.PNG)
* After that, I imported the same mysql table into different folder queryResult. I have created a different mysql table employee1. Then I used sqoop export command to transfer data from hdfs to mysql new table (employee1).
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_3.PNG)

### Output
part1 output
![](https://github.com/paul-gmz/ICP5/blob/master/Documentation/1_4.PNG)
## Limitation/Issues
## References
