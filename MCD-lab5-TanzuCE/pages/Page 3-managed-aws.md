<a name = "Pg3"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>

<style> 
blockquote.red { border-color:#f00; background-color:#f001; } 
blockquote.green { border-color:#0f0; background-color:#0f01; }
blockquote.blue { border-color:#00f; background-color:#00f1; }
</style>

<!-- Warning block
<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Text......
</blockquote>

-->

<!-- Note block
<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> Text......
</blockquote>
-->

# **Chapter 3** - Create a Managed Cluster

<!-- Use this link instead: https://tanzucommunityedition.io/docs/v0.12/getting-started/ -->

In this chapter, we will deploy a Tanzu managed cluster with two components: a management cluster and a workload cluster. We will start Tanzu TCE and use the web UI to configure and create the management cluster, and then use command line to create the workload cluster. For this managed cluster, we will use AWS as the infrastructure provider. 

### 3.1 Start Tanzu TCE

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Before running tanzu commands, you will need to allow your ubuntu user to access Docker Daemon. If you have logged out of the VM instance in chapter 2 after installing Docker, then you are good. Otherwise, do it now: log out and log back into the VM instance with your SSH private key. If this step is not done, you will see error messages when running tanzu commands. 
</blockquote>
  
* From your terminal running the AWS EC2 instance, run the following command to start TCE: 

```bash
$ tanzu management-cluster create --ui --browser none 
```

The --browser=none argument tells the command to serve up the web interface, but do not attempt to launch a browser instance to connect to it.

You will see the following output: 

<p align="center"> <img src="../img/managedCluster-aws/cluster-00.png" width="600px"></p>


The above command will start up the Tanzu TCE, and bring up a web page for you to configure and create a cluster. However, on the EC2 Linux instance, we only have command line access without a browser. In this case, we will use a technique called "SSH port forwarding" to forward the web page link to your local computer, so you can connect to the web page created by Tanzu TCE, and configure your cluster on the AWS EC2 VM instance. 

* On your local computer which you use to SSH to the AWS EC2 instance, from the directory containing your .pem key file, run the following command (<span style="color:red">Replace the "your-key.pem" with the path and name of your own key file, and the "VM_IP" with the public IP of your AWS EC2 instance</span>): 

```bash
$ ssh -i your-key.pem -N -f -L localhost:8080:localhost:8080 ubuntu@VM_IP
```

In the above command, you connect to your AWS EC2 instance using the -L argument for local port forwarding. The -N specifies not remote command is executed, and just forward the port. The -f option requests ssh to go to background just before command execution. With the command, the local port 8080 on the remote VM instance is forwarded to your local port 8080 on your local machine. 

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> If you are running into an error saying that the port 8080 has been occupied by other application on your local computer, you can simply change the first port to a different numer, e.g., 8081.  In this case your command will be: "ssh -i your-key.pem -N -f -L localhost:8081:localhost:8080 ubuntu@VM_IP" 
</blockquote>

* Open your web browser from your computer, and open the URL "http://localhost:8080" (or with your own port number if you did not use 8080). If the SSH forwarding works, you will see the following page: 

<p align="center"> <img src="../img/managedCluster-aws/cluster-01.png" width="600px"></p>



## 3.2	Create a management cluster on AWS
In this lab, we will create a managed cluster on AWS infrastructure. From the main Tanzu page, click the "Deploy" in the "Amazon Web Services" section. Click "DEPLOY". It will ask you to restore cached data if you have done similar step before, just click "START FRESH".

<p align="center"> <img src="../img/managedCluster-aws/cluster-02.png" width="400px"></p>

In the configuration steps, Tanzu will ask you to input a number of parameters. 

* Validate AWS credentials. From the drop downs, select your AWS credential profile and AWS region:
  
  <p align="center"> <img src="../img/managedCluster-aws/cluster-03.png" width="600px"></p>

	Click "CONNECT" and your credential will be tested. If correct, it will say: "CONNECTED".

* Click "NEXT", then configure Kubernetes network settings. You can ask Tanzu to create a new VPC for you on AWS that will be correctly configured, otherwise if you know how to create your own VPC. 

  <p align="center"> <img src="../img/managedCluster-aws/cluster-04.png" width="600px"></p>

* Click "NEXT", then choose management cluster settings. You will need to select AWS EC2 instance type to use as your cluster control node, e.g., t2.large type. And the key pair needs to be an existing keypair that you previously created. For security purpose, you can add a Bastion Host instance in your cluster to access the cluster nodes. Otherwise you can opt out if security is not a big concern (just for dev purpose). For worker node, you will need to choose based on your workload. In this lab we will use t2.large as well. 
   
  <p align="center"> <img src="../img/managedCluster-aws/cluster-06-no-bastion.png" width="600px"></p>

*  Click "NEXT", then input any metadata for your cluster. We will skip them for this lab.
  <p align="center"> <img src="../img/managedCluster-aws/cluster-07.png" width="600px"></p>

* Click "NEXT", then choose Kubernetes network settings. We will use default values and turn off proxy. 
  <p align="center"> <img src="../img/managedCluster-aws/cluster-08.png" width="600px"></p>

* Click "NEXT", then go to "identity Management". For this lab we will disable Identity Management. 
  
  <p align="center"> <img src="../img/managedCluster-aws/cluster-09.png" width="600px"></p>

* Click "OK", and finally you will need to choose the OS image type. We will use "Ubuntu-20.04-amd64" image in this lab. 

  <p align="center"> <img src="../img/managedCluster-aws/cluster-010.png" width="600px"></p>

* Once you have finished all settings, click "REVIEW CONFIGURATION". 

  <p align="center"> <img src="../img/managedCluster-aws/cluster-011.png" width="600px"></p>

* Then you will shown all the configuration, with the equivalent cli command as following. Click "DEPLOY MANAGEMENT CLUSTER". 
  
  <p align="center"> <img src="../img/managedCluster-aws/cluster-012.png" width="600px"></p>

* Deployment of the management cluster can take 15-20 minutes to complete. Once it is done, you will see the Tanzu web page like below: 
  
  <p align="center"> <img src="../img/managedCluster-aws/cluster-1.png" width="600px"></p>

At this point, you can close your browser, as you will complete the rest of the lab on your CLI terminal.


## 3.3 Verify cluster and change settings

After your management cluster has been created, you can check the cluster status and information, as well as updating settings for kubectl tool. 

#### 3.3.1 Validate the management cluster started:
You can check the status and information regarding to your management cluster by using the following command: 

```bash
$ tanzu management-cluster get
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-aws/cluster-2.png" width="800px"></p>


#### 3.3.2 Capture the management cluster’s kubeconfig 
You should now check the configuration for your cluster, and take note of the command for accessing the cluster in the message, as you will use this for setting the context in the next step. Run the following command to save your cluster credentials into 

```bash
$ tanzu management-cluster kubeconfig get <MGMT-CLUSTER-NAME> --admin
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-13.png" width="800px"></p>

#### 3.3.3 Set your kubectl context to the management cluster.


```bash
$ kubectl config use-context <MGMT-CLUSTER-NAME>-admin@<MGMT-CLUSTER-NAME>
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-14.png" width="700px"></p>


#### 3.3.4 Validate you can access the management cluster’s API server.

```bash
$ kubectl get nodes
```

You should see an output similar to the following:

<p align="center"> <img src="../img/managedCluster-docker/cluster-15.png" width="700px"></p>



## 3.4 Deploy a Workload Cluster
Now you will create a workload cluster, which is basically worker nodes to perform tasks specified from the management cluster. 

#### 3.4.1 Create workload cluster configuration

Copy the management cluster configuration file and modify it to use workload cluster, using the command below: 

```bash 
$ ls ~/.config/tanzu/tkg/clusterconfigs/
# You will see one .yaml file in there
$ cp ~/.config/tanzu/tkg/clusterconfigs/"Name_of_the_file".yaml ~/.config/tanzu/tkg/clusterconfigs/worker.yaml
$ sed -i "s/CLUSTER_NAME: my-cluster/CLUSTER_NAME: worker-cluster/g" ~/.config/tanzu/tkg/clusterconfigs/worker.yaml
```

Verify that the cluster name has been correctly replaced: 
<p align="center"> <img src="../img/managedCluster-aws/cluster-4.png" width="600px"></p>

#### 3.4.2 Create the workload cluster

```bash
$ tanzu cluster create worker-cluster --file ~/.config/tanzu/tkg/clusterconfigs/worker.yaml
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-aws/cluster-5.png" width="800px"></p>

#### 3.4.3 Validate the cluster starts successfully.

```bash
$ tanzu cluster list
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-17.png" width="700px"></p>

#### 3.4.4 Capture the workload cluster’s kubeconfig.

```bash
$ tanzu cluster kubeconfig get <WORKLOAD-CLUSTER-NAME> --admin
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-18.png" width="800px"></p>

#### 3.4.5 Set your kubectl context accordingly.


```bash
$ kubectl config use-context <WORKLOAD-CLUSTER-NAME>-admin@<WORKLOAD-CLUSTER-NAME>
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-19.png" width="800px"></p>

#### 3.4.6 Verify you can see pods in the cluster.


```bash
$ kubectl get pods --all-namespaces
```

You should see an output similar to the following: 

<p align="center"> <img src="../img/managedCluster-docker/cluster-20.png" width="800px"></p>

