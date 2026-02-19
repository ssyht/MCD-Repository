

# Chapter 5

# Controlling Network Routing and Packet Capture

## 5.1 Network packet flow capture

With the Dolus and SDN appropriately set up, we will now start to monitor network traffic in the topology by capturing network packet data on the two switches, Root Switch and Slave Switch. During our Docker image building, we have installed two utilities, i.e.,tsharkandbwm-ng. Thetsharkwill be used to collect network packets data, and bwm-ngwill be used to collect network bandwidth consumption data.

Run the following commands, each in a separate terminal (for both Root and Slave Switches. That means you will have four terminals, two for each switches, and each terminal running one of the commands below):
Root Switch terminal one:

```bash
$ cd ~
$ tshark -i vxlan_sys_4789 -T fields -e frame.number -e frame.time_relative -e frame.time_epoch -e frame.protocols -e frame.len -e eth.src -e eth.dst -e eth.type -e ip.proto -e ip.src -e ip.dst -E header=y -E separator=, -E occurrence=f > ~/root-capture.csv
```
Root Switch terminal two:

```bash
$ cd ~
$ bwm-ng -o csv -T sum -F stats.csv
```
Slave Switch terminal one:

```bash
$ cd ~
$ tshark -i vxlan_sys_4789 -T fields -e frame.number -e frame.time_relative -e frame.time_epoch -e frame.protocols -e frame.len -e eth.src -e eth.dst -e eth.type -e ip.proto -e ip.src -e ip.dst -E header=y -E separator=, -E occurrence=f > ~/root-capture.csv
```
Slave Switch terminal two:

```bash
$ cd ~
$ bwm-ng -o csv -T sum -F stats.csv
```
Go to your Attacker terminal, and issue a ping command to initiate a network connection to one of the other nodes, e.g. Server:

```bash
$ ping 100.0.0.102
```
You will notice that the tshark on Root and Slave switches will show the number of captured packets on your terminal as shown in the screenshot, while the packets data are written into a file named “root-capture.csv”. The bwm-ng does not show anything on the stdout since the output is redirected to a file named “stats.csv”.
Output from tshark console:

and output from bwm console:

## 5.2 Visualize the captured data

Now you can look at the data collected in these files on both the Root Switch and the Slave Switch. Using the head command with the option “-n 20” you will see the first 20 lines of data in the csv files.


```bash
$ head -n 20 root-capture.csv
$ head -n 20 stats.csv
```
Part of the data collected from tshark:

<p align="center"> <img src="../img/tshark-3.png" width="1000px"> </p>



Part of the data collected from bwm:

<p align="center"> <img src="../img/bwm-3.png" width="400px"> </p>


These data collected in the two files on both switches will be used by the Dolus system to identify malicious activities from the attacker in the topology, which we will discuss further in our other hands-on labs, Mizzou Cyber Range learning labs.

<!--<a href="#" class="previous">&laquo; Previous</a>
<p align = "right"><a href="#" class="next">Next &raquo;</a></p>-->