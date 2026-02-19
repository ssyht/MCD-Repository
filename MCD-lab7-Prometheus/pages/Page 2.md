
# Chapter 2

# Preparation of lab environment

## 2.1 AWS VM instance preparation

### 2.1.1 AWS EC2 overview

*Figure 2.1* shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch a virtual instance created in a new 'Volume' from an Amazon EBS-backed instance snapshot (called 'Root'), in order to access your reserved infrastructure resources over the Internet; you will need to create key pairs and secure it through a security group; all the infrastructure will be created in a specific zone.

<p align = "center"> <img src = "../img/ec2-overview.png" width = "500"></p>

<p style="text-align:center;"><i> Figure 2.1: Overview of an AWS EC2 Instance </i> </p>

### 2.1.2 Create an EC2 VM instance

**Access AWS EC2 Service**

- Login to your Amazon AWS cloud account,
- Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click "Services"
    on the top left corner and select "EC2" service (Elastic Compute Cloud) under the "Compute".

**Manage Key Pairs**

- In left menu, select "Key Pairs" under "Network Security" option.

<p align = "center">	<img src = "../img/ec2-2.png" width = "600" style="align:middle" /></p>

- Click on "Create Key Pair" and create a key pair with a name you like, type "RSA", and pem/ppk based on
    your SSH client type (pem for Mac, and ppk for Windows). Store your downloaded .pem file in a safe
    location, you will need this file to login to your EC2 instance.

**Manage Security Group**

- Select "Security Groups" from the left menu, and click "create security group". Give it a name that you like,     add any description, and appropriate inbound/outbound rules to the security group. Make sure to allow your     computer's IP to connect to the EC2 instance. For the lab purpose, you can set the inbound/outbound rules to allow all traffic/protocol/ports and set the Source IP range to 0.0.0.0/0.

<p align = "center"><img src = "../img/ec2-4-1.png" width = "600" style="align:middle" /></p>
<p align = "center"><img src = "../img/ec2-4-2.png" width = "600" style="align:middle" /></p>

**Launch an Instance**

- In the left-side menu, launch a new instance in the 'Instances' option by clicking on the 'Launch Instance' button
- In step 1 'choose AMI', select the image of 'Ubuntu Server 22.04 LTS' on the AMI list (Select the "64-bit (x86)" architecture);

<p align = "center"><img src = "../img/ec2-5.png" width = "800" /></p>

- In step 2 'Choose Instance Type', select the t2.medium instance to give you 2 vCPUs and 4GB of memory;
 
<p align = "center"><img src = "../img/ec2-6.png" width = "800" /></p>
- In step 3 'configure instance', keep all as default;

<p align = "center"><img src = "../img/ec2-8.png" width = "800" /></p>

- In step 4 'add storage', change the storage size to 30GB;

<p align = "center"><img src = "../img/ec2-9.png" width = "800" /></p>

- In step 5 'Add tags', add 'Key' and 'Value' as you wish or simply skip it;

<p align = "center"><img src = "../img/ec2-7.png" width = "800" /></p>

- In step 6 'Security Group', click "Select an existing security group" and select the security group you just
    created;
<p align = "center"><img src = "../img/ec2-11.png" width = "800" /></p>

- In step 7, review your instance configuration, and then click 'Launch'.

<p align = "center"><img src = "../img/ec2-10.png" width = "800" /></p>

- You will be prompted to choose a key pair, use the 'key-ec2' you created previously. Acknowledge and click
    on "Launch Instances" button.

<p align = "center"><img src = "../img/ec2-12.png" width = "700" /></p>

- In a short time your new instance will be deployed and ready for you to use. Note down the "Public IPv4 address" of the VM instance in the "Details". You will need the IP address to login to the VM instance.

<p align = "center"><img src = "../img/ec2-13.png" width = "700" /></p>

## 2.2 Prometheus/Grafana Installation

In this section, you will install VMware TCE on the Ubuntu Linux running on the EC2 instance you just created.

### 2.2.1 Login to the AWS EC2 instance

AWS EC2 instance using Ubuntu as machine image requires you to login to the VM instance using the user **"ubuntu"**. Login to the VM with the following command from the directory that contains your SSH key:

```bash
$ ssh -i Your_Key ubuntu@VM_public_IP
```

We assume that you are using a MacOS terminal program. If you are using Windows SSH client programs such as PuTTY, please refer to their manual on how to make SSH connections using SSH key. 

