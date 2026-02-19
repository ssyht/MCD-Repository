
## Chapter 2

# Preparation of lab environment

### 2.1 AWS VM instance preparation.

#### 2.1.1 AWS EC2 overview.

Figure2.1shows the instance architecture to be configured in this Lab. Using your AWS account, you will launch a virtual instance created in a new ‘Volume’ from an Amazon EBS-backed instance snapshot (called ‘Root’), in order to access your reserved infrastructure resources over the Internet; you will need to create key pairs and secure it through a security group; all the infrastructure will be created in a specific zone.
![ec2-overview](../img/ec2-overview.png)
*Figure 2.1: Overview of an AWS EC2 Instance*
#### 2.1.2 Create an EC2 VM instance

**Access AWS EC2 Service**

- Login to your Amazon AWS cloud account,
- Make sure to select the US East (N. Virginia) region in the top-right part of your screen. Then click “Services”
    on the top left corner and select “EC2” service (Elastic Compute Cloud) under the “Compute”.

**Manage Key Pairs**

- In left menu, select “Key Pairs” under “Network Security” option.
![create-key-pair](../img/ec2-2.png)

- Click on “Create Key Pair” and create a key pair with a name you like, type ”RSA”, and pem/ppk based on
    your SSH client type (pem for Mac and ppk for Win10 with PuTTY). Store your downloaded .pem file in a safe
    location, you will need this file to login to your EC2 instance.

**Manage Security Group**

- Select “Security Groups” from the left menu, and click ”create security group”. Give it a name that you like,     add any description, and appropriate inbound/outbound rules to the security group. Make sure to allow your     computer’s IP to connect to the EC2 instance. For the lab purpose, you can set the inbound/outbound rules to allow all traffic/protocol/ports and set the Source IP range to 0.0.0.0/0.

![create-security-group](../img/ec2-4.png)

**Launch an Instance**

Installing Jenkins on AWS EC2 instance requires a number of pre-requisite libraries, e.g., Docker, Docker-compose, Git, Java, Maven, Tomcat, etc. For this lab, we have prepared an AWS machine image (AMI) that has these libraries installed. You will just use the AMI to launch new instances, and continue with the rest of the lab procedure.


- From the left-side menu, click the “AMIs” tab under “Images”
- On the right-hand side, select “Public images” from the drop down menu, and search for our prepared image
    using the image ID “ami-0c1fbbca2421ba6dc”. It should shows you an image with the name “Jenkins-base-img”;
- Once the image shows up, click the image ID and then “Launch instance from image”.
![AMI](../img/ec2-5-2.png)
- In step 2 ‘Choose Instance Type’, select the t2.medium instance;
![chooose-instance](../img/ec2-6.png)
- In step 3 ‘configure instance’, keep all as default;
![instance-details](../img/ec2-8.png)

- In step 4 ‘add storage’, change the storage size to 20GB;
![add-storage](../img/ec2-9.png)
- In step 5 ‘Add tags’, add a pair of ‘Key’ and ‘Value’ as you wish;
![add-storage](../img/ec2-7.png)
- In step 6 ‘Security Group’, click “Select an existing security group” and select the security group we just created;
![add-storage](../img/ec2-11.png)

- In step 7, review your instance configuration, and then click ‘Launch’.
![configuration](../img/ec2-10.png)
- You will be prompted to choose a key pair, use the ‘key-ec2’ you created previously. Acknowledge and click
    on “Launch Instances” button.

![key ](../img/ec2-12.png)
- In a short time your new instance will be deployed and ready for you to use. Note down the “Public IPv    address” of the VM instance in the “Details”. YOu will need the IP address to login to the VM instance.
![add-storage](../img/ec2-13.png)

### 2.2 Jenkins installation

In this lab, we will install Jenkins using the Linux version. It can also be installed using the Docker version, however we found that it will be quite complicated to deploy our example use case application, which is also Docker-based, later in the lab. Jenkins can be installed on the EC2 instance by following this link:Jenkins Installation on Ubuntu.


#### 2.2.1 Login to the AWS EC2 instance

