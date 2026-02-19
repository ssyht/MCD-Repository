# Chapter 3

# Topology and VXLAN Setup

You will use Docker containers and Docker-compose to setup your topology in this lab.

## 3.1 Creating your customized Docker images

### 3.1.1 Controller node.

On the Controller node, you will install Dolus System that runs the Frenetic SDN controller. The controller is used to store the network traffic packet data collected on the Root Switch and Slave Switch, analyze the data and calculate the suspiciousness scores, and detect an attack.

We have prepared the Controller node as a Docker container, and installed all the required software and libraries. You will just need to install the Dolus Admin UI, and configure the node to connect to the Root Switch and Slave Switch. This will need to be done after you correctly configure the two switches. To configure the Controller, please follow the steps below:

* Download the Controller Docker container image

	```bash
	$ docker pull mizzouceri/dolus-controller:devops
	```

	<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
This step will be done automatically during our later docker-compose step if the image is not present on your EC instance. But doing it here can save you some waiting time while you are going through the below sections. </blockquote>


	In this Docker image, we have pre-installed Open vSwitch ver 2.11.0, since it will take a lot of efforts to install it on your own, and it is really error prone. In addition, we have installed other required software/libraries, e.g. MySQL, sqlalchemy, Frenetic, PHP 7.2, and etc.

* Create your customized Controller image

	You will use the downloaded Docker image and the Dockerfile shown below to create your customized Docker image for the Controller node by installing Dolus system.

	```bash
	$ cd ~/Dolus-SDN-demo/controller
	$ cat Dockerfile
	```
Output:

	```docker
	FROM mizzouceri/dolus-controller:devops
	RUN mv /var/www/html /var/www/public_html
	RUN git clone https://github.com/wangso/Dolus_DDos.git /var/www/public_html/Dolus_DDos
	RUN chmod -R 777 /var/www/ && chmod -R 774 /var/www/public_html/Dolus_DDos
	WORKDIR /var/www/public_html/Dolus_DDos
	RUN composer install \
	&& chmod -R 755 /var/www/public_html/Dolus_DDos \
	&& chmod -R 777 storage \
	&& chmod -R 775 .env \
	&& php artisan key:generate
	```
	You do not need to build your customized image yet. Instead, we will use docker-compose to automate the process
	in later section.
	
	<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
The Controller Docker image and container will take 10GB of space. Plus there are images/containers for other nodes in the topology. Make sure your VM instance has enough storage space available, and then continue to setup the lab environment. </blockquote>

### 3.1.2 General installation of Open vSwitch

Other than the Controller node, all the other nodes in our Dolus topology need to be configured as SDN switches that use VXLAN to configure SDN connections among the nodes. To install Open vSwitch, we used the installation release that can be found fromInstalling Open vSwitch. In this lab, we use the Open vSwitch ver 2.11.0. We compiled a bash script to install Open vSwitch in a Docker container running Debian 10 Buster operating system is as follows.
Interested users can try to install Open vSwitch in a Docker container on your own. For this lab, we have prepared a Docker image that has Open vSwitch installed so you can use right away, and save the efforts to install it on your own.

The general script to install Open vSwitch:

\# ovs-install.sh

```bash
#!/bin/bash
apt -y update && apt -y upgrade
apt -y install git automake autoconf gcc uml-utilities libtool build-essential pkg-config iperf screen python3-pip
wget

# install open vSwitch
mkdir /local && cd /local
wget http://openvswitch.org/releases/openvswitch-2.11.0.tar.gz
tar xvfz openvswitch-2.11.0.tar.gz
cd openvswitch-2.11.0/
./boot.sh
./configure --disable-ssl --disable-libcapng
make
make install
make modules_install
modprobe openvswitch

# create necessary directories for Open vSwitch
mkdir -p /usr/local/etc/openvswitch
mkdir -p /usr/local/var/run/openvswitch
mkdir -p /usr/local/var/log/openvswitch

# init database
ovsdb-tool create /usr/local/etc/openvswitch/conf.db /local/openvswitch-2.11.0/vswitchd/vswitch.ovsschema

# run ovs database
ovsdb-server -v --log-file --pidfile --remote=punix:/usr/local/var/run/openvswitch/db.sock >/var/log/ovsdb.log
2>&1 &

# run ovs switch
ovs-vswitchd --pidfile >/var/log/vswitchd.log 2>&1 &
```

In this script, we first update the Linux OS to update software packages. We then will install several dependencies for running Open vSwitch. Then we download the OVS ver2.11.0 installation package, extract files, and compile and install the package. For vSwitch to store data and logs, we also need to create directories and files for database. At the end, we initialize database and start running the vSwitch.

### 3.1.3 The rest of the topology

You will use the pre-built Docker image to build your own customized image for all the rest of the nodes in the topology (except the Controller). Download the base Docker image to use for other nodes:

```bash
$ docker pull mizzouceri/ovs-base:latest
```
<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
This step will be done automatically during our later docker-compose step if the base image is not present on your EC2 instance. But doing it here can save you some waiting time while you are going through the below sections. </blockquote>




## 3.2 Build and start the topology using docker-compose

