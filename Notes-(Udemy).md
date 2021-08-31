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

Hive:
  Translates SQL queries to MapReduce or Tez jobs on your cluster
  - Hive - MapReduce - Hadoop Yarn
         - Tez       - Hadoop Yarn
  - uses sql syntax
  - scalable - uses "big data" on a cluster
  - Easy OLAP queries
  - Highly optimized
  Why not to use:
    - High latency - not appropriate for OLTP
    - store data de-normalized
    - SQL is limited in what it can do
      - Pig, Spark allows more complex stuff
    - NO Trasactions
    - NO record-level updates, inserts, deletes
  HiveQL:
    - Pretty much MySQL
    - Allows to specify how structured data is stored and partitioned
  How Hive works:
    - Schema on Read
      - imposing schema on read not like RDBMS which impose schema on write
      - Hive maintains a "metastore" which store the structure of unstructured data
    - where is the data?
      - LOAD DATA - MOVES data from file system to hive
      - LOAD DATA LOCAL - COPIES data from filelocal system to hive
      - Managed vs External Tables
        - managed means hive only used no other system
        - External means data is shared with other sytems
    - It include Thrift service
    - Partitioning
      - you can store your data in partitioned subdirectories

Sqoop: 
  - import and export data from MySQL to Hadoop or vice versa
  - Sqoop can handle BIG data
    - actually kick off MapReduce jobs to handle importing and exporting of your data
  - sqoop import --connet jdbc:mysql://localhost/movielens --driver com.mysql.jdbc.Driver --table movies
  - incremental imports

NoSQL:
  - Random access to Planet-Size data
  - Denormalization
  - Caching layers
  - Master/Slave setup
  - Sharding
  - Materialized views
  - Removing Stored Procedures

HBASE:
  - Non-relational, scalable database built on HDFS
  - Based on Google's BigTable
  - Does not have CLI to query but have CRUD Apis
  - Below is the Architecture
  - HBase Data model:
    - Fast access to any given ROW
    - A ROW is referenced by a unique key
    - Each ROW has some small number of column families
    - A column family may contain arbitrary columns
    - you can have very large number of columns in a column family
    - Each CELL can have may versions with given timestamps
    - Sparse data is A-OK - missing column in a row consume no storage
  - Pig can be integrated with HBase
    - can work at scale - HBase is transactional on rows

Cassandra:
  - No Master node
  - It uses Gossip protocol
  - A distributed database with no single point of failure
  - Data model is similar to BigTable / Hbase
  - its non-relational, but has a limited CQL query languague as its interface  
  - Cassandra's Design Choices:
    - The CAP Theorem says you can only have 2 out of 3: consistency, availability, partition-tolerance
      - And partition-tolerance is a requirement with "big data", so you really only get to choose between consistency and availability
    - Cassandra favours availability over consistency
      - it is "eventually consistent"
      - But you can specify your consistency requirement as part of your requests. So really its "tunable consistency"
    - MySQL - Availability / Consistency
    - HBase/MongoDB - Consistency / Partition-Tolerance
    - Cassandra - Availability / Partition-Tolerance
  - It has CQL (Cassandra query Language)
  - All tables must be in a keyspace - keyspaces are like databases
  - Cassandra and Spark
    - DataStax offers a Spark-Cassandra Connector
    - Allows you to read/write Cassandra Tables as DataFrames
    - is smart about about passing queries on those DataFrames down to the appropriate level
    - Use Cases:
      - Use Spark for analytics on data stored in cassandra
      - Use Spark to transform data and store it into Cassandra for transactional use

MongoDB:
  - No Schema enforced
  - Replication Sets
    - Single-Master
    - Maintains backup copies of your database instance
  - can create indices
  - Problems:
    - Need odd number of servers
    - Replicas only address durability, not your ability to scale
  - Sharding :
    - big data
    - auto sharding sometimes doesnt work
    - shard key should have high cardinality
    - Build-in aggregation capabilities, MapReduce, GridFS
    - SQL connector available - MongoDB is not designed for joins and normalized data really

Database Consideration:
  - Integration Considerations
  - Scaling Requirements
  - Look for Transaction rate
  - Support Considerations
  - Budget considerations
  - CAP Considerations
  - Simplicity
  - example:
    - phone directory app
      - scale : limited
      - consistency : Eventual is fine
      - Availabelity requirement: not mission critical
      - MySql already insatalled

Query Engines:
  - Apache Drill
    - SQL for NoSQL
    - SQL query engine for variety of non-relational database and data files
      - Hive, MongoDB, HBase
      - Even flat Json on HDFS, S3, Azure, google cloud, local file system
    - Based on Google's Dremel
    - It has ODBC and JDBC driver so other tools can connect just like relational db
    - internally data represented as JSON and so has no fixed schema
    - you can join across different database technology
  - HUE
  - Apache Phoenix
    - SQL for HBase that supports transactions
    - expose JDBC connector for HBase
    - Integrates with MapReduce, Spark, Hive, Pig and Flume
    - 
  - Presto
    - used by Facebook to query large amount of data
    - it can connect to Cassandra, Hive, MongoDB, MySQL, Local Files
  - Apache Zeppelin

Hadoop YARN:
  - yet another resource negotiator
  - HDFS (Storage Layer) -> YARN (Compute Layer) -> MapReduce/Spark/Tez (YARN Application)
  - 

```
### How MapReduce works
<img width="1496" alt="image" src="https://user-images.githubusercontent.com/31788288/131560845-2d40f258-ab4e-4be5-8d73-446983ff0030.png">

### HBase Arichitecture
![HBase Arichitecture](https://user-images.githubusercontent.com/31788288/126894932-18cdb92e-b0d1-4a95-a7c5-f0176d07aff2.png)

### CAP Theorem
![CAP Theorem](https://user-images.githubusercontent.com/31788288/126902327-1ba54885-6f0d-4c0e-bc69-838d2cfea168.png)

### Cassandra Arichitecture
![Cassandra Arichitecture](https://user-images.githubusercontent.com/31788288/126902489-677f82af-7f54-4289-bc3c-e4a7008869d7.png)

### MongoDB Sharding
<img width="1551" alt="image" src="https://user-images.githubusercontent.com/31788288/127750295-6eaa4c94-6bd4-493b-a717-0aadc46ede21.png">

### Apache Phoenix Architecture
<img width="1399" alt="image" src="https://user-images.githubusercontent.com/31788288/128362443-e372c2e6-27fa-4e88-ad71-13dbc2b1ac24.png">

