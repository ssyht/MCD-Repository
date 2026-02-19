<a name = "Pg5"></a>

# **Chapter 5** - Cybersecurity use case

In this chapter, we will be working with a 3-node infrastructure, a master node with Ansible Engine and 2 worker nodes, one of the worker node will be working as an attacker and the other worker node will be working as the victim, both nodes will be administrated by Ansible. Our main goal is to use Ansible to determine trough an audit any suspicious action in the nodes.

## 5.1 Ansible Configurations ##

### 5.1.1 Ansible Ping Job ###

Our first task is to SSH into the Ansible Engine and verify connectivy and correctness to the nodes with the following command.

```bash
$ ansible all -m ping
```

### 5.1.2 Describing an Ansible Audit Playbook ###

The Ansible Audit Playbook has two goals. First, it will be used to obtain a baseline to understand the initial configuration of the nodes, in our case, only 2 nodes, however this can be easily implemented in several nodes. This first step is pretty common whenever new infrastructure is deployed in a Data Center. Second, the Ansible Audit Playbook will be used to Audit the nodes and obtain a report, that can be used to compare againts the baseline report obtained in the first step. 

Our Audit Playbook is taking into consideration the following aspects

* System data acquisition (type of OS, CPU model, CPU Speed, CPU cores, Physical Memory, Used physical memory, etc.)
* Users and groups data acquisition (List of users created after Linux installation, list of users with sudo access, groups, groups with sudo access, etc.)
* Storage data acquisition (Installed Physical Disks, partition, and available disk space, filesystem, etc.)
* Networking data acquisition (Network devices, routing table, open ports, established SSH connections, daemon logs, active system services, etc.)

### 5.1.3 Describing the Ansible Audit Playbook ###

Go to the audit directory in our ansible-demo repository: 
```bash
 $ cd ~/ansible-demo/audit
 $ cat audit.yaml
```
The output: 