AWS EC2 instance using Ubuntu as machine image requires you to login to the VM instance using the user ”ubuntu”. Login to the VM with the following command from the directory that contains your SSH key:

```bash
$ ssh -i Your_Key ubuntu@VM_public_IP
```
#### 2.2.2 Install Jenkins.

On Debian and Debian-based distributions like Ubuntu you can install Jenkins through apt. Follow the below commands to install Jenkins:

```bash
$ wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
$ sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > \
/etc/apt/sources.list.d/jenkins.list'
$ sudo apt-get update
$ sudo apt-get install jenkins
```
Register the Jenkins service with the command:
```bash
$ sudo systemctl daemon-reload
```
You can start the Jenkins service with the command:

```bash
$ sudo systemctl start jenkins
```
You can check the status of the Jenkins service using the command:

```bash
$ sudo systemctl status jenkins
```

If everything has been set up correctly, you should see an output like this:

```
● jenkins.service - Jenkins Continuous Integration Server
  Loaded: loaded (/lib/systemd/system/jenkins.service; enabled; vendor preset: enabled)
  Active: active (running) since Wed 2022-04-06 16:39:54 UTC; 34s ago
  Main PID: 3714 (java)
    Tasks: 47 (limit: 4693)
```

#### 2.2.3 Post-installation setup wizard.

Now you have the Jenkins installed, and it’s up and running, you will now setup the Jenkins through its web portal by following the steps below. This setup wizard takes you through a few quick ”one-of” steps to unlock Jenkins, customize it with plugins and create the first administrator user through which you can continue accessing Jenkins.

**Unlocking Jenkins**

When you first access a new Jenkins instance, you are asked to unlock it using an automatically-generated password.