We will use docker-compose to build all the Docker images for all the nodes in our topology, and automatically create Docker containers for them.

### 3.2.1 Docker-compose configuration

```bash
$ cd ~/Dolus-SDN-demo
$ cat docker-compose.yaml
```
Output:

```yaml
# docker-compose.yaml
version: "3"

services:
    controller:
        build: ./controller
        image: controller:latest
        container_name: controller
        tty: true
        network_mode: host
        privileged: true
        restart: always
        ports:
        - 3306:3306
        - 33060:33060
        - 80:80
        - 6633:6633

    rootSwitch:
        build: ./root-switch
        image: rootswitch:latest
        container_name: rootswitch
        tty: true
        restart: always
        privileged: true
        networks:
            localNet:
            ipv4_address: 172.18.0.3

    slaveSwitch:
        build: ./slave-switch
        image: slaveswitch:latest
        container_name: slaveswitch
        tty: true
        restart: always
        privileged: true
        networks:
        localNet:
        ipv4_address: 172.18.0.4

    server:
        build: ./server
        image: server:latest
        container_name: server
        restart: always
        tty: true
        privileged: true
        networks:
            localNet:
                ipv4_address: 172.18.0.5

    attacker:
        build: ./attacker
        image: attacker:latest
        container_name: attacker
        restart: always
        tty: true
        privileged: true
        networks:
            localNet:
                ipv4_address: 172.18.0.6

    qvm:
        build: ./qvm
        image: qvm:latest
        container_name: qvm
        restart: always
        tty: true
        privileged: true
        networks:
            localNet:
                ipv4_address: 172.18.0.7

    user:
        build: ./user
        image: user:latest
        container_name: user
        restart: always
        tty: true
        privileged: true
        networks:
            localNet:
                ipv4_address: 172.18.0.8

    networks:
        localNet:
            ipam:
                config:
                - subnet: 172.18.0.0/24
```

In this docker-compose configuration manifest, we create a topology that consists all the 7 nodes for our Dolus system setup. We also create a local Docker network (172.18.0.0/24) to run these nodes (except the Controller which is running on the host network) in. Each of the nodes is given a local IP that we will use to build the VXLAN virtual network. For each of the nodes, we build a customized image using their individual directory inside the GitHub repo, and specify the name of the image to build, the name of the container to run. We also grant “privileged” to the user of the containers to fully leverage the Linux kernel and network capabilities for this lab.

### 3.2.2 Start the docker-compose topology

With the docker-compose configuration in place, we can create our topology by running:

```bash
$ cd ~/Dolus-SDN-demo
$ docker-compose up -d --build
```
We run “docker-compose up” command with the “-d” option to run the containers detached, and the “–build” option to explicitly build brand new images using our configuration.

You will notice that docker-compose first builds all the customized images using our template and configurations, and then start all the services by creating Docker containers for each of the nodes.

<p align="center"> <img src="../img/compose-1.png" width="800px"> </p>


At the end of the process, you will see that all container images are built.

<p align="center"> <img src="../img/compose-2.png" width="250px"> </p>

Now check for running nodes

```bash
$ docker ps -a
```

Output should be similar to:

<!--![compose-3](../img/compose-3.png)-->
<p align="center"> <img src="../img/compose-3.png" width="1000px"> </p>


## 3.3 Open vSwitch configuration on the other nodes

Once your docker-compose topology is up and running, you will configure all the nodes except the Controller to activate the Open vSwitches (it is required on all the nodes, not just the two switches). First let’s look at the OVS configuration scripts on all the nodes (we use the Root Switch script as an example).

Root Switch:

```bash
$ cat ~/Dolus-SDN-demo/root-switch/local/rootSwitch_config.sh
```
Output:

```bash
#!/bin/bash

# $1 is the public IP of your computer (local IP if you are using a router based home network)

#Color declarations
RED='\033[0;31m'
GREEN='\033[0;32m'
BLUE='\033[0;34m'
LIGHTBLUE='\033[1;34m'
LIGHTGREEN='\033[1;32m'
NC='\033[0m' # No Color

function checkErr() {
echo -e "${RED}$1 failed. Exiting.${NC}" >&2; exit;
}

#check to make sure argument IPs are provided
if [ "$#" -lt 1 ]
then
echo -e "\n${RED}Not enough arguments supplied, please provide the IP of the Controller. Exiting...${NC}"
exit
fi

# run ovs db
ovsdb-server -v --log-file --pidfile --remote=punix:/usr/local/var/run/openvswitch/db.sock >/var/log/ovsdb.log
2>&1 &
sleep 2

# run ovs switch
ovs-vswitchd --pidfile >/var/log/vswitchd.log 2>&1 &
echo -e "\n${GREEN}Open vswitch service started... ${NC}\n"
sleep 2


# set up bridges
echo -e "\n${BLUE}Setting up briges... ${NC}\n"
ovs-vsctl add-br br0 || checkErr "setting up bridge error..."

# setup VXLAN connections
echo -e "\n#{BLUE}Setting up VXLAN connections ... \n"
ovs-vsctl add-port br0 eth1 -- set interface eth1 type=vxlan options:remote_ip=172.18.0.4 options:key=
ovs-vsctl add-port br0 eth2 -- set interface eth2 type=vxlan options:remote_ip=172.18.0.5 options:key=

ifconfig br0 100.0.0.100 mtu 1400 up
```

