
<a name = "Pg4"></a>



# **Chapter 4** - Example Stateless Application - Deploying PHP Guestbook application with MongoDB

This chapter shows you how to build and deploy a simple, multi-tier web application using Kubernetes and Docker (<i><a href ="https://kubernetes.io/docs/tutorials/stateless-application/guestbook/">https://kubernetes.io/docs/tutorials/stateless-application/guestbook/</a> </font></i>). This example consists of the following components:
* A single-instance MongoDB to store guestbook entries
* Multiple web frontend instances

Steps for this chapter include the following:

* Start up the backend Mongo database.
* Start up the guestbook frontend web portal.
* Expose and view the frontend service.
* Clean up

From where you are in the git repository directory:

```bash
$ cd "your-path-of-repository"/guestbook-app
```

## <a name = "4.1"> </a> 4.1 Create the Mongo Database Deployment 

### 4.1.1 Open “<font color= "blue">mongo-deployment.yaml</font>” and examine the code in the file:

```yaml
# mongo-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mongo
  labels:
    app.kubernetes.io/name: mongo
    app.kubernetes.io/component: backend
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: mongo
      app.kubernetes.io/component: backend
  replicas: 1
  template:
    metadata:
      labels:
        app.kubernetes.io/name: mongo
        app.kubernetes.io/component: backend
    spec:
      containers:
      - name: mongo
        image: mongo:4.2
        args:
          - --bind_ip
          - 0.0.0.0
        resources:
          limits:
            memory: 200Mi
            cpu: 1
          requests:
            memory: 100Mi
            cpu: 100m
        ports:
        - containerPort: 27017
```

</p>

### 4.1.2 Create the database Deployment and interact with it using the kubectl tool

* Create the MongoDB Deployment:

    ```bash
    $ kubectl apply -f mongo-deployment.yaml
    ```

* Query the list of Pods to verify that the MongoDB Pod is running:

    ```bash
    $ kubectl get pods
    ```

* The response should be similar to this:

    ```bash
    NAME                        READY           STATUS          RESTARTS       AGE
    mongo-5cfd459dd4-lrcjb      1/1             Running         0              28s
    ```

* Run the following command to view the logs from the MongoDB Deployment:

    ```bash
    $ kubectl logs -f deployment/mongo
    ```

## 4.2 Create the Mongo Service

The guestbook application needs to communicate to the MongoDB to write its data. You need to apply a Service to proxy the traffic to the MongoDB Pod. A Service defines a policy to access the Pods.

### 4.2.1 Open “<font color= "blue">mongo-service.yaml</font>” and examine the code in the file:


```yaml
# mongo-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: mongo
  labels:
    app.kubernetes.io/name: mongo
    app.kubernetes.io/component: backend
spec:
  ports:
  - port: 27017
    targetPort: 27017
  selector:
    app.kubernetes.io/name: mongo
    app.kubernetes.io/component: backend
```

### 4.2.2 Create the database Service and interact with it using the kubectl tool

* Create the MongoDB Service from the .yaml file

    ```bash
    $ kubectl apply -f mongo-service.yaml
    ```

* Query the list of Services to verify that the MongoDB Service is running:

    ```bash
    $ kubectl get service
    ```

    The response should be similar to this:

    ```bash
    NAME   TYPE         CLUSTER-IP       EXTERNAL-IP         PORT(S)         AGE
    mongo   ClusterIP   10.0.0.151       <none>              27017/TCP       8s
    ```


## 4.3 Create the Guestbook Frontend Deployment
The guestbook application has a web frontend serving the HTTP requests written in PHP. It is configured to connect to the mongo Service to store Guestbook entries.

### 4.3.1 Open “<font color= "blue">frontend-deployment.yaml</font>” and examine the code in the file:

```yaml
# frontend-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend
  labels:
    app.kubernetes.io/name: guestbook
    app.kubernetes.io/component: frontend
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: guestbook
      app.kubernetes.io/component: frontend
  replicas: 1
  template:
    metadata:
      labels:
        app.kubernetes.io/name: guestbook
        app.kubernetes.io/component: frontend
    spec:
      containers:
      - name: guestbook
        image: paulczar/gb-frontend:v5
        resources:
          requests:
            cpu: 300m
            memory: 300Mi
          limits:
            cpu: 1
            memory: 500Mi
        env:
        - name: GET_HOSTS_FROM
          value: dns
        ports:
        - containerPort: 80
```

</p>


### 4.3.2 Create the frontend Deployment and interact with it using the kubectl tool

* Apply the frontend Deployment from the frontend-deployment.yaml file:

    ```bash
    $ kubectl apply -f frontend-deployment.yaml
    ```

* Query the list of Pods to verify that the three frontend replicas are running:

    ```bash
    $ kubectl get pods - lapp.kubernetes.io/name=guestbook -l app.kubernetes.io/component=frontend
    ```

    The response should be similar to this:

    ```bash
    NAME                        READY         STATUS          RESTARTS       AGE
    frontend-3823415956-dsvc5   1/1           Running            0           54s
    ```

## 4.4 Create the frontend Service
The mongo Services you applied is only accessible within the Kubernetes cluster because the default type for a Service is ClusterIP. ClusterIP provides a single IP address for the set of Pods the Service is pointing to. This IP address is accessible only within the cluster.
If you want guests to be able to access your guestbook, you must configure the frontend Service to be externally visible, so a client can request the Service from outside the Kubernetes cluster. However a Kubernetes user you can use kubectl port-forward to access the service even though it uses a ClusterIP.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font> <font color = 'black'>
Some cloud providers, like Google Compute Engine or Google Kubernetes Engine, support external load balancers. If your cloud provider supports load balancers and you want to use it, uncomment type: LoadBalancer.
</font></blockquote>

### 4.4.1 Open “<font color = "blue">frontend-service.yaml</font>” and examine the code in the file:

```yaml
# frontend-service.yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  labels:
    app.kubernetes.io/name: guestbook
    app.kubernetes.io/component: frontend
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: guestbook
    app.kubernetes.io/component: frontend
  ports:
  - name: http
    port: 80
    targetPort: 80
    protocol: TCP
```

### 4.4.2 Create the frontend Service and interact with it using the kubectl tool

* <a name = "4.5"> Apply the frontend Service from the frontend-service.yaml file:

    ```bash
    $ kubectl apply -f frontend-service.yaml
    ```

* Query the list of Services to verify that the frontend Service is running:

    ```bash
    $ kubectl get services
    ```

    The response should be similar to this:
                                                                            
    ```bash
    NAME        TYPE            CLUSTER-IP          EXTERNAL-IP PORT(S)       AGE
    frontend   ClusterIP 10.0.0.112 <none>              80/TCP                6s
    mongo      ClusterIP 10.0.0.151 <none>              6379/TCP              2m
    ```

## </a> 4.5 Exposing the Frontend Service with Ingress

Now we are going to use Ingress rules to expose the frontend service and make it accessible over the public internet.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = 'black'>
Nautilus does not provide public IPs, so we will only be able to access the web app through dynamic DNS services that Nautilus offers.
</font></blockquote>

### 4.5.1 Open “<font color = "blue">frontend-ingress.yaml</font>” and examine the code in the file:

```yaml
# frontend-ingress.yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  annotations:
    kubernetes.io/ingress.class: haproxy
  name: frontend-ingress
spec:
  rules:
  - host: Your-Unique-Host-Name.nrp-nautilus.io
    http:
      paths:
      - backend:
          service:
            name: frontend-service
            port:
              number: 80
        path: /
        pathType: ImplementationSpecific
  tls:
  - hosts:
    - Your-Unique-Host-Name.nrp-nautilus.io
```
 
<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >

<font size = 3 color = red> <b> Warning: </b></font><font color = 'black'>
You need to change the ”rules -> host:” field in the Ingress portion of the manifest file to include your own unique hostname to avoid conflict with other students, e.g. you can use ”Your- Namespace.nrp-nautilus.io”.
<font color = 'black'></blockquote>

### 4.5.2 Create the frontend Ingress and interact with it using the kubectl tool

* Apply the frontend Ingress from the frontend-ingress.yaml file:

    ```bash
    $ kubectl apply -f frontend-ingress.yaml
    ```

* Run the following to make sure your ingress has been applied:

    ```bash
    $ kubectl get ingress
    ```

* Now you should now be able to fetch the Web pages from your browser by opening <i><font color = "blue">https://</font><font color = "red">Your-Unique-Host-Name</font><font color = "blue">.nrp-nautilus.io</font></i> (replace the <font color = "red">“Your-Unique-Host-Name”</font> with your unique host name), as shown below:
<center>
<img src = "../img/guestbook.png" align = "center" width = "800"/>
</center>

* From the home page, you can add messages into the guest book, which will be displayed on the the same page right away.
	
	<center>
	<img src = "../img/guestbook2.png" align = "center" width = "800"/>
	</center>

## 4.6 Verify the stateless nature of your application

### 4.6.1 Delete your application

```bash
$ kubectl delete -f frontend-service.yaml
$ kubectl delete -f frontend-deployment.yaml
$ kubectl delete -f mongo-service.yaml
$ kubectl delete -f mongo-deployment.yaml
$ kubectl delete -f frontend-ingress.yaml
```

### 4.6.2 Check to see if anything is left behind

```bash
$ kubectl get pods
$ kubectl get deployments
$ kubectl get services
$ kubectl get ingresses
```

You should not see any objects running in your own namespace now.

### 4.6.3 Re-create your application

Re-create the entire application by following Section <a href = "#4.1">4.1</a>-<a href = "#4.5">4.5</a>.

### 4.6.4 Verify data storage
Open up the link to the home page of the Guestbook application, and check to see if the guest entries that you have
entered before are still there.

### 4.7 Remove your application and release resources
When you finish experimenting this section, you should clean up the resources that you created for it. <br>

In this section, you have learned how to create two pods for a stateless application, Guestbook web application, using deployment, expose the pods using services, and finally using ingress rules to route the services to the internet.

