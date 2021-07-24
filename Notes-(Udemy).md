```

Author:
---------
Frank kane

Download material:
-------------------
https://sundog-education.com/hadoop-materials/

Downlaod setup:
 https://archive.cloudera.com/hwx-sandbox/hdp/hdp-2.6.5/HDP_2.6.5_virtualbox_180626.ova

To download Data sets:
 grouplens.org -->  click on datasets
 	u.data
 	u.item

Dasboard:
 http://localhost:1080 or http://127.0.0.1:8080
 user/pass : maria_dev


HIVE (To run sql like query on data):
  Go to Hive view
  Upload files downloaded from grouplens.org --> u.data / u.item
  Click on query tab

Command line:
 login : maria_dev@127.0.0.1 / port=2222

command to access hadoop file system:
  > hadoop fs <linux commands>
  ex: hadoop fs -ls
      hadoop fs -mkdir hive

  copy file from local to hadoop:
  > hadoop fs -copyFromLocal u.data ml-100k/u.data
  > hadoop fs -ls ml-100k

HDFS:
 name node
 data node

Mapreduce concepts:
 Divides data into partition then map(transform) then reduce(aggregate)
 Mapper -> Suffle and Sort -> Reducer
 Client node -> YARN -> NodeManager -> NodeManager Node-2 -> HDFS => (Reducer) NodeManager

 Problem : count the number of movies rated by a user
  map the values
  sort and groups the mapped data (shuffle and sort)
  Reducer processes each key's values


PIG:
  pig latin a scripting language to write sql like map-reduce jobs
  HDFS -> YARN -> MapReduce / TEZ -> PIG
  
Spark:
  Run 100X faster than Hadoop MapReduce on memory and 10X on disk
  DAG (Directed Acyclic graph) optimizes workflows
  Build around one main concept: the Resilient Distributed Dataset (RDD)
  Component of Spark:
   - Spark CORE - Spark Stream
                - Spark SQL
                - MLLib
                - GraphX
  SparkContext:
    - is responsible for making RDD's resilent and distributed
  Transforming RDD:
    - map, flatmap, filter, distinct, sample, union, intersection, subtract, cartesian
  Actions for RDD:
    - collect, count, countByValue, take, top, reduce, more...
  Lazy evaluation:
    - nothing happen until Actions called
  
  Spark SQL:
    - Extends RDD to a "DataFrame" object
    - spark 2.0, a DataFrame is really a DataSet of Row objects
    - spark 2.0, we have SparkSession rather SparkContext
      - SparkSession contain SparkContext

```