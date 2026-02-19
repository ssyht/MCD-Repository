<a name = "Pg1"></a>

<!--# **Chapter 1** - Overview and Getting started with Kubernetes and Nautilus-->
## 1.1 Purpose of the Lab
In this lab, you will learn Kubernetes knowledge and skills by using the PRP Nautilus cloud platform. You will
perform hands-on activities on the fundamentals of Kubernetes, e.g., Pod, Deployment, Service, Load Balancing,
Ingress, and Persistent Volumes, deploy an example stateless application to learn how to deploy application without
persistent data storage, and deploy the a visual cloud computing (VCC) application to learn how to stream and
analyze video data with object tracking algorithms on the cluster.

## 1.2 Prerequisites
* For you to be able to understand the concepts in this lab, we recommend that you have existing knowledge
and experience with Docker containers. You could still follow along the lab without knowledge on Docker, but
it would be difficult to understand how applications are running and communicating in Kubernetes cluster.
* You need to have a personal computer with command line access. We recommend that you use Linux/MacOS.
If you are using Windows machine, we will provide link to help you install command line tools on it.

## 1.3 References to guide lab work
Please use the links below to learn more about the PRP Nautilus platform, Docker, and Kubernetes to help you
understand the lab contents.

* Pacific Research Platform – <a href = "http://pacificresearchplatform.org/">*http://pacificresearchplatform.org/*</a>
* Nautilus Kubernetes Cluster – <a href = "http://pacificresearchplatform.org/nautilus/">*http://pacificresearchplatform.org/nautilus/*</a>
* Docker – <a href="https://docs.docker.com">*https://docs.docker.com*</a>
* Docker Hub – <a href ="https://hub.docker.com/">*https://hub.docker.com*</a>
* Kubernetes – <a href="https://kubernetes.io/">*https://kubernetes.io*</a>
* Kubectl overview – <a href = "https://kubernetes.io/docs/reference/kubectl">*https://kubernetes.io/docs/reference/kubectl*</a>
* Some of the essential concepts:

    – Pods: <a href = "https://kubernetes.io/docs/concepts/workloads/pods/">*https://kubernetes.io/docs/concepts/workloads/pods/* </a>

    – Deployment: <a href = "https://kubernetes.io/docs/concepts/workloads/controllers/deployment/">*https://kubernetes.io/docs/concepts/workloads/controllers/deployment/*</a> 

    – Service: <a href = "https://kubernetes.io/docs/concepts/services-networking/service/">*https://kubernetes.io/docs/concepts/services-networking/service/*</a> 

    – Ingress: <a href = "https://kubernetes.io/docs/concepts/services-networking/ingress/">*https://kubernetes.io/docs/concepts/services-networking/ingress/*</a> 

    – Cluster DNS:<a href ="https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/">*https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/*</a> 

    – PersistentVolumes: <a href = "https://kubernetes.io/docs/concepts/storage/persistent-volumes/">*https://kubernetes.io/docs/concepts/storage/persistent-volumes/*</a> 

    – StatefulSets: <a href = "https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/">*https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/*</a> 

## 1.4 Overview
Kubernetes is a popular open-source system for automating the deployment, scaling, and management of containerized
applications. In this lab, we will do some hands-on learning of Kubernetes fundamental knowledge and skills.
We use the Nautilus, a Kubernetes cluster provided by the Pacific Research Platform (PRP) and supported by National
Science Foundation. Nautilus is a HyperCluster for running containerized Big Data Applications. It is using
Kubernetes for managing and scaling containerized applications and Rook for automating Ceph data services. Nautilus
runs up-to-date versions of the open-source Kubernetes software, so you can use all the existing plugins and
tooling from the Kubernetes community. Applications running on Nautilus are fully compatible with applications
running on any standard Kubernetes environment, whether running in on-premises data centers or public clouds
such as Amazon AWS or Google GCP. This means that you can easily migrate any standard Kubernetes application
to other platforms without any code modification required.
