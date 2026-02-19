<a name = "Pg3"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>

<style> 
blockquote.red { border-color:#f00; background-color:#f001; } 
blockquote.green { border-color:#0f0; background-color:#0f01; }
blockquote.blue { border-color:#00f; background-color:#00f1; }
</style>

<!-- Warning block
<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Text......
</blockquote>
-->

<!-- Note block
<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> Text......
</blockquote>
-->

# **Chapter 3** - Monitoring with Prometheus
In this chapter, we will learn how Prometheus monitor application with metrics. First we will look at the default application that is monitored by Prometheus - that is itself!

## 3.1 Default Monitoring

### 3.1.1 Prometheus Configuration
In Chapter 2, we looked at the default configuration of Promethus in the "Prometheus.yml" file, which defines the scrape_configs specifying the job_name is "Prometheus" and the target is "localhost:9090". This is exactly Prometheus itself. Now we shall look at some of the metrics about Promethus running on your instance. 

### 3.1.2  Querying Prometheus metrics

- **Using the table View**
  
    Let us explore data that Prometheus has collected about itself. To use Prometheus's built-in expression browser, navigate to http://localhost:9090/graph and choose the "Table" view within the "Graph" tab.

    <p align = "center"><img src = "../img/prometheus-5.png" width = "700" /></p>

    As you can gather from localhost:9090/metrics, one metric that Prometheus exports about itself is named prometheus_target_interval_length_seconds (the actual amount of time between target scrapes). Enter the below into the expression console and then click "Execute":

    <p align = "center"><img src = "../img/prometheus-6.png" width = "700" /></p>


    This should return a number of different time series (along with the latest value recorded for each), each with the metric name prometheus_target_interval_length_seconds, but with different labels. These labels designate different latency percentiles and target group intervals.



    If we are interested only in 99th percentile latencies, we could use this query:
    <p align = "center"><img src = "../img/prometheus-7.png" width = "700" /></p>

    To count the number of returned time series, you could write:

     <p align = "center"><img src = "../img/prometheus-8.png" width = "700" /></p>   

- **Using the graphing interface**
    Click the Graph tab. 


    For example, enter the following expression to graph the per-second rate of chunks being created in the self-scraped Prometheus:

    <p align = "center"><img src = "../img/prometheus-9.png" width = "700" /></p> 



## 3.2 Monitoring System information with Node Exporter 

- **Installing and running the Node Exporter**

    ```bash
    cd ~ && export node_exporter_ver=1.3.1 && \
    wget https://github.com/prometheus/node_exporter/releases/download/v${node_exporter_ver}/node_exporter-${node_exporter_ver}.linux-amd64.tar.gz && \
    tar xvfz node_exporter-${node_exporter_ver}.linux-amd64.tar.gz && \
    mv node_exporter-${node_exporter_ver}.linux-amd64 node_exporter && \
    cd node_exporter && \
    ./node_exporter
    ```

    You should see output like this indicating that the Node Exporter is now running and exposing metrics on port 9100:

    <p align = "center"><img src = "../img/node_exporter-1.png" width = "700" /></p> 

- **Node Exporter metrics**
    Once the Node Exporter is installed and running, you can verify that metrics are being exported by cURLing the /metrics endpoint:

    ```bash
    $ curl http://localhost:9100/metrics
    ``` 
    You should see output like this:

    <p align = "center"><img src = "../img/node_exporter-2.png" width = "700" /></p> 

    Success! The Node Exporter is now exposing metrics that Prometheus can scrape, including a wide variety of system metrics further down in the output (prefixed with node_). To view those metrics (along with help and type information):

    ```bash
    $ curl http://localhost:9100/metrics | grep "node_"
    ```
    <p align = "center"><img src = "../img/node_exporter-3.png" width = "700" /></p> 



- **Configuring your Prometheus**
    Your locally running Prometheus instance needs to be properly configured in order to access Node Exporter metrics. The following prometheus.yml example configuration file will tell the Prometheus instance to scrape, and how frequently, from the Node Exporter via localhost:9100:

    ```bash
    $ cd ~/prometheus
    $ vim prometheus.yml
    ```
    Update the configuration with the following in the "scrape_configs" section:

    ```yaml
    scrape_configs:
    - job_name: node
        static_configs:
        - targets: ['localhost:9100']
    ```

- **Start Prometheus server**
  Once Prometheus is installed you can start it up, using the --config.file flag to point to the Prometheus configuration that you created above:
     
    ```bash
    $ ./prometheus --config.file=./prometheus.yml
    ```

- **Exploring Node Exporter metrics**
  
    Now that Prometheus is scraping metrics from a running Node Exporter instance, you can explore those metrics using the Prometheus UI (aka the expression browser). Navigate to localhost:9090/graph in your browser and use the main expression bar at the top of the page to enter expressions.

    Metrics specific to the Node Exporter are prefixed with node_ and include metrics like node_cpu_seconds_total and node_exporter_build_info.

    <p align = "center"><img src = "../img/node_exporter-4.png" width = "700" /></p> 


    <p align = "center"><img src = "../img/node_exporter-5.png" width = "700" /></p> 


## 3.3 Visualization with Grafana 

- **Login to Grafana portal**       
    If you have not logged into Grafana dashboard portal, do so by connecting to "*http://VM_IP:3000*" using the default username and password "admin" and "admin". You can skip to update the password, but it will be a good security practice if you do so to make sure the portal is safe from malicious logins. 

   <p align = "center"><img src = "../img/grafana-4.png" width = "700" /></p> 


- **Add Prometheus as data source**
    Before you can create your first dashboard, you need to add your data source. To add a data source, Move your cursor to the cog icon on the side menu which will show the configuration options, and click on "Data sources". 

   <p align = "center"><img src = "../img/grafana-5.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-6.png" width = "700" /></p> 



   <p align = "center"><img src = "../img/grafana-7.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-8.png" width = "700" /></p> 



   <p align = "center"><img src = "../img/grafana-9.png" width = "700" /></p> 



- **Create Dashboard**

   <p align = "center"><img src = "../img/grafana-10.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-11.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-12.png" width = "700" /></p> 


- **Query Node metric**

   <p align = "center"><img src = "../img/grafana-13.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-14.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-15.png" width = "700" /></p> 


- **Change filters**


   <p align = "center"><img src = "../img/grafana-16.png" width = "700" /></p> 


   <p align = "center"><img src = "../img/grafana-17.png" width = "700" /></p> 



## 3.4 Monitoring HTTP request metrics with Nginx Exporter
    

- **Install Nginx on the EC2 instance**

   ```bash
   $ sudo apt-get update && sudo apt-get install nginx
   ```

   <p align = "center"><img src = "../img/nginx-1.png" width = "700" /></p> 


- **Expose the stub_status page**

   Change the Nginx configuration by adding the following code into "/etc/nginx/nginx.conf" in the http{} block: 

   ```bash
   $ vim /etc/nginx/nginx.conf
   ```
    

  ```bash
    server {
        listen localhost:81;
        location /metrics {
            stub_status on;
        }
    }
  ``` 

   For example: 

   <p align = "center"><img src = "../img/nginx-2.png" width = "400" /></p> 

   With this configuration, Nginx exposes the stub_status page at /stub_status on port 81 to localhost.

- **Install Nginx Prometheus Exporter**
   Install Nginx Exporter on the instance: 

   ```bash
   $ sudo snap install nginx-prometheus-exporter --beta
   ```

   <p align = "center"><img src = "../img/nginx-3.png" width = "600" /></p> 

- **Start Nginx Prometheus Exporter** 

   ```bash
   $ nginx-prometheus-exporter -nginx.scrape-uri=http://localhost:81/metrics
   ```
   <p align = "center"><img src = "../img/nginx-4.png" width = "600" /></p> 

- **Configure Prometheus to scrape from Nginx** 

   ```bash
   $ cd ~/prometheus
   $ vim prometheus.yml
   ```

   Add the following by replacing the older code: 
   ```yaml
    scrape_configs:
    - job_name: "nginx"
        static_configs:
        - targets: ["localhost:9113"]
    ```
   <p align = "center"><img src = "../img/nginx-5.png" width = "400" /></p> 

- **Restart Promethus**
  
  ```bash
  $ ./prometheus --config.file=prometheus.yml
  ```

- **Run Querries against Nginx server in the Prometheus dashboard**
  
  Some of the querries that can be run : 

  ```bash
  nginx_connections_accepted
  nginx_connections_handled
  nginx_http_requests_total
  nginx_up
  ...
  ```
   <p align = "center"><img src = "../img/nginx-6.png" width = "600" /></p> 
   <p align = "center"><img src = "../img/nginx-7.png" width = "600" /></p> 
   <p align = "center"><img src = "../img/nginx-8.png" width = "600" /></p> 

- **Visualize data with Grafana**
   In our last section, we created a dashboard in Grafana that used Data source "Prometheus". Now that Promethus dashboard is still there in the dashboard, and it is accepting data from the Nginx Exporter, we are ready to visualize the data in Grafana. 

   Switch to Grafana portal, and go to the dashboard with Prometheus as the data source. In the Metric, navigate down to where your see metrics start with "nginx_", and those are the metrics that you can visualize. 
   
   <p align = "center"><img src = "../img/nginx-9.png" width = "600" /></p> 

   Select one of the and observe the data in the dashboard, click "Run queries". You will see the data panel like below: 

   <p align = "center"><img src = "../img/nginx-10.png" width = "600" /></p> 
   <p align = "center"><img src = "../img/nginx-11.png" width = "600" /></p> 