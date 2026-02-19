
<a name = "Pg4"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>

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

# **Chapter 4** - Build a Custom Prometheus Exporter 

<!-- (Which ?? Random number generator or the httpd log viewer or Nginx metrics viewer ? )
https://levelup.gitconnected.com/building-a-prometheus-exporter-8a4bbc3825f5
https://matthewzhaocc.com/building-a-custom-prometheus-exporter-in-python-6491d4cdcef3 -->


Exporter is the heart of Prometheus. For any application to be able to send metrics data to Prometheus, you will need to implement an Exporter. This is done via the Prometheus client libraries. These libraries provide necessary building blocks for implementation of the four Prometheus metric types we mentioned before. Prometheus provide programming libraries for development of Exporter in many languages, including GO, JAVA, Python, JavaScript, etc. In this chapter, we will build a simple custom Promethus Exporter that will send metric data to our Promethus server for visualization on Grafana. We will be using two simpler metrics, Gauge and Counter, to send some data to Prometheus. We will use the Python client library and build an Exporter in Python. 

<!-- ## 4.1 Prometheus Client Library -->
To develop an Exporter in whichever programming language, you will need to use the **Prometheus client library** that matches your language of choice. The client libraries implements the aforementioned Exporter metrics types, so you do not have to re-invent the wheel from scratch. For this lab, we will use the Python client library to develop up a simple Exporter. 


### 4.1 Building a random number genertor Exporter

#### 4.1.1 Clone repository: 
  Clone our GitHub repository from the below link: <a href="https://github.com/MizzouCloudDevOps/prometheus_custom_exporter">prometheus_custom_exporter</a>
  
  ```bash
  $ git clone https://github.com/MizzouCloudDevOps/prometheus_custom_exporter.git
  ```

#### 4.1.2 Implementation:
Go to the cloned repository and take a look at the python code.

```bash
$ cd prometheus_custom_exporter
$ cat rand_num.py
```

The random number generator Exporter code is as follows: 

```python
import time
import random
from os import path
import yaml
from prometheus_client.core import GaugeMetricFamily, REGISTRY, CounterMetricFamily
from prometheus_client import start_http_server
totalRandomNumber = 0
class RandomNumberCollector(object):
    def __init__(self):
        pass
    def collect(self):
        rand_num = random.randint(1,20)
        gauge = GaugeMetricFamily("random_number", "A random number gauge", labels=["randomNum"])
        gauge.add_metric(['random_num'], rand_num)
        yield gauge
        count = CounterMetricFamily("random_number_2", "A random number counter", labels=['randomNum'])
        global totalRandomNumber
        totalRandomNumber += rand_num
        count.add_metric(['random_num'], totalRandomNumber)
        yield count

if __name__ == "__main__":
    port = 9001
    frequency = 1

    start_http_server(port)
    REGISTRY.register(RandomNumberCollector())
    while True:
        # period between collection
        time.sleep(frequency)
```

In the above code, we use the Prometheus Python client library to generate two metrics, Gauge and Count. In the Gauge, we randomly generate a integer between 1 and 20, and publish that number for Prometheus to scrape. Then we add the new integer into the summed Count metric and export the Count.After this, we spin up a server at the local host on port 9001 for Prometheus to collect data from and register the Python class on Prometheus. Finally, our Exporter will generate and publish data after defined time interval, in this case, every 1 second. 


#### 4.1.3 Generate Data: 
Once the random numbers are generated and exported via Exporter, we can visualize the data from the web address with port 9001 as below (**Note:** Modify the IP to the public IP of your EC2 instance): 
<p align="center"> <img src="../img/random_num-1.png" width="700px"> </p>
If you keep refreshing the web page, you will see that the random number and the the total are updated every second. 

#### 4.1.4 Prometheus to scrape the data: 

* **Configure Prometheus to scrape data from the Exporter:** 
In the Prometheus configuration file on the EC2 instance, update the application to monitor by doing the following: 

    ```bash
    $ cd ~/prometheus
    $ vim prometheus.yml
    ```
    Update the configuration with the following in the "scrape_configs" section:

    ```yaml
    scrape_configs:
    - job_name: rand_num
        static_configs:
        - targets: ['localhost:9001']
    ```

* **Query the Prometheus metrics:**
  
    Scrape the random number in Gauge metric by executing the "random_number" query. This will show you the number of the integers that have been scraped by Prometheus:
    
    <p align="center"> <img src="../img/random_num-2.png" width="700px"> </p>

    Scrape the total number in Counter metric by executing the "random_number_2_total" query.  This will show you the sum of all the numbers that were scraped from the Exporter:
    
    <p align="center"> <img src="../img/random_num-3.png" width="700px"> </p>
   
#### 4.1.5 Grafana dashboard for data visualization
Now we can use Grafana to visualize the scraped data using diagrams. 

* **Connect to Prometheus data source:** 
  From Grafana dashboard, add a new data source or modify an existing data source to connect to Prometheus at port 9090. If Prometheus/Grafana are on the same machine, then the URL will be "http://localhost:9090", else it will be "http://Prometheus_Server_IP:9090".
  
<p align="center"> <img src="../img/random_num-4.png" width="500px"> </p>

* **Add a dashboard**
  Create a new dashboard or use an existing dashboard to use "Prometheus" as the data srouce:
<p align="center"> <img src="../img/random_num-5.png" width="700px"> </p>

* **Select metric**
In the Query A, select "random_number_2_total" from the "Metric" dropdown menu, and click "Run queries"

<p align="center"> <img src="../img/random_num-6.png" width="700px"> </p>

<p align="center"> <img src="../img/random_num-7.png" width="700px"> </p>

* **Visualize historic data**
  You will be shown the history of the random numbers as below:

<p align="center"> <img src="../img/random_num-8.png" width="700px"> </p>

And the sum of the random numbers as below: 
<p align="center"> <img src="../img/random_num-9.png" width="700px"> </p>


