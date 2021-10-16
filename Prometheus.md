### Background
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
* 



