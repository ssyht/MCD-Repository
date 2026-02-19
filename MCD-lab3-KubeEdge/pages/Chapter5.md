# **Chapter 5 - Use Case application on Bioinformatics**
In this chapter, you will run our example application – a Volunteer Edge Computing with Trusted Bioinformatics application. You will use the AWS EC2 instances that you have created in the KubeEdge setup steps, run the application on a specified node, and see how the application helps you to run Bioinformatics workflows within the KubeEdge cluster. KubeEdge assumes you to have edge computing nodes to run your computation on the edge. But for the simplicity of the lab purpose, you will use the edge nodes in your AWS account to mimic edge nodes. In a real-world scenario, you can create the Edge Core nodes on any edge computing resources located on your side, register your Edge Core nodes to the Cloud Core node, and run your workflow in the KubeEdge cluster.

## 5.1 Application Background
Our Volunteer Edge Computing application leverages a cloud resource broker named OnTimeURB (Web Link: <a href ="www.ontimeurb.net">OnTimeURB</a>), which stands for On Time Universal Resource Broker. OnTimeURB framework is created for configuring cloud infrastructure for scientific/Bioinformatics workflows. It enables researchers better identifying and utilizing compute resources available in local servers as well as resources available on public cloud platforms. It enables researchers flexibility in creating hybrid cyber infrastructure for their applications requirements, thus reducing the
computing time for their workflow execution.

OnTimeURB is designed for a large spectrum of researchers. It has multiple advantages:

* It is ideal for researchers from small-scale lab, which do not have enough in-house computing resources but
wish to use public or community cloud resources optionally.
* Large-scale cyber infrastructure engineers can leverage multiple clouds simultaneously to create large clusters
of machine for analyzing big data ( 100Gbs).
* Optimal resource allocations/recommendations depending on user requirements of performance, agility, cost
and security (PACS).
* It is compatible with workflows created from Pegasus workflow management system.

OnTimeURB integrates multiple components to identify and submitting large workflow on cloud computing infrasturcture.
The most significant ones include the Pegasus Workflow Management System (Web Link: <a href = "www.pegasus.isi.edu">Pegasus</a>), HTCondor high throughput workload manager (Web Link: <a href = "www.research.cs.wisc.edu/htcondor/index.html">HTCondor</a>), and Pyglidein, a python server-client pair for submitting HTCondor glidein jobs on remote batch systems (Web Link: <a href = "www.github.com/WIPACrepo/pyglidein">pyglidein</a>). The diagram below shows how the entire system works: pyglidein is used to run glideins on remote sites, adjusting for pool demand automatically. It consists of a server running on the central HTCondor submit machine and a number of clients on remote
submit machines. The client will submit glideins which connect back to the central HTCondor machine and advertise slots for jobs to run in. Jobs will then run as normal.

<center><img src = "../img/Pyglidein.png" width = 600></center>


In this lab exercise, we will utilize a part of the OnTimeURB framework, and show how we could leverage the
KubeEdge system to submit Bioinformatics job to the desired worker node.

## 5.2 PGen Bioinformatics workflow
In this section, your will submit and run a Bioinformatics workflow, PGEN workflow, within the KubeEdge cluster. PGen workflow (Web Link:<a href = "https://github.com/wangso/OnTimeURB/tree/master/Docker_containers/Bioinformatics_Workflows/PGen"> PGen Bioinformatics Workflow </a>) is used to efficiently facilitate large-scale next generation sequencing (NGS) data analysis to identify genomic variations. The workflow allows users to identify single nucleotide polymorphisms (SNPs) and insertion-deletions (Indels), perform SNP annotation and conduct copy number variation (CNV) analyses on multiple resequencing datasets. PGen workflow is developed using many widely accepted open-source NGS tools for alignment of reads, variants calling, variants filtration, VCF merging and others. The workflow starts by aligning either paired-end or single-end FASTQ reads against the organisms reference genome using BWA. Picard Tools is also used at this step to locate duplicate molecules and assign all reads into groups with the default parameters. After alignment, SNPs and Indels are called using the Haplotype Caller algorithm from Genome Analysis Toolkit (GATK). Filtering criteria are defined in INFO filed in vcf file, where QD stands for quality by depth, FS is Fisher strand values and MQ is mapping quality of variants. Detected variants were then filtered using criteria QD < 26.0 || FS > 60.0 || MQ < 40.0 for SNPs and DQ < 26.0 || FS > 200.0 || MQ < 40.0 for indels. Custom criteria can also be applied by the user. Outputs are generated as BAM and VCF standard formats. In the filtering step, only the SNPs and Indels are considered; however other types of variants can extracted from the generated unfiltered files.

We have pre-built the Docker container image for the PGen workflow, which can be accessed at <a href = "https://hub.docker.com/repository/docker/mizzouceri/fastqc_wf">fastqc_wf</a> and downloaded using the below command:

```bash
$ docker pull mizzouceri/fastqc_wf
```

In this lab, we will configure KubeEdge Pod to automatically download this Docker image to the specified Edge core node that we will run the PGen workflow on. The downloading process will take several minutes when its the first time the Pod runs the PGen workflow. After the first running, the Docker image will be cached on the same node, and thus it will take much shorter time to initialize a pod to run the same container.

## 5.3 Deploy the application in your KubeEge cluster

You will need to use the Kubernetes manifest file that we have prepared for this lab to submit and run the PGen Bioinformatic workflow. The manifest file defines a Kubernetes Deployment that deploys the PGen container to run in a Pod on a specific Node in your KubeEdge cluster.

