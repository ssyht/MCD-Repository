<a name = "Pg3"></a>

# **Chapter 3** - Ansible Basics
Now you have Ansible installed on the Control node, in this chapter first we will guide you through some of the Ansible basic concepts. Later you will use Ansible Playbooks to manage and configure the Managed nodes to prepare them for the upcoming chapters.   

### 3.1 Ansible Configurations

#### 3.1.1 Ansible inventory file
Ansible uses an inventory file (basically, a list of servers) to communicate with your servers. Like a hosts file (at /etc/hosts) that matches IP addresses to domain names, an Ansible inventory file matches servers (IP addresses or domain names) to groups. 

Now take a look at the inventory file in your cloned Git repo: 

```bash
$ cat ~/ansible-demo/inventory/hosts
```
Output:

```bash 
[local]
ansibleEngine ansible_connection=local

[nodes]
node1 ansible_host="node1_ip" 
node2 ansible_host="node2_ip"
```

In this hosts file, we have defined two groups of nodes, "local" and "nodes". The "local" is the VM instance running Ansible, that contains the name of the Control node, ansibleEngine, and the connection type, which is local connection. The "nodes" group contains two instances, named node1 and node2, which has the "ansible_host" variable that you will need to modify with your own node IPs. Since the Control node and the Managed nodes are in the same VPC on AWS, you can use the private IP addresses of the nodes, and we will show you how to update these values later. 

#### 3.1.2 Ansible configuration file
Ansible’s configuration file, ususally found as "**/etc/ansible/ansible.cfg**", allows you optimizations and customizations for running playbooks and ad-hoc tasks. In many times you can create and use your own configuration file, like we will be doing in this lab. Read through the official documentation at <a href="https://docs.ansible.com/ansible/latest/installation_guide/intro_configuration.html"> Ansible Configuration </a> for customizable options in ansible.cfg.

Now take a look at one of the configuration files in your cloned Git repo: 

```bash
$ cat ~/ansible-demo/manage-user/ansible.cfg
```
Output:

```bash
[defaults]
host_key_checking = False
inventory = /home/ec2-user/ansible-demo/inventory/hosts
remote_user = ec2-user
private_key_file = /home/ec2-user/.ssh/"Your_Private_Key"
```
This configuration file specifies no to check host key when connecting to the remote nodes, and the path of the inventory file and private key file for connecting to the nodes, as well as the remote user for SSH connection. These settings will be used as the parameters when running ansible ad-hoc command or playbooks in the manage-user directory. Similarly, you will need to modify the "Your_Private_Key" variable to use your own private key, and we will show you how to update this value later.

#### 3.1.3 Update the Ansible inventory and configuration
Before running any ansible commands or playbooks, you will need to update the IP addresses of the Managed nodes, so that the Control node knows where to look for the nodes to manage. Also you need to update the path of your private SSH key file. To update these settings, do the following: 

* **Update the inventory file**
  Replace the two IPs with your actual node private IPs: 

  ```bash
  $ cd ~/ansible-demo
  $ sudo bash ~/ansible-demo/control-node-configure.sh "Private_IP_of_node1" "Private_IP_of_node2" 
  ```

  For example, in my case: 

  ```bash
  $ sudo bash ~/ansible-demo/control-node-configure.sh "10.123.1.67" "10.123.1.17" 
  ```
  <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color = green> <b> Note: </b></font>
  <font color = "black">The IP addresses used in the inventory file for the two nodes are the private ip addresses for the Ansible Managed node instances node1 and node2. Please find these values from the details of the nodes under the “Private IPv4 addresses” in AWS EC2.
  </font></blockquote>

  Confirm that hosts are correctly added: 

  ```bash
  $ cat inventory/hosts
  $ cat /etc/hosts
  ```
  The outputs should look like as follows:
<p align="center"> <img src="../img/chapter3/chapter3-16.png" width="500px"></p>
<p align="center"> <img src="../img/chapter3/chapter3-17.png" width="600px"></p>

* **Update the Ansible configuration**

  Update the "private_key_file" variable to use your own private key by changing "Your_Private_Key" to your own value. In VIM update the value "Your_Private_Key" in the last line to the name of your private key.

  ```bash
  $ cd ~/ansible-demo/manage-user
  $ vim ansible.cfg
  ```
  And to exit and save with VIM use ":wq!". 

#### 3.1.4 Testing connections from the engine node to other nodes: 

Make sure to change the permissions of your private key before SSHing to node1 and node2.

```bash
  $ chmod 400 ~/.ssh/ansibleKey.pem
  $ ssh -i ~/.ssh/ansibleKey ec2-user@"Node1_Private_IP"
``` 
When you are prompted to confirm ECDSA fingerprint, just answer "yes". After you successfully login to the node1, type "exit" to log out. 

