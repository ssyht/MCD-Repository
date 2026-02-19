
# Chapter 2

# Preparation of lab environment

## 2.1 AWS VM instance preparation

### 2.1.1 AWS EC2 overview

Figure 2.1 shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch a virtual instance created in a new 'Volume' from an Amazon EBS-backed instance snapshot (called 'Root'), in order to access your reserved infrastructure resources over the Internet; you will need to create key pairs and secure it through a security group; all the infrastructure will be created in a specific zone.

<p align = "center"> <img src = "../img/ec2/ec2-overview.png" width = "500"></p>

<p style="text-align:center;"><i> Figure 2.1: Overview of an AWS EC2 Instance </i> </p>

### 2.1.2 Create an EC2 VM instance

**Access AWS EC2 Service**

- Login to your Amazon AWS cloud account,
- Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click "Services"
    on the top left corner and select "EC2" service (Elastic Compute Cloud) under the "Compute".

**Manage Key Pairs**

- In left menu, select "Key Pairs" under "Network Security" option.

- Click on "Create Key Pair" and give a name you like, select type "RSA", and pem/ppk based on your SSH client type (pem for Mac and ppk for Win10 with PuTTY). 

<p align = "center">	<img src = "../img/ec2/ec2-2.png" width = "600" style="align:middle" /></p>

- Click "create key pair", and once its done, store your downloaded .pem/.ppk file in a safe location, you will need this file to login to your EC2 instance.

**Manage Security Group**

- Select "Security Groups" from the left menu, and click "create security group". Give it a name that you like, add any description, and select your default VPC. 

<p align = "center"><img src = "../img/ec2/ec2-4-1.png" width = "600" style="align:middle" /></p>

Add appropriate inbound/outbound rules to the security group. Make sure to allow your computer's IP to connect to the EC2 instance. For the lab purpose, you can set the inbound/outbound rules to allow all traffic/protocol/ports and set the Source IP range to 0.0.0.0/0. Also add "SSH" with protocol "TCP" with Source IP range to 0.0.0.0/0.

<p align = "center"><img src = "../img/ec2/ec2-4-2.png" width = "600" style="align:middle" /></p>

<p align = "center"><img src = "../img/ec2/ec2-4-3.png" width = "600" style="align:middle" /></p>

**Launch an Instance**

- In the left-side menu, launch a new instance in the 'Instances' option by clicking on the 'Launch Instance' button. Give it a name you like, such as "VMware-tce". 

<p align = "center"><img src = "../img/ec2/ec2-5.png" width = "500" /></p>

- In 'Application and OS Images', select 'Ubuntu' and the image of 'Ubuntu Server 22.04 LTS' on the AMI list (Select the "64-bit (x86)" architecture);
  
<p align = "center"><img src = "../img/ec2/ec2-6.png" width = "500" /></p>

- In 'Instance Type', select the t2.large instance to give you 2 vCPUs and 8GB of memory;

<p align = "center"><img src = "../img/ec2/ec2-8.png" width = "500" /></p>

- In 'Key pair', choose the key pair you just created from the drop down menu;

<p align = "center"><img src = "../img/ec2/ec2-9.png" width = "500" /></p>

- In 'Network settings', click "Select an existing security group" and select the security group you just created;

<p align = "center"><img src = "../img/ec2/ec2-10.png" width = "500" /></p>

- In 'Configure storage', change the size to 30GiB of 'gp2' Root volume. 

<p align = "center"><img src = "../img/ec2/ec2-11.png" width = "500" /></p>

- On the right hand side, in 'Summary', make sure you have the right settings, and then click 'Launch instance'.

<p align = "center"><img src = "../img/ec2/ec2-12.png" width = "250" /></p>

- You will be shown a 'success' message, and click button to 'View all instance'.

<p align = "center"><img src = "../img/ec2/ec2-13.png" width = "600" /></p>

- In a short time your new instance will be deployed and ready for you to use. Note down the "Public IPv address" of the VM instance in the "Details". You will need the IP address to login to the VM instance.

