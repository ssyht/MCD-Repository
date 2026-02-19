<a name = "Ch2"></a>

# **Chapter 3** - KubeEdge Cluster Installation and Configuration

In this chapter, you will install and configure KubeEdge on all the nodes, including the Cloud Core node, and the two Edge Core node.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
<font color = 'black'>If something is wrong during your installation process and you can not have your cluster running appropriately,
we recommend that you delete the troubling EC2 instance and start from the beginning of the installation process.
We have tried to re-install/re-configure either the Cloud Core node and the Edge Core nodes, and had encountered
many other issues. We do not recommend spending a lot of time/efforts debugging, but rather, we recommend
creating and installing a fresh node.</font>
</blockquote>


## 3.1 KubeEdge installation on Cloud Core node

This section guides you to perform pre-installation setup on the Cloud Core node.

* SSH login to your Cloud Core node
From where you have your downloaded private key, login to all of your EC2 instances by following the example here:

<p align="center"> <img src="../img/ec2-login.png" width="700px"></p>

* Switch to root user
All the installation requires to have root privilege. Switch to root user:

    ```bash
    $ sudo su
    ```

* Clone KubeEdge installation git repo

    ```bash
    $ cd /root
    $ git clone https://github.com/wangso/KubeEdge-demo.git
    ```

* Allow Root SSH login with password

    ```bash
    $ sed -i "s/#PermitRootLogin prohibit-password/PermitRootLogin yes/g" /etc/ssh/sshd_config
    $ sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config
    $ systemctl restart sshd
    ```

* Create root user password

    ```bash  
    $ passwd
    ```

    Create your root password by following screen prompts. Keep record of the password you have input.
* Install KubeEdge on Cloud Core node and create a KubeEdge cluster Use our automated scripts to install KubeEdge on the Cloud Core node, which also will install all other required libraries and tools, and at the end it will create KubeEdge cluster. Run the following commands, and replace the <span style="color:blue">“Cloud-Core-Public-IP”</span> with your Cloud Core node public IP address.

    ```bash
    $ cd /root
    $ bash /root/KubeEdge-demo/kubeedge-cloud-install/cloud-core-install.sh "Cloud-Core-Public-IP"
    ```
    For example:

    ```bash
    $ bash /root/KubeEdge-demo/kubeedge-cloud-install/cloud-core-install.sh 54.243.15.167
    ```

    When prompted with a pop-up window asking you to configure openssh server, just hit enter.
    When prompted to create an ssh key pair, just hit enter to create to the default file as “id_rsa”, and leave with no password (this is set so to allow Cloud Core node to login to the Edge Core nodes without having to ask you to input passphrase of the SSH key in the future).

    <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
        <font size = 3 color = green> <b> Note: </b></font><font color = "black">
    This process could take 5-10 minutes to complete.
    </blockquote></font>

You will pause here for the Cloud Core node installation and go to the Edge Core nodes installation. You will come
back to the Cloud Core node once the KubeEdge is installed on all the edge nodes.

## 3.2 KubeEdge Installation on both Edge Core nodes
On each of your Edge core node, do the following (similar to the Cloud Core node) to allow SSH communication of the nodes.
* SSH login to your Edge Core node
From where you have your downloaded private key, login to all of your EC2 instances by following the example here:

<p align="center"> <img src="../img/ec2-login.png" width="700px"></p>

* Switch to root user
All the installation requires to have root privilege. Switch to root user:

    ```bash
    $ sudo su
    ```

* Update the OS

    ```bash
    $ apt-get update
    ```

* Clone our prepared GitHub repository to your node:

    ```bash
    $ cd /root
    $ git clone https://github.com/wangso/KubeEdge-demo.git
    ```

* Allow Root SSH login with password

    ```bash
    $ sed -i "s/#PermitRootLogin prohibit-password/PermitRootLogin yes/g" /etc/ssh/sshd_config
    $ sed -i "s/PasswordAuthentication no/PasswordAuthentication yes/g" /etc/ssh/sshd_config
    $ systemctl restart sshd
    ```