```bash
---
- name: Audit
  user: ansibledevops
  hosts: node1
  become: yes

  vars:
    - destination: /home/ec2-user/ansible-demo/audit/baseline.txt
  tasks:

    - name: Create a file
      file:
        dest: "{{ destination }}"
        state: touch
      delegate_to: localhost

    - name: Hostname
      shell:
        hostname
      register: hostname
    - debug:
        msg: "{{hostname.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== HOSTNAME =========="
        insertafter: OEF
      delegate_to: localhost


    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{hostname.stdout}}"
        insertafter: OEF
      delegate_to: localhost


    - name: Current date and time
      shell:
        date
      register: date
    - debug:
        msg: "{{date.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== DATE =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{date.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Operating System Information
      shell:
        cat /etc/os-release
      register: os_info
    - debug:
        msg: "{{os_info.stdout_lines}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== OPERATING SYSTEM =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{os_info.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: System Uptime
      shell:
        uptime
      register: uptime
    - debug:
        msg: "{{uptime.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== SYSTEM UPTIME =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{uptime.stdout}}"
        insertafter: OEF
      delegate_to: localhost
        
    - name: CPU Model
      shell:
        cat /proc/cpuinfo | grep name | cut -d':' -f2
      register: cpumodel
    - debug:
        msg: "{{cpumodel.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== CPU MODEL =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{cpumodel.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: CPU Speed
      shell:
        cat /proc/cpuinfo | grep MHz | cut -d':' -f2
      register: cpuspeed
    - debug:
        msg: "{{cpuspeed.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== CPU SPEED =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{cpuspeed.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: CPU Cores
      shell:
        cat /proc/cpuinfo | grep cores | cut -d':' -f2
      register: cpucores
    - debug:
        msg: "{{cpucores.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== CPU CORES  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{cpucores.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Total Physicall Memory
      shell:
        free -m | grep Mem | tr -s ' ' | cut -d ' ' -f2
      register: totalmemory
    - debug:
        msg: "{{totalmemory.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== TOTAL PHYSICAL MEMORY =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{totalmemory.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Used Physicall Memory
      shell:
        free -m | grep Mem | tr -s ' ' | cut -d ' ' -f3
      register: usedmemory
    - debug:
        msg: "{{usedmemory.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== USED PHYSICAL MEMORY =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{usedmemory.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: List of users created after Linux installation
      shell:
        " awk -F: '($3>999 && $3<65534) {print $1}' /etc/passwd "
      register: userslist
    - debug:
        msg: "{{userslist.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== LIST OF USERS CREATED AFTER LINUS INSTALLATION =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{userslist.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: List of users with Sudo access
      shell:
        " sudo grep '^sudo:.*$' /etc/group | cut -d: -f4 "
      register: usersWithSudoAccess
    - debug:
        msg: "{{usersWithSudoAccess.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== LIST OF USERS WITH SUDO ACCESS =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{usersWithSudoAccess.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Groups information
      shell:
        " awk -F: '($3>999 && $3<65534) {print $1 $3 $4}' /etc/group "
      register: GroupsInformation
    - debug:
        msg: "{{GroupsInformation.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== GROUPS INFORMATION =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{GroupsInformation.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Groups in Sudoers
      shell:
        " sudo cat /etc/sudoers | awk '{print $1}' | grep % "
      register: GroupsInSudoers
    - debug:
        msg: "{{GroupsInSudoers.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== GROUPS IN SUDOERS =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{GroupsInSudoers.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Information on the installed physical disks on a system
      shell:
        " sudo fdisk -l | head -2 | grep Disk "
      register: installedPhysicalDisks
    - debug:
        msg: "{{installedPhysicalDisks.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== HARD DISK INFORMATION  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{installedPhysicalDisks.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Information on the installed physical partitions on a system
      shell:
        sudo fdisk -l | tail -8 | awk '/dev/ { print $1 " " $5 " " $7 }'
      register: installedPhysicalPartitions
    - debug:
        msg: "{{installedPhysicalPartitions.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== HARD DISK PARTITION'S INFORMATION  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{installedPhysicalPartitions.stdout}}"
        insertafter: OEF
      delegate_to: localhost
        
    - name: Information on the available free disk space on a system
      shell:
        sudo df -h | awk '{if ($1 != "Filesystem" && $1 != "none") print $1 " " $5}'
      register: availableFreeDiskSpace
    - debug:
        msg: "{{availableFreeDiskSpace.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== HARD DISK INFORMATION (Free disk space)  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{availableFreeDiskSpace.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: IP Addresses
      shell:
        " ifconfig | grep broadcast | tr -s ' ' | cut -d' ' -f3 "
      register: IPAddresses
    - debug:
        msg: "{{IPAddresses.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== NETWORK DEVICES & IP ADDRESSES  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{IPAddresses.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: IP Routing Table
      shell:
        route
      register: IPRoutingTable
    - debug:
        msg: "{{IPRoutingTable.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== ROUTING TABLE  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{IPRoutingTable.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Install Nmap
      yum:
        name:
          - nmap
        state: latest

    - name: Scanning Open Ports
      shell:
        nmap -sT -p- 127.0.0.1 | sed 1,4d
      register: ScanningOpenPorts
    - debug:
        msg: "{{ScanningOpenPorts.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== OPEN PORTS  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{ScanningOpenPorts.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Audit Established SSH connections
      shell:
        sudo lsof -i -n -P | grep sshd | grep IPv4 | grep ESTABLISHED
      register: AuditSSHConnections
    - debug:
        msg: "{{AuditSSHConnections.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== AUDIT SSH CONNECTIONS  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{AuditSSHConnections.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: Audit Daemons logs
      shell:
        sudo aureport -ts this-month -te now --summary -i | grep failed
      register: AuditDaemonsLogs
    - debug:
        msg: "{{AuditDaemonsLogs.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== AUDIT DAEMON LOGS  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{AuditDaemonsLogs.stdout}}"
        insertafter: OEF
      delegate_to: localhost

    - name: List System services
      shell:
        sudo systemctl list-units --type=service | grep running
      register: ListSystemServices
    - debug:
        msg: "{{ListSystemServices.stdout}}"

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "========== LIST SYSTEM SERVICES  =========="
        insertafter: OEF
      delegate_to: localhost

    - name: append
      lineinfile:
        dest: "{{ destination }}"
        line: "{{ListSystemServices.stdout}}"
        insertafter: OEF
      delegate_to: localhost

 ```

