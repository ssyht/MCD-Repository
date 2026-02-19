<a name = "Pg5"></a>

<script>
    function copyEvent(id)
    {
        var str = document.getElementById(id);
        window.getSelection().selectAllChildren(str);
        document.execCommand("Copy")
    }
</script>


# **Chapter 5** - Example Stateful Application with Deep Learning Pipeline 

In this chapter, we will run an example stateful application – an image analytics application that performs the object detection/classification and motion tracking from a video. This application includes two components, the Client and the Server. The Client streams video and sends video frames to the Server, whereas the Server takes the video frames and performs image analytics to detect and classify the moving objects. These two components are implemented
into microservices encapsulated in Docker containers, where they communicate via RESTful APIs using the python Flask package. The overall video analytics pipeline is shown in Figure <a href = "#fig5.1">5.1</a> below.
<br>
In this lab, we will deploy this image processing application into two pods on Nautilus Kubernetes cluster, perform example video streaming and objection classification, and collect analytics results in the form of category/number
of objects. You will use Deployment to create pods, and Service/Ingress to expose RESTful APIs so Client can communicate with the Server, and finally use Persistent Volumes to store the result data. We have prepared Docker


<center>
<a name = "fig5.1"></a><img src = "../img/image-processing.png" align = "center"/></center>
<center><br>

###### Figure 5.1: Image processing pipeline to investigate computation offloading.
</center><br>

container images of both the Client and Server, and you can use them directly in the cluster deployment.
### 5.1 Prepare a Persistent Volume
For this section of the lab, you will need to create a Persistent Volume for your own namespace, so you can use the
Volume to store your data permanently until you manually delete the data or the Persistent Volume.
From where you are in the git repository directory:

```bash
$ cd "your-path-of-repository"/pvc
```

### 5.1.1 Open “<font color = "blue">pvc.yaml</font>” and examine the code in the file:

```yaml
# pvc.yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: Your-Unique-Volume-Name
spec:
  storageClassName: rook-cephfs-east
  accessModes:
  - ReadWriteMany
  resources:
    requests:
      storage: 200Mi
```
</p>

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
You need to change the name of PVC (“<font color = "red">Your-Unique-Volume-Name</font>”) to something unique to you. The name needs to contain lower case letters. Once you change the PVC name here, you will also need to update the name in your Server and Client manifest files to match to the name you use here.</font>
</blockquote>

### 5.1.2 Create a Persistent Volume for your Namespace

```bash
$ kubectl apply -f pvc.yaml
```

* Check the status of the Persistent Volume

```bash
$ kubectl get pvc
```

You should see the ”STATUS” as ”Bound”, which means your requested Persistent Volume is ready to use to persist your data.

```bash
NAME    STATUS  VOLUME           CAPACITY    ACCESS  MODES   STORAGECLASS AGE
volume  Bound   pvc-6a054b00-... 200Mi       RWX     rook-cephfs-east     1d
```

## 5.2 Create the Server Node to Accept Streamed Video Frames

Now we are going to start the Server node of the application to listen to streamed video frames from any Client nodes. 
From where you are in the git repository directory:

```bash
$ cd "your-path-of-repository"/ImageProcessingWebServices
```

### 5.2.1 Create the Server Service with Attached Ingress Policy

In this part, we show you how we can just use one yaml file to configure the Deployment, Service and Ingress altogether for our application. By doing this, you do not need to create separate configuration files, and create the
resources separately. The idea of this is to use “− − −” to include and separate different documents in the same yaml file. In our below yaml file, we have three documents, each defining a resource (i.e. Deployment, Service and
Ingress) in our Kubernetes cluster.

### <div id = "5.2.2">5.2.2 Open “<font color = "blue">server-deployment.yaml</font>” and examine the code in the file:</div>

