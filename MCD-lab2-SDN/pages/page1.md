<style> blockquote.red { border-color:#f00; background-color:#f001; } 
blockquote.green { border-color:#0f0; background-color:#0f01; }
blockquote.blue { border-color:#00f; background-color:#00f1; }
</style>

# **Chapter 1**

# Overview and Getting started with SDN

## 1.1 Purpose of the Lab

In this lab, you will learn how to setup Software Defined Networking (SDN) capability using Virtual eXtensible Local Area Network (VXLAN) protocol on a public cloud, Amazon AWS. You will learn the basics of how to create virtual network overlay on top of layer3 network, and create a virtual network topology with a number of virtual machines nodes for Dolus, a cyber defense by pretense system, for the learning of a series of Dolus cyber defense labs.
The topology created in this lab will be used in a Cyber Defense lab using the Dolus system, in which you will create a simulated DDoS attack on a Server to make the service unavailable. You will then detect the DDoS attack and apply defense-by-pretense methodology to the attacker, resulting in a smooth traffic to the actual virtual machine hosting web server.

## 1.2 References to guide lab work

Please use the links below to learn the related information for this lab.

- Amazon AWS platform – *https://aws.amazon.com/*
- SDN – *https://en.wikipedia.org/wiki/Software-defined_networking/*
- Virtual Extensible LAN (VXLAN))– *https://en.wikipedia.org/wiki/Virtual_Extensible_LAN*
- Open vSwitch – *https://www.openvswitch.org/*
- Frenetic Programming Interface – *http://frenetic-lang.org/*
- Frenetic Programming Guide – *https://github.com/frenetic-lang/manual/blob/master/programmers_guide/frenetic_programmers_guide.pdf/*
- Docker – *https://docs.docker.com*
- Docker Hub – *https://hub.docker.com/

## 1.3 Overview

Software-defined networking (SDN) technology is an approach to network management that enables dynamic, programmatically efficient network configuration in order to improve network performance and monitoring, making it more like cloud computing than traditional network management. SDN was commonly associated with the Open Flow protocol, which allows a controller to tell network switches where and how to send network packets, thus allowing network to be programmed independent of the individual switches, in other words, separating control plane from data plane, as illustrated in Figure 1.1. Conventionally, networks are hierarchical with tiers of switches arranged in a tree structure, which is static and not suitable for dynamic computing and storage needs of modern data centers and campuses environments. For the purpose of programmable networks, SDN has been implemented on traditional switching devices to allow controlling of network routing. However, with the vast growth and usage of cloud services in many enterprises and academic institutes, using traditional SDN is largely not feasible since cloud service providers will not allow users to manipulate their switch devices. Hence, Virtual Extensible LAN (VXLAN) protocol comes into play to address the network programmability problems associated with cloud platforms, as it provides network connectivity using tunneling to stretch Layer 2 connections over an underlying Layer 3 network, i.e. overlay networks that sit on top of the physical network, enabling the use of virtual networks. 

<p align="center"> <img src="../img/sdn.png" width="800px"> </p>

<p align="center"> <i> Figure 1.1: Decoupling of control plane from data plane in modern Software defined networks (SDN) as compared to traditional networks. <br>(Image credit: <a> https://www.commsbusiness.co.uk/features/software-defined-networking-sdn-explained/)</a> </i> </p>


In this lab, we will guide you to create an SDN virtual network with a Controller node running Frenetic as the control plane. You will create two Open vSwitches, a Root Switch and a Slave Switch, that are connected to the Controller via TCP/IP connection. And then you will create a number of host VM instances that are connected to the two vSwitches via VXLAN network overlay. These nodes will serve as the servers and clients of our example application, the Dolus application. Dolus application includes several cyber defense lab testbeds that will need a Server, an Attacker, a QVM machine, and a legitimate User node. In total, we will setup 7 nodes in the SDN network to be used for each of the nodes we mentioned above. However, to minimize the amount of AWS services to use for this lab, and thus to save unnecessary costs, we will instead use Docker containers to implement the nodes in the topology. The topology setup for Dolus is shown in Figure 1.2.

<p align="center"> <img src="../img/dolus.png" width="800px"> </p>

<p align="center"> <i>Figure 1.2: Topology setup of Dolus cyber defense by pretense system. </i> </p>


