<a name = "Ch1"></a>

# **Chapter 1** - Overview and Getting started with KubeEdge

## 1.1 Overview
In this lab, we will explore KubeEdge system, an open source system for extending native containerized application orchestration capabilities to hosts at Edge. It is built upon kubernetes and provides fundamental infrastructure support for network, app. deployment and metadata synchronization between cloud and edge.

In this lab, we will learn how to setup KubeEdge capability on a public cloud, Amazon AWS. We will create a KubeEdge cluster that has a master node, and a few Edge nodes with different computing power to mimic different edge devices in a real world scenario. Once the cluster is setup, we will leverage a use case application - volunteer edge computing with Trusted Bioinformatics, and show how we can leverage the KubeEdge cluster to orchestrate HPC workflows on selected edge nodes in the cluster.

## 1.2 References to guide lab work
Please use the links below to learn more about KubeEdge and to help you understand the lab contents.

* KubeEdge - <a href = "– https://kubeedge.io/en/">https://kubeedge.io/en/</a>
* KubeEdge documentation – <a href = "https://kubeedge-docs.readthedocs.io/en/latest/modules/kubeedge.html">https://kubeedge-docs.readthedocs.io/en/latest/modules/kubeedge.html</a>
* KubeEdge git repo – <a href = "https://github.com/kubeedge/kubeedge/releases">https://github.com/kubeedge/kubeedge/releases</a>
* Keadm installation – <a href = "https://kubeedge.io/en/">https://kubeedge.io/en/</a>
  
For this lab, we assume that you already have some knowledge/experience with Docker and Kubernetes. Here are some references for these pre-requisites:

* Docker – <a href = "https://docs.docker.com">https://docs.docker.com</a>
* Docker Hub – <a href="https://hub.docker.com/">https://hub.docker.com/</a>
* Kubernetes – <a href = "https://kubernetes.io/">https://kubernetes.io/</a>
* Kubectl overview – <a href = "https://kubernetes.io/docs/reference/kubectl">https://kubernetes.io/docs/reference/kubectl</a>

## 1.3 KubeEdge background
KubeEdge is an open source system extending native containerized application orchestration and device management
to hosts at the Edge. It is built upon Kubernetes and provides core infrastructure support for networking, application
deployment and metadata synchronization between cloud and edge. It also supports MQTT and allows developers
to author custom logic and enable resource constrained device communication at the Edge. KubeEdge consists of
a cloud part and an edge part. The cloud part normally consists one master node and the edge part can include as
many edge nodes based on user’s requirement.

### 1.3.1 Advantages of KubeEdge
* Edge Computing With business logic running at the Edge, much larger volumes of data can be secured processed
locally where the data is produced. This reduces the network bandwidth requirements and consumption
between Edge and Cloud. This increases responsiveness, decreases costs, and protects customers’ data privacy.
* Simplified development Developers can write regular http or mqtt based applications, containerize these, and
run them anywhere - either at the Edge or in the Cloud - whichever is more appropriate.
* Kubernetes-native support With KubeEdge, users can orchestrate apps, manage devices and monitor app and
device status on Edge nodes just like a traditional Kubernetes cluster in the Cloud
* Abundant applications It is easy to get and deploy existing complicated machine learning, image recognition,
event processing and other high level applications to the Edge.

### 1.3.2 KubeEdge Architecture and Components

<p align="center"> <img src="../img/kubeedge_arch.png" width="700px"> </p>

<p align="center"> <i> Figure 1.1: KubeEdge system architecture</center> </i></p>


KubeEdge is composed of these components:

* **Edged:** an agent that runs on edge nodes and manages containerized applications.
* **EdgeHub**: a web socket client responsible for interacting with Cloud Service for edge computing (like Edge
Controller as in the KubeEdge Architecture). This includes syncing cloud-side resource updates to the edge
and reporting edge-side host and device status changes to the cloud.
* **CloudHub**: A web socket server responsible for watching changes at the cloud side, caching and sending
messages to EdgeHub.
* **EdgeController**: an extended kubernetes controller which manages edge nodes and pods metadata so that the
data can be targeted to a specific edge node.
* **EventBus**: an MQTT client to interact with MQTT servers (mosquitto), offering publish and subscribe capabilities
to other components.
* **DeviceTwin**: responsible for storing device status and syncing device status to the cloud. It also provides query
interfaces for applications.
* **MetaManager**: the message processor between edged and edgehub. It is also responsible for storing/retrieving metadata to/from a lightweight database (SQLite).

## 1.4 Lab Topology
In this lab, we will setup a topology that has a Cloud Core node, an Edge Core node with two VM instances of
different configurations, i.e., t2.micro, and t2.large. The Cloud core node has 4 CPU and 4 GB of memory. On the
Edge core sites, the micro VM instances have 1 CPU, and 1GB of memory, while the large VM instance have 2 CPU,
and 8GB of memory.

<p align="center"> <img src="../img/topology.png" width="300px"> </p>

<p align="center"> <i> Figure 1.2: Lab topology</center> </i></p>



## 1.5 Github Repo
For the purpose of the lab setup, we have created a Github repository that has the scripts to install and configure KubeEdge on the Cloud/Edge core nodes. The link to the repo is at <a href = "https://github.com/wangso/KubeEdge-demo.git">https://github.com/wangso/KubeEdge-demo.git</a>