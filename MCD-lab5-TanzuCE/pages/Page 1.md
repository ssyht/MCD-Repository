<a name = "Pg1"></a>

# **Chapter 1** - Overview and Getting started with VMware Tanzu Community Edition (TCE)
## 1.1 Purpose of the Lab

<h3> Overview</h3>

In this lab, you will learn about VMware Tanzu Community Edition (TCE), a full-featured, easy-to-manage Kubernetes platform for learners and users, especially those working in small-scale or preproduction environments. It is a freely available, community supported, open source distribution of VMware Tanzu that can be installed and configured in minutes on your local workstation or your favorite cloud. 

Tanzu Community Edition enables the creation of application platforms. It does this by leveraging Cluster API to provide declarative deployment and management of Kubernetes clusters. Kubernetes acts as the foundation in which we orchestrate workloads. With this foundation in place, Tanzu Community Edition enables the installation of platform packages that support applications running in clusters.

Tanzu Community Edition allows you to get bootstrapped by providing a set of opinionated building blocks. Additionally, it enables you to add or replace these with your own components. This flexibility enables you to produce application platforms that meet your unique requirements without having to start from scratch.

With Tanzu Community Edition, it is easy for experienced and aspiring cloud native practitioners to independently learn about, evaluate, and/or use Kubernetes and other cloud native technologies, in community-supported environments.

<h3> Who should use Tanzu Community Edition</h3>

* Aspiring and experienced cloud native practitioners (including operators, DevOps, and developers) looking to build new cloud native skills
* Skilled cloud native practitioners looking for a free Kubernetes-based application platform to use in their self-supported environment
* Platform and IT infrastructure operators as well as Site Reliability Engineers looking to provide and manage container infrastructure for their internal users or customers in self-supported environments
* Cloud native ecosystem participants, for example, independent software vendors looking to build their businesses around platform-adjacent opportunities

<h3> What will you be doing in this lab </h3>

Tanzu Community Edition enables the creation of modern application platforms. These platforms can be created on local laptops or various cloud and infrastructure options. A platform deployed using Tanzu Community Edition provides a Kubernetes runtime, tooling, and additional repository of packages that can be installed/updated very easily. Tanzu Community Edition is a freely available and community-supported. The platform itself consists of various open source software components to enable various functions.

## 1.2 Prerequisites

* For you to be able to understand the concepts in this lab, we recommend that you have existing knowledge
and experience with Docker containers. You could still follow along the lab without knowledge on Docker, but
it would be difficult to understand how applications are running and communicating in Kubernetes cluster.
* You are expected to know the basics about Kubernetes (if not, we recommend you to go through our first lab in this series - <font color= "blue"><b>Lab 1 Kubernetes on Nautilus</b></font>)
* You need to have a personal computer with command line access. We recommend that you use Linux/MacOS.
If you are using Windows machine, we will provide link to help you install command line tools on it.

## 1.3 References to guide lab work

Please use the links below to learn more about the PRP Nautilus platform, Docker, and Kubernetes to help you
understand the lab contents.

* Docker – <a href="https://docs.docker.com">https://docs.docker.com</a>
* Docker Hub – <a href ="https://hub.docker.com/">https://hub.docker.com/</a>
* Kubernetes – <a href="https://kubernetes.io/">https://kubernetes.io/</a>
* Kubectl overview – <a href = "https://kubernetes.io/docs/reference/kubectl">https://kubernetes.io/docs/reference/kubectl</a>
* VMware Tanzu Community Edition - <a href = "https://tanzucommunityedition.io/">https://tanzucommunityedition.io/</a>


## 1.4 Overview
Tanzu Community Edition enables the creation of modern application platforms. These platforms can be created on local laptops or various cloud and Infrastructure options. A platform deployed using tanzu Community edition provides a Kubernetes Run time, Tooling and additional repository of packages that can be installed/updated very easily.

<br>
<p align = "center">
    <img src = "../img/tce-intro.png" width = "800" align = "center"/> 
</p>
<p align= "center"> <i>Figure 1.1: Overview of VMware Tanzu Community Edition.</i> </p>

<br>

## 1.5 Architecture 
Tanzu Community Edition is a freely available, Community supported Tanzu Platform. The Platform itself consists of various Open Source Software (OSS) to enable various functions. Tanzu Community Edition consists of a variety of components that enable the bootstrapping and management of Kubernetes clusters and the various platform services ran atop. This page details the architecture of:

* **Tanzu CLI**
Users can leverage Tanzu CLI to create a Kubernetes Cluster and add additional tooling to build and Deploy Modern Apps efficiently. The tanzu CLI command exposes multiple subcommands. Each subcommand provides functionality for Tanzu Community Edition. This functionality can range from creating clusters to managing the software running in clusters. Subcommands in tanzu are independent static binaries hosted on a client system. 

* **Managed Clusters**
Managed clusters are deployed and managed by a Tanzu management cluster. This is the primary deployment model for clusters in the Tanzu ecosystem and is recommended for production scenarios. To bootstrap managed clusters, you first need a management cluster. First a bootstrap cluster is created locally and is used to then create the management cluster. Once the management cluster has been created, the bootstrap cluster will perform a move (aka pivot) of all management objects to the management cluster. From this point forward, the management cluster is responsible for managing itself and any new clusters you create. These new clusters, managed by the management cluster, are referred to as workload clusters.

* **Unmanaged Clusters**
An unmanaged cluster offers a single node, local workstation cluster suitable for a development/test environment. It requires minimal local resources and is fast to deploy. It provides support for running multiple clusters. The default Tanzu Community Edition package repository is automatically installed when you deploy an unmanaged cluster.

* **Package Management**
Package management is defined as the discovery, installation, upgrading, and deletion of software that runs on Tanzu clusters. If you deploy an unmanaged cluster, the default Tanzu Community Edition package repository ‘tce-repo’ is automatically installed.

<br>
<p align = "center">
    <img src = "../img/tce-architecture.png" width = "800" align = "center"/>
</p>
<p align= "center"> *Figure 1.2: Component architecture of VMware Tanzu Community Edition.* </p>
<br>

<h3>What you will do in this lab</h3>

* Install Tanzu TCE on AWS VM instance
* Deploy an unmanaged cluster on the same instance
* Familiarize with Tanzu CLI
* Deploy an example application
* Try out our video analytics use case application
