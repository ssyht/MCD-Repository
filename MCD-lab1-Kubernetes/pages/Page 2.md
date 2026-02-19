
<a name = "Pg2"></a>

<!--# **Chapter 2** - Preparation of lab environment-->

## 2.1 Access Nautilus Account Web Portal - Optional

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
This section is just for your information. We will not use this login method for this lab. Instead we will distribute a user namespace to you upon request. You will be able to interact with the cluster using the config file that you will receive for your individual namespace (we will send you the config file upon request).</font> </blockquote>

Nautilus platform integrates CILogin to allow any users from participated institutions to login and use their platform. But to simplify the lab, we have created a temporary account for each student to practice the lab. To get access to the PRP Nautilus cluster, do the following:

* Point your browser to the PRP Nautilus portal <a href = "https://nautilus.optiputer.net/"> ***https://portal.nrp-nautilus.io/***</a>
* On the portal page click on "Login" button at the top right corner
* On this page, select an Identity Provider from the menu by searching for "Missouri" and select "University of
Missouri System", and Click "Log On" button to use your existing credentials from Mizzou to sign in.
* You could also use your personal email (e.g. Gmail) to login and access the platform. Just select Google on the
main login page and you will be able to log in.
* Once you login to the portal, you will need to submit individual request to join a project by sending email to
the project admin.

## 2.2 Command Line Access to Nautilus Cluster
Kubernetes largely relies on command line operations to interact with the cluster resources as well as your application
that will be deployed on the cluster. For this purpose, you will need to setup remote command line interface
using the Kubernetes tools, Kubectl.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
It is highly recommended that you use Linux/MacOS for running the commands in this lab. On Windows you can
use PowerShell, but some of the commands might be different from the lab instruction.</font> </blockquote> 

### 2.2.1 Install Kuberctl Cli tool
Kubectl allows you to run commands against Kubernetes clusters. You can use kubectl to deploy applications, inspect and manage cluster resources, and view logs. Follow the official Kubernetes documentation to install the Kubectl
tool on your local laptop – <a href = "https://kubernetes.io/docs/tasks/tools/"> <i>**Kubectl Installation**</i></a>. From this link, you can click the instruction links to install Kubectl
on Linux, MacOS, or Windows.
###  2.2.2 Configure kubectl to access Nautilus
Once you have installed Kubectl tool, you will need to configure the Kubectl tool with your own information:

* We have worked with Nautilus technical support team to acquire a namespace for each of you to do this lab.
The namespace and its related login information are enclosed in a configuration file named "config".

	<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
    Pay attention to the config file. Open the file with your preferred text editor and look for the line with "namespace: mizzou-nautilus-user-XXX". The namespace will be YOUR namespace to interact with the Nautilus cluster.</font> </blockquote>

* You will need to download your specific config file, re-name it into "config", and place it in the " /.kube" directory on your computer to be able to interact with the Nautilus Kubernetes cluster.

    <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
    This ".kube" folder should be there on your computer after you install kubectl tool. If it does not exist, then run the following command to create one.</font></blockquote><br>

    ```bash
    $ mkdir ~/.kube
    $ cp /your/path/to/downloaded/config ~/.kube/.
    ```


* Test to see if kubectl can connect to the cluster:
    ```bash
    $ kubectl get nodes 
    ```
    You should see the above result that shows all the nodes included in the Nautilus Kubernetes cluster. If you do not see the output, re-configure your Kubectl with the right configuration file.
* Some useful commands to learn

    – List all the pods in your namespace (if you dont specify the -n option, kubectl will run the commands
    using your default namespace)

    ```bash
    $ kubectl get pods -n Your-NameSpace
    ```

    [<img src = "../img/Picture1.png"/>](Picture1.png)

    You can also try without -n option.

    – List all the deployments in your namespace

    ```bash    
    $ kubectl get deployments -n Your-NameSpace
    ```

    You can also try without -n option.

    – List all the services in your namespace

    ```bash    
    $ kubectl get services -n Your-NameSpace
    ```

    You can also try without -n option.


## 2.3 Download the source git repo for the lab
We have prepared a git repository with all the source files for this lab. Please use your installed Git (either command
line or desktop version) to download the repo onto your local machine:

```bash
# from your local directory
$ git clone https://github.com/wangso/mizzou_nautilus_k8s_lab.git
```
<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>The remaining of the lab will be done inside the cloned git repo directory.</font>
</blockquote>