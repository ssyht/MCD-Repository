<a name = "Pg3"></a>

# **Chapter 3** - Basic Kubernetes Objects and Commands

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Containers are stateless. ALL your data <b>WILL BE GONE FOREVER</b> when container restarts, unless you store it in a persistent volume (we will touch this later in the lab).
</blockquote>

## 3.1 Launch a simple pod
In this section, we will create a simple generic pod using a base Linux Docker image, and login into it.
### 3.1.1 Create a pod definition file (.yaml file or manifest file)



<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color = green> <b> Note: </b></font>
<font color = "black">Indentation is important in manifest files, just like in Python. Please pay attention to all the indentation in your
manifest files and do not break them, otherwise your resource will be created correctly. Also, do not use tabs,
always use spaces to align the text. After you copy the code, make sure they all align the same way as in this manual.
</blockquote>

From where you are in the git repository directory,

```bash
$ cd "your-path-of-repository"/basics
```

Open “<font color = "blue">test-pod.yaml</font>” and examine the code in the file:

```yaml
# test-pod.yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
    - name: mypod
    image: centos:centos7
    resources:
     limits:
      memory: 100Mi
      cpu: 100m
     requests:
      memory: 100Mi
      cpu: 100m
    command: ["sh", "-c", "sleep infinity"]
```

</p>

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color =  red> <b> Warning: </b></font><font color ='black'>Nautilus platform requires that you always specify a minimum amount of resources (CPU, memory, etc) in your manifest files. Nautilus will continue to monitor your resources usage as opposed to the amount you requested, and will warn you and even temporarily lock your namespace if you are under-utilizing the resources. So please <b>DO NOT</b> try to increase the limits/requests in the manifest files to large amounts!
</font></blockquote>

### <a name = "3.1.2"></a> 3.1.2 Create a pod and interact with it using kubectl commands

* From the “basics” directory, create a simple pod based on the manifest file:

  ```bash
  $ kubectl apply -f test-pod.yaml
  ```

* Check to see if the pod is there:

  ```bash
  $ kubectl get pods
  ```

* If it is not yet in running state, you can check what is going on with it using:

  ```bash
  $ kubectl get events --sort-by=.metadata.creationTimestamp
  ```

* Events and other useful information about the pod can be seen using describe command:

  ```bash
  $ kubectl describe pod test-pod
  ```

* If the pod is in Running state, let’s log into it

  ```bash
  $ kubectl exec -it test-pod -- /bin/bash
  ```

  You are now inside the (container in the) pod!

* We will want to check the status of the networking. But ifconfig is not available in the image we are using; so
let’s install it

  ```bash
  $ yum install net-tools
  ```

* Now check the networking:

  ```bash
  $ ifconfig -a
  ```

* Exit the Pod (with either Control-D or exit). You should see the same IP displayed with kubectl

  ```bash
  $ kubectl get pod -o wide test-pod
  ```

* We can now destroy the pod

  ```bash
  $ kubectl delete -f test-pod.yaml
  ```

* Check that it is actually gone:

  ```bash
  $ kubectl get pods
  ```

* Now, let’s create it again:

  ```bash
  $ kubectl apply -f test-pod.yaml
  ```

* Does it have the same IP?

  ```bash
  $ kubectl get pod -o wide test-pod
  ```

* Log back into the pod:

  ```bash
  $ kubectl exec -it test-pod -- /bin/bash
  ```

  Install again net-tools, and check the IP of the pod. What does the network look like now?
* Press Ctrl+D to exit from the pod
* Finally, let’s delete explicitly the pod:

  ```bash
  $ kubectl delete pod test-pod
  ```

## 3.2 Launch a deployment
You saw that when a pod was terminated, it was gone. While above we did it by ourselves, the result would have
been the same if a node died or was restarted. However, in a real-world application, in most cases we want to have
a pod re-created if we accidentally delete it or if the pod dies for some reason. In order to gain a higher availability,
the use of Deployments is recommended. With a Deployment, whenever a pod is deleted or died, the Deployment
will automatically create a replacement pod that does the same job.

### 3.2.1 Create a deployment definition file (.yaml file)
From where you are in the git repository directory,

