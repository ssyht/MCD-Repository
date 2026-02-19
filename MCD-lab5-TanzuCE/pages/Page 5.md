
<a name = "Pg4"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>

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


# **Chapter 5** - Deploy an Image Processing Use Case Application with Deep Learning Pipeline
In this chapter, we will run a use case application – an image analytics application that performs object detection/classification from a traffic video. This application includes two components, a Client and a Server. The Client streams video and sends video frames to the Server, whereas the Server takes the video frames and performs image analytics to detect and classify the moving objects. These two components are implemented into microservices encapsulated in Docker containers, where they communicate via RESTful APIs using the python Flask package. The overall video analytics pipeline is shown in Figure <a href = "#fig5.1">5.1</a> below.

You will deploy this image processing application in two Pods in your TCE cluster, perform example video streaming and objection classification, and collect analytics results in the form of category/number of objects. You will use Deployment to create pods, and Service to expose RESTful APIs so Client can communicate with the Server. We have prepared Docker container images of both the Client and Server, and you can use them directly in the cluster deployment.


<center>
<a name = "fig4.1"></a><img src = "../img/imgproc/image-processing.png" align = "center"/></center>
<center><br>

###### Figure 5.1: Image processing pipeline to investigate computation offloading.
</center><br>


### 5.1 Clone our git repository 
From your Master node, run the following command to clone our git repo: 

```bash
$ cd ~
$ git clone https://github.com/MizzouCloudDevOps/tanzu-demo.git
$ cd tanzu-demo
```

### 5.2 Deploy the Server 

#### 5.2.1 Check deployment configurations: 

  ```bash
  $ cd ImageProcessingWebServices/
  $ cat server-deployment.yaml
  ```

  The code: 

  ```yaml
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: imgproc-server
    labels: 
      app: imageProcessing
      tier: server
  spec:
    replicas: 1
    selector:
      matchLabels: 
        app: imageProcessing
        tier: server
    template:
      metadata:
        labels:
          app: imageProcessing
          tier: server
      spec:
        containers:
        - name: imgproc-server
          image: wangso/imgproc-server:V2
          imagePullPolicy: Always
          env:
            - name: server
              value: "Your-LoadBancer-Name"
          ports:
            - containerPort: 5000
        restartPolicy: Always
  ---
  apiVersion: v1
  kind: Service
  metadata:
    name: server-service
  spec:
    type: LoadBalancer
    selector:
      app: imageProcessing
      tier: server
    ports:
    - name: http
      port: 5000
      targetPort: 5000
      protocol: TCP
  ```

  In the code above, the env value for "server" should be the LoadBalancer endpoint after you deploy the service of the Server. However, before deploying the Service you won't have an endpoint. Hence, you will create the server deployment and service first, then come back to update the server value in the yaml file by changing the "Your-LoadBalancer-Name" to your LoadBalancer address followed by :5000, and then update the deployment as described in the next steps.

#### 5.2.2 Deploy the Server 
Create Server Deployment and Service by running the commands below: 

  ```bash
  $ cd ~/tanzu-demo/ImageProcessingWebServices/ # in case you changed to another dir
  $ kubectl apply -f server-deployment.yaml
  ```

  You will see the following: 

  <p align="center"> <img src="../img/imgproc/imgproc-1.png" width="600px"></p>

  Make sure Deployment/Pod are deployed correctly.
  <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> It will take a few minutes for Server to be ready if this is the first time you deploy the Server in the cluster, since the cluster needs to download the Docker image for the Server which is quite large. 
</blockquote>

  ```bash
  $ kubectl get pods
  ```

  <p align="center"> <img src="../img/imgproc/imgproc-2.png" width="600px"></p>

#### 5.2.3 Update AWS LoadBalancer address in both configuration files
Once your Server Service is up and running, you will see the EXTERNAL-IP address of it, which is the AWS Load Balancer endpoint link. 

* First obtain the AWS LoadBalancer endpoint: 

  ```bash
  $ kubectl get svc
  ```

  <p align="center"> <img src="../img/imgproc/imgproc-3.png" width="600px"></p>
  
*  Copy the long External-IP that has the AWS elastic load balancer endpoint, and use its value followed by :5000 to update the Server config file (.yaml file). E.g.,

    <blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color =  red> <b> Warning: </b></font>
    <font color = 'black'> It is important that you append the ":5000" after the ELB end point. 
    </blockquote>

  ```yaml
  ...
  - name: server
    value: a8539......89341.us-east-1.elb.amazonaws.com:5000
  ... 
  ```

