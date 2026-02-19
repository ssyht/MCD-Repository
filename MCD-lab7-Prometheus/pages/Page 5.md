<a name = "Pg5"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>


<!-- # **Chapter 5** - Prometheus and Grafan with Docker 
https://logz.io/blog/prometheus-monitoring/
https://github.com/sonnyyu/docker-prometheus-caddy-stack -->

<!-- Reference: 
https://levelup.gitconnected.com/building-a-prometheus-exporter-8a4bbc3825f5 -->

# **Chapter 5** - Monitoring HTTP server through log files
In this chapter, we will go a little further and develop a more applicable Exporter. The Exporter will be deployed on a server that has Apache httpd installed. It will check for http requests made on the server, and export the total number of http requests as well as the total transferred size of the requests, publish the data for Prometheus and Grafana to scrape and visualize the data. 

#### 5.1 Building a log metric Exporter


* **Implementation:** 
  The log metric Exporter code is as follows: 

    ```python
    import os
    import re
    from time import sleep

    from prometheus_client import start_http_server, Counter

    def main():
        start_http_server(9002)
        gather_metrics()

    def gather_metrics():
        print("collecting httpd metrics")
        regex = r"\d+\.\d+\.\d+\.\d+ - \S+ \[.*\] \".*?\" (\d+) (\d+|-).*"
        request_counter = Counter('httpd_requests', 'http request', ["status_code"])
        bytes_sent = Counter('httpd_bytes_sent', 'Total bytes sent by httpd')
        for line in follow_log("/var/log/apache2/access.log"):
            match = re.match(regex, line)
            if match:
                print("updating values")
                status_code = int(match.group(1))
                request_counter.labels(status_code=status_code).inc()
                if match.group(2) != "-":
                    size = int(match.group(2))
                    bytes_sent.inc(size)
                sleep(1)
            else:
                print("line did not match")


    def follow_log(file):
        with open(file, 'r') as f:
            #f.seek(0, os.SEEK_END)
            # infinite loop
            while True:
                line = f.readline()
                if not line:
                    sleep(0.1)
                    continue

                yield line


    if __name__ == '__main__':
        main()
    ```

In the above code, we use the Prometheus Python client library to generate two Counter metrics, a total http requests and a total bytes sent by http requests. Both of these two metrics are the summed values for all the http requests made, retrieved from Apache log file "/var/logs/apache2/access.log". 

* **Configure Prometheus to scrape data from the Exporter:** 
In the Prometheus configuration file on the EC2 instance, update the application to monitor by doing the following: 

    ```bash
    $ cd ~/prometheus
    $ vim prometheus.yml
    ```
    Update the configuration with the following in the "scrape_configs" section (you can also keep the older configs and add the last 3 lines from below):

    ```yaml
    scrape_configs:
    - job_name: logs_metric
        static_configs:
        - targets: ['localhost:9002']
    ```


* **Generate Data:** 
From your web browser, connect to http://EC2_IP:9002 (or any other port that you defined in the Exporter code)
<p align="center"> <img src="../img/log-1.png" width="700px"> </p>

#### 5.2 Prometheus
Now you have successively deployed your Exporter and published metric data for consumption, let's connect Prometheus to scrape the data!

* **Connect Prometheus metrics:**
  
    Scrape the random number in Gauge metric by executing the "httpd_requests" query. This will show you the number of the integers that have been scraped from the Exporter by Prometheus:

    <p align="center"> <img src="../img/log-2.png" width="700px"> </p>


    Scrape the total number in Counter metric by executing the "httpd_bytes_sent" query.  This will show you the sum of all the numbers that were scraped from the Exporter by Prometheus:
    <p align="center"> <img src="../img/log-3.png" width="700px"> </p>

#### 5.3 Grafana

* **Select the metric:**
  From the Metric dropdown menu with in Query A, select "http_requests_total" to visualize the total number of http requests made to the server. Or select "httpd_bytes_sent_total" to visualize the total bytes from all http requests. 
<p align="center"> <img src="../img/log-4.png" width="700px"> </p>


* **Run query to visualize http requests logs:**
  Change the time period toe "Last 5 minutes" to visualize the log data in the past 5 minutes:
<p align="center"> <img src="../img/log-5.png" width="700px"> </p>


* **Run query to visualize total bytes of http requests:**
   Change the time period toe "Last 5 minutes" to visualize the log data in the past 5 minutes:
<p align="center"> <img src="../img/log-6.png" width="700px"> </p>

