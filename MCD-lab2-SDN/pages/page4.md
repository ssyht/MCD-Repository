
# Chapter 4

# Setting up Dolus system and Frenetic SDN

## 4.1 Dolus initial configuration

So far you have created the Controller node with Dolus system, and the rest of the nodes with OVS capabilities based on VXLAN. Now you will use Frenetic to obtain information of all the nodes in the topology, especially the two virtual switches. Then you will add these information into the MySQL database of the Dolus system, so that Dolus can use these information to control the network connections among the nodes.
From now on, you will need to open total of 10 terminals (SSH sessions) to your AWS EC2 instance, 2 of which will be used for the controller node, 2 for Root Switch node, 2 for Slave Switch node, and 1 for each of the rest of the


4 nodes. We will use these terminals to configure and run the Dolus and SDN in the containers. You will just need to use the following command to login to each container:

```bash
$ docker exec -it Container_name bash
```
For example:

```bash
$ docker exec -it controller bash
```

<!--![docker-login](../img/docker-login.png)-->
<p align="center"> <img src="../img/docker-login.png" width="700px"> </p>

### 4.1.1 Start Frenetic

From one of the Controller terminal, start Frenetic.

```bash
$ ~/.opam/4.06.0/bin/frenetic http-controller --verbosity debug
```
You should see the following output (without any flow table shown):

<p align="center"> <img src="../img/controller-1.png" width="900px"> </p>


At this stage, you won’t see any switches, since we have not yet configured the switches. Leave this Controller node terminal running, and go to a Root Switch terminal.

### 4.1.2 Set Controller on Root Switch

From the Root Switch Docker container terminal, run the following command (replace the <span style="color:blue">"Controller\_Public\_IP"</span>  with your EC2 instance public IP):

```bash
$ ovs-vsctl set-controller br0 tcp:Controller_Public_IP:6633
```
For example:

```bash
$ ovs-vsctl set-controller br0 tcp:54.172.114.170:6633
```
Go back to the Controller Docker terminal where you have the Frenetic running, and check the output from Frenetic. You should see one entry in the flow table, which is the Root Switch Datapath ID (DPID).

<p align="center"> <img src="../img/controller-2.png" width="900px"> </p>


Note down the long number which is the DPID of the Root Switch, and export it as a Shell variable in your second Controller terminal:

```bash
$ export rootDPID="The_DPID_of_your_root_switch"
```

For example in my case:

```bash
$ export rootDPID=217715505996874
```

### 4.1.3 Set Controller on Slave Switch

Repeat the same for Slave Switch, note down the DPID of the Slave Switch (the second number which is different from the Root Switch), and export it as a Shell variable in your second Controller terminal.

<p align="center"> <img src="../img/controller-3.png" width="900px"> </p>


```bash
$ export slaveDPID="The_DPID_of_your_slave_switch"
```

For example in my case:

```bash
$ export slaveDPID=28786058662980
```

Stop Frenetic by pressing “Ctrl+C” from the Controller container terminal running the Frenetic command!


<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
If you mess up with OVS configuration in a node and are not sure how to recover, here is how you can re-configure the OVS: From the container terminal, issue the following commands (replace Node with the correct node name): "$ ovs-vsctl del-br br0" and "$ bash /local/Node_configure.sh". </blockquote>

### 4.1.4 Checking for Dolus web interface:

When you setup the topology using docker-compose, you have installed Dolus in the Controller container. Dolus has a web interface for your to login and use its functionalities. Now open your favorite web browser and open Dolus portal:http://Your_EC2_Public_IP. You will see the Dolus main page shown on next page. BUT, Do not do anything on the Dolus portal yet since we have not configure it with the topology information. Now continue on to the next step.

<p align="center"> <img src="../img/admin-1.png" width="600px"> </p>


## 4.2 Update Dolus with the Switch information

Now you need to update the database that Dolus is using. By default, Dolus does not know the DPIDs of the Switches in the topology, so it will not be able to display them in the web portal or use them in collecting network packets and detecting cyber attacks.


### 4.2.1 Update Dolus database.

