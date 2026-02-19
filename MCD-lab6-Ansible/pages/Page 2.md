
<a name = "Pg2"></a>

# **Chapter 2** - Preparation of lab environment

In this chapter, you will create the launch the Ansible nodes using AWS EC2 services, and then configure the nodes to speak to each other using Secure Shell (SSH) concepts.

## 2.1 AWS VM instance preparation

### 2.1.1 AWS EC2 overview
Figure 2.1 shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch three EC2 instances that will be used to perform this lab. You will assign a key pair to be able to SSH into these instances from your computer. You will also create a security group to write different inbound and outbound rules. ; all the infrastructure will be created in a specific zone.

<p align="center"> <img src="../img/ec2-overview.png" width="500px"></p>
<p align="center"> <i> Figure 2.1: AWS EC2 Service</i></p>

### 2.1.2 Create Ansible nodes on AWS

As mentioned earlier, you will be starting with creation of a key pair that will be used to gain a command line access to the EC2 instances. Then you will set up a security group with different rules. You will then go through the process of launching the AWS instances for this lab.

**Access AWS EC2 Service**

* Login to your Amazon AWS cloud account,
* Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click "Services" on the top left corner and select "EC2" service (Elastic Compute Cloud) under the "Compute" or simply type 'EC2' to access the service (See Fig. 2.2).

<p align="center"> <img src="../img/ec2_finder.png" width="500px"></p>
<p align="center"> <i> Figure 2.2: Accessing to the EC2 Service.</i></p>

**Manage Key Pairs**

<p align="center"> <img src="../img/sg-nav.png" width="200px"></p>
<p align="center"> <i> Figure 2.3: EC2 key pairs and security group navigation.</i></p>

* In left menu, select "Key Pairs" under "Network & Security" option as shown in 2.3.

<p align="center"> <img src="../img/create-keypair.png" width="300px"></p>
<p align="center"> <i> Figure 2.4: Creating Key Pair in EC2.</i></p>

* Click on "Create Key Pair" and create a key pair with a name you like, select "RSA", and "pem/ppk" basedonyour SSH client type ("pem" for Mac and "ppk" for Win10 with PuTTY, See Fig. 2.4). Additionally, the "pem" file can be used with MobaXterm in Win10. Once the key pair is created, download and store your .pem/.ppk file somewhere in your local computer, you will need this file to login to your EC2 instance and for Ansible nodes communication.

* If you are on MacOS, Linux, or any *nix based OS you will need to set the file permissions on the key for it to work with SSH. This will prevent any other user or group from reading, writing or modifying the key.

  ```bash
  $ chmod 600 yourkeyfilename
  ```

***Manage Security Group*** 

* Select "Security Groups" as shown in 2.3, and click "create security group". Give it a name that you like, add any description, and choose the inbound rules for this security group as shown in Fig. 2.5 For this lab, you can set the inbound/outbound rules to allow all traffic/protocol/ports and set the Source IP range to 0.0.0.0/0.

<p align = "center"><img src = "../img/ec2-4-2.png" width = "600" style="align:middle" /></p>

<p align = "center"><img src = "../img/ec2-4-3.png" width = "600" style="align:middle" /></p>

<p align="center"> <i> Figure 2.5: Setting inbound rules in Security group</i></p>


***Launch Ansible Instances***

For this lab, you will need three instances, one for ansible engine and two for ansible nodes. There is no difference in the configuration type and allocation settings, so you can initiate the launch of all the three instances at once.
* From the left navigation menu in EC2, select 'Instances' to create instances and then click on 'Launch Instance' from the right-top.
* Setting the tags is not required, but is a best practice. You can give module = ansible as the key pair if you want

<p align = "center"><img src = "../img/instance_launch.png" width = "500" /></p>

* Choose the Amazon Linux 2 AMI (HVM) that you can see under 'Quick start' under the section 'Application and OS Images (Amazon Machine Image)'. Keep default for architecture