### 2.2.2 Install Prometheus

- **Download Prometheus** 
  Download the latest release of Prometheus and extract on the instance (Feel free to change the Prometheus_version variable if there are newer versions available)

    ```bash
    $ sudo apt update && cd ~ && \
      export Prometheus_version=2.36.1
      wget https://github.com/prometheus/prometheus/releases/download/v2.36.1/prometheus-${Prometheus_version}.linux-amd64.tar.gz && \
      tar xvfz prometheus-${Prometheus_version}.linux-amd64.tar.gz && \
      mv prometheus-2.36.1.linux-amd64 prometheus && cd $_

    ```

    You will see a lot of output on the terminal, but at the end you shoud have extracted Prometheus and changed into the "Prometheus" directory, same as below.

    <p align = "center"><img src = "../img/prometheus-1.png" width = "700" /></p>


- **Configuring Prometheus**
  
    Prometheus collects metrics from targets by scraping metrics HTTP endpoints. Since Prometheus exposes data in the same manner about itself, it can also scrape and monitor its own health.

    While a Prometheus server that collects only data about itself is not very useful, it is a good starting example. Save the following basic Prometheus configuration as a file named **prometheus.yml**:

    ```yaml
    # my global config
    global:
        scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
        evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
        # scrape_timeout is set to the global default (10s).

    # Alertmanager configuration
    alerting:
    alertmanagers:
        - static_configs:
            - targets:
                # - alertmanager:9093

    # Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
    rule_files:
        # - "first_rules.yml"
        # - "second_rules.yml"

    # A scrape configuration containing exactly one endpoint to scrape:
    # Here it's Prometheus itself.
    scrape_configs:
        # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
        - job_name: "prometheus"

            # metrics_path defaults to '/metrics'
            # scheme defaults to 'http'.

            static_configs:
            - targets: ["localhost:9090"]
    ```



- **Starting Prometheus**
  To start Prometheus with your newly created configuration file, change to the directory containing the Prometheus binary and run:
  
    ```bash
    $ ./prometheus --config.file=prometheus.yml
    ``` 

        <p align="center"><img src="../img/prometheus-3.png" width = "800" ></p>

- **Connecting to Prometheus**: 
In your web browser, go to  http://IP_Address:9090 to connec to the Prometheus web page: 

    <p align="center"><img src="../img/prometheus-4.png" width = "800" ></p>


### 2.2.3 Install Grafana
There are multiple ways to install Grafana, which are described on the official webpage here: <a href ="https://grafana.com/docs/grafana/next/setup-grafana/installation/debian/">Grafana Installation.</a> In this lab, we will use the APT method to install it. Leave your Prometheus console running, open another console, log into your EC2 instance, and do the following: 

- **Install from APT repository** 
  If you install from the APT repository, then Grafana is automatically updated every time you run apt-get update.

    ```bash
    $ sudo apt-get install -y apt-transport-https
    $ sudo apt-get install -y software-properties-common wget
    $ wget -q -O - https://packages.grafana.com/gpg.key | sudo apt-key add -
    $ echo "deb https://packages.grafana.com/enterprise/deb stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
    $ sudo apt-get update
    $ sudo apt-get install grafana-enterprise 
    ```

    You will see a lot of output on the terminal, but at the end you shoud see that Grafana has been installed on the EC2 instance.

    <p align = "center"><img src = "../img/grafana-1.png" width = "700" /></p>


- **Start Grafana**
  This starts the grafana-server process as the grafana user, which was created during the package installation.

    ```bash
    $ sudo systemctl daemon-reload
    $ sudo systemctl enable grafana-server.service
    $ sudo systemctl start grafana-server
    $ sudo systemctl status grafana-server
    ``` 

  Check the status of Grafana server: 

    ```bash
    $ sudo systemctl status grafana-server
    ``` 
  The output should show the following: 
  <p align="center"><img src="../img/grafana-2.png" width = "600" ></p>

- **Connecting to Grafana Portal**: 
    By default, Grafana runs on the port 3000 on your host instance. In your web browser, go to  http://IP_Address:3000 to connec to the Grafana web page: 

    <p align="center"><img src="../img/grafana-3.png" width = "600" ></p>




**Congratulations!** You have successfully installed both Prometheus and Grafana on your EC2 instance!