The previous Ansible Playbook take into consideration characteristics described in Step 5.1.2.

### 5.1.4 Update Ansible configuration file ### 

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

This is an exemplary output

<p align="center"> <img src="../img/chapter5-13.png" width="500px"></p>

As with any other Ansible playbook a good practice is to verify the correctness of the playbook with the syntax check.

```bash
$ ansible-playbook --syntax-check audit.yaml 
```

### 5.1.6 Executing the Playbook to obtain baselines ###

*Node1* will play the Victim role and node the Attacker role. We are going to gather baseline information from *node1* through the Ansible Audit Playbook execution, then we are going to attack the victim and finally we are going to gather again information from *node1* in order to compare results and analize the output.

<p align="center"> <img src="../img/chapter5-16.png" width="500px"></p>

By executing the following command we are going to gather information from *node1* into the baseline.txt file (specified name in the audit.yaml file) as an initial baseline and will be used later for comparission once the Playbook is executed again, after an attack.

```bash
$ ansible-playbook audit.yaml 
```

### 5.1.7 Cybersecurity scenario
Our small infrastructure has purposely 2 nodes. First, we are going to make *node1* vulnerable by executing a script that will:

* Create different user accounts
* Create a group named *attack* and make new users part of it.
* Assign to the new group all the permission in the system so users who belong to that group will be able to execute *sudo* commands.
* Collect internal data into a file.
* Move the collected data to node2.


On the other hand, *node2* is going to receive the collected data from *node1*. Let's see first the bash script that needs to be executed in *node1*. Of course there are multiple methods to trick users in *node1* to download and execute the script, we are going to do it manually.

SSH to *node1*. 

```bash
$ ssh -i "Path/Your_Private_Key" ansibledevops@"Your_Instance_Public_IP"
```

Create a bash script in the home directory, name it attacker.sh

```bash
$ cd ~
$ vim attacker.sh
```

Copy the content below on it.

```bash
#!/bin/bash
###################FEDORA FAMILY#######################
#Script to be executed in a EC2 instance
#Creating user accounts
#input file requires 2 columns: username and password
file="users.txt"
sudo groupadd attack
while read user password ;
do
        echo Creating $user
        sudo adduser $user
        sudo usermod -aG attack $user
        echo $password | sudo passwd --stdin $user
        sleep 1
done < "$file"

# Allow the attack group execute the yum command
echo "%attack  ALL=(ALL) NOPASSWD: /usr/bin/yum" | sudo EDITOR='tee -a' visudo
sudo chown :attack /etc/sudoers

#Install and start additional services in default ports
sudo yum install vsftpd -y
sudo systemctl start vsftpd
```

Before executing our script, we also need to create a *users.txt* file that will contain two columns separated by and empty space, the first column will specify the username and the second one will specify the password.

Below is and example of the file that also needs to be created in the home directory.

```bash
$ cat users.txt
user1 1234
user2 123456
user3 qwerty
```
You will need to create the file by copying this text into vim and saving it as users.txt

first run

```bash
vim users.txt
```
then copy this into vim

```bash
user1 1234
user2 123456
user3 qwerty
```
exit via ":wq!"

Execute the bash script with the following command

```bash
$ sudo bash ~/attacker.sh
$ exit
```

### 5.1.8 Gathering results

Now that the attack was executed in *node1*, we need to use our Audit Playbook in the *Ansible Controller* to collect data into a second file. Access to the audit.yaml file and replace *baseline.txt* to *data.txt* to gather the new data into a new file.

<p align="center"> <img src="../img/chapter5-18.png" width="500px"></p>

```bash
$ ansible-playbook audit.yaml
```

Finally we will compare both files to see differences and analyse the output.

```bash
$ diff -y baseline.txt data.txt
```
Let's pay attention the below output, section 'List of users created after Linux Installation'. Notice that the output on the left belongs to the baseline.txt file and it shows only 2 users created. However, the output on the left belongs to the data.txt file, and it shows that 3 additional users were created and all of them belong to a new group named: attack. This output will greatly help us to understand better the changes a system had in the initial configuration.

<p align="center"> <img src="../img/chapter5-18a.png" width="500px"></p>