<p align = "center"><img src = "../img/instance_type.png" width = "500" /></p>

* Under the 'Instance Type', select 't2.micro (Free Tier Eligible)'

<p align = "center"><img src = "../img/instance_micro.png" width = "500" /></p>

* Under the 'Key pair (login)', from the dropdown, click on the key you created before

<p align = "center"><img src = "../img/instance_key.png" width = "500" /></p>

* In 'Network settings', click "Select an existing security group" and select the security group you just created;

<p align = "center"><img src = "../img/ec2-10.png" width = "500" /></p>

* In 'Configure storage', change the size to 8GiB of 'gp2' Root volume.

<p align = "center"><img src = "../img/instance_volume.png" width = "500" /></p>

* On the right hand side, in 'Summary', change the number of instances from 1 to 3. Make sure you have the right settings, and then click 'Launch instance'. Click on 'Launch Instance'. This will create the instances.

<p align = "center"><img src = "../img/instance_sumary.png" width = "500" /></p>

* You will be shown a 'success' message, and click button to 'View all instance'.

<p align = "center"><img src = "../img/instance_deployed.png" width = "500" /></p>

* In a short time your new instance will be deployed and ready for you to use. Make sure to change the names of the instances to ansible, node1 and node2. Note down the "Public IPv address" of the VM instance in the "Details". You will need the IP address to login to the VM instance.

<p align = "center"><img src = "../img/instance_ready.png" width = "500" /></p>


### 2.2 Configuring Ansible Control Node
In this section, you will configure the Ansible Control node, and install Ansible as well as required libraries. Ansible Control instance is where you will be installing the Ansible framework to get started with Ansible.

#### 2.2.1 Upload your key pair to the Ansible Control node

  You will use SSH login for the Ansible engine and the nodes to work together in this lab. For this purpose, we will upload the private key downloaded from AWS to the engine instance, so it can login to the nodes in the topology without having to generate new keypairs. To upload the key, do the following from your local machine where your private key is stored: 

  ```bash 
  $ scp -i "Your_Private_Key" "Your_Private_Key" ec2-user@"Your_Instance_Public_IP":~/.ssh/
  ```
  For example, for this case: 
  ```bash 
  $ scp -i ansibleKey ansibleKey ec2-user@34.200.214.26:~/.ssh/
  ```

#### 2.2.2 Login to the Ansible Control node

  You will be using the key-pair that you created during AWS instance creation steps to login to the instance. Change the two quoted variables to your own values. 

  ```bash
  $ ssh -i "Path/Your_Private_Key" ec2-user@"Your_Instance_Public_IP"
  ```
    For example, for this case: 
  ```bash 
  $ ssh -i ansibleKey ec2-user@34.200.214.26
  ```
  
<p align="center"> <img src="../img/chapter3/chapter3-1.png" width="550px"></p>

#### 2.2.3 Clone our Github repository to the Control node
We have created a Github repo that has the template Ansible code for this lab. You will need to clone this repo and work from the code in there. However, the Amazon Linux 2 machine image we used does not have git by default, so you will need to install it first, and then clone our Git repo.

* **Install git** 

  ```bash 
  $ sudo yum -y install git
  ```
  <p align="center"> <img src="../img/chapter3/chapter3-7.png" width="700px"></p>

* **Clone Git repo**

  ```bash
  $ cd ~
  $ git clone https://github.com/MizzouCloudDevOps/ansible-demo.git
  ```
  <p align="center"> <img src="../img/chapter3/chapter3-8.png" width="600px"></p>

#### 2.2.4 Install Ansible

  ```bash
  $ cd ~/ansible-demo
  $ sudo bash ./control-node-install.sh
  ```
  This installation process will take a couple of minutes to complete. 
  <p align="center"> <img src="../img/chapter3/chapter3-10.png" width="500px"></p>
