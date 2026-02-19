## Chapter 1

# Overview and Getting started with Jenkins

### 1.1 Purpose of the lab.

In this lab, you will learn how to deploy a Jenkins server on a VM instance on the Amazon AWS cloud platform using AWS EC2 services, and use the Jenkins server to automate the integration and deployment of an example web application, the KnowCOVID-19 application that was developed in the VIMAN lab at the University of Missouri.

### 1.2 References to guide lab work.

Please use the links below to learn more about the Jenkins tool, and to help you understand the lab contents.

- Jenkins –https://www.jenkins.io/
- Docker –https://docs.docker.com
- Docker Hub –https://hub.docker.com/
- KnowCOVID-19 –https://sites.google.com/view/knowCOVID-
- AWS essential concepts:
    - Amazon EC2 Linux Instances –http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html
    - Connecting to your Instance
       ∗Linux SSH/SCP Client -http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html
       ∗Windows -
          ·Putty –http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/putty.html
          ·Transfer files from Windows to AWS Instance using PSCP –http://the.earth.li/ sgtatham/put-
             ty/0.62/htmldoc/Chapter5.htmlpscp

### 1.3 Overview.

In this lab, we will learn about about continuous integration (CI) and continuous deployment (CD), and Jenkins, the leading open source automation server for adopting CI/CD.

**What is Continuous Integration?** Integration is the development practice that requires developers to integrate code into a shared repository several times a day each check and then verified by an automated build teams to detect problems early.

**A continuous integration** system usually involves a tool that keeps a mandatory version control system. When-ever a change to version control system is detected, the system would automatically build and test your application.
If a built or test has certain problem, the system immediately notifies the developers to fix the issue right away.

**Jenkins automation** Jenkins is a continuous integration and pute server. It’s used to manually periodically or automatically build software development projects. Jenkins provides hundreds of plugins to support building, de-ploying and automating any project. Jenkins offers a simple way to set up a continuous integration or continuous delivery (CI/CD) environment for almost any combination of languages and source code repositories using pipelines, as well as automating other routine development tasks. While Jenkins doesn’t eliminate the need to create scripts for individual steps, it does give you a faster and more robust way to integrate your entire chain of build, test, and deployment tools than you can easily build yourself.

**Why has Jenkins been so widely used?** Firstly it’s very easy to use. The UI is simple, intuitive, and visually appealing. Overall, Jenkins as a whole has a relatively low learning curve. You can get started with Jenkins’ in just a few minutes. Also it has great extensibility. It’s extremely flexible and easy to adapt to your own purposes. You can find thousands of open source plugins are available these plugins provide various functionalities, such as version control systems, code quality metrics, build notifiers, UI customization, and etc.

### 1.4 How does Jenkins work?

#### 1.4.1 Jenkins’ Workflow

Jenkins a continuous integration and a build tool. Integration is the development practice that requires developers to integrate code into a shared repository several times a day each check and then verified by an automated build teams to detect problems early. As shown in Figure1.1, Jenkins system usually involves a mandatory version control system, e.g., GitHub. Whenever a change to version control system is detected by the developer pushing a change into the repository, Jenkins would automatically build and test the application using the user-defined job or pipeline.
Once the build is completed, it will deploy the application according to the defined pipeline. If the build fails, the system immediately notifies the developers to fix the issue right away.


<img src=../img/jenkins-arch.png  width="70%"/>
 

*Figure 1.1: Overview of Jenkins’ workflow*

#### 1.4.2 Jenkins’ Distributed Architecture

Jenkins can be deployed using a Master-Slave architecture to manage distributed builds, although it can also run on just the master node. In the distributed architecture, Master and Slave communicate through TCP/IP protocol and coordinate to build the Jenkins jobs/pipelines.

**Master**: Your main Jenkins server is the Master. The Master’s job is to handle:
- Scheduling build jobs.
- Dispatching builds to the slaves for the actual execution.
- Monitor the slaves (possibly taking them online and offline as required).
- Recording and presenting the build results.
- A Master instance of Jenkins can also execute build jobs directly.

**Slave**: Slaves are executables that run on remote machines and are set up to build projects for a master.

- Jenkins runs a separate program called ”slave agent” on slaves.
- When slaves are registered to a master, a master starts distributing loads to slaves.
- Node is used to refer to all machines that are part of Jenkins grid, slaves and master
- You can configure a project to always run on a particular Slave machine or a particular type of Slave machine,
    or simply let Jenkins pick the next available Slave.

In this lab, we will make the Jenkins setup simple and only use a Master node to both manage the Jenkins server and execute the jobs.

#### 1.4.3 Some important Jenkins’ terminologies.

**Job/Project**: These two terms are used interchangeably. They all refer to runnable tasks that are controlled/monitored by Jenkins.

**Executor**: Executor is a separate stream of builds to be run on a node in parallel. A Node can have one or more executors.

**Build**: A build is a result of one of the projects.

**Plugin**: A Plugin, like plugins on any other system, is a piece of software that extends the core functionality of the core Jenkins server.

### 1.5 Jenkins resource requirements.

Jenkins is typically run as a standalone application in its own process with the built-in Java servlet container/application server (Jetty). Jenkins can be installed on different platforms (such as Linux, Windows, etc) and set-up in different ways. It can be installed as a jar file deployed using Java, as a repository in Linux environments, as a war file deployed to a Servlet such as Apache Tomcat, as a Docker container either locally or on a public or private cloud, or as a SAAS hosted by the companies like Cloudbees, Azure, etc.

In this lab, we will deploy a Jenkins server on a Linux VM instance hosted in the Amazon AWS cloud.

The recommended hardware configuration for this lab:

- 4 GB+ of RAM
- 30 GB+ of drive space

In this lab, we will create a t2.medium type of VM instance on AWS, which consists of 2 CPUs, 4 GB memory, and 30 GB SSD storage.

