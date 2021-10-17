## Introduction
* Open-source monitoring solution & time series database
* Joined the cloud native Computing foundation (CNCF) in 2016
* Provides Metrics and alerting
* Inspired by Google's Borgmon, which uses time-series data as a datasource, to then send alert based on this data
* In prometheus, we talk about Dimensional Data: time series are identified by metric name and a set of key/value pair
* Includes Flexible Query Language
* visualization can be shown using built-in expression browser or with integrations like grafana
* stores metrics in memory and local disk in an own custom, efficient format
* written in go
* many client libraries and integrations available

### How Prometheus works:
* it collects metrics from monitored targets by scraping metrics HTTP endpoints
* scraping endpoints is much more efficient than other mechanisms like 3rd party agents
* A single Prometheus server is able to ingest up to one million samples per second as several million time series

### Concepts
* All data is stored as time series
* every time series is identified by "metric name" and a set of key/value pair, called labels
![Example](https://user-images.githubusercontent.com/31788288/137600021-52333123-113d-4184-a969-fabe0a39e39b.png)
* Time series data also consists of the actual data called Samples
* * it can be float64 value
* * or a millisecond-precision timestamp
![Example](https://user-images.githubusercontent.com/31788288/137600156-e338abf5-07a8-4ccb-811b-a34eef490d64.png)
* The notation of the time series is often using this notation:
* * <metric-name>{<label-name>=<label-value>,...}
* * node_boot_time{instance="localhost:9000",job="node_exporter"}

### Prometheus Configurations
* configuration stored in yaml file
* configuration can be change and applied with restart of the prometheus server
* reload can be done executing kill -SIGHUP <pid>
* parameters can be passed at startup time and those cant be change
* config file passed using flag --config.file
* default configuration looks like below:
![default configuration](https://user-images.githubusercontent.com/31788288/137600856-6c326e62-5d48-4466-a233-a75cdeb1f5a5.png) 
* To scrape metrics, you need to add configuration to the prometheus config file
![scrape metrics ](https://user-images.githubusercontent.com/31788288/137600946-cbfeaa31-44f9-423e-87f8-636e650b1ec6.png)

### Monitor Nodes
* To monitor nodes, you need to install the node-exporter
* The node exporter will expose machine metrics of Linux/*Nix machines like cpu,memory usage
* can create alerts based on these ingested metrics
![Monitor Nodes](https://user-images.githubusercontent.com/31788288/137601380-db14897c-bb8d-47e8-976d-0335608f53cc.png)

### Prometheus Architecture
![Prometheus Architecture](https://user-images.githubusercontent.com/31788288/137601533-f646a9d1-981e-485e-911d-138a5e844803.png)

## Monitoring

### Client Libraries
4 Types of metrics:
1. Counter
  - A Value that only goes up (e.g. visits to a website)
2. Gauge
  - Single numeric value that go up and down (e.g. CPU load, temperature)
3. Histogram
  - Sample Observations (e.g. request durations or response sizes) and these observations get counted into buckets. (Includes _count and _sum)
  - Main purpose is calculating quantiles
4. Summary
  - Similar to a histogram, a summary samples observations (e.g. request durations or response sizes). A summary also provides a total count of observations and a sum of all observed values, it calculates configurable quantiles over a sliding time window.
  - Example: you need 2 counters for calculating the latency
     1) total request (_count)
     2) the total latency of those requests (_sum)  
    Take the rate() and divide = average latency

### Pushing metrics
![Pushing metrics](https://user-images.githubusercontent.com/31788288/137626223-0f2fbea4-9916-42a1-aeaa-9fa543d74838.png)
* Sometimes metrics cannot be scraped.
Exp: batch jobs, servers are not reachable due to NAT, firewall
* Pushgateway is used as an intermediary service which allows you to push metrics.
* Pitfalls
  - Most of the times this is a single instance so this result in a SPOF (Single point of failure)
  - Prometheus's automatic instance health monitoring is not possible
  - Pushgateways never forget the metrics unless they are deleted via the api
  - Pushgateway function take a grouping key:
    - push_to_gateway: replaces metrics with the same grouping key
    - pushadd_to_gateway: only replaces metrics with the same name and grouping key
    - delete_from_gateway: deletes metrics with the given job and grouping key

### Querying
* Prometheus provides a functional expressing language called PromQL
  - Provides built in operators and functions
  - Vector-based calculations like Excel
  - Expressions over time-series vectors
* PromQL is read only
* Example: 100 - (avg by (instance) (irate(node_cpu_seconds_total{job='node_exporter',mode='idle'}[5m])) * 100)
* Querying Metrics
  - Instant Vector - a set of time series containing a single sample for each time series, all sharing the same timestamp
    - Example: node_cpu_seconds_total
  - Range Vector - a set of time series containing a range of data points over time for each time series
    - Example: node_cpu_seconds_total[5m]
  - Scalar: a simple numeric floating point value
    - Example: -3.14
  - String: a simple string value, currently unused
    - Example: foobar
* Operators
  - Arithmetic binary operators like -,+,*,/,%,^
  - Comparison binary operators like ==,!=.>=,<=,>,<
  - Logical/set binary operators like and, or, unless
  - Aggregation Operators like sum, min, max, avg, stddev, stdvar, count, count_values, bottomk, topk, quantile

### Service Discovery
* Service Discovery is the automatic detection of devices and services offered by these devices on a computer network
* Service Discovery by DNS
![Service Discovery by DNS](https://user-images.githubusercontent.com/31788288/137640018-b2cada6a-97b0-4cc9-9805-abd972328cbc.png)
* Service Discovery by File
![Service Discovery by File](https://user-images.githubusercontent.com/31788288/137640065-2f6cd09b-3f5b-4d95-81b8-e858e9340c43.png)

### Prometheus Exporters
Examples: MySql, Memchached, Consul, Node/System, MongoDB, Redis and many more exporters
<img width="824" alt="image" src="https://user-images.githubusercontent.com/31788288/137640196-db641c66-ab6c-4662-bc67-983192d760c2.png">

### Alerting
<img width="1074" alt="image" src="https://user-images.githubusercontent.com/31788288/137640269-aa5aa6a8-136b-41af-976a-a8708642dbb1.png">
<img width="1595" alt="image" src="https://user-images.githubusercontent.com/31788288/137640368-74dd5c8f-86ee-4cd5-a692-b55c404c8b5a.png">
<img width="1450" alt="image" src="https://user-images.githubusercontent.com/31788288/137640441-4be9f294-27d0-43d5-96e3-8d450af8383f.png">
* Alertmanager
  - Alertmanager handles the alerts fired by the prometheus sever
  - Handles deduplications, grouping and routing of alerts
  - Routes alerts to receivers (Pagerduty, Opsgenie, email, Slack, ...)
  - Alertmanager configuration (/etc/alertmanager/alertmanager.yml)
<img width="755" alt="image" src="https://user-images.githubusercontent.com/31788288/137640590-dd53547f-eab7-4830-97e5-3c0fa540aa0b.png">
* Setup Alertmanager in prometheus yml
<img width="1286" alt="image" src="https://user-images.githubusercontent.com/31788288/137640660-cdadb74a-a153-42a5-b8db-048d7ec2c4da.png">
* Concepts
  - Grouping: Groups similar alerts into 1 notification
  - Inhibition: Silence other alerts if one specified alert is already fired
  - Silences: A simple way to mute certain notifications
* High availability
  - you can create a high available alertmanager cluster using mesh config
  - Do not load balance this service
    - use list of alertmanager nodes in prometheus config
  - all alerts sent to all known alertmanager nodes
  - no need to monitor the monitoring
  - Guanrantees the notification is at least send once
* Alert States
  - Inactive: no rule is met
  - Pending: Rule is met but can be suppressed due to validations
  - Firing: Alert is sent to the configured channel(mail, slack..)


