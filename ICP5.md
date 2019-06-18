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

Table in mysql:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/tableinql.PNG)

Part3:

Choose one of following datasets:

I have chosen stock dataset and i have downloaded.

Create table in hive and load the dataset:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/part3.1hivetable%20creation.PNG)

creating the table in mysql to import from hive:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/part3.2sqlTC.PNG)

Importing from hive to sql using sqoop:
![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3importtosqlPNG.PNG)

Form 3 intuitive questions from your dataset:
1.Statistics
2.WordCount
3.Identifying pattern

1.statistical query in hbase using the stock table:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3statistics.PNG)

2. Wordcount query in hbase:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/wcquery.PNG)

WordCount Output:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/wc%20output.PNG)

3.Identifying pattern:

I used the pattern "LIKE" in hbase to find %24% inbetween occurring values in the stock dataset.

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/p3Identifypattern%20output.PNG)

This is how the result of pattern is shown in the hive.

BONUS:

1.Save your queries resultsinto Hive Table
2.Use complex datatypes for your queries

I have saved the pattern result in a separate table in hive using a single query as follows:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/bonus1.PNG)

Thus showing the created output pattern in a separate table as follows:

![Half bonus](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/bonuspattern%20in%20a%20separate%20hive%20table.PNG)

2.use complex datatypes for your queries:

I have created complex datatype table in hive as follows:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/dataset%20in%20hive.PNG)

using the complex dataset in query as follows:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/bonus%20complexdatasetquery%20output.PNG)

grouping the complex datatype column in my query and doing the group by in hive:

![](https://github.com/gracesyl/big-data-hadoop/blob/master/ICP5/documentation/bonusfinalquerycomplex%20datatype.PNG)

Thus the import and export queries are run using sqoop command in hadoop.



