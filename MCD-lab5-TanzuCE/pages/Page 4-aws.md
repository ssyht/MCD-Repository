<a name = "Pg5"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>

<!--link at: https://tanzu.vmware.com/developer/workshops/lab-tce-deploy/ -->

# **Chapter 4** - Deploy a Pet Clinic Example Applications in the cluster 

<!-- ##<font color="red">Chapter 1-3 are done. Chapter 4 in progress: ..... </font> -->

### 4.1 Check cluster for running resources

The terminal environment on the right hand side has the Kubernetes CLI authenticated against the Tanzu Community Edition Cluster

```bash
$ kubectl cluster-info
```

Currently, there are not many applications deployed. Let's take a look at the current application running.

You can either look at the running applications using Kubectl CLI or check the Console tab on the right hand side to view Applications

```bash
$ kubectl get pods
```

To view in the User Interface (UI), Click on the Console tab on the Right Hand side, -->Select Workloads from the left hand panel --> click on Deployments.


Let's deploy a spring based application. This is an application that has a directory of clinics/veterinarians to look up for pets (Note: The entire code block below is ONE command). 

### 4.2 Create the Pet Clinic application using inline configuration

```bash
$ cat << EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: petclinic-tce-lab
spec:
  selector:
    matchLabels:
      app: petclinic
  replicas: 1
  template:
    metadata:
      labels:
        app: petclinic
      annotations:
        prometheus.io/scrape: "true"
        prometheus.io/port: "8080"
        prometheus.io/path: "/actuator/prometheus"
    spec:
      containers:
        - name: petclinic
          image: ghcr.io/boskey/petclinic:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
EOF
```
The output should look like so: 

<p align="center"> <img src="../img/pet-clinic/pet-1.png" width="600px"></p>

### 4.3 (Optional) Create the Pet Clinic application using local configuration

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> This section is an alternative to section 4.2. If you created the Deployment in Section 4.2, then do NOT run the below, but rather skip to section 4.4. 
</blockquote>


You could also do the following to create a local file of the configuration, and create Deployment from there, like: 

  ```bash
  $ cd ~
  $ mkdir petclinic && cd $_
  $ cat <<EOF > petclinic.yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: petclinic-tce-lab
  spec:
    selector:
      matchLabels:
        app: petclinic
    replicas: 1
    template:
      metadata:
        labels:
          app: petclinic
        annotations:
          prometheus.io/scrape: "true"
          prometheus.io/port: "8080"
          prometheus.io/path: "/actuator/prometheus"
      spec:
        containers:
          - name: petclinic
            image: ghcr.io/boskey/petclinic:latest
            imagePullPolicy: Always
            ports:
              - containerPort: 8080
  EOF  
  $ kubectl create -f petclinic.yaml # create Deployment from the yaml file
  ```
The good thing about using a local yaml file is that you can easily revisit what you have created, and make updates by modifying the file and re-deploy. 


### 4.4 Check the Deployment and Pods:

```bash
$ kubectl get deployment
```
<p align="center"> <img src="../img/pet-clinic/pet-2.png" width="450px"></p>


```bash
$ kubectl get pods
```
<p align="center"> <img src="../img/pet-clinic/pet-3.png" width="520px"></p>


Wait a few minutes if the status is not running and re-run the command above. You will notice the application has been deployed and is running. You just deployed a containerized application effortlessly without needing to understand the hardware the platform is running on!

<!-- Next, lets scale the application. Click Continue. -->

<!-- 
### 3: Scale Applications
We just deployed a containerized application, by default when we do not specify any scale options, only one instance of the application pod gets deployed.

If the application pod instance dies for some reason, Kubernetes will bring it back automatically.

Lets, kill the pod we just deployed and check the status

```bash
$ kubectl delete pod $(kubectl get pods | grep petclinic  | awk '{print $1}' )
```

You will see a message saying the Pod is deleted, notice the name of the pod in the message.

Now, let's look at the pods still running

```bash
$ kubectl get pods
```

You will notice a new pod has spun up with a different name for Petclinic.

Unless the deployment is deleted, application pods will automatically re-spin to the count that was specified.

Let's scale the application
Scaling an application is very simple, you specify the no. of instances you want for a Deployment, Kubernetes will automatically scale the apps to the desired state.

Currently, the petclinic application only has one instance, let's scale the app to have 3 instances. When we deployed petclinic in the earlier lesson, Kubernetes automatically created a ReplicaSet that sets the no. of Pods for this application to be 1 ( since we did not specify a count).

```bash
$ kubectl scale deployment/petclinic-tce-workshops-w02-s382 --replicas=3
```

This will scale the pods for petclinic to a count of 3. Let's confirm by listing pods

```bash
$ kubectl get pods
``` 

You should see three pods for the petclinic application.
-->


### 4.5 Publish the application
By Default all Application Pods that get created do not allow external traffic or traffic from other Application Pods. In order to receive traffic we need to publish the app to have a service. Since we are running the cluster on AWS platform, we have the option to use a Load Balancer provided by AWS. Let's create a Load Balancer service for the Pet Clinic application. This will allow external traffic to reach the application inside our cluster.