### 5.3.1 Examine the manifest file
From your Cloud core node terminal, run the following commands to examine the manifest file that defines your Kubernetes deployment configuration.

```bash
$ cd /root/KubeEdge-demo/
$ cat fastqc-deployment.yaml
```
Output:

```yaml
# fastqc-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
    name: fastqc
    labels:
        app: fastqc
        tier: server
spec:
    replicas: 1
    selector:
        matchLabels:
            app: fastqc
            tier: server
    template:
        metadata:
            labels:
                app: fastqc
                tier: server
        spec:
            nodeSelector:
                kubernetes.io/hostname: Name-of-Your-Node
            containers:
                - name: fastqc
                image: mizzouceri/fastqc_wf:V1
                securityContext:
                    allowPrivilegeEscalation: true
                command: ["/bin/bash", "-c"]
                args: ["service ssh start; . ~/condor-8.8.9/condor.sh; ~/condor-8.8.9/condor_master; .
                ~/pegasus-source/script1.sh; sleep 1000"]

                imagePullPolicy: Always
                ports:
                    - containerPort: 22
                    hostPort: 20
                volumeMounts:
                    - name: output
                    mountPath: ~/output
        restartPolicy: Always
        volumes:
            - name: output
            hostPath:
                path: /output
```

In the above configuration, you define to run a Deployment with one Pod running the Docker container, which will be created from the image <span style="color:blue"> "mizzouceri/fastqc_wf:V1" </span> hosted in DockerHub. The image will be first downloaded when you first run it on the node and then saved for later runs. You define where to run the pod by specifying the <span style="color:blue"> "nodeSelector" </span> to use the the node with the defined name.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete" >
    <font size = 3 color = green> <b> Note: </b></font><font color = "black">
You will need to replace the <span style="color:blue">“Name\_of\_your\_Node”</span> with the actual name of the node you want to run your workflow.</blockquote></font>

The name of the nodes can be retrieved by running the following command:

```bash
$ kubectl get nodes -a
```

The string in the <span style="color:blue"> “NAME” </span> column will be the name to use in the manifest file. For example, I can use

```yaml
nodeSelector:
  kubernetes.io/hostname: edge1
```

### 5.3.2 Create deployments for example workflow
Once you are done modifiying the manifest file, from your Cloud core node terminal, run the following commands:

```bash
$ cd /root/KubeEdge-demo/
$ kubectl apply -f fastqc_deployment.yaml
```

Once you see that the Deployment has been created, your Pod has been created and submitted to the node you specified in the manifest file.

 You can also check the status of your deployment:

```bash
$ kubectl get deployments
```

 You can also check your Pod:

```bash
$ kubectl get pods
```

<center><img src = "../img/deployment.png" width = 600></center>

At the beginning, you will see that the status of your Pod is “Container Creating”, meaning that your cluster is deploying the Pod by first downloading the Docker image and then creating Docker container from it.

At the same time, you can check the details of your Pod (replace the <span style="color:blue">"name\_of\_your\_pod"</span>  with the name of your
Pod).:

```bash
$ kubectl describe pod "name_of_your_pod"
```

<center><img src = "../img/fastqc-2.png" width = 700></center>

After a few minutes (this takes a while since the Docker image is really large, > 6GB), you will see that your Pod is up and running.

### 5.3.3 Check the status and output of the workflow
One you see that the status of the Pod has changed to “Running”, then the Pod is running on your specified node, and the use case workflow has started running.

Go to your edge node on which you have assigned your Pod and workflow, and check the status of the workflow:

```bash
$ sudo su
$ docker ps -a
```

Copy your Container ID, and then:

```bash
$ docker logs Your_Container_ID
```

You will see that the workflow has been created and submitted through Pegasus workflow manager, similar to the screenshot below:

<center><img src = "../img/fastqc-3.png" width = 800></center>

The workflow will take a few minutes to finish. During this running time, you can keep checking the progress of the workflow by using a simple script file that we have prepared.

```bash
$ cd ~/KubeEdge-demo
$ bash ./checkStatus.sh Your_Container_ID
```

You will see the output similar to this:

<center><img src = "../img/workflow-8.png" width = 800></center>

When the workflow has completed, you will see the output that has a summary of the running time in it:

<center><img src = "../img/workflow-10.png" width = 800></center>

You can also see the details of the workflow from the mapped local volume on the Edge node by going to “/output/Your_Job_Id” directory.

### 5.3.4 Performance comparison
In this lab, we asked you to create two Edge Core nodes with different computing power. The larger machine has 2 CPUs, 8 GB of memory, while the smaller machine has 1 CPU and 1 GB of memory. In this simple use case application, you can run the workflow on both Edge nodes, and see if the workflow will be run at different speed.

Remove your previous deployment by running the following command on your Cloud Core node:

```bash
$ cd ~/KubeEdge-demo
$ kubectl delete -f fastqc-deployment.yaml
```

Repeat the previous section (Section 5.3.1) by changing the <span style="color:blue"> “nodeSelector:” </span> field with the host name of your second Edge Core node. That is, if you used “edge1” before, now change it to “edge2”, and vice versa.

Then create a new Deployment:

```bash
$ kubectl apply -f fastqc-deployment.yaml
```

Repeat the previous section to monitor the progress of the workflow, and at the end check the Workflow wall time.
In the previous section, I have used the large Edge Core node first, and got a running time of the 2 mins and 42 secs.
Below I show the result of running the workflow on the small machine (T2.micro type EC2 instance):

<center><img src = "../img/workflow-11.png" width = 800></center>

Can you tell if there is any difference in processing time?