Then 

```bash
  $ ssh -i ~/.ssh/ansibleKey ec2-user@"Node2_Private_IP"
``` 
When you are prompted to confirm ECDSA fingerprint, just answer "yes". After you successfully login to the node2, type "exit" to log out. 


### 3.2 Ansible Ad-Hoc Commands
Before diving into Ansible Playbooks, we would like to run some Ad-Hoc commands. Ansible Ad-Hoc commands are similar to Python interactive mode, allow you to do some simple jobs on the remote nodes in Ansible cluster. Now that you’ve installed Ansible and cloned our template configurations, it’s time to run a command to see if everything works!

#### 3.2.1 Ping module 

A simple ping job on the engine can help us test the Ansible configuration running. Run the following command to ping both nodes in your Ansible topology:

```bash
$ cd ~/ansible-demo/
$ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -m ping -u ec2-user
```
In this command, the "**nodes**" is the node group you define in the inventory; the "**-i inventory/hosts**" specifies where your inventory file is; the "**--private-key ~/.ssh/ansibleKey**" tells ansible where your private key is; the "**-m ping**" is the module command to run on the nodes; and the "**-u ec2-user**" specifies the user you use to log into the server. In this command, the "-u ec2-user" can be omitted as it is the default user to login. If you would like to know more about the ansible command arguments, you can run "ansible --help" or refer to Ansible official documentation at <a href="https://docs.ansible.com/ansible/latest/index.html"> Ansible Documentation</a>.

If everything worked, you should see a message from the Managed nodes like: "*node1 | SUCCESS =>*" and "*node2 | SUCCESS =>*", similar to below snapshot. If you see the results similar to this, it means Ansible is correctly configured and Ansible engine is able to access all the nodes in the architecture.

<p align="center"> <img src="../img/chapter3/chapter3-19.png" width="700px"></p>


#### 3.2.2 Running simple bash commands on the nodes
You can run many Ad-Hoc commands to interact with the remote nodes by using the "-a" that specifies arguments (bash commands) to run on the nodes, e.g., 

* **Check hostnames**
  ```bash 
  $ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -a "hostname"
  ``` 
  <p align="center"> <img src="../img/chapter3/chapter3-22.png" width="650px"></p>

* **Check system storage**
  ```bash 
  $ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -a "df -h" 
  ```
  <p align="center"> <img src="../img/chapter3/chapter3-21.png" width="600px"></p>

* **Check system memory**
  ```bash 
  $ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -a "free -m" 
  ```
  <p align="center"> <img src="../img/chapter3/chapter3-24.png" width="650px"></p>

* Or commands that does not have arguments at all, e.g., **list all the remote nodes**: 
  
  ```bash
  $ ansible nodes -i inventory/hosts --list-hosts
  ```
  <p align="center"> <img src="../img/chapter3/chapter3-23.png" width="650px"></p>

#### 3.2.3 Making changes on the nodes
To make changes on the remote nodes, normally you will need to have sudo privilege. In this case, the "-b" option (alias for --become) that tells Ansible to run the command with become (basically, run commands with 'sudo' privilege).

* **Restart SSH Daemon**
  ```bash
  $ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -b -m service -a "name=sshd state=restarted enabled=yes"
  ```
  You will see a long output basically telling you that SSHD has been restarted and enabled on both remote nodes. 
  <p align="center"> <img src="../img/chapter3/chapter3-25.png" width="600px"></p>


* **Install a package**
  ```bash
  $ ansible nodes -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -b -m package -a "name=git state=present"
  ```  
  Again you will see a long output telling you that git has been installed on both remote nodes. You can always specify the command to be run on only one node by changing "nodes" to "node1" or "node2". 
  <p align="center"> <img src="../img/chapter3/chapter3-26.png" width="650px"></p>

* **Upload/download files to/from remote nodes** (node1 as an example)
  ```bash
  $ touch ~/test_file
  $ ansible node1 -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -m copy -a "src=~/test_file dest=/tmp/uploaded_file" 
  $ ansible node1 -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -m fetch -a "src=/tmp/uploaded_file dest=~/downloaded_file"
  ``` 
  **Note:** Fetch will, by default, put the "downloaded_file" file from node1 into a folder in the Control node with the name of the host and the location defined by "src". 
    <p align="center"> <img src="../img/chapter3/chapter3-27.png" width="700px"></p>
    <p align="center"> <img src="../img/chapter3/chapter3-28.png" width="700px"></p>

 * **Check for the existance of the uploaded and downloaded files**

    ```bash 
    $ ansible node1 -i inventory/hosts --private-key ~/.ssh/ansibleKey.pem -a "ls /tmp/" 
    $ ls ~/downloaded_file/node1/tmp/
    ``` 
    <p align="center"> <img src="../img/chapter3/chapter3-29.png" width="700px"></p>
    and
    <p align="center"> <img src="../img/chapter3/chapter3-30.png" width="600px"></p>

