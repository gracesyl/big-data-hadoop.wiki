ICP5:

# Sqoop introduction:

Hadoop is great for storing massive data in terms of volume using HDFS•It provides scalable processing environment for structured and unstructured data•But’s it is batch-oriented processing thus not suitable for interactive query applications•Sqoop act like ETL tool used to copy data between HDFS and SQL databases.

part1:

1.Create table in MySQL and Import into HDFS through Sqoop.
2.Export table from HDFS to MySQL

creation of table in mysql:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/TablecreaNinsert.PNG)

Importing by using the sqoop:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/sqoopimport.PNG)

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/sqoopimp1.PNG)

Part2: Create HIVE tables using Hbase;

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/Hivetabcreation.PNG)

Creating target table in mysql:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/targetabmql.PNG)

exporting in hadoop:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/exportinginhadoop.PNG)

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/exportedhadoop.PNG)

Part3:

Choose one of following datasets:

I have chosen stock dataset and i have downloaded.

Create table in hive and load the dataset:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/part3.1hivetable%20creation.PNG)
