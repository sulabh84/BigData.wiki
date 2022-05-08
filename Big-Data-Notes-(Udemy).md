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

```
### HIVE (To run sql like query on data):
```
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
```
### HDFS:
```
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

```
### PIG:
```
  pig latin a scripting language to write sql like map-reduce jobs
  HDFS -> YARN -> MapReduce / TEZ -> PIG
  
```
### Spark:
```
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
### Hive:
```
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
```
### Sqoop:
``` 
  - import and export data from MySQL to Hadoop or vice versa
  - Sqoop can handle BIG data
    - actually kick off MapReduce jobs to handle importing and exporting of your data
  - sqoop import --connet jdbc:mysql://localhost/movielens --driver com.mysql.jdbc.Driver --table movies
  - incremental imports
```
### NoSQL:
```
  - Random access to Planet-Size data
  - Denormalization
  - Caching layers
  - Master/Slave setup
  - Sharding
  - Materialized views
  - Removing Stored Procedures
```
### HBASE:
```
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
```
### Cassandra:
```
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
```
### MongoDB:
```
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
```
### Database Consideration:
```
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
```
### Query Engines:
```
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
```
### Hadoop YARN:
```
  - yet another resource negotiator
  - HDFS (Storage Layer) -> YARN (Compute Layer) -> MapReduce/Spark/Tez (YARN Application)
  - you can specify different scheduling options for applications
    - so you can run more than one application at once on your cluster
    - FIFO, capacity, and Fair Scheduler
      - FIFO runs jobs in sequence
      - Capacity may run jobs in parellel if there's enough spare capacity
      - Fair may cut into larger running job if you just want to squeeze in a small one
  - application can be written directly on yarn using frameworks like Apache Slider, Apache Twill
```
### TEZ:
```
  - makes Hive, Pig, MapReduce jobs faster
  - constructs DAG for more efficient processing of distributed jobs
    - Relies on a more holistic view of your job, eliminates unnecessary steps and dependencies
  - Optimizes physical data flow and resource usage
  - you can use TEZ with Hive/Pig
```
### MESOS:
```
  - Yes, Yet another resource negotiator
  - came out of twitter - its a system that manages resource across your data center(s)
  - not just for big data stuff - it can allocate resource for web servers, small scripts
  - meant to solve more general problem than YARN - its a general container mgmt system
  - Diff b/t yarn and mesos
    - YARN is a monolithic scheduler 
      - it a job YARN figure out where to run
    - Mesos is a two-tiered system
      - Mesos makes offer of resources to appication
      - framework decide to accept or reject 
      - you also decide your own scheduling algo
    - YARN is optimized for long, analytical jobs like you see in Hadoop
    - Mesos is build to handle that, as well as long/short lived processes
```
### Zookeeper:
```
  - It basically keep track of information that must be synchronized across your cluster
  - Works in Master/Worker concept like mongo db
  - Failure modes
    - Master/worker crashes or Network trouble
  - Primitive operations in a distributed system
    - Master election
    - Crash detection
    - Group mgmt
    - Metadata - list of outstanding tasks, task assignments
  - Zookeeper API
    - little distributed file system
       - file is replaced with znode
    - create, delete, exists, setData, getData, getChildren
  - Notifications
    - A client can register for notifications on a znode 
  - Persistent and ephemeral znodes
  - Zookeeper quorums
```
### OOZIE: (Orchestrating your hadoop jobs)
```
  - A system for running and scheduling Hadoop tasks
  - Workflows:
    - A multi-stage Hadoop job
      - chain together MapReduce, Hive, pig, sqoop tasks
    - workflow is Directive Acyclic graph of actions
      - specified via xml
      - run actions parallel that dont depened on each other
```
### Zeppelin
```
  - A Notebook interface to your Big Data
  - like iPhython notebook
    - Lets you interactively run scripts/code 
  - Apache Spark Integration
    - Can run Spark Code interactively
    - Can execute SQL Queries directly against SparkSQL
    - Query results may be visualized in charts and graphs
    - Makes Spark feel more like a data science tool
  - Zeppelin has lot more interpreters like spark
  - Exp Notebook : http://media.sundog-soft.com/hadoop/MovieLens.json
```
### HUE (Hadoop User Experience)
```
  - Hortonworks
    - Ambari used for mgmt and query / files UI
    - Zeppline used for notebook
  - Cloudera 
    - Hue used for query / files UI and notebook
    - Cloudera manager used for mgmt
  - Hue is Cloudera's Ambari - sort of.
  - Oozie editor
    - Also spark, pig, hive, HBase, HDFS, Sqoop
  - Buildin notebooks
  - it is open source
    - maintained by cloudera
```
### Administrative Technologies: (Not much used now)
```
  - Ganglia
    - Distributed Monitoring System
    - supplanted by Ambari / Cloudera Manager / Grafana
    - it is dead today
  - Chukwa
    - System for collecting and analyzing logs from your hadoop cluster
    - Supplanted by Flume and kafka

```
### Streaming Data:
```
  - publish/susbcribe messaging system
  - Streaming publish big data in real time to your cluster from diffrent sources
     - and it can be processed real time as it comes in
  - Two Problems
    - How to get data from many different sources flowing into your cluster
      - Kafka
      - Flume
        - Originally made to handle log aggregation
        - Flume Agent
          -> souce -> Channel -> sink ->
          source 
            - where data is coming from
            - can optionally have  channel selectors and Interceptors
          Channel
            - how data is trasformed
          Sink
            - where the data is going
            - A sink can connect to only one channel
              - channel is notified to delete the message once sink processes it
    - Processing when it gets there
  - 
```
### Spark Streaming:
```
  - Processing continuous streams of data in near realtime
  - Micro batching
  - Data Stream -> Receiver -> RDDs -> Transform and output to other system
  - DStreams (Discrettized Streams)
    - works like RDD but it continues receive/process data where as RDD processed in batches
  - Stateful data
    - you can also maintain a long-lived state on a DStream
    - exp: aggregating session data in web activity
  - Windowing
    - Windowed Transformations
      - Allows to compute result across a longer time period than your batch interval
      - Exp: Top sellers from past hour
        - you might process data every one second (the batch interval)
        - But maintain a window of one hour
      - The window "slides" as time goes on, to represent batches within the window interval
  - Batch Interval
    - how often data is "captured" in DStream
  - Slide Interval
    - how often windowed transformation is "computed"
  - Window Interval
    - how far back in time the windowed tranformation goes
  - Exp: batch interval is every second but slide/compute interval 30 minutes and it can capture past 1 hour(Window interval) data 
  - Structured Streaming
    - Higher level API for streaming structure data
    - Uses DataSets
     - like DataFrame, but with more explicit type information
     - a DataFrame is really a DataSet[Row]
    - Imagine a DataFrame that never ends
      - New data just keep getting appended to it
      - your continuous application keeps querying updated data as it comes in
    - Advantages
      - Streaming code looks a lot like non streaming code
      - Structured data allows spark to represent data more efficiently
      - SQL style quries with query optimization and performance
      - MLLib is moving toward DataSets as its primary API
    - exercise: spark streaming with Flume
      - Logs -> Source(Spooldir) -> Channel(memory) -> Sink(Avro) -> Spark Streaming -> Console
```
### Apache Storm:
```
  - Another framework for processing continuous stream of data on a cluster
    - can run on the top of YARN
  - Works on individual events, not micro-batches (like spark streaming does)
    - if you need sub-second latency, Storm is for you
  - Storm terminology
    - A stream consists of tuples that flow through
    - Spouts that are sources of stream data (Kafka, twitter etc)
    - Bolts that process Stream data as it received
      - Transform, aggregate, write to database / HDFS
    - A topology is a graph of spouts and bolts that process your stream
    - Storm Architecture:
      - Nimbus (Single Node) -> Zookeeper's -> Supervisor's
    - Developing Storm application
      - mostly written in java
      - Storm Core -> Low-level api
      - Trident -> Higher-level api
      - Storm runs application forever until stopped
    - Core storm offers "tumbling window" in addition to "sliding window"
      - tumbling window - no overlapping of events
      - sliding window - overlapping of events
```
### Flink:
```
  - Stream processing engine - most similar to Storm
  - Can run on standalone cluster or YARN or Mesos
  - Highly scalable (1000's of nodes)
  - Fault-tolerent
    - can survive failure while still guranteeing exactly once processing
    - uses "State snapshots" to achieve this
  - Flink can process data based on event times, not when data was received
    - This plus real-time streaming and exactly-once semantics is important for financial applications

```
### Impala:
```
  - Cloudera alternative to Hive
  - Massively Parallel SQL Engine on Hadoop
  - Impala often faster than Hive, but Hive offers more versatility
```
### Accumulo:
```
  - Another BigTable clone (like HBase)
  - better security, cell based access control
  - server side programming
  - consider it for NOSql needs if you have complex security requiremens
```
### Redis:  
```
  - a distributed in-memory data store (like memcache)
  - its more than a cache
  - good support for storing data structures
  - can persist data on disk
  - can be used as a data store and not just a cache
  - Popular caching layre for web apps
```
### Ignite:
```
  - in-memory data fabric
  - alternative to redis
  - closer to a database
    - ACID guarantees
    - SQL Support
    - all done in memory
```
### Elasticsearch:
```
  - distributed document search and analytics engine
  - can handle think like real-time search-as-you-type
  - when paired with kibana, great for interactive exploration
```
### Kinesis (AWS ecosystem):
```
  - Amazon Kinesis is basically the AWS version of kafka
  - Amazon has whole ecosystem of its own:
    - Elastic MapReduce (EMR)
    - S3   -- like HDFS
    - Elasticsearch service / ClouldSearch
    - DynamoDB  -- like cassandra
    - Amazon RDS  -- relational DB
    - ElastiCache 
    - AI / Machine Learning Service
  - EMR easy way to spin up a Hadoop cluster on demand
```
### Apache NiFi:
```
  - Directed graphs of data routing
    - can connect to kafka, HDFS, Hive
  - web UI for designing complex system
  - Often seen in the context of IoT sensors and managing their data

```
### Apache Falcon:
```
  - "data governance engine" that sits on the top of Oozie
  - like nifi, allows construction of data processing graphs
  - its really meant to organize the flow of your data within Hadoop
```
### Apache Slider:
```
  - Deployment tool for apps on a YARN cluster
  - Allows monitoring of your apps
  - Allows growing or shrinking your deployemnt as its running
  - Manages mixed configurations
  - Start / Stop application on your cluster
  - Incubating
```
### Real Problem [Exercise]:
```
  - provide top 10 sellers last one hour
  Purchase server -> Flume -> Spark Streaming -> Cassandra -> Web App Server

  - Movie recommendations
    - User wants to watch movie they havent watch
    - own behavior are best predictors
    - availability and partition tolerance are important, consistency not so much
    - diagram of solution is down

  - Need Graph of total number of sessions per day for a website
    - you works for a big website
    - Some manager wants a graph of total number of sessions per day
    - Requirement:
      - Only run daily bases on previous day's activity
      - Sessions are defined as traffic from same IP address within a sliding one hour window
        - Hint: Spark streaming etc can handle "stateful" data like this
      - Lets assume your existing web logs do not have session data in them
      - Data is only used for analytic purposes, internally
    - How would you do it?
      - Things to consider:
        - A daily SQL query run automatically is all you really need
        - But this query needs some table that contains session data
          - And that will need to be built up thourghout the day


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

### Zookeeper Architecture
<img width="1485" alt="image" src="https://user-images.githubusercontent.com/31788288/132057607-df7fe573-5525-4eda-a66b-6de5666599da.png">

### Flink Architecture
<img width="1490" alt="image" src="https://user-images.githubusercontent.com/31788288/137471723-5bba2c24-7681-4649-8273-76c20af7c18e.png">

### Movie recommendations solution Architecture
<img width="1214" alt="image" src="https://user-images.githubusercontent.com/31788288/137480806-8e703e37-bf9c-4edd-90b3-af058a272f4a.png">

### Need Graph of total number of sessions per day for a website
<img width="981" alt="image" src="https://user-images.githubusercontent.com/31788288/137590599-297c7737-a279-4db8-b835-29da715638ad.png">

### Books recommendation
<img width="664" alt="image" src="https://user-images.githubusercontent.com/31788288/137590802-996b505f-3f12-462d-8727-f1b9313cffe8.png">