- Browse to [http://Host_VM_IP:8080](http://Host_VM_IP:8080) (Replace the Host_VM_IP with the public IP (IPv4) of the AWS EC2 instance). If you configured the Jenkins with a different port, change 8080 to the actual port you are using.
![add-storage](../img/unlock-1.png)

- From the Jenkins console log output, copy the automatically-generated alphanumeric password (between the 2 sets of asterisks).
    Run the command:

    ```bash
    $ sudo cat /var/lib/jenkins/secrets/initialAdminPassword
    ```
- On the Unlock Jenkins page, paste this password into the Administrator password field and click Continue.


    <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font>
    The Jenkins console log indicates the location (in the Jenkins home directory) where this password can also be obtained. This password must be entered in the setup wizard on new Jenkins installations before you can access Jenkins’s main UI. This password also serves as the default admininstrator account’s password (with username ”admin”) if you happen to skip the subsequent user-creation step in the setup wizard. </blockquote>

#### 2.2.4 Customizing Jenkins with plugins.

After unlocking Jenkins, the Customize Jenkins page appears. Here you can install any number of useful plugins as part of your initial setup. Click one of the two options shown:

- Install suggested plugins - to install the recommended set of plugins, which are based on most common use cases.
- Select plugins to install - to choose which set of plugins to initially install. When you first access the plugin selection page, the suggested plugins are selected by default.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
If you are not sure what plugins you need, choose Install suggested plugins. You can install (or remove) additional Jenkins plugins at a later point in time via the Manage Jenkins >Manage Plugins page in Jenkins. </blockquote>



#### 2.2.5 Creating the first administrator user

After customizing Jenkins with plugins, Jenkins asks you to create your first administrator user.

**When the Create First Admin User page appears, specify the details for your administrator user in the respective fields and click Save and Finish.**

**When the Jenkins is ready, click Start using Jenkins**

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
If the page does not automatically refresh after a minute, use your web browser to refresh the page manually. </blockquote><br>


**Log in to Jenkins with the credentials of the user you just created and you are ready to start using Jenkins!**

### 2.3 Jenkins UI Overview

Once you login to the Jenkins portal, you are at the main landing page or dashboard.
![landing](../up_img/welcome_page.png)
On the left hand side of the dashboard, you will the following tabs:

- **New Item**: the item refers to a job or a project. It helps us to create a new job.
- **People**: this menu item manages users within Jenkins.
- **Build History**: shows us a history of builds in this Jenkins instance. It includes the builds that were executed
    not only on the master node but also on the slave nodes.
- **Manage Jenkins**: This configure System item can help us to configure global settings and paths, such as the
    path to Maven and Java, security settings, system information and system logs, etc.
- **My views**: This displays a private view which provides a possibility for every user to have its own filter of
    Jenkins Jobs.
- **Open Blue Ocean**: to switch to Blue Ocean, a new user interface for Jenkins. Blue Ocean makes Jenkins, and
    continuous delivery, approachable to all team members.


- **Lockable Resources**: allows defining lockable resources (such as printers, phones, computers, etc.) that can
    be used by builds. If a build requires a resource which is already locked, it will wait for the resource to be free.
- **New View**: allows you to create a customized view of the items in a simple list format or displays all the jobs
    that the you have access to.
- **Build Queue**: shows all the builds that have been triggered.
- **Build Executor Status**: displays the current build executors on this Jenkins instance.

On the right hand side, there are:

- **A welcome message**: “Welcome to Jenkins!”
- **Start building your software project**: for creating a Jenkins job.
- **Set up a distributed build**: to create a distributed job on a cluster.

### 2.4 Add Required Library Support

To execute the rest of the Jenkins pipelines, we need to configure the required tools, including Git/Java/Maven in the Jenkins portal. For your convenience, we have installed all of these tools, so you only need to configure them.

#### 2.4.1 Configure Git Plugin.

On your Jenkins landing page, click “Manage Jenkins”. Then click “Manage Plulgins”.
![git1](../up_img/manage_jenkins.png) 



Then click “Manage Plulgins”.
![git1](../up_img/manage_jenkins_view.png) 

Click on the installed tab and type ”github” in the filter and look for ”GitHub plugin” in the shown lists. If you see the check mark in front of the ”GitHub plugin”, then you already have github linked in Jenkins.

![git4](../img/git-4.png) 

If not, then you need to install the plugin as follows:
Click the available tab. Go to the filter search and type in Github. Locate the ”github plugin” and then click the check box next to it. There are two buttons to install the plugins: install without restart, and download now and install it after restart. We will choose the ”install without restart”. Click on install without restart and Jenkins will start the installation process. Once installation is done, you should see that github plugin is installed, and you can see the version of it, which in our example is 1.33.1.

### 2.5 Configure Java/Maven Support.

#### 2.5.1 Java configuration

<blockquote style
 = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = green> <b> Note: </b></font>
Jenkins has stringent Java requirements as can be referred on this link:https://www.jenkins.io/. So far, it only works with Java 8 or Java 11. In this lab, we are using Jenkins with Java 11. </blockquote><br>


From the Jenkins web portal landing page, go to “Manage Jenkins” then “Global Tool Configuration” to configure Java JDK as shown in the screenshot below:

![ci5](../img/ci-5.png)

<img src="../img/ci-5.png" alt="ci5"   width="40%"/>

#### 2.5.2 Maven installation and configuration.

Next, we will configure Maven in Jenkins:
From the Jenkins web portal landing page, go to “Manage Jenkins” then “Global Tool Configuration” to configure Maven as shown in the screenshot below:
![ci7](../img/ci-7.png)


#### 2.5.3 Create a simple Maven job.

Obtain the simple ”Hello world!” Java application from GitHub, by forking the sample repository of the application’s source code from into your own GitHub account and then cloning this fork locally.

**Forking a simple Java application**

Fork the Jenkins-demo on GitHub into your GitHub account:https://github.com/wangso/jenkins-demo.git.

**Create a Maven job**

From the Jenkins landing page, click “New Item”, enter a name you like for this job (here we use ”maven-job”. You will need to modify commands later if you use a different name), and select “Freestyle”. Check the “GitHub project”
and in the “Project url”, put the link of your forked Maven application, i.e. “https://github.com/YOUR-GITHUB-ID/jenkins-demo.git”.
![ci8](../img/ci-8.png)

In the Source Code Management, click “Git” to turn on connection to Github repository. In the “Repository URL”, put the link of your forked Maven application, i.e. “https://github.com/YOUR-GITHUB-ACCOUNT-NAME/jenkins-demo.git”. In the Branch Specifier, leave the default “*/master”.
![ci9](../img/ci-9.png)


Scroll down to the Build section, where you specify the build steps. In this section, select ”Invoke top-level Maven targets”. Then in the Maven Version, select the name of your Maven compiler that you specified earlier, and in the Goals, input “clean package”.
![ci10](../img/ci-10.png)

Skip the rest of the configuration, and click “Save”.

**Build the job**

After you have saved the project configuration, you will be redirected back to your project main page similar to below screenshot:
![ci11](../img/ci-11.png)


From the project page, click “Build Now” to build the job. In a few seconds, you will see that under the “Build History” section, there will be a “#1” build that first spins and then turns into a green check mark, which indicates that the build has been successful!
![ci12](../img/ci-12.png)

Click the “#1” to go to the build page, you will see the overview of the build as follows:
![ci13](../img/ci-13.png)

Then click “Console Output”, you will see the log information about the current build, similar to the below screenshot.
![ci14](../img/ci-14.png)

**Verify you have a clean build of the Maven project**

Go to your Jenkins directory, and check for the compiled Java application (Note: change “maven-job” in the below command to use your own job name):

```bash
$ ls /var/lib/jenkins/workspace/maven-job/server/target/.
```
You should see that there is a “server.jar” file in the directory that we just built with Jenkins. The name of the .jar file will match the name of the application that is specified in the .pom file in the Github repository.

![ci17](../img/ci-17.png)


The workspace can also be viewed from Jenkins web UI by clicking the “Workspace” tab from the project page:

![ci18](../img/ci-18.png)
**Adding automate build triggers to the project**

Go to the Maven project home page, and click “Configure”. Scroll down to the “Build Triggers” section.
From this section, you will see a few options as triggers as follows:

- **Trigger builds remotely**: Jenkins provides machine-consumable remote access API to its functionalities.
    This trigger allows you to trigger a build by using the Jenkins API URL to manually trigger the build.
**- Build after other projects are built:** This option lets you set up a build that will be run whenever another
    build has finished. This is an easy way to set up a build pipeline.
**- Build periodically:** This allows you to trigger the build job at regular intervals.
**- Build GitHub hook trigger for GITScm polling:** This feature enables builds after post-receive hooks in
    your GitHub repositories. Basically instead of Jenkins polls SCM every minute, what happens here is that
    whenever a commit is made to Github, a web hook will be triggered which will notify Jenkins to kick off a
    build right away.
**- Poll SCM:** This option allows you to configure Jenkins to pull the source code periodically, and triggers a build
    whenever it sees any changes in the source code. With this option, all you need to do is to specify a schedule,
    e.g. every hour or every day, for Jenkins to check for source code changes and trigger builds. This options has
    huge overhead as every polling requires Jenkins to scan the entire workspace and verify it with the server for
    any source code changes.

In this lab, we will try one of the options, the “Build GitHub hook trigger for GITScm polling” option. From the
“Build Triggers”, check the “Build GitHub hook trigger for GITScm polling” option”, and click “Save”.
![ci182](../img/ci-18-2.png)

From your github account, go to your cloned “jenkins-demo” repository. From the repo root page, click “Settings”, and then “Webhooks”. Then click “Add webhook”. Use the settings from the screenshot below by replacing the “your_IP” with your own IP address running the Jenkins server. And click “Add webhook”.
![ci20](../img/ci-20.png)

![ci21](../img/ci-21.png)


From your GitHub repo webpage, make some modification, e.g. adding a new file or make some changes to the README file, then commit changes to your repo.

Now, go back to your Jenkins dashboard, refresh the maven-job project and check for new builds. If everything is set correctly, you should be able to see a new job build that just finished. Inside the project, click “GitHub Hook Log”
tab, you should see the log output similar to the following screenshot:


![ci22](../img/ci-22.png)

**Now, your Maven project has been configured with Continuous Integration, and will automatically integrate any new changes to the source code in your GitHub repo!**