* Publish Pet Clinic using a service named "petclinic-tce-lab"

  ```bash
  $ kubectl expose deployment/petclinic-tce-lab --port 80 --target-port 8080 --type=LoadBalancer
  ```

<p align="center"> <img src="../img/pet-clinic/pet-4.png" width="600px"></p>

* List running Kubernetes Services, and you will see that in the Service named "petclinic-tce-lab" has an EXTERNAL-IP, which specifies the AWS elastic load balancer (ELB) endpoint that we can use to access your Pet Clinic application, like below:

  ```bash
  $ kubectl get svc
  ```
<p align="center"> <img src="../img/pet-clinic/pet-5.png" width="600px"></p>



### 4.6 Access application from web browser

Copy the EXTERNAL-IP from the petclinic-tce-lab Service, and connect to it in your web browser of choice. It may take a minute or two to get the URL Routed, so if the webapp does not show up, just keep refreshing your browser. 

* Pet Clinic main web page: 
  
<p align="center"> <img src="../img/pet-clinic/pet-6.png" width="600px"></p>

* Feel free to navigate around inside the webapp. You can use the application to manage your pets and veterinarians, search/add owners, and schedule visits, etc.
  
<p align="center"> <img src="../img/pet-clinic/pet-7.png" width="800px"></p>
<p align="center"> <img src="../img/pet-clinic/pet-8.png" width="800px"></p>
<p align="center"> <img src="../img/pet-clinic/pet-9.png" width="800px"></p>
<p align="center"> <img src="../img/pet-clinic/pet-12.png" width="800px"></p>
<p align="center"> <img src="../img/pet-clinic/pet-14.png" width="800px"></p>
<p align="center"> <img src="../img/pet-clinic/pet-18.png" width="800px"></p>


**Congratulations!** You just deployed and used a microservice for the Pet Clinic in your TCE cluster!

### 4.7 Delete your deployment from the cluster
Once you are done with the pet-clinic application, it's time to remove it from your TCE cluster. Run the following commands to delete all running resources: 

```bash
 $ kubectl delete svc petclinic-tce-lab
 $ kubectl delete deployment petclinic-tce-lab
```

<!-- #### <span style="color:red"> --- Unable to install prometheus by any means of any version. Skip the monitoring part of the lab. </span> -->

<!-- 
#### 4.1.3: Monitor Applications
Let's monitor the Application we deployed using Prometheus and Grafana

Promethues- Is a tool that can ingest application metrics and store them in a time series database. Grafana- lets us visualize metrics that Prometheus gathers

Tanzu Community Edition provides a way to deploy additional Packages that can be deployed on the Kubernetes Cluster. In this case since we need Promethues and Grafana, we use Tanzu CLI to easily install them.

Tanzu Community edition had a repository of packages that can be installed/updated/configured.

To take a look at the packages that can be installed run:

```bash
$ tanzu package available list 
```

If the above does not work, run the following: 
```bash
$ tanzu package repository add tce-repo --url projects.registry.vmware.com/tce/main:0.11.0 --namespace tanzu-package-repo-global
```

We can install Promethues and Grafana by simply selecting the version from the available packages list.

#### 4.1.4: Install Cert Manager and Contour: 
Cert manager and Contour packages are required for Prometheus and Grafana.  In the next step we will install Prometheus and Grafana for monitoring, which have a requirement on an Ingress/HTTPProxy. Contour projectcontour.io provides this functionality via an Envoy Ingress controller. Contour is an open source Kubernetes Ingress controller that acts as a control plane for the Envoy edge and service proxy.

* **Install cert-manager** 
```bash 
$ tanzu package install cert-manager --package-name cert-manager.community.tanzu.vmware.com --version 1.6.1
```

* **Install Contour Ingress Controller**
```bash
$ tanzu package install contour --package-name contour.community.tanzu.vmware.com --version 1.20.1
```

#### 4.1.5 Monitoring with Prometheus & Grafana

Below commands will install Prometheus and Grafana on the cluster. 
**Note: These are made non-executable on purpose as the Kubernetes Cluster is shared. Re-running the below commands will show a message that they are already configured or installed. **

```bash
$ tanzu package install prometheus --package-name prometheus.community.tanzu.vmware.com --version 2.27.0-1
```

```bash
$ tanzu package install grafana --package-name grafana.community.tanzu.vmware.com --version 7.5.11 
```

This will install Prometheus and Grafana, take a look at the Packages installed.

```bash
$ tanzu package installed list
```

We can also verify this by looking at the Pods in the Clusters

```bash
$ kubectl get pods -n prometheus
$ kubectl get pods -n grafana
```

Let's logon to Grafana and look at the metrics from the application Petcilinic that we deployed in Exercise-1

Let's get the service URL for Grafana Dashboard.

```bash
$ kubectl get svc -n grafana | awk '{print $4}'
```

Copy the URL and paste it in a new browser tab. The user name to logon to is tce and password is TCEuser@Grafana

Go to the Dashbaord JVM(Micrometer)

You will see Promethues already scrapping metrics from your application. -->




