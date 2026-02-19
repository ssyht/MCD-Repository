
# Chapter 2

# Preparation of lab environment

## 2.1 AWS VM instance preparation.

### 2.1.1 AWS EC2 overview.

Figure2.1shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch a virtual instance created in a new ‘Volume’ from an Amazon EBS-backed instance snapshot (called ‘Root’), in order to access your reserved infrastructure resources over the Internet; you will need to create key pairs and secure it through a security group; all the infrastructure will be created in a specific zone.

<p align="center"> <img src="../img/ec2-overview.png" width="500px"> </p>
<p align="center"> <i>Figure 2.1: Overview of an AWS EC2 Instance. </i> </p>


### 2.1.2 Create an EC2 VM instance

* Access AWS EC2 Service

	- Login to your Amazon AWS cloud account or if you are using AWS EDUCATE, login to your EDUCATE account from EDUCATE Classroom.
	- Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click “Services” on the top left corner and select “EC2” service (Elastic Compute Cloud) under the “Compute”.


* Manage Key Pairs

	- In left menu, select “Key Pairs” under “Network Security” option.

		<p align="center"> <img src="../img/ec2-2.png" width="700px"> </p>

	- Click on “Create Key Pair” and create a key pair with a name you like, type ”RSA”, and pem/ppk based on your SSH client type (pem for Mac and ppk for Win10 with PuTTY). Store your downloaded .pem file in a safe    location, you will need this file to login to your EC2 instance.

* Manage Security Group

	- Select “Security Groups” from the left menu, and click ”create security group”. Give it a name that you like, add any description, and appropriate inbound/outbound rules to the security group. Make sure to allow your    computer’s IP to connect to the EC2 instance. For the lab purpose, you can set the inbound/outbound rules to allow all TCP/SSH traffics and set the Source IP range to 0.0.0.0/0.

<p align="center"> <img src="../img/ec2-4.png" width="800px"> </p>

* Launch an Instance

	- In the left-side menu, launch a new instance in the ‘Instances’ option by clicking on the ‘Launch Instance’    button
	- In step 1 ‘choose AMI’, select the image of ‘Ubuntu Server 20.04 LTS’ on the AMI list;

	<p align="center"> <img src="../img/ec2-5.png" width="900px"> </p>

	- In step 2 ‘Choose Instance Type’, select the t2.medium instance;

	<p align="center"> <img src="../img/ec2-6.png" width="900px"> </p>

	- In step 3 ‘configure instance’, keep all as default;

	<p align="center"> <img src="../img/ec2-8.png" width="900px"> </p>

	- In step 4 ‘add storage’, change the storage size to 30GB;

	<p align="center"> <img src="../img/ec2-9.png" width="900px"> </p>

	- In step 5 ‘Add tags’, add ‘Key’ and ‘Value’ as you wish or simply skip it;

	<p align="center"> <img src="../img/ec2-7.png" width="900px"> </p>

	- In step 6 ‘Security Group’, click “Select an existing security group” and select the security group you just
    created;

	<p align="center"> <img src="../img/ec2-11.png" width="700px"> </p>

	- In step 7, review your instance configuration, and then click ‘Launch’.
	
	<p align="center"> <img src="../img/ec2-10.png" width="900px"> </p>

	- You will be prompted to choose a key pair, use the ‘key-ec2’ you created previously. Acknowledge and click
    on “Launch Instances” button.

	<p align="center"> <img src="../img/ec2-12.png" width="600px"> </p>

	- In a short time your new instance will be deployed and ready for you to use. Note down the “Public IPv address” of the VM instance in the “Details”. You will need the IP address to login to the VM instance.

	<p align="center"> <img src="../img/ec2-13.png" width="900px"> </p>

## 2.2 Topology
Once the VM instance has been created and is up running, please note down the public IP of the VM instance (Used for the Controller node).


The virtual IPs and ports that we will configure for the rest of the topology (Used for the other 6 nodes).

<p align="center"> <img src="../img/vIP_tables.png" width="700px"> </p>
<p align="center"> <i>Table 2.1: Virtual IPs and ports for the topology</i></p>


<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
Root and Slave switches do not have a port on each other, so they can not be reached using ping commands. In this way, we keep them safe by not allowing users to connect to them. </blockquote>

```
```
## 2.3 Login to the AWS EC2 instance

Once the VM instance is up and running, use the key pair you created and downloaded earlier to log in to the EC instance.

<p align="center"> <img src="../img/ec2-login.png" width="700px"> </p>


Update the instance Linux by running:

```bash
$ sudo apt-get -y update
```
## 2.4 Install Docker and Docker-compose

To be able to use Docker container, we need to install Docker on the VM instance first. From your command line terminal, run the following commands:

```bash
$ sudo curl -fsSL https://get.docker.com -o get-docker.sh
$ sudo sh get-docker.sh
$ sudo usermod -aG docker $USER
$ sudo apt-get -y install docker-compose
```
Log out and back into the EC2 instance to grant your non-root user access to run the Docker daemon as a fully privileged service and avoid having to use “sudo”.

## 2.5 Download our GitHub repo

We have prepared a Github repository with the scripts required in this lab for you to download and use. From your home directory, run

```bash
$ cd ~
$ git clone https://github.com/wangso/Dolus-SDN-demo.git
$ cd Dolus-SDN-demo
```