* Create root user password

    ```bash
    $ passwd
    ```

Create your root password by following screen prompts. Keep record of the password you have input. We recommend you use the same password on all the nodes to avoid mistakes and confusion.

* Install KubeEdge on Edge Core node Use our automated scripts to install KubeEdge on the Edge Core node, which also will install all other required libraries and tools. Run the following commands:

    ```bash
    $ cd /root
    $ bash /root/KubeEdge-demo/kubeedge-edge-install/edge-core-install.sh
    ```
    <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
        <font size = 3 color = green> <b> Note: </b></font><font color ="black">
    This process could take 5-10 minutes to complete.</blockquote></font>

## 3.3 Cloud Core node configuration
Now you will go back to your Cloud Core node terminal, and continue with KubeEdge configuration.

* Obtain secret token on the Cloud Core node: The secret token is used for Edge core nodes to join to the Cloud core node as worker nodes. Run the following command to obtain the secret token and paste to the commands on the Edge nodes later.

	```bash
	$ cd /root
	$ bash /root/KubeEdge-demo/kubeedge-cloud-install/obtain-token.sh
	```

	<p align="center"> <img src="../img/kubeedge-token.png" width="700px"></p>

	Copy the token (the long green string) and write it into a file (recommended) for later use

* After the installation, you will have created a KubeEge cluster, with the Cloud core running on the same VM instance.
Run the following commands to check for your installation:

	```bash
	$ kubectl get nodes
	```

	You will see the following output:

	<p align="center"> <img src="../img/cloud-core-node.png" width="500px"></p>

* The entire cluster is controlled by a Docker container running on the Cloud core node named ”control-plane”. Run the following command to check for the Docker container:

	```bash
	$ docker ps -a
	```
	
	<p align="center"> <img src="../img/kubeedge-docker.png" width="800px"></p>


## 3.4 Edge Core nodes configuration
Now you will go back to your Edge Core nodes, and continue with KubeEdge configuration. On each of the Edge core nodes, run the following command to join the node to the KubeEdge cluster running on the Cloud core node VM. In the join command, there are three variables that need to be replaced with your own values: <span style="color:blue"> "cloud\_node\_IP" </span> with your Cloud Core node IP, <span style="color:blue">“the\_token”</span> with the long string you copied from the Cloud Core node, and the <span style="color:blue">“node\_name”</span> could be something you can easily remember, e.g. worker-1 and worker-2, or edge-1 and edge-2, etc.

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" ><font size = 3 color = red> <b> Warning: </b></font><font color = "black">
	Make sure you use a distinct “node_name” for each of the Edge core nodes, otherwise you will have conflicts between nodes and wont be able to see all the Edge nodes in the cluster.</blockquote></font>

* Join KubeEdge cluster as worker nodes

    ```bash
    $ cd /root
    $ bash /root/KubeEdge-demo/kubeedge-edge-install/edge-core-join.sh "cloud_node_IP" "the_token" "node_name"
    ```

    For example (I am going to show only part of the token since it is very long):

    ```bash
    # on Edge node 1:
    $ bash /root/KubeEdge-demo/kubeedge-edge-install/edge-core-join.sh 54.243.15.167
    3b64449c7f0c3d289a392361c11b344503510fa3cd2801537432db66f5bd143d... edge1
    # on Edge node 2:
    $ bash /root/KubeEdge-demo/kubeedge-edge-install/edge-core-join.sh 54.243.15.167
    3b64449c7f0c3d289a392361c11b344503510fa3cd2801537432db66f5bd143d... edge2
    ```

## 3.5 Check your KubeEdge cluster status
At this point, you will have a KubeEdge cluster configured and up and running. Run the following command on the Cloud Core node to check the status of the cluster.

```bash
$ kubectl get nodes
```

If everything has been installed and configured correctly, you will see that the cluster has the master node and the two edge nodes ready as follows:

<p align="center"> <img src="../img/node2.png" width="700px"></p>


**Congratulations!** You have successfully installed and configured a KubeEdge cluster with one master node, and two edge nodes!