### 3.3 Ansible Playbooks  
So far, you have configured the Control node and went through some example Ad-Hoc ansible commands to get you started working with the Managed nodes. Next we will use Ansible Playbooks to do something more than just single commands on the remote nodes. In this section, you will configure a new user, i.e., ansibledevops user, on the Managed nodes to allow you to use in the rest of the lab. For this, you will use the same directory in your cloned Git repo, the manage_user directory. 

#### 3.3.1 Create a new ssh key-pair for the ansibledevops user on the remote node

We will create a new key-pai in the specified folder. You can name the key to anything you want, or leave the name by default "id_rsa" when prompt to do so similar to the screenshot below. You should skip the passphrase.

  ```bash
  $ cd /home/ec2-user/.ssh/
  $ ssh-keygen
  ```
  
<p align="center"> <img src="../img/chapter3/chapter3-33.png" width="500px"></p>


#### 3.3.2 Using Playbook to configure Managed nodes
Playbooks are created using YAML files. 
* **Change to the "manage-user" directory**

  ```bash
  $ cd ~/ansible-demo/manage-user
  ```

* **Check the Ansible playbook file**
  
  ```bash
  $ cat manage_user.yaml
  ```

  Output: 

  ```yaml
  # The following create and allow an ansibledevops user on remote hosts
  ---
  - name: create a user on all hosts
    hosts: nodes
    remote_user: ec2-user
    become: yes 
    gather_facts: no

    vars:
      - ansible_ssh_public_key_file: "Your_Public_Key"
      - user: ansibledevops
    tasks:
      - name: Create a login user
        user:
          name: "{{ user }}"
          shell: /bin/bash
          createhome: yes
          home: /home/ansibledevops
          state: present

      - file:
          path: /home/ansibledevops/.ssh
          state: directory
          owner: ansibledevops
          group: ansibledevops
          mode: '0700'

      - name: Upload the public SSH key to remote servers
        copy:
          src: /home/ec2-user/.ssh/{{ ansible_ssh_public_key_file }}
          dest: /home/ansibledevops/.ssh/{{ ansible_ssh_public_key_file }}
          owner: ansibledevops
          group: ansibledevops
          mode: '0766'

      - name: add the public key into Authorized_keys file to enable Key Auth
        shell: "cat /home/ansibledevops/.ssh/'{{ ansible_ssh_public_key_file }}' >> /home/ansibledevops/.ssh/authorized_keys &&
         chmod 600 /home/ansibledevops/.ssh/authorized_keys && 
         chown ansibledevops:ansibledevops /home/ansibledevops/.ssh/authorized_keys"

      - name: Deny root from logging in 
        ansible.builtin.lineinfile:
          dest: /etc/ssh/sshd_config
          regexp: '^(#)?PermitRootLogin \w*$'
          line: 'PermitRootLogin no'
          state: present
        notify:
         - restart ssh

      - name: add {{user }} to sudoers file 
        ansible.builtin.lineinfile:
          path: /etc/sudoers
          regexp: '^{{ user }}'
          line: '{{ user }} ALL=(ALL) NOPASSWD: ALL'
          validate: 'visudo -cf %s' 
        notify:
         - restart ssh

    handlers:
      - name: restart ssh
        ansible.builtin.service:
          name: sshd
          state: restarted
  ```


* **Update the playbook file**
  
  Update the value "Your_Public_Key" in "manage_user.yaml" to the name of your public key in VIM.
  
  ```bash
  $ vim manage_user.yaml
  ``` 
  Then save and exit with ":wq!". 

* **Run the playbook to configure new user on your Managed nodes** 
  
  ```bash
  $ ansible-playbook manage_user.yaml
  ```
  You will see the following output: 
  <p align="center"> <img src="../img/chapter3/chapter3-31.png" width="700px"></p>

* **Check to make sure the new user has been created on either of the nodes** (replace node1_IP with your own node1 private IP)
  
  ```bash
  $ ssh -i ~/.ssh/"Your_Private_Key" ansibledevops@node1_IP
  ```
  For example, in my case: 

  ```bash
  $ ssh -i ~/.ssh/id_rsa ansibledevops@10.123.1.67
  ```

  If you see that you are logged into the node1 and the command prompt has changed into user "ansibledevops", like the below snapshot, that proves that you have correctly created and configured the new user on the remote nodes.

  <p align="center"> <img src="../img/chapter3/chapter3-32.png" width="600px"></p>

  Now log out from node1: 
  ```bash
  $ exit
  ```


<span style="color:blue;"> <b> Congratulations! you have configured your Control node and Managed nodes for the rest of your lab exercise.</b> </span>