```bash
$ cd "your-path-of-repository"/basics
```

Open “<font color = "blue">test-deployment.yaml</font>” and examine the code in the file:

```yaml
# test-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-dep
    labels:
      k8s-app: test-dep
spec:
    replicas: 1
    selector:
      matchLabels:
        k8s-app: test-dep
  template:
      metadata:
      labels:
        k8s-app: test-dep
      spec:
        containers:
          - name: mypod
          image: centos:centos7
          resources:
            limits:
              memory: 500Mi
              cpu: 500m
            requests:
              memory: 100Mi
              cpu: 50m
          command: ["sh", "-c", "sleep infinity"]
```

</p>

### 3.2.2 Create a deployment and interact with it using the kubectl tool
* From the “basics” directory, create a deployment based on the manifest file:

  ```bash
  $ kubectl apply -f test-deployment.yaml
  ```

* See if you can find it:

  ```bash
  $ kubectl get deployments
  ```

* The Deployment is just a conceptual service, though. See if you can find the associated pod:

  ```bash
  $ kubectl get pods
  ```

* Once you have found its name, let’s log into it (replace the name of the pod with your own pod IDs))

  ```bash
  $ kubectl get pod -o wide pod_ID
  $ kubectl exec -it pod_ID -- /bin/bash 
  ```
  You are now inside the (container in the) pod! Try various commands as before(e.g. install net-tools and check your network configuration).

* Press Ctrl+D to exit the pod when you are done

* Let’s now delete the pod!

  ```bash
  $ kubectl delete pod pod_ID
  ```

* Is it really gone?

  ```bash
  $ kubectl get pods
  ```

* What happened to the deployment?

  ```bash
  $ kubectl get deployments
  ```

* Get into the new pod

  ```bash
  $ kubectl get pod -o wide pod_ID
  $ kubectl exec -it pod_ID -- /bin/bash
  ```

  Was anything preserved?

* Let’s now delete the deployment:

  ```bash
  $ kubectl delete -f test-deployment.yaml
  ```

* Verify everything is gone:

  ```bash
  $ kubectl get deployments
  $ kubectl get pods
  ```

## 3.3 Load Balancing and Service
Orchestration is often used to spread the load over multiple nodes. In this section, we will launch multiple Web servers. To make distinguishing the two servers easier, we will force the node name into their homepages. Using
stock images, we achieve this by using an initial container.

### 3.3.1 Create a Deployment with multiple HTTP servers
From where you are in the git repository directory,

```bash
$ cd "your-path-of-repository"/basics
```

Open “<font color = "blue">test-http.yaml</font>” and examine the code in the file:


```yaml
# test-http.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-http
  labels:
    k8s-app: test-http
spec:
  replicas: 2
  selector:
    matchLabels:
      k8s-app: test-http
  template:
    metadata:
      labels:
        k8s-app: test-http
    spec:
      initContainers:
      - name: myinit
        image: busybox
        command: ["sh", "-c", "echo '<html><body><h1>I am ' `hostname` '</h1></body></html$
        volumeMounts:
        - name: dataroot
          mountPath: /usr/local/apache2/htdocs
      containers:
      - name: mypod
        image: httpd:alpine
        resources:
           limits:
             memory: 200Mi
             cpu: 1
           requests:
             memory: 50Mi
             cpu: 50m
        volumeMounts:
        - name: dataroot
          mountPath: /usr/local/apache2/htdocs
      volumes:
      - name: dataroot
        emptyDir: {}
```

</p>

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
  <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
Feel free to change the number of replicas (within reason) and the text it is shown in home page of each server, if so desired.</font></blockquote>

###  3.3.2 Create the Deployment and interact with the servers using the kubectl tool

* Launch the deployment

  ```bash
  $ kubectl apply -f test-http.yaml
  ```

* Check the pods you have, alongside the IPs they were assigned to:

  ```bash
  $ kubectl get pods -o wide
  ```

* Re-create test-pod (if you have deleted it in Section <a href = "3.1.2">3.1.2</a>) and log into it

  ```bash
  $ kubectl apply -f test-pod.yaml
  $ kubectl exec -it test-pod -- /bin/sh
  ```

