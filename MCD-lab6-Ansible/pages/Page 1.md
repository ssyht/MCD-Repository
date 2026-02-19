<a name = "Pg1"></a>

<!--# **Overview and Getting started with Ansible-->

<h1 id="chapter-1---cybersecurity-use-case"><strong>Chapter 1</strong> - Overview and Getting started Ansible</h1>


### 1.1 Purpose of the Lab

<h3> Overview </h3>
<p>In this chapter, we will explore Ansible as an automation tool for managing servers in the cloud. You will learn how to use AWS cloud to bring up a simple Ansible topology that has 3 nodes - one Control node and 2 Managed nodes. Then you will go through several modules to learn how Ansible can be used to automate processes, e.g., user management and software/library management. In the last module in this lab, you will go through a use case application designed using cyber defense basics to learn about how to use Ansible to manage different hosts in the AWS cloud, including a vulnerable server and an attacker, and then you will perform some attack/defense practices in these two hosts. </p>


### 1.2 References to guide lab work
Please use the links below to learn more about Ansible and to help you understand the lab contents.

* Ansible – *https://www.ansible.com/*
* Ansible documentation – *https://docs.ansible.com/*
* Ansible git repo – *https://github.com/ansible/ansible*

For this lab, we assume that you already have some knowledge/experience with using AWS platform. Here are some references for these pre-requisites:
* Amazon Web Services – *https://aws.amazon.com*
* AWS Documentation– *https://docs.aws.amazon.com*

### 1.3 Ansible background
Ansible is an open-source automation tool to perform tasks such as configuration management, application deployment, service orchestration and integration. Ansible helps improve the efficiency, management, scale, and performance of the end-to-end development stack of an organizational unit. 

Ansible works by connecting to your nodes and pushing out small programs—called modules—to these nodes. Modules are used to accomplish automation tasks in Ansible. These programs are written to be resource models of the desired state of the system. Ansible then executes these modules and removes them when finished.

Ansible can be installed on Red Hat® Enterprise Linux®, CentOS, or Fedora; Ubuntu; Debian; and many other operating systems.

#### 1.3.1 Advantages of Ansible

Ansible is agentless, which means the nodes it manages do not require any software to be installed on them. Ansible reads information about which machines you want to manage from your inventory. Ansible has a default inventory file, but you can create your own and define which servers you want to be managed. 

Ansible uses SSH protocol to connect to servers and run tasks. By default, Ansible uses SSH keys with ssh-agent and connects to remote machines using your current user name. Root logins are not required. You can log in as any user, and then su or sudo to any user.

#### 1.3.2 Basic Ansible environment components: 
A basic Ansible environment has three main components:

<p align="center"> <img src="../img/ansible-arch.png" width="300px"></p>
<p align="center"> <i> Figure 1.1: Ansible basic components</i></p>


* **Control node**: Any machine with Ansible installed. You can run Ansible commands and playbooks by invoking the ansible or ansible-playbook command from any control node. You can use any computer that has a Python installation as a control node - laptops, shared desktops, and servers can all run Ansible. However, you cannot use a Windows machine as a control node. You can have multiple control nodes.
* **Managed nodes**: The network devices (and/or servers) you manage with Ansible. Managed nodes are also sometimes called “hosts”. Ansible is not installed on managed nodes.
* **Inventory**: A list of managed nodes. An inventory file is also sometimes called a “hostfile”. Your inventory can specify information like IP address for each managed node. An inventory can also organize managed nodes, creating and nesting groups for easier scaling. To learn more about inventory, see the Working with Inventory section.


#### 1.3.3 Other essential concepts in Ansible

* **Collections**: Collections are a distribution format for Ansible content that can include playbooks, roles, modules, and plugins. You can install and use collections through Ansible Galaxy. To learn more about collections, see Using collections.
* **Modules**: The units of code Ansible executes. Each module has a particular use, from administering users on a specific type of database to managing VLAN interfaces on a specific type of network device. You can invoke a single module with a task, or invoke several different modules in a playbook. Starting in Ansible 2.10, modules are grouped in collections. For an idea of how many collections Ansible includes, take a look at the Collection Index.
* **Tasks**: The units of action in Ansible. You can execute a single task once with an ad-hoc command.
* **Playbooks**: Ordered lists of tasks, saved so you can run those tasks in that order repeatedly. Playbooks can include variables as well as tasks. Playbooks are written in YAML and are easy to read, write, share and understand. To learn more about playbooks, see Intro to playbooks.

<p align="center"> <img src="../img/ansible-file-template-modules.png" width="300px"></p>
<p align="center"> <i> Figure 1.2: Ansible Playbook Implementation</i></p>



## 1.4 Lab topology
In this lab, we will setup a topology that uses i) one EC2 instance with t2.micro configuration to be used as the Ansible Control node, and two more t2.micro instances that are used as Managed nodes. All the t2.micro VM instances have 1 CPU, and 1GB of memory, and 30GB of storage.

<p align="center"> <img src="../img/topology.png" width="300px"></p>
<p align="center"> <i> Figure 1.3: Lab Topology</i></p>

## 1.5 Prerequisites
The prerequisites for this lab are:
* AWS Account – You will require an AWS account to perform this lab. All of the resources to be used are free tier so they will not incur any charges.
* Basic Linux knowledge – You will require some basic Linux command line knowledge in order to configure the Ansible nodes.
* Github Account - You will require to download scripts from our Github account.

## 1.6 What you will do in this lab

* Deploy 3 EC2 instaces in AWS
* Install Ansible in a main instance
* Familiarize with Ansible commands
* Deploy an example Ansible Web application Playbook
* Deploy an Ansible Audit Playbook
