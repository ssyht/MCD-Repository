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

# **Chapter 3** - Create a Full Fledge Managed Cluster


## 3.1	Start Tanzu
In this section, we will start Tanzu TCE. For demonstration purpose, we will create an managed cluster using Docker engine (vs to deploying directly to a Cloud platform). 

<!-- Switching to the alternative non-UI method since using UI is kind of silly -->

<!--
### 3.1.1 Start Tanzu TCE

* From your terminal running the AWS EC2 instance, run the following command to start TCE: 

```bash
$ tanzu management-cluster create --ui --browser none 
```
The --browser=none argument tells the command to serve up the web interface, but do not attempt to launch a browser instance to connect to it.

You will see the following output: 
<p align="center"> <img src="../img/cluster-1.png" width="600px"></p>


The above command will start up the Tanzu TCE, and bring up a web page for you to configure and create a cluster. However, on the EC2 Linux instance, we only have command line access without a browser. In this case, we will use a technique called "SSH port forwarding" to forward the web page link to your local computer, so you can connect to the web page created by Tanzu TCE, and configure your cluster on the AWS EC2 VM instance. 

* On your local computer which you use to SSH to the AWS EC2 instance, from the directory containing your .pem key file, run the following command (<span style="color:red"> Replace the "your-key.pem" with the path and name of your own key file, and the "VM_IP" with the public IP of your AWS EC2 instance</span>): 

```bash
$ ssh -i your-key.pem -N -f -L localhost:8080:localhost:8080 ubuntu@VM_IP
```

In the above command, you connect to your AWS EC2 instance using the -L argument for local port forwarding. The -N specifies not remote command is executed, and just forward the port. The -f option requests ssh to go to background just before command execution. With the command, the local port 8080 on the remote VM instance is forwarded to your local port 8080 on your local machine. 

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> If you are running into an error saying that the port 8080 has been occupied by other application on your local computer, you can simply change the first port to a different numer, e.g., 8081.  In this case your command will be: "ssh -i your-key.pem -N -f -L localhost:8081:localhost:8080 ubuntu@VM_IP" 
</blockquote>

* Open your web browser from your computer, and open the URL "http://localhost:8080" (or with your own port number if you did not use 8080). If the SSH forwarding works, you will see the following page: 

<p align="center"> <img src="../img/cluster-2.png" width="800px"></p>



## 3.2	Create a management cluster
In this lab, we will use Docker to create a cluster within the AWS EC2 instance to minimize the usage of AWS services and hence the cost. The Docker based cluster is a light-weight cluster, in which the nodes will share the resource from the EC2 instance. 

From the main Tanzu page, click the "Deploy" in the "Docker" section. 

In the first step, Tanzu will validate that you have enough system resource to bring up a Docker-based cluster. If your AWS EC2 instance was created with at least 4 CPUs and 6GB of memory, it should validate successfuly, as shown below: 

<p align="center"> <img src="../img/cluster-3.png" width="800px"></p>

Click "NEXT", then give a name you like for your cluster. 
<p align="center"> <img src="../img/cluster-4.png" width="800px"></p>

Click "NEXT", then configure Kubernetes network settings. You can leave all settings as default. 
<p align="center"> <img src="../img/cluster-5.png" width="800px"></p>

Click "NEXT", then click "Review" configurations. 
<p align="center"> <img src="../img/cluster-6.png" width="800px"></p>

Click "DEPLOY MANAGEMENT CLUSTER" once you verify your settings. Tanzu will start creating your cluster:
<p align="center"> <img src="../img/cluster-7.png" width="800px"></p>

Creating the cluster will take some time. Please be patient and wait for this process to finish. Meanwhile, while you can see the process from the web browser, you will also notice that your terminal running the Tanzu CLI also shows a lot of text output. 
<p align="center"> <img src="../img/cluster-9.png" width="800px"></p>

Once this process finishes, you will see the following output from the terminal: 
<p align="center"> <img src="../img/cluster-10.png" width="800px"></p>

and on the web page, it will show the following message: 
<p align="center"> <img src="../img/cluster-11.png" width="800px"></p>

At this point, you can close your browser, as you will complete the rest of the lab on your CLI terminal.

-->



## 3.2 Create a management cluster 

### 3.2.1 Create a configuration file for cluster

Create a configuration file in the default configuration directory on the VM instance using the command below (**Feel free** to update the CLUSTER_NAME field to use your own names, e.g., "new-cluster"): 

