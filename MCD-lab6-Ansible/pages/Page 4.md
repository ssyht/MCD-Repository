
<a name = "Pg4"></a>



# **Chapter 4** - Deploying an Example Application in Ansible
In this chapter, you will continue from the concepts learnt from the last chapter, and create a LAMP stack that runs a web server on the Magaged nodes.

## 4.1 Ansible Playbook
A LAMP stack is web application stack that is used to create websites using some of the most used technologies. The following are the four technologies that are collectively known as the 'LAMP':
* **Linux**: The operating system for the server being used.
* **Apache**: Apache is the web server which is used for creating the application.
* **MySQL/MariaDB**: The database to be used which can aid in feeding the data to the web application 
* **PHP**: The language used to create the logic/pages of the websites.

In this section, we will be creating a LAMP stack to host a website on the Node1. This playbook is going to perform the following plays:
* Install packages on the node such as Apache server (HTTPD), MariaDB, PHP
* Enabling HTTP services on the node such that the example website is accessible on the Internet. (Remember we set the HTTP protocol in our Security Group, that enabled the inbound rule for accepting the HTTP requests)
* Start Apache's HTTPD web server
* Start MariaDB database server
* Download a sample PHP page from a remote URL
* Access the website through this PHP page

#### 4.1.1 Ansible configuration file
First we need to look at and update the ansible configuration file.

* **Configuration files in your cloned Git repo**

  ```bash
  $ cd ~/ansible-demo/lamp
  $ cat ansible.cfg
  ```
  Output:

  ```bash
  [defaults]
  host_key_checking = False
  inventory= /home/ec2-user/ansible-demo/inventory/hosts
  remote_user = ansibledevops
  private_key_file = /home/ec2-user/.ssh/"Your_Private_Key"
  ```
  **Notice** that this configuration file is almost the same to the previous one that we used in Chapter 3, with only one difference: the remote_user is now changed to "ansibledevops". This is because we have configured a new user on the remote nodes and disabled ec2-user from logging into the nodes. From now on, the remote user you will be using on the remote nodes will be just the "ansibledevops". 

* **Update the Ansible configuration**

  Update the "private_key_file" variable to use your own private key by changing "Your_Private_Key" to your own value. In the below command, change the 2nd "Your_Private_Key" to your own private key name.

  ```bash
  $ sed -i 's&private_key_file = /home/ec2-user/.ssh/"Your_Private_Key"&private_key_file = /home/ec2-user/.ssh/"Your_Private_Key"&g' ansible.cfg
  ```

  For example, in my case (my private key is "id_rsa"): 

  ```bash
  $ sed -i 's&private_key_file = /home/ec2-user/.ssh/"Your_Private_Key"&private_key_file = /home/ec2-user/.ssh/id_rsa&g' ansible.cfg
  ```

  Or, if the command above is confusing you, just do the following: 

  ```bash
  $ vim ansible.cfg
  ```
  And manually update the value "Your_Private_Key" in the last line to the name of your private key. 

#### 4.1.2 Check Playbook file
We have prepared the Playbook yaml file for this example application. 

* **Check the Playbook file**: 

  ```bash
  $ cd ~/ansible-demo/lamp
  $ cat lampStack.yaml
  ```
  Output:

    ```yaml
    ---
    - name: LAMP for website
      user: ansibledevops 
      hosts: node1 
      become: yes
      tasks:
        - name: install related packages 
          yum:
            name:
              - httpd
              - mariadb-server 
              - php
              - php-mysql
            state: latest
        - name: enable and start HTTP service
          service:
            name: httpd 
            enabled: true 
            state: started
        - name: enable and start mariadb 
          service:
            name: mariadb 
            enabled: true 
            state: started
        - name: get index file 
          get_url:
            url: "https://www.middlewareinventory.com/index.php" 
            dest: /var/www/html/index.php
            mode: 0644
          check_mode: no
        - name: view webpage 
          uri:
            url: http://Node1_Public_IP/index.php 
            status_code: 200
          check_mode: no
    ```

  Use the following content in the yaml file. Observe the YAML file will define the following things:
  * **user** - which user to use, for sudo purposes or as different settings.
  * **name** - sets the name of the plays
  * **hosts** - mostly used as a group of hosts defined in the inventory file. For our example, we will just pick the node1 as host.
  * **become** - gives flexibility for the engine to become certain user such as e.g., a root user
  * **tasks** - are just the different tasks that are streamlined. Note that tasks as 'yum', 'service' etc. are linux commands that the playbook is going to execute.
  * **Check_mode: no** - specifies that during dry-run these tasks are not going to be executed since they have dependencies on previous tasks which do not get executed during dry-run as well. 

* **Update the Playbook file**
  You will need to update the Playbook to access the web page after installing the LAMP stack on your node1. Run the following command to update the "url" by **replacing** **"Your_Node1_Public_IP"** with your own node1 public IP: 

  ```bash
  $ sed -i "s&url: http://Node1_Public_IP/index.php&url: http://Your_Node1_Public_IP/index.php&g" lampStack.yaml
  ```
  For example, in my case: 
  ```bash
  $ sed -i "s&url: http://Node1_Public_IP/index.php&url: http://44.200.9.15/index.php&g" lampStack.yaml
  ```

#### 4.1.3 Syntax Checking
Ansible allows you to check the syntax of the playbook. This allows for quickly verifying that everything on the playbook is correctly coded.
Run the following command on the engine to verify whether or not the lampStack.yaml is a correctly prepared playbook.

  ```bash
  #navigate to ansible-basic folder where there are the config and the yaml files are present 
  $ cd ~/ansible-demo/lamp
  #perform the syntax checking on the lampStack.yaml file.
  $ ansible-playbook --syntax-check lampStack.yaml
  ```
  * A correctly syntaxed file will result in output as shown in figure below:

  <p align="center"> <img src="../img/chapter4/chapter4-01.png" width="600px"></p>

  * If there is an mistyped the word 'tasks' as 'taks' in the playbook, then the resulting output would be:

  <p align="center"> <img src="../img/chapter4/chapter4-02.png" width="700px"></p>

### 4.3.2 Dry-Running Playbook
Ansible also allows to dry run the playbook without making the actual changes to the system. This can be achieved by using the '-C' flag on the ansible-playbook startup code.
```bash
$ ansible-playbook -C lampStack.yaml
```
Following snapshot shows how this task carries out. Do not panic if you see the "Fatal" error message as since we are doing a dry run, the php file is not loaded at all. 

  <p align="center"> <img src="../img/chapter4/chapter4-04.png" width="700px"></p>
  
### 4.3.3 Executing a Playbook
Running a playbook can be achieved by using the following command:

```bash
  $ ansible-playbook lampStack.yaml
```

Following snapshot shows how this task carries out.

  <p align="center"> <img src="../img/chapter4/chapter4-03.png" width="700px"></p>

### 4.3.4 Realizing the Ansible Automation
By executing the playbook, you have successfully started a fully functioning website on the ansibleNode1. To realize that this is indeed the case, go to the AWS console where your ansibleNode1 resides. From the details, copy the public IP of the instance, and use it in a new tab in your browser.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color = green> <b> Note: </b></font>
  <font color = "black">By default, the copy-pasting of the public IP from AWS uses HTTPS protocol. This means that on the first try, the web browser may return error. Fix the URL by removing the 's' to use HTTP protocol instead.
  </font></blockquote>

The following snapshot shows that the playbook was indeed able to copy the index.php file from the URL we used in the YAML file and to point the landing page for the Node1 instance:

  <p align="center"> <img src="../img/chapter4/chapter4-05.png" width="700px"></p>