```yaml
# server-deployment.yaml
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
        image: wangso/imgproc-server:V1
        imagePullPolicy: Always
        env:
          - name: server
            value: Your-Unique-Host-Name.nrp-nautilus.io
        resources:
          limits:
            memory: 2000Mi
            cpu: 2
          requests:
            memory: 1000Mi
            cpu: 1
        ports:
          - containerPort: 5000
        volumeMounts:
        - mountPath: /ImageProcessingWebServices/output/server
          name: myvolume
      volumes:
      - name: myvolume
        persistentVolumeClaim:
          claimName: Your-Unique-Volume-Name
      restartPolicy: Always
---
apiVersion: v1
kind: Service
metadata:
  name: server-service
spec:
  type: ClusterIP
  selector:
    app: imageProcessing
    tier: server
  ports:
  - name: http
    port: 5000
    targetPort: 5000
    protocol: TCP
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: haproxy
  name: server-ingress
spec:
  rules:
  - host: Your-Unique-Host-Name.nrp-nautilus.io
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: server-service
            port:
              number: 5000
```

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font> <font color = 'black'>
You need to update the “claimName: <font color = "red">Your-Unique-Volume-Name</font>” field in the image-processing Deployment
of the manifest file above to match your PVC claimName defined in your pvc.yaml.
</font></blockquote>

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
You need to change the “env-> value:” field in the deployment and the “rules -> host:” field in the Ingress portion of the manifest file to include your own unique hostname to avoid conflict with other students. Replace the “<font color = "red">Your-Unique-Host-Name</font>” with your own unique host name, e.g. you can use your unique namespace.
</font></blockquote>

### 5.2.3 Create Server Deployment

* Create the Server node from the yaml file:

    ```bash
    $ kubectl apply -f server-deployment.yaml
    ```

* You should expect to see the following output:

    ```
    deployment.apps/imgproc-server created
    service/server-service created
    ingress.extensions/server-ingress created
    ```

* Query the list of Pods to verify that the Server Pod is running:

    ```bash
    $ kubectl get pods
    ```

* The response should be similar to this right after you create the deployment:

    ```bash
    NAME                            READY STATUS            RESTARTS     AGE
    imgproc-server-56b6cdf898-x7hhm 0/1   ContainerCreating 0            77s
    ```

    It will take several minutes for the pod to download the Docker image, then you will see that the pod is running:

    ```bash
    NAME                                READY   STATUS           RESTARTS     AGE
    imgproc-server-56b6cdf898-x7hhm     1/1     Running           0           2m5s
    ```

* Check the deployment

    ```bash
    $ kubectl get deployments
    ```

    You will see the output:

    ```bash
    NAME             READY       UP-TO-DATE      AVAILABLE               AGE
    image-processing 1/1         1               1                       3m54s
    ```

* Run the following command to view the logs from the Server Deployment:

    ```bash
    $ kubectl logs -f deployment/imgproc-server
    ```

    You will see output similar to the following, which indicates that Server is up and running:

    ```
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

### 5.2.4 Update the Server Address on the Server

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
This step is critical! If you do not update the Server address, you won’t be able to communicate between your
Server and Client machines, and the video streaming and analytics pipeline will <b>NOT</b> work!
</font></blockquote>

* To double check your Server address:

    ```bash
    $ kubectl get ingress
    ```

    You should see the output like this:

    ```bash
    NAME           CLASS  HOSTS             ADDRESS                     PORTS AGE
    server-ingress <none> mizzou-nautillus-user-1.nrp-nautilus.io 80    1h
    ```

    And the HOSTS field is what your Server’s address should be at.<br>

* From your local computer, keep the Server terminal up, open up another terminal, and run the following command (Replace both of the “Your_Server_Ingress_Address” with the Ingress HOST name you specified in
previous section (<a href = "#5.2.2">Section 5.2.2</a>)) (keep the double quotes in the -d argument):

    ```bash
    $ curl -X POST -H 'Content-Type: application/json'https://Your_Server_Ingress_Address/setNextServer 
    -d '{"server":"Your_Server_Ingress_Address"}'
    ```
* After running the command, you will see a confirmation message like shown below. Leave this terminal running and proceed to the next section in a new terminal.

    [<img src = "../img/curl.png"/>](curl.png)


## 5.3 Create the Client Node to Stream Video to the Server

The Client side will be used to send video streams to the Server for image processing and object recognition/counting.
For the Client, since we are not exposing its address, we will just need a deployment document in the manifest file.

### 5.3.1 Open "<font color = "blue">client-deployment.yaml</font>” and examine the code in the file:

```yaml
# client-deployment.yaml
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
              image: wangso/imgproc-client:V1
              imagePullPolicy: Always
              env:
                - name: server
                  value: Your-Unique-Host-Name.nrp-nautilus.io
              resources:
                limits:
                  memory: 2000Mi
                  cpu: 2
                requests:
                  memory: 1000Mi
                  cpu: 1
              volumeMounts:
              - mountPath: /ImageProcessingWebServices/output/client
                name: myvolume
            volumes:
            - name: myvolume
              persistentVolumeClaim:
                claimName: Your-Unique-Volume-Name
            restartPolicy: Always
