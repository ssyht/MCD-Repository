<a name = "Ch2"></a>

# **Chapter 2** - Preparation of lab environment
In this chapter, you will create the KubeEdge nodes using AWS EC2 services, and then install a KubeEdge cluster, including one Cloud Core node and two Edge Core nodes, on these instances.

## 2.1 AWS EC2 overview
Figure 2.1 shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch a
virtual instance created in a new ‘Volume’ from an Amazon EBS-backed instance snapshot (called ‘Root’), in order
to access your reserved infrastructure resources over the Internet; you will need to create key pairs and secure it
through a security group; all the infrastructure will be created in a specific zone.

<p align="center"> <img src="../img/ec2-overview.png" width="500px"> </p>

<p align="center"> <i> Figure 2.1: Overview of an AWS EC2 Instance </i></p>

## 2.2 Create Cloud Core instance on AWS
### 2.2.1 Connect to AWS EC2 Service
We first need to create a EC2 instance, and run the Cloud Core on it. The Cloud Core will be used to create and manage a KubeEdge cluster, and publish its IP for Edge Core to be added to the cluster.

* Login to your Amazon AWS cloud account,
* Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click “Services” on the top left corner and select “EC2” service (Elastic Compute Cloud) under the “Compute”.

### 2.2.2 Manage Key Pairs

* In left menu, select “Key Pairs” under “Network Security” option.

<p align="center"> <img src="../img/ec2-2.png" width="600px"></p>

* Click on “Create Key Pair” and create a key pair with a name you like, type ”RSA”, and pem/ppk based on
your SSH client type (pem for Mac and ppk for Win10 with PuTTY). Store your downloaded .pem file in a safe
location, you will need this file to login to your EC2 instance.

### 2.2.3 Manage Security Group
* Select “Security Groups” from the left menu, and click ”create security group”. Give it a name that you like,
add any description, and appropriate inbound/outbound rules to the security group. Make sure to allow your
computer’s IP to connect to the EC2 instance. For the lab purpose, you can set the inbound/outbound rules to
allow all traffic/protocol/ports and set the Source IP range to 0.0.0.0/0.

<p align="center"> <img src="../img/ec2-4.png" width="700px"></p>

### 2.2.4 Launch an Instance
* In the left-side menu, launch a new instance in the ‘Instances’ option by clicking on the ‘Launch Instance’
button
* In step 1 ‘choose AMI’, select the image of ‘Ubuntu Server 20.04 LTS’ on the AMI list;

<p align="center"> <img src="../img/ec2-5.png" width="900px"></p>

* In step 2 ‘Choose Instance Type’, select the t2.medium instance;

<p align="center"> <img src="../img/ec2-6.png" width="800px"></p>

* In step 3 ‘configure instance’, keep all as default;
  
<p align="center"> <img src="../img/ec2-8.png" width="800px"></p>

* In step 4 ‘add storage’, change the storage size to 30GB;

<p align="center"> <img src="../img/ec2-9.png" width="800px"></p>

* In step 5 ‘Add tags’, add ‘Key’ and ‘Value’ as you wish;

<p align="center"> <img src="../img/ec2-7.png" width="800px"></p>

* In step 6 ‘Security Group’, click “Select an existing security group” and select the security group we just created;
  
<p align="center"> <img src="../img/ec2-11.png" width="600px"></p>

* In step 7, review your instance configuration, and then click ‘Launch’.

<p align="center"> <img src="../img/ec2-10.png" width="600px"></p>

* You will be prompted to choose a key pair, use the ‘key-ec2’ you created previously. Acknowledge and click
on “Launch Instances” button

<p align="center"> <img src="../img/ec2-12.png" width="600px"></p>

* In a short time your new instance will be deployed and ready for you to use. Note down the “Public IPv4
address” of the VM instance in the “Details”. You will need the IP address to login to the VM instance.

<p align="center"> <img src="../img/ec2-13.png" width="700px"></p>

## 2.3 Create Edge Core nodes

Repeat the above EC2 section to create the Edge Core nodes. For the lab demonstration purpose, you will create 2
EC2 instances of different sizes, i.e. one of t2.small type, and one of t2.large type. Keep the other configurations the
same on both machines as the Cloud Core node. We will use these two different configuration to show how you can
run your application on selected node based on your requirement.