From the second Controller terminal, run the database_update.sh script that we provided to you (Don’t use sudo, as it is not allowed in the container), with the Root Switch and Slave Switch DPID as arguments (You can leave variable names as is if you exported the DPIDs in the previous step, or you should paste the numbers to replace the ${rootDPID} and ${slaveDPID} in the commands). This step updates the Dolus database with the new DPIDs from your switches.

```bash
$ cd /var/www/public_html/Dolus_DDos/app/Python
$ bash ./database_update.sh ${rootDPID} ${slaveDPID}
```
You should see message that the AdminUI webpage has been configured properly as the screenshot below:

<p align="center"> <img src="../img/controller-4.png" width="900px"> </p>


### 4.2.2 Verify database information

Login to the MySQL database on the Controller node to verify that all the topology data have been inserted (password for the “monty” user is “some_pass”. This password is not secure and we know it! But we just want to make this lab easier for you since you have to type the password many times...):

```bash
$ mysql -u monty -p test
> show tables;
> select * from devices; # or any table you'd like to examine
```
You will see the tables:

<p align="center"> <img src="../img/controller-5.png" width="300px"> </p>


And the data entries in the example table:

<p align="center"> <img src="../img/controller-6.png" width="700px"> </p>


Press ”Ctrl+D” to exit from the interactive MySQL terminal.


### 4.2.3 Access Dolus portal again

Once the database is updated, go back to your browser where you have your Dolus portal (open a new one if you don’t have it any more). Now click “register” and try to register for an account by filling out the registration form.
You can use any username or password that you want, but be sure to remember it, because you will need it to log in. Also note that your password must be at least 6 characters long.

<p align="center"> <img src="../img/admin-2.png" width="900px"> </p>

After registration, you will be taken to the login page.

<p align="center"> <img src="../img/admin-3.png" width="900px"> </p>

Enter the credentials you entered to register with the site, and you will be taken to the Dolus home page as follows:

<p align="center"> <img src="../img/admin-4.png" width="900px"> </p>

You can now browse in the adminUI to examine all the web pages, e.g. explore all the tabs on the left hand side:

<p align="center"> <img src="../img/admin-5.png" width="900px"> </p>

### 4.2.4 Setup default routing protocol in SDN

Start again the Frenetic on your first Controller container terminal.

```bash
$ ~/.opam/4.06.0/bin/frenetic http-controller --verbosity debug
```

We have prepared a Python script that uses Frenetic programming interface to interact with the network controller by writing network flow policies in the flow table. The script is as follows:

```python
import frenetic
from frenetic.syntax import *
from settings import Session, engine, Base
from models import Policies

class MyApp(frenetic.App):



    def __init__(self):
    frenetic.App.__init__(self)
    self.topo = {}

    def connected(self):

        root_switch = rootDPID
        pol = Filter(SwitchEq(root_switch) & IP4DstEq("100.0.0.102")) >> SetPort(2)
        pol = pol | Filter(SwitchEq(root_switch) & IP4DstEq("100.0.0.103")) >> SetPort(1)
        pol = pol | Filter(SwitchEq(root_switch) & IP4DstEq("100.0.0.104")) >> SetPort(1)
        pol = pol | Filter(SwitchEq(root_switch) & IP4DstEq("100.0.0.105")) >> SetPort(1)


        slave_switch_1 = slaveDPID
        pol = pol | Filter(SwitchEq(slave_switch_1) & IP4DstEq("100.0.0.105")) >> SetPort(4)
        pol = pol | Filter(SwitchEq(slave_switch_1) & IP4DstEq("100.0.0.103")) >> SetPort(2)
        pol = pol | Filter(SwitchEq(slave_switch_1) & IP4DstEq("100.0.0.104")) >> SetPort(3)
        pol = pol | Filter(SwitchEq(slave_switch_1) & IP4DstEq("100.0.0.102")) >> SetPort(1)


        session = Session()
        policies = session.query(Policies).filter_by(loaded=1)
        for p in policies:
            pol = pol | Filter(SwitchEq(p.switch1) & IP4SrcEq(p.src_ip)) >> SetIP4Dst("100.0.0.104")
            pol = pol | Filter(SwitchEq(p.switch1) & IP4SrcEq(p.src_ip)) >> SetPort(3)
        app.update(pol)


    def policy(self):
        return Union(self.sw_policy(sw) for sw in self.topo.keys())
    def sw_policy(self, sw):
        ports = self.topo[sw]
        p = Union(self.port_policy(in_port, ports) for in_port in ports)
        return Filter(SwitchEq(sw)) >> p
    def port_policy(self, in_port, ports):
        p = SetPort([port for port in ports if port != in_port])
        return Filter(PortEq(in_port)) >> p
    def switch_up(self, switch_id, ports):
        self.topo[switch_id] = ports
        app.update(self.policy())
    def switch_down(self, switch_id):
        del self.topo[switch_id]
        app.update(self.policy())
    def port_up(self, switch_id, port_id):
        self.topo[switch_id].append(port_id)
        app.update(self.policy())
    def port_down(self, switch_id, port_id):
        self.topo[switch_id].remove(port_id)
        app.update(self.policy())

app = MyApp()
app.start_event_loop()
```

