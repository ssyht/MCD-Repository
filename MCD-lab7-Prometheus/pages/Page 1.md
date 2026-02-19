<a name = "Pg1"></a>

# **Chapter 1** - Overview and Getting started with Prometheus and Grafana
## 1.1 Purpose of the Lab

Monitoring and securing of cloud applications has become an important part of any DevOps projects nowadays. In this lab, you will learn about using Prometheus and Grafana tools for monitoring applications running in the Cloud. 

**Prometheus** is an open-source systems monitoring and alerting toolkit. Prometheus collects and stores its metrics as time series data, i.e. metrics information is stored with the timestamp at which it was recorded, alongside optional key-value pairs called labels. The Prometheus monitoring system includes a rich, multidimensional data model, a concise and powerful query language called PromQL, an efficient embedded time series database, and over 150 integrations with third-party systems.

**Grafana** allows you to query, visualize, alert on and understand your metrics no matter where they are stored. Create, explore, and share beautiful dashboards with your team and foster a data driven culture. Grafana Labs is proud to support the development of the Prometheus project by employing Prometheus maintainers, building first-class integration with Prometheus into Grafana, and ensuring Grafana customers receive Prometheus features they need. Grafana offers a stack of tools to visualize data with Grafana core, generate metrics with Mimir, Prometheus, and Graphite, create logs with Loki, and collect traces with Tempo. 

The **combination** of Grafana and Prometheus is becoming a more and more common monitoring stack used by DevOps teams for storing and visualizing time series data. Prometheus acts as the storage backend and open source grafana as the interface for analysis and visualization. In this lab, we will go through installation of the Promethus/Grafana tools, and some of the basics in using the combination of the two to collect data and monitor an example application that we will deploy. All of these deployment will be in AWS EC2 instances. 

## 1.2 Prerequisites

* You need to have a personal computer with command line access. We recommend that you use Linux/MacOS.
If you are using Windows machine, we will provide link to help you install command line tools on it.
* You will need to have an AWS account with admin privilege to execute the lab without any issues 

## 1.3 References to guide lab work

Please use the links below to learn more about Prometheus and Grafana to help you understand these two tools, all the components within, and this lab.

* Prometheus official website – <a href="https://prometheus.io/">https://prometheus.io/</a>
* Grafana official website – <a href ="https://grafana.com/">https://grafana.com/</a>
* Prometheus repository: – <a href ="https://github.com/prometheus">https://github.com/prometheus</a>
* Grafan Github repository: – <a href ="https://github.com/grafana">https://github.com/grafana</a>
* Node Exporter: - <a href ="https://github.com/prometheus/node_exporter">https://github.com/prometheus/node_exporter</a>

## 1.4 Prometheus Overview

### 1.4.1 Prometheus Features

Prometheus's main features include:
* a multi-dimensional data model with time series data identified by metric name and key/value pairs
* PromQL, a flexible query language to leverage this dimensionality
* no reliance on distributed storage; single server nodes are autonomous
* time series collection happens via a pull model over HTTP
* pushing time series is supported via an intermediary gateway
* targets are discovered via service discovery or static configuration
* multiple modes of graphing and dashboarding support

### 1.4.2 Prometheus Architecture 

<br>
<p align = "center">
    <img src = "../img/prometheus-architecture.png" width = "800" align = "center"/> 
</p>
<p align= "center"> <i>Figure 1.1: Overview of Prometheus Architecture.</i> </p>

<br>

### 1.4.3 Prometheus Data Model
Prometheus fundamentally stores all data as time series: streams of timestamped values belonging to the same metric and the same set of labeled dimensions. Besides stored time series, Prometheus may generate temporary derived time series as the result of queries. Every time series is uniquely identified by its **metric name** and optional key-value pairs called **labels**.

The metric name specifies the general feature of a system that is measured (e.g. http_requests_total - the total number of HTTP requests received). 

Labels enable Prometheus's dimensional data model: any given combination of labels for the same metric name identifies a particular dimensional instantiation of that metric (for example: all HTTP requests that used the method POST to the /api/tracks handler). The query language allows filtering and aggregation based on these dimensions. 


### 1.4.4 Metric Types
The Prometheus client libraries offer four core metric types, including Counter, Gauge, Histogram, Summary. Counter and Gauge are simpler, while Histogram and Summary are more complicated metrics. 

* **Counter**: Counters represent the cumulative value of a metric that increases over time. It can be reset to zero, otherwise it will keep increasing, e.g., the number of total HTTP requests made. 
* **Gauge**: a Gauge is a metric that represents a single value that can change over time, either up or down, e.g. the number of current users in the application. 
* **Histogram**: a histogram represents a summed values of the data divided in smaller time frame in the history, e.g., application response time in the past
* **Summary**: similar to histogram, with the difference being that quantiles are calculated on the client-side as well, e.g., 95th percentile.


## 1.5 Grafana Overview



### 1.5.1 Grafana Features 

### 1.5.2 Grafana Architecture 

### 




## 1.6 What you will do in this lab

* Install Prometheus and Grafana on AWS VM instance 
* Using an example exporter to collect information about the host machine
* Use Grafana dashboard to visualize the data stored on Promethus
* Deploy a sample web application 
* Write up an exporter to collect and send metrics to Promethus

  