<p align = "center"><img src = "../img/ec2/ec2-14.png" width = "600" /></p>

## 2.2 TCE installation

In this section, you will install VMware TCE on the Ubuntu Linux running on the EC2 instance you just created.


#### 2.2.1 Login to the AWS EC2 instance

AWS EC2 instance using Ubuntu as machine image requires you to login to the VM instance using the user **"ubuntu"**. Login to the VM with the following command from the directory that contains your SSH key:

```bash
$ ssh -i Your_Key ubuntu@VM_public_IP
```

#### 2.2.2 Install Docker and Kubectl

Follow the below commands to install Docker on the VM instance:

```bash
$ sudo apt -y update
$ sudo apt -y install apt-transport-https ca-certificates curl gnupg-agent software-properties-common 
$ sudo apt -y update 
$ sudo apt -y install docker.io containerd 
$ sudo usermod -aG docker ubuntu  
```

Verify that Docker has been successfully installed: 

```bash
$ sudo docker version 
```

<p align="center"><img src="../img/installation/docker-install.png" width = "400" ></p>
  
Install Kubectl tool to interact with Kubernetes cluster:

```bash
$ sudo snap install kubectl --classic
```

Verify that Docker has been successfully installed: 

```bash
$ kubectl version --client 
```

<p align="center"><img src="../img/installation/kubectl-install.png" width = "800" ></p>


#### 2.2.3 Install Tanzu CLI
The tanzu CLI is used for deploying and managing Tanzu Community Edition. For the purpose of this lab, you will install the CLI on the Ubuntu Linux instance that you have created during previous step. 

First you need to download Tanzu CLI tarball file. From your terminal, run the following command: 

<!-- ```bash
$ wget https://github.com/vmware-tanzu/community-edition/releases/download/v0.11.0-rc.2/tce-linux-amd64-v0.11.0-rc.2.tar.gz
``` -->

```bash
$ wget https://github.com/vmware-tanzu/community-edition/releases/download/v0.12.1/tce-linux-amd64-v0.12.1.tar.gz
```

<p align="center"><img src="../img/installation/tce-3.png" width = "700" ></p>

Uncompress the tarball file:

```bash
$ tar -xzvf tce-linux-amd64-v0.12.1.tar.gz
```

Install Tanzu CLI:

```bash
$ cd tce-linux-amd64-v0.12.1
$ ./install.sh
```

<p align="center"><img src="../img/installation/tce-cli-install.png" width = "400" ></p>

<!--
#### Install AWS CLI 
To be able to use AWS services from the EC2 VM instance with Tanzu CLI, you also need to configure AWS CLI 
-->

#### 2.2.3 Install AWS cli:

```bash
$ sudo apt install -y awscli
```

<p align="center"><img src="../img/installation/awscli-install.png" width = "600" ></p>

#### 2.2.4 Configure AWS credentials:

```bash
$ aws configure
``` 

You will need to use your own aws key and secret key to configure AWS access. The aws key and secret key can be obtained only when you create a new access key. If you lose or forget your secret key, you cannot retrieve it. Instead, create a new access key and make the old key inactive. Click your account name on the top right corner of your account, then 'Security credentials', 

<p align = "center"><img src = "../img/ec2/ec2-15.png" width = "300" /></p>

then click 'create access key', 

<p align = "center"><img src = "../img/ec2/ec2-16.png" width = "700" /></p>

then click 'Download .csv file',

<p align = "center"><img src = "../img/ec2/ec2-17.png" width = "500" /></p>

You will be able to open up the csv file and retrieve your access key and secret key. 

Then with your access key and secret key, configure your aws cli with your preferred AWS region, as shown below: 

<p align="center"><img src="../img/installation/aws-configure1.png" width = "550" ></p>

To make sure your have correctly configured AWS cli, run the following command to verify: 

```bash
$ cat ~/.aws/credentials
``` 

<p align="center"><img src="../img/installation/aws-configure2.png" width = "550" ></p>