```bash 
$ mkdir -p ~/.config/tanzu/tkg/clusterconfigs
$ cat << EOF > ~/.config/tanzu/tkg/clusterconfigs/my-cluster.yaml
CLUSTER_CIDR: 100.96.0.0/11
CLUSTER_NAME: my-cluster
CLUSTER_PLAN: dev
ENABLE_MHC: "false"
IDENTITY_MANAGEMENT_TYPE: none
INFRASTRUCTURE_PROVIDER: docker 
LDAP_BIND_DN: ""
LDAP_BIND_PASSWORD: ""
LDAP_GROUP_SEARCH_BASE_DN: ""
LDAP_GROUP_SEARCH_FILTER: ""
LDAP_GROUP_SEARCH_GROUP_ATTRIBUTE: ""
LDAP_GROUP_SEARCH_NAME_ATTRIBUTE: cn
LDAP_GROUP_SEARCH_USER_ATTRIBUTE: DN
LDAP_HOST: ""
LDAP_ROOT_CA_DATA_B64: ""
LDAP_USER_SEARCH_BASE_DN: ""
LDAP_USER_SEARCH_FILTER: ""
LDAP_USER_SEARCH_NAME_ATTRIBUTE: ""
LDAP_USER_SEARCH_USERNAME: userPrincipalName
OIDC_IDENTITY_PROVIDER_CLIENT_ID: ""
OIDC_IDENTITY_PROVIDER_CLIENT_SECRET: ""
OIDC_IDENTITY_PROVIDER_GROUPS_CLAIM: ""
OIDC_IDENTITY_PROVIDER_ISSUER_URL: ""
OIDC_IDENTITY_PROVIDER_NAME: ""
OIDC_IDENTITY_PROVIDER_SCOPES: ""
OIDC_IDENTITY_PROVIDER_USERNAME_CLAIM: ""
OS_ARCH: ""
OS_NAME: ""
OS_VERSION: ""
SERVICE_CIDR: 100.64.0.0/13
TKG_HTTP_PROXY_ENABLED: "false"
EOF
```

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Your VM instance must have at least <font color= "red"> <b> 4 CPUs and 6GB of memory </b> </font> to be able to create a Docker based cluster!!!
</blockquote>

### 3.2.2 Create cluster 



Run the following command to create the management cluster 

```bash
$ tanzu management-cluster create -f ~/.config/tanzu/tkg/clusterconfigs/my-cluster.yaml --browser none
```

You will see the following output: 
You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-9.png" width="700px"></p>

After a while, the creation process will finish: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-8.png" width="700px"></p>

## 3.3 Verify cluster and change settings

After your management cluster has been created, you can check the cluster status and information, as well as updating settings for kubectl tool. 


### 3.3.1 Validate the management cluster started:
You can check the status and information regarding to your management cluster by using the following command: 

```bash
$ tanzu management-cluster get
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-12.png" width="800px"></p>



### 3.3.2 Capture the management cluster’s kubeconfig 
You should now check the configuration for your cluster, and take note of the command for accessing the cluster in the message, as you will use this for setting the context in the next step. Run the following command to save your cluster credentials into 

```bash
$ tanzu management-cluster kubeconfig get <MGMT-CLUSTER-NAME> --admin
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-13.png" width="800px"></p>

### 3.3.3 Set your kubectl context to the management cluster.


```bash
$ kubectl config use-context <MGMT-CLUSTER-NAME>-admin@<MGMT-CLUSTER-NAME>
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-14.png" width="800px"></p>


### 3.3.4 Validate you can access the management cluster’s API server.

```bash
$ kubectl get nodes
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-15.png" width="800px"></p>



## 3.4 Deploy a Workload Cluster
Now you will create a workload cluster, which is basically worker nodes to perform tasks specified from the management cluster. 

### 3.4.1 Create a workload cluster

```bash
$ tanzu cluster create <WORKLOAD-CLUSTER-NAME> --plan dev
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-16.png" width="800px"></p>

### 3.4.2 Validate the cluster starts successfully.

```bash
$ tanzu cluster list
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-17.png" width="700px"></p>

### 3.4.3 Capture the workload cluster’s kubeconfig.

```bash
$ tanzu cluster kubeconfig get <WORKLOAD-CLUSTER-NAME> --admin
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-18.png" width="800px"></p>

### 3.4.4 Set your kubectl context accordingly.


```bash
$ kubectl config use-context <WORKLOAD-CLUSTER-NAME>-admin@<WORKLOAD-CLUSTER-NAME>
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-19.png" width="800px"></p>

### 3.4.5 Verify you can see pods in the cluster.


```bash
$ kubectl get pods --all-namespaces
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-20.png" width="800px"></p>


### 3.4.6 You now have local clusters running on Docker. The nodes can be seen by running the following command

```bash
$ docker ps 
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-21.png" width="800px"></p>