```

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
You will need to update the “<font color = "red">Your-Unique-Host-Name</font>” field in the manifest file to match the Ingress host
name of your Server (see Section 5.2.2). If it does not match to your Server address, your Client will not be
able to connect to your Server!
</blockquote>
<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
If you modified the Persistent Volume in the pvc.yaml file, you will need to update the “<font color = "red">Your-Unique-Volume-Name</font>” field and change it to your unique volume name in the manifest file above to match your PVC claim-Name.
</blockquote>

### 5.3.2 Create Client Deployment


* Create the Client Deployment

    ```bash
    $ kubectl apply -f client-deployment.yaml
    ```

    You will see that deployment has been created:
    deployment.apps/imgproc-client created

* Query the list of Pods to verify that the Client is running:

    ```bash
    $ kubectl get pods
    ```

    The response should be similar to this:

    ```
    NAME                                READY   STATUS      RESTARTS        AGE
    image-processing-56b6cdf898-x7hhm   1/1     Running     0               45m
    imgproc-client-5fd5d87556-5xr45     1/1     Running     0               59s
    ```

* On your Server terminal, you will see output messages that indicate your application is running – Client is sending video frames to the Server and the Server is performing object recognition and counting. Let it run for a while until you see something similar to the following:

    ```
    * Debugger is active!
    * Debugger PIN: 171-809-077
    Initializing Application
    Output Counter Initialized
    bounding box file reset
    54.91.45.118 - - [15/Oct/2021 14:48:01] ”POST /init HTTP/1.1” 200 -
    Classifying
    <type ’cv2.dnn_Net’>
    detecting
    detecting
    detecting
    (’Object detected: car’, ’# 1’, ’Confidence: 0.984030544758’)
    Object bounding box: center at (306 189), width: 18; height 12.
    (’Object detected: car’, ’# 2’, ’Confidence: 0.966504633427’)
    Object bounding box: center at (207 314), width: 66; height 54.
    (’Object detected: car’, ’# 3’, ’Confidence: 0.962379395962’)
    Object bounding box: center at (410 211), width: 28; height 25.
    (’Object detected: car’, ’# 4’, ’Confidence: 0.928536713123’)
    Object bounding box: center at (288 208), width: 22; height 21.
    ```

### 5.4 Log into either Server or Client pod to see the output result data

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
The output data will be in the ../output/server directory if you login to the Server Pod, and in the ../output/client directory if you login to the Client pod.
</font></blockquote>

* Log into your pod:

    ```bash
    $ kubectl exec -it Your_Pod_Name -- bash
    ```

    e.g.

    ```bash
    $ kubectl exec -it image-processing-56b6cdf898-x7hhm -- bash
    ```

* Then go to the output directory:

    ```bash
    $ cd ../output/server
    ```

* You will see the output result files:

    ```bash
    $ ls -la
    total 307
    drwxrwxrwx 2 root root 3 Oct 15 14:53 .
    drwxr-xr-x 1 root root 62 Oct 15 14:58 ..
    -rw-r--r-- 1 root root 168477 Oct 15 15:01 boundingBox.txt
    -rw-r--r-- 1 root root 1111 Oct 15 15:01 output.txt
    -rw-r--r-- 1 root root 142998 Oct 15 15:01 result.txt
    ```

* The output.txt will be the object classification results. And the result.txt is the performance data.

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

    In the output.txt, you can see the list of our objects and the number of occurrence of each object in the streamed video. In the boundingBox.txt, you will see the the name and number of the object with detection confidence
    level, and the bounding box of the object in the video frame with the center of the box, and the size of the box in terms of width and height.

    Since our example video is traffic monitor, our result will mostly contain object counts for vehicles, such as cars, trucks, etc. With the bounding box information of all the detected objects, these results show the detection
    and tracking of the moving objects in each of the video frame, which is shown belldow in Figure 5.2.

<center><img src = "../img/processed_frame_example.png" width = 600/></center>

###### <center>Figure 5.2: Example of the moving object classification results on the ground surveillance video from the drone.</center></img>

To show the content of the result.txt file:

```bash
$ head -n 20 result.txt
{Your results...}
```

In the result.txt the "frame" is the number of frame in the original streamed video file, and "fps" shows the speed of processing each of the frames in seconds.
		
<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
In the yaml file, you might have noticed that we used Persistent Volume we have claimed (by using PersistentVolumeClaim) and mounted on both the Server and Client. This means that the output data are persisted on the mounted volume and will be accessible permanently unless you delete them purposely. In this case, even if your pod dies/restarts for some reason, or you have deleted our deployment, the data will not get lost, and you will still be available to access them.
</font></blockquote>

### 5.5 Delete your image processing pipeline application resources

Remove the resources that you created for this section.

```bash
# delete your Image processing pods
$ cd "your-path-of-repository"/ImageProcessingWebServices
$ kubectl delete -f server-deployment.yaml
$ kubectl delete -f client-deployment.yaml
# check your resources
$ kubectl get deployments
$ kubectl get services
$ kubectl get ingress
```

### 5.6 Access your PVC volume data

Now you are done with your image processing pipeline, and you have deleted your running application. What about the data files that you saved in your PVC volume? Can you still access the data? Let’s try!

#### 5.6.1 Defining a test Pod to access your data saved in the PVC

```bash
$ cd "your-path-of-repository"/ImageProcessingWebServices
$ cat pvc-access.yaml
```

Output:

```yaml
# pvc-access.yaml
apiVersion: v1
kind: Pod
metadata:
  name: pvc-access-pod
spec:
  containers:
  - name: pvc-access-pod
    image: ubuntu:20.04
    command: ["/bin/bash", "-c"]
    args: ["mkdir /data; sleep 1000"]
    imagePullPolicy: Always
    resources:
        limits:
          memory: 200Mi
          cpu: 2
        requests:
          memory: 100Mi
          cpu: 1
    volumeMounts:
    - mountPath: /data
      name: myvolume
  volumes:
  - name: myvolume
    persistentVolumeClaim:
      claimName: Your-Unique-Volume-Name
  restartPolicy: Always
```

#### 5.6.2 Create the test Pod and check data files
You use the above manifest file to map the PVC volume to the Pod that we will create using Ubuntu as a base image. 
And then you will take a look at the volume and see if the data are still there.

* Create test Pod

    ```bash
    $ cd "your-path-of-repository"/ImageProcessingWebServices
    $ kubectl apply -f pvc-access.yaml
    $ kubectl get pods
    ```

* Once you see that the pvc-access pod is up and running like this:

    ```bash
    pvc-access-pod 1/1 Running 0 8m27s
    ```

    Run below command to login to the Pod:

    ```bash
    $ kubectl exec -it pvc-access-pod -- bash
    ```

* And then look at the mounted PVC volume in the Pod:

    ```bash
    $ cd /data
    $ ls
    ```

* You will see that the result files from your earlier image processing pipeline are saved in that volume, and you are still able to check your results!

    ```bash
    root@pvc-access-pod:/data$ ls -la
    total 307
    drwxrwxrwx 2 root root 3 Oct 15 14:53 .
    drwxr-xr-x 1 root root 62 Oct 15 14:58 ..
    -rw-r--r-- 1 root root 168477 Oct 15 15:01 boundingBox.txt
    -rw-r--r-- 1 root root 1111 Oct 15 15:01 output.txt
    -rw-r--r-- 1 root root 142998 Oct 15 15:01 result.txt
    ```

* Check your data files:

    ```bash
    $ head -n 20 output.txt
    $ head -n 20 result.txt
    $ head -n 20 boundingBox.txt
    ```

    You will see that all of your previously obtained results are preserved in these files and kept in the PVC volume!

### 5.7 Delete your Pod and PVC
Now we are done checking your PVC and data files, please delete the resources and complete the lab.

```bash
# delete your test Pod:
$ cd "your-path-of-repository"/ImageProcessingWebServices
$ kubectl delete -f pvc-access.yaml
# delete your PVC claim:
$ cd "your-path-of-repository"/pvc
$ kubectl delete -f pvc.yaml
# check your Pod and PVC, making sure they are all deleted:
$ kubectl get pods
$ kubectl get pvc
```