In this configuration script, you first start the OVS database and the OVS daemon process. Then you create a network bridge, add two interfaces each connecting to the two nodes attached to the Root Switch (reference the topology diagram to see which nodes are connected to the Root Switch and Slave Switch). Finally, you bring up the bridge network and activate it with the specified virtual IP.

Similarly, check the configuration scripts for all the other nodes in their respective directories in the GitHub repo.
You will see similar scripts, but with different number of interfaces depending on how many nodes they are connected to (you will only need to set controller to the Root and Slave Switches, not other nodes).

## 3.4 Configure the nodes

For each of the nodes in the topology, we have prepared a Shell script file to configure the node to start up the OVS and create VXLAN to connect the nodes to either the Controller (from the Switches), or other nodes in the topology. For your convenience, we have prepared a Shell script to automate the configuration of all the nodes.

### 3.4.1 Configuration script

```bash
$ cat ~/Dolus-SDN-demo/ovs_configure.sh
```
Output:

```bash
#!/bin/bash

#Color declarations
RED='\033[0;31m'
GREEN='\033[0;32m'
BLUE='\033[0;34m'
LIGHTBLUE='\033[1;34m'
LIGHTGREEN='\033[1;32m'
NC='\033[0m' # No Color

function checkErr() {
echo -e "${RED}$1 failed. Exiting.${NC}" >&2; exit;
}

echo "\n${BLUE}Acquiring Controller public IP address... ${NC}"
export Controller_Public_IP=$(dig +short myip.opendns.com @resolver1.opendns.com) || checkErr "Acquiring
Controller public IP"

echo "\n${BLUE}Controller public IP address is: ${NC}"
echo $Controller_Public_IP

echo "\n${BLUE}Setting up root switch node ${NC}"
docker exec rootswitch bash -c "bash /local/rootSwitch_config.sh ${Controller_Public_IP}" || checkErr
"Configuring Root Switch"


echo "\n${BLUE}Setting up slave switch node ${NC}"
docker exec slaveswitch bash -c "bash /local/slaveSwitch_config.sh ${Controller_Public_IP}" || checkErr
"Configuring Slave Switch"

echo "\n${BLUE}Setting up server node ${NC}"
docker exec server bash -c "bash /local/server_config.sh" || checkErr "Configuring Server"

echo "\n${BLUE}Setting up attacker node ${NC}"
docker exec attacker bash -c "bash /local/attacker_config.sh" || checkErr "Configuring Attacker"

echo "\n${BLUE}Setting up user node ${NC}"
docker exec user bash -c "bash /local/user_config.sh" || checkErr "Configuring User"

echo "\n${BLUE}Setting up qvm node ${NC}"
docker exec qvm bash -c "bash /local/qvm_config.sh" || checkErr "Configuring QVM"

echo "\n${GREEN}Finished configuring OVS on all the nodes... ${NC}"
```

### 3.4.2 Run the configuration

Configure the VXLAN by running the following command:

```bash
$ bash ~/Dolus-SDN-demo/ovs_configure.sh
```
You will a long output on your screen displaying the configuration progress.

<!--![ovs-6](../img/ovs-6.png)-->
<p align="center"> <img src="../img/ovs-6.png" width="500px"> </p>


At the end, you will see “Finished configuring OVS on all the nodes...” if everything goes well on your instance.

<!--![ovs-7](../img/ovs-7.png)-->
<p align="center"> <img src="../img/ovs-7.png" width="400px"> </p>


### 3.4.3 Checking OVS setup in the nodes.

Run the following command to check OVS bridge and interface setup in your topology.

```bash
$ docker exec Node_Name ovs-vsctl show
```
For example:

```bash
$ docker exec rootswitch ovs-vsctl show
```
Output:

<!--![ovs-2](../img/ovs-2.png)-->
<p align="center"> <img src="../img/ovs-2.png" width="700px"> </p>


### 3.4.4 Checking for network connections in your topology

Before we use Frenetic to control your network, you should be able to make network connections among your nodes in the topology. Let’s try some ping commands and see if your VXLAN is actually up and running!

```bash
$ docker exec attacker ping 100.0.0.102
```
You should see responses messages from the Server back to the Attacker:

<!--![ovs-4](../img/ovs-4.png)-->
<p align="center"> <img src="../img/ovs-4.png" width="700px"> </p>


You can try out some other connections to see if all the nodes are able to connect to each other (not the Controller thougH). For example from Server to other nodes as below:

<!--![ovs-5](../img/ovs-5.png)-->
<p align="center"> <img src="../img/ovs-5.png" width="700px"> </p>


**Congratulations!** You have a working VXLAN network in your topology, and now you are ready to use it for SDN!


<!--<a href="#" class="previous">&laquo; Previous</a>
<p align = "right"><a href="#" class="next">Next &raquo;</a></p>-->