* Now try to pull the home pages from the two Web servers; use the IPs you obtained above for each of the pod:

  ```bash
  $ curl http://IP_of_Pod1
  $ curl http://IP_of_Pod2
  ```

  You should get a different answer from the two pods.

### 3.3.3 Load Balancing with Service

Having to manually switch between the two Pods is obviously tedious. What we really want is to have a single
logical address that will automatically load-balance between them.
From where you are in the git repository directory,

```bash
$ cd "your-path-of-repository"/basics
```

Open “<font color = "blue">test-service.yaml</font>” and examine the code in the file:


```yaml
# test-service.yaml
apiVersion: v1
kind: Service
metadata:
  labels:
    k8s-app: test-svc
  name: test-svc
spec:
  ports:
  - port: 80
    protocol: TCP
    targetPort: 80
  selector:
    k8s-app: test-http
  type: ClusterIP
```

</p>

### 3.3.4 Create the Service and interact with it using the kubectl tool

* Launch the service

  ```bash
  $ kubectl apply -f test-service.yaml
  ```

* Look up your service, and write down the IP it is reporting under:

  ```bash
  $ kubectl get services
  ```

* Log into the test-pod you re-created in the previous section (create a new one if you have deleted it)

  ```bash
  $ kubectl exec -it test-pod -- /bin/sh
  ```

* Now from the test-pod command line, try to pull the home page from the service IP:

  ```bash
  $ curl http://IP_of_Service
  ```

  Try it a few times… Which Web server is serving you?

  <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
  <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
  You can also use the local DNS name for this (from test-pod).</font></blockquote>

  ```bash
  $ curl http://test-svc.<YOUR-NameSpace>.svc.cluster.local
  ```

  For example (in my case) :

  ```bash
  $ curl http://test-svc.mizzou-nautilus-user-1.svc.cluster.local
  ```

### 3.4 Exposing Public Services with Ingress
Sometimes you have the opposite problem; you want to export resources of a single node to the public internet. The
above Web services only serve traffic on the private IP network (LAN). If you try curl from your laptops, you will
never reach those Pods!

From where you are in the git repository directory:

```bash
$ cd "your-path-of-repository"/basics
```

Open “<font color = "blue">test-ingress.yaml</font>” and examine the code in the file:

```yaml
# test-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: haproxy
  name: test-ingress
spec:
  rules:
  - host: Your-Unique-Host-Name.nrp-nautilus.io
    http:
      paths:
      - backend:
          service:
            name: test-svc
            port:
              number: 80
        path: /
        pathType: ImplementationSpecific
  tls:
  - hosts:
    - Your-Unique-Host-Name.nrp-nautilus.io
```



<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color =  red> <b> Warning: </b></font><font color = 'black'>
You need to change the “rules -> host:” field in the manifest file to include your own unique hostname to avoid conflict with other students, e.g. you can use “<font color = "red">Your-Namespace</font><font color = "blue">.nrp-nautilus.io</font>”. In my case, it would be “<font color = "red">mizzou-nautilus-user-1</font><font color = "blue">.nrp-nautilus.io</font>”. </font></blockquote>

## 3.4.1 Create the Ingress and interact with it using the kubectl tool

* Launch the ingress service

  ```bash
  $ kubectl apply -f test-ingress.yaml
  ```

  You should now be able to fetch the Web pages from your browser by opening
  “<i><font color = "blue">https://</font></font><font color = "red">Your-Unique-Name</font><font color = "blue">.nrp-nautilus.io</font></i>”.

  <blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
  Nautilus does not provide public IPs to access your services, so the only way to access you web pages is through the host name defined in the .yaml file.</font> </blockquote>

* You can now delete the deployment:

  ```bash
  $ kubectl delete -f test-ingress.yaml
  ```

## 3.5 Clean up your resources

When you are done with the above experimenting, you should clean up any resources that you created for this
section using the “kubectl delete” commands that we have learned from above.

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
  <font size = 3 color =  red> <b> Warning: </b></font><font color = 'black'><b>DO NOT </b> leave any resources behind as you will forget about them and your namespace could get suspended!</font></blockquote>