### The above reflects 1 management cluster and 1 workload cluster, both featuring 1 control plane node and 1 worker node. Each cluster gets an haproxy container fronting the control plane node(s). This enables scaling the control plane into an HA configuration.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
<font size = 3 color = green> <b> Note: </b></font>
<font color = 'black'> For troubleshooting failed bootstraps, you can exec into a container and use the kubeconfig at /etc/kubernetes/admin.conf to access the API server directly. For example: "docker exec -it 4ae /bin/bash", then "root@guest-control-plane-tcjk2:/# kubectl –kubeconfig=/etc/kubernetes/admin.conf get nodes" (In the above 4ae is a control plane node Docker container ID)
	
</blockquote>

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> If the Docker host machine is rebooted, the cluster will need to be re-created.
</blockquote>

## Examine the Management Cluster Deployment
During the deployment of the management cluster, either from the installer interface or the CLI, Tanzu Community Edition creates a temporary management cluster using a Kubernetes in Docker, kind, cluster on the bootstrap machine. Then, Tanzu Community Edition uses it to provision the final management cluster to the platform of your choice. After the deployment of the management cluster finishes successfully, Tanzu Community Edition deletes the temporary kind cluster.

### Run the following command to verify that management cluster started successfully.

```bash
$ tanzu management-cluster get
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-22.png" width="800px"></p>


### Examine the folder structure. 
When you first deploy a management cluster, the ~/.config/tanzu/tkg/providers folder is created. This folder contains all of the files required by Cluster API to create the management cluster. Settings for the management cluster are save in a cluster configuration file ~/.config/tanzu/tkg/clusterconfigs/<UNIQUE-ID>.yaml. Where UNIQUE-ID is a generated filename.

```bash
$ ls ~/.config/tanzu/tkg/providers
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-23.png" width="800px"></p>

## View Management Cluster Details With Tanzu CLI and kubectl
Tanzu CLI provides commands that facilitate many of the operations that you can perform with your management cluster. However, for certain operations, you still need to use kubectl.

Tanzu Community Edition provides two access level contexts for every management and workload cluster:

* Admin context:  gives you full access to a cluster
	* If you implemented identity management on the cluster, using admin context allows you to run kubectl operations without requiring authentication with your identity provider (IDP).
	* If you did not implement identity management on the management cluster, you must use the admin context to run kubectl operations.
* Regular context: If you implemented identity management on the cluster, using the regular context, you must authenticate with your IDP before you can run kubectl operations on the cluster.

When you deploy a management cluster, the kubectl context is not automatically set to the context of the management cluster.

Before you can run kubectl operations on a management cluster, you must obtain its kubeconfig and set the context to the management cluster.

* On the bootstrap machine, run the tanzu login command to see the available management clusters and which one is the current login context for the CLI.

* To see the details of the management cluster, run tanzu management-cluster get.

* To retrieve the kubeconfig for the management cluster, run the tanzu management-cluster kubeconfig get command with the following options:
	* --export-file FILE 
		* Without option: Add the retrieved cluster configuration information to the kubectl CLI’s current kubeconfig file, whether it is the default ~/.kube/config or set by the KUBECONFIG environment variable.
		* With option: Write the cluster configuration to a standalone kubeconfig file FILE that you can share with others. 	 
	* --admin
		* Without option: Generate a regular kubeconfig that requires the user to authenticate with an external identity provider, and grants them access to cluster resources based on their assigned roles. To generate a regular kubeconfig, identity management must be configured on the cluster. The context name for this kubeconfig includes a tanzu-cli- prefix. For example, tanzu-cli-id-mgmt-test@id-mgmt-test.

		* With option: Generate an administrator kubeconfig containing embedded credentials that lets the user access the cluster without logging in to an identity provider, and grants full access to the cluster’s resources. If identity management is not configured on the cluster, you must specify the --admin option. The context name for this kubeconfig includes an -admin suffix. For example, id-mgmt-test-admin@id-mgmt-test.
		For example, to generate a standalone kubeconfig file to share with someone to grant them full access to your current management cluster:
	
```bash
$ tanzu management-cluster kubeconfig get --admin --export-file MC-ADMIN-KUBECONFIG
```

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-24.png" width="800px"></p>

* Set the context of kubectl to the management cluster.

```bash
$ kubectl config use-context <MGMT-CLUSTER>-admin@<MGMT-CLUSTER>
```
where <MGMT-CLUSTER> is the name of the management cluster

You should see an output similar to the following: 
<p align="center"> <img src="../img/managedCluster-docker/cluster-25.png" width="600px"></p>

* Use kubectl commands to examine the resources of the management cluster.
For example, run `$ kubectl get nodes`, `$ kubectl get pods`, or `$ kubectl get namespaces` to see the nodes, pods, and namespaces running in the management cluster.

### Management Cluster Networking
When you deploy a management cluster, pod-to-pod networking with [Antrea](https://antrea.io/) is automatically enabled in the management cluster.