* Update the Server Deployment: 

  ```bash
  $ kubectl apply -f server-deployment.yaml
  ```

* Check the status of the Server deployment: 
  
  ```bash
  $ kubectl get pods
  ```

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> It will take a few minutes for the Server Pod to go to "Running" status the first time you run the Pod, since the cluster needs to download the Docker container for Server which is quite large in size.  
</blockquote>

### 5.2.4 Observe Server logs
Once you see the Server Pod is in "Running" status, run the following command to view the logs from the Server Deployment:

  ```bash
  $ kubectl logs -f deployment/imgproc-server
  ```

You will see output similar to the following, which indicates that Server is up and running:

  ```txt
  * Serving Flask app "server" (lazy loading)
  * Environment: production
  WARNING: This is a development server. Do not use it in a production deployment.
  Use a production WSGI server instead.
  * Debug mode: on
  * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
  * Restarting with stat
  * Debugger is active!
  * Debugger PIN: 365-795-907
  ```

Leave this output console running like above, and open up another terminal for the Client Deployment. 

### 5.3 Deploy the Client
From a second terminal (open up another terminal if you do not have it and SSH into the Tanzu VM instance), deploy the Client side of the image processing application. 

#### 5.3.1 Check Client Deployment configurations: 

  ```bash
  $ cd ~/tanzu-demo/ImageProcessingWebServices/
  $ cat client-deployment.yaml
  ```

  The code: 

  ```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: imgproc-client
spec:
    replicas: 1
    selector:
        matchLabels:
            app: imageProcessing
            tier: client
    template:
        metadata:
            labels:
                app: imageProcessing
                tier: client
        spec:          
            containers:
            - name: imgproc-client
              image: wangso/imgproc-client:V2
              imagePullPolicy: Always
              env:
                - name: server
                  value: "Your-LoadBancer-Name"
            restartPolicy: Always
  ```

  In the code above, the env value for "server" should be the LoadBalancer endpoint after you deploy the service of the Server. Repeat what you have done in 5.2.3 by changing the "Your-LoadBalancer-Name" to your LoadBalancer address followed by :5000, and then update the deployment as described in the next steps.

  <blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color =  red> <b> Warning: </b></font>
  <font color = 'black'> It is important that you append the ":5000" after the ELB end point. 
  </blockquote>

#### 5.3.2 Update Server address in the Client configuration
Once your Server Service is up and running, you will see the EXTERNAL-IP address of it, which is the AWS Load Balancer endpoint link. Obtain the AWS LoadBalancer endpoint (skip this step if you have it copied to somewhere in 5.2.3)

  ```bash
  $ kubectl get svc
  ```

  <p align="center"> <img src="../img/imgproc/imgproc-3.png" width="600px"></p>
  
  Copy the long External-IP that has the AWS elastic load balancer endpoint, and use its value followed by :5000 to update the Server config file (.yaml file). E.g.,

  ```yaml
  ...
  - name: server
    value: a8539......89341.us-east-1.elb.amazonaws.com:5000
  ... 
  ```

#### 5.3.3 Deploy the Client 
Create Client Deployment by running the commands below: 

  ```bash
  $ cd ~/tanzu-demo/ImageProcessingWebServices/ # in case you changed to another dir
  $ kubectl apply -f client-deployment.yaml
  ```

  <!-- You will see the following: 
  <p align="center"> <img src="../img/imgproc/imgproc-9.png" width="600px"></p> -->

  <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color = green> <b> Note: </b></font>
<font color = "black"> It will take a few minutes for Client to be ready if this is the first time you deploy the Client in the cluster, since the cluster needs to download the Docker image for the Client which is quite large. </blockquote>

Make sure Deployment/Pod are deployed correctly.

  ```bash
  $ kubectl get pods
  ```

  <p align="center"> <img src="../img/imgproc/imgproc-9.png" width="600px"></p>


### 5.4 Observe Server status
Switch to your terminal running the Server logs, observe Server activity. You will see output messages that indicate your application is running, i.e., Client is sending video frames to the Server and the Server is performing object recognition and counting. Let it run for a while until you see something similar to the following:

```text
* Debugger is active!
* Debugger PIN: 171-809-077
Initializing Application
Output Counter Initialized
Classifying
<class 'cv2.dnn_Net'>
detecting
detecting
detecting
car 186 0.9781967401504517
car 187 0.9560095071792603
car 188 0.9323307871818542
truck 46 0.8982315063476562
car 189 0.8952726125717163
car 190 0.8658465147018433
bus 12 0.7923343777656555
car 191 0.7616730332374573
car 192 0.7584433555603027
...
...
```

