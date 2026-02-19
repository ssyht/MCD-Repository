# **Chapter 1** - Overview and Getting started with KubeFlow

### 1.1 Purpose of the lab.

In this lab, you will learn building end-to-end ML workflows with Kubeflow Pipelines by using AWS. You will perform hands-on activities on the fundamentals of Kubeflow Pipelines, e.g., creating Container Image for Components, developing Python code to Wrap Components, compiling and deploying Pipeline

### 1.2.1 Prerequisites
* For you to be able to understand the concepts in this lab, we recommend that you have existing knowledge and experience with Docker and Kubernetes. You could still follow along the lab without knowledge on those, but it would be difficult to understand how applications are running and communicating in Kubeflow Pipelines.
* You need to have an AWS account.
This lab uses NON free EC2 instance.

### 1.2.2 References to guide lab work.

Please use the links below to learn more about the Kubeflow, and to help you understand the lab contents.


- Amazon EC2 Linux Instances – <a href="http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html">*http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html*</a>
- Docker – <a href="https://docs.docker.com">*https://docs.docker.com*</a>
- Kubernetes – <a href="https://kubernetes.io/">*https://kubernetes.io*</a>
- Kubeflow – <a href="https://www.kubeflow.org/">*https://www.kubeflow.org/*</a>
- Kubectl overview – <a href = "https://kubernetes.io/docs/reference/kubectl">*https://kubernetes.io/docs/reference/kubectl*</a>
- SDK-Overview – <a href = "https://www.kubeflow.org/docs/components/pipelines/sdk/sdk-overview/">*https://www.kubeflow.org/docs/components/pipelines/sdk/sdk-overview/*</a>
- Kale - <a href ="https://www.kubeflow.org/docs/external-add-ons/kale/">*https://www.kubeflow.org/docs/external-add-ons/kale/</a>

### 1.3 Overview.

In this lab, we will learn simple, portable and scalable deployment of ML workflows on Kubernetes by means of Kubeflow.

<b>What is ML workflow?</b>

ML workflow is a set of phases required to achieve ML project.
The ML workflow typically consists of several stages, which you need to evaluate and change when necessary to keep your model working well. Developing an ML system is an iterative process. 

Big variety of tools are used in ML workflows, some of the samples are PyTorch, Jupyter Notebook, Katib, scikit-learn, Fairing, TensorFlow, XGBoost, Chainer, KFServing,TFJob,Seldon and etc.

<b>What is Kubeflow?</b>

Kubeflow is a one stop shop, for building, deploying, and managing multi-step ML workflows based on Docker containers and orchestrating them by Kubernetes.


<!-- Kubeflow cluster single machine this sample -->
### 1.4 Conceptual overview


Kubeflow is a platform for data scientists who want to build and experiment with ML pipelines. Kubeflow is also for ML engineers and operational teams who want to deploy ML systems to various environments for development, testing, and production-level serving.

The following diagram shows Kubeflow as a platform for arranging the components of your ML system on top of Kubernetes:
![jenkins-arch](../img/Conceptual_overview.svg)
<center>Figure 1.1: Overview of Kubeflow (https://www.kubeflow.org/docs/started/architecture/)</center>

### 1.5 Kubeflow resource requirements.

Kubeflow could be installed using cluster or standalone using minikf.

In this lab, we will deploy a Kubeflow using Minikf.

MiniKF is a single VM solution on the AWS Marketplace, and installs:


- Kubernetes (using Minikube)
- Kubeflow
- Kale, an orchestration and workflow tool for Kubeflow that enables you to run complete data science workflows starting from a notebook
- Arrikto’s Rok, a data management software for data versioning and reproducibility