In the script, we added the two switches into the control plane, each with the nodes attached along with their IP address (virtual IPs) and the ports they are connected to (defined during OVS configurations in your earlier section).
We also defined extra policy that will redirect any network traffic to the IP of the QVM node if there are any policies present in the “policies” table in the MySQL database.

Now, you will need to update the switch <span style="color:blue"> DPID</span> in the Python script (be careful about the “ and the ” symbols in the commands copied from this pdf file, they will be changed to ):


```bash
$ cd /var/www/public_html/Dolus_DDos/app/Python
$ sed -i "s/root_switch = rootDPID/root_switch = ${rootDPID}/g" openNetwork-ADAPTS.py
$ sed -i "s/slave_switch_1 = slaveDPID/slave_switch_1 = ${slaveDPID}/g" openNetwork-ADAPTS.py
```
Once this is done, take a look at your script and verify that the <span style="color:blue"> “root\_switch= ” </span> and <span style="color:blue">“slave\_switch\_1= ” </span> lines have your actual DPIDs of the two switches.

```bash
$ cat openNetwork-ADAPTS.py
```

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
Pay attention to the IP addresses in the IP4DstEq() and ports in the SetPort(). The IP addresses are OpenFlow virtual IP addresses, and the ports are the interfaces shown in the bridge br0 in the switch configuration steps. 
</blockquote>


Before staring the SDN controller script, lets verify that running Frenetic without the default network routing will cause all the nodes in the topology unable to connect to each other (meaning we are in control of all network connections through the open vSwitches in our topology). With the first Controller terminal running Frenetic (with only the switch DPIDs but no flow table), try to make some ping connections between any nodes in the topology.
For example, from Attacker node, run:

```bash
$ ping 100.0.0.102
```
Or from your AWS EC2 instance terminal, run:
```bash
$ docker exec attacker ping 100.0.0.102
```
You will see that any ping command will fail with no response from destination IPs, similar to the below:

<p align="center"> <img src="../img/ping-fail.png" width="500px"> </p>

Now go to the second Controller container terminal, run the following command to initiate the default network routing (Your other Controller terminal must be running the Frenetic now, otherwise you will see error message):

```bash
$ cd /var/www/public_html/Dolus_DDos/app/Python
$ python openNetwork-ADAPTS.py
```

<p align="center"> <img src="../img/routing-2.png" width="800px"> </p>


From your other Controller terminal, you should see the default policy table in the output of Frenetic like below (only showing a part of the table):

<p align="center"> <img src="../img/routing-3.png" width="500px"> </p>

Now that the file has been executed, the bridge has been created to allow the servers connected to the Root Switch to be able to communicate with the servers connected to the slave-switch. Try again the ping commands, for example, from the Attacker node:

```bash
$ ping 100.0.0.102
```
Also try to ping from any node to any other node in the topology (except the Controller). Each ping should succeed, showing that network traffic can be sent via the connection between the two switches when the default network routing in SDN is in place.

<p align="center"> <img src="../img/ping-succeed.png" width="500px"> </p>



<!--<a href="#" class="previous">&laquo; Previous</a>
<p align = "right"><a href="#" class="next">Next &raquo;</a></p>-->