### 5.5 Log into either Server or Client pod to see the result data

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
The output data will be in the "../output/server" directory if you login to the Server Pod, and in the "../output/client" directory if you login to the Client pod.
</font></blockquote>

* **Find your Pods**: 
  
  ```bash
  $ kubectl get pods
  ```

  <p align="center"> <img src="../img/imgproc/imgproc-9.png" width="600px"></p>
  Locate the Name of each Pod running in your cluster, with "imgproc-client-****" being your Client Pod, and the "imgproc-server-****" being your Server Pod. Pick one of these names and run the below commands to access into the Pod.  

* **Log into a pod**:

    ```bash
    $ kubectl exec -it Your_Pod_Name -- bash
    ```

    e.g.

    ```bash
    $ kubectl exec -it image-server-6cc56bd56-lbf4z -- bash
    ```

* **Change to the output directory**:

    ```bash
    $ cd ../output/server
    ```

	You will see the output result files:

    ```bash
    $ ls -la
    total 307
    drwxrwxrwx 2 root root 3  Oct 15 14:53 .
    drwxr-xr-x 1 root root 62 Oct 15 14:58 ..
    -rw-r--r-- 1 root root 168477 Oct 15 15:01 boundingBox.txt
    -rw-r--r-- 1 root root 1111 Oct 15 15:01 output.txt
    -rw-r--r-- 1 root root 142998 Oct 15 15:01 result.txt
    ```

* **View output file**: 
  The output.txt will be the object classification results. And the result.txt is the performance data.

    E.g. To show the content of the output.txt file:

    ```bash
    $ head -n 20 output.txt
    {Your results ...}
    ```

    E.g. To show the content of the boundingBox.txt file:

    ```bash
    $ head -n 20 boundingBox.txt
    {Your results ...}
    ```

    In the output.txt, you can see the list of our objects and the number of occurrence of each object in the streamed video. In the boundingBox.txt, you will see the the name and number of the object with detection confidence level, and the bounding box of the object in the video frame with the center of the box, and the size of the box in terms of width and height.

    Since our example video is traffic video, our result will mostly contain object counts for vehicles, such as cars, trucks, etc. With the bounding box information of all the detected objects, these results show the detection
    and tracking of the moving objects in each of the video frame, which is shown belldow in Figure 5.2.

  <p align="center"> <img src="../img/imgproc/imgproc-11.png" width="600px"></p>

###### <center>Figure 5.2: Example of the moving object classification results on the ground surveillance video from the drone.</center></img>

To show the content of the result.txt file:

```bash
$ head -n 20 result.txt
{Your results...}
```

In the result.txt the "frame" is the number of frame in the original streamed video file, and "fps" shows the speed of processing each of the frames in seconds.


### 5.6 Delete your image processing pipeline application resources

Remove the resources that you created for this section.

```bash
$ cd ~/tanzu-demo/ImageProcessingWebServices
$ kubectl delete -f server-deployment.yaml
$ kubectl delete -f client-deployment.yaml
```

Verify that all resources have been removed:

```bash
$ kubectl get deployments
$ kubectl get services
```


### 5.7 Clean up your cluster 
Once you have completed the lab, please make sure you delete the cluster that you created, and then the AWS EC2 instance installed with TCE. 

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> It is very important that you delete your clusters before deleting your EC2 instances, as there will be other AWS resources created during cluster creation, and deleting your EC2 instances only will leave those services running behind!
</blockquote>

* **Delete your workload cluster**: 
  
  ```bash
  $ tanzu cluster delete worker-cluster
  ```

  <p align="center"> <img src="../img/managedCluster-aws/cluster-19.png" width="600px"></p>

* **Delete your management cluster**: 
  
  ```bash
  $ tanzu management-cluster delete my-cluster
  ```
  
  <p align="center"> <img src="../img/managedCluster-aws/cluster-20.png" width="700px"></p>

* **Verify deletion**
  To verify that your clusters are deleted, go to your AWS console, and verify that you do not have extra EC2 instances running other than the original instance that you used to install TCE cli (e.g., in my case the instance with the name "VMware-tce"). 

### 5.8 Clean up your AWS EC2 instance
After you have deleted your clusters, from your AWS console webpage, delete your VMware-tce EC2 instance by selecting your EC2 instance and click "instance state" followed by "Terminate Instance". 