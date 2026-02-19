# **Chapter 4 - KubeEdge demo application**
In this chapter, we will try one of the KubeEdge example demo applications that have been published from KubeEdge, which can be accessed at: <a href = "https://github.com/kubeedge/examples">KubeEdge example applications</a>. Since most of the example applications require to have certain edge device to run, in this lab you will try one application, i.e. the “kubeedge-counter-demo” application, in which you can use a Cloud VM instance to mimic an edge device.

## 4.1 Introduction
The counter demo application Counter is a pseudo device that user can run a counter on the web page, similar to a timer that increment 1 per second, but running on an edge device and controlled on the Cloud Core node. In this demo, you will run the counter application without an actual physical devices, but will mimic the edge device using an EC2 VM instance on AWS (thus called Pseudo Counter). The counter runs at edge side, and users control it in web from cloud side. In addition, users also can get counter values from the web page. We use this simple application to show how the KubeEdge cluster works by synchronizing the Cloud Core node with Edge nodes via “mosquitto” message queue, as shown in the below diagram.

<p align="center"> <img src="../img/counter-demo.png" width="600px"></p>

## 4.2 Download the KubeEdge example application
Go to your Cloud Core node terminal, and download the kubeedge-counter-demo application from GitHub repository to your previously downloaded KubeEdge directory:

```bash
$ source /etc/bash.bashrc
$ echo $GOPATH (# to verify you still have the environment variable, it needs to be /usr/go/)
$ git clone https://github.com/wangso/kubeedge-examples $GOPATH/src/github.com/kubeedge/examples
```

## 4.3 Install the demo application
Go to your example application directory on your Cloud Core node, and install the demo application:

```bash
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo
# replace "<your edge node name>" with your edge node name
$ sed -i "s#edge-node#<your edge node name>#" crds/kubeedge-counter-instance.yaml
# for example: sed -i "s#edge-node#edge1#" crds/kubeedge-counter-instance.yaml

$ kubectl create -f crds/kubeedge-counter-model.yaml
$ kubectl create -f crds/kubeedge-counter-instance.yaml
```

You should see that the counter model and counter instance have created:

## 4.4 Run KubeEdge Web App on Cloud node

```bash
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo/web-controller-app
$ make
$ make docker
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo/crds
$ kubectl create -f kubeedge-web-controller-app.yaml
```

## 4.5 Run KubeEdge Counter App on Edge node
From your Edge node (that you defined in the kubeedge-counter-instance.yaml file), do the following:

```bash
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo/counter-mapper
$ make
$ make docker
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo/crds
$ kubectl create -f kubeedge-pi-counter-app.yaml
```

Check if the Pods are up and running:

```bash
$ kubectl get pods
```

You will see that the following two Pods have been started:

<center><img src = "../img/counter-2.png" width = 700></center>


The Counter app will subscribe to the $hw/events/device/counter/twin/update/document topic, and when it receives the expected control command on the topic, it will turn on/off the counter, also it will fresh counter value and publish value to $hw/events/device/counter/twin/update topic, then the latest Counter status will be synchronized between edge and cloud.

## 4.6 Control counter on the counter app web page
Visit the Counter web app page by the web app link.

<p align="center"> <img src="../img/counter-3.png" width="600px"></p>

* Choose ON option, and click Execute, then you can see that the counter starts to count by running the following command at Edge side.

    ```bash
    $ docker ps -a
    $ docker logs -f "counter-container-id"
    ```

<p align="center"> <img src="../img/counter-7.png" width="500px"></p>

* Choose STATUS option, then click Execute to get the counter status, finally counter status and current counter value will display in web.

<p align="center"> <img src="../img/counter-6.png" width="600px"></p>


* You can watch counter status by running the following command at Cloud side.

    ```bash
    $ kubectl get device counter -o yaml -w
    ```

The end of the output will tell you the status of the counter:

<p align="center"> <img src="../img/counter-8.png" width="600px"></p>


* Choose OFF option, and click Execute, the counter will stop working at Edge side.

<p align="center"> <img src="../img/counter-5.png" width="600px"></p>

## 4.7 Clean up application resources
Once you are done with this section, you need to remove the cluster resources from the Cloud and Edge nodes:

```bash
$ cd $GOPATH/src/github.com/kubeedge/examples/kubeedge-counter-demo/crds
$ kubectl delete -f kubeedge-web-controller-app.yaml
$ kubectl delete -f kubeedge-pi-counter-app.yaml
$ kubectl delete -f kubeedge-counter-instance.yaml
$ kubectl delete -f kubeedge-counter-model.yaml
```

Check to make sure nothing is left behind:

```bash
$ kubectl get pods
$ kubectl get deployments
$ kubectl get device
$ kubectl get devicemodel
```