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

# **Chapter 3** - Create an Unmanaged Cluster
In this chapter, we will deploy an Unmanaged cluster on the AWS EC2 instance. An unmanaged cluster contains a single node, which is a local workstation cluster suitable for a development/test environment. 

## 3.1	Deploy a cluster

### 3.1.1 Create the cluster
On your command line console, create the cluster 

```bash
$ tanzu unmanaged-cluster create demo-cluster
```

You will see the following output indicating that your cluster is creating. 
<p align="center"> <img src="../img/unmanagedCluster/cluster-1.png" width="800px"></p>

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> The cluster will take some time to initialize due to the use of a large Docker container image. 
</blockquote>

Once your cluster is created, you will see the following: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-2.png" width="300px"></p>

### 3.1.2 Check for cluster information
Run the following command to determine the name of this cluster, you will use this if you need to change context to this cluster at a later time

```bash
$ kubectl config view --minify
``` 
You will see the following output with the cluster information printed in yaml format: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-3.png" width="400px"></p>


## 3.2	Deploy a package

### 3.2.1 List the available package repositories.

```bash
$ tanzu package repository list --all-namespaces
``` 

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-4.png" width="800px"></p>


Check for the "STATUS" field to verify that "Reconcile succeeded" in the output.

### 3.2.2 Check available packages.

```bash
$ tanzu package available list
```

You should see the following output (with a lot more): 
<p align="center"> <img src="../img/unmanagedCluster/cluster-5.png" width="800px"></p>

### 3.2.3 List the available versions of cert-manager.

```bash
$ tanzu package available list cert-manager.community.tanzu.vmware.com
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-6.png" width="500px"></p>

### 3.2.4 Install the 1.5.4 version of cert-manager.

```bash
$ tanzu package install cert-manager --package-name cert-manager.community.tanzu.vmware.com --version 1.5.4 
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-7.png" width="500px"></p>

### 3.2.5 Verify the package is now installed.

```bash
$ tanzu package installed list
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-8.png" width="600px"></p>

<!-- ### 3.2.6 To update a package to newer version
We use the cert-manager as an example to update a package to newer version as below: 

```bash
$ tanzu package installed update cert-manager --package-name cert-manager.community.tanzu.vmware.com --version 1.6.1
```

You should see the following output: 
<p align="center"> <img src="../img/cluster-9.png" width="600px"></p>
 -->


### 3.2.6 To delete the package.

```bash 
$ tanzu package installed delete cert-manager
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-10.png" width="600px"></p>

## 3.3 Deploy a Test Workload to Unmanaged Cluster
In this section, we will perform a test of the cluster you just created by using a "hello world" type application, the <a href="https://github.com/kubernetes-up-and-running/kuard">"kuard"</a> demo application.

For this purpose, you should have a running cluster that you deployed from the previous section. 

### 3.3.1 Switch context of the cluster

```bash
$ kubectl config use-context kind-demo-cluster
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-13.png" width="600px"></p>

### 3.3.2 Deploy the kuard demo app.

```bash
$ kubectl run --restart=Never --image=gcr.io/kuar-demo/kuard-amd64:blue kuard
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-14.png" width="800px"></p>

### 3.3.3 Verify that the pod is running.

```bash
$ kubectl get pods
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-15.png" width="350px"></p>


### 3.3.4 Expose the application.
Use port forwarding to forward the pod container port 8080 to your local host port 8080.

```bash
$ kubectl port-forward kuard 8080:8080
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-16.png" width="500px"></p>

### 3.3.5 SSH port forwarding to your local computer
From your local computer, open another terminal, type the command: 

```bash
$ ssh -i Your_Key -N -f -L localhost:8080:localhost:8080 ubuntu@VM_IP
```

### 3.3.6 Connect to your application.

From this point, your kuard application is accessible from web browser. Using a browser of your choise, and go to "http:/localhost:8080" (replace VM_IP with public IP of your EC2 instance). The kuard demo app web page appears which you can interact with and verify aspects of your cluster. For example, perform liveness and readiness probes.

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-17.png" width="800px"></p>


### 3.3.7 Delete application

Stop port forwarding by pressing Ctrl+C in the kubectl port-forwarding session. And then delete the kuard pod by using:

```bash
$ kubectl delete pod kuard
```
  
You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-12.png" width="400px"></p>

Verify that the pod is deleted: 

```bash
$ kubectl get pods  
```

You should not see any active pods.


## 3.4 Delete the cluster.

## 3.4.1 List the available clusters.

```bash 
$ tanzu unmanaged-cluster list
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-11.png" width="400px"></p>

## 3.4.2 Delete the cluster.

<!-- <blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> If you plan on continuing through the next step, then do not delete the cluster now. You will be reminded at the end of the lab to remove your resources. 
</blockquote> -->

```bash
$ tanzu unmanaged-cluster delete demo-cluster
```

You should see the following output: 
<p align="center"> <img src="../img/unmanagedCluster/cluster-18.png" width="500px"></p>
