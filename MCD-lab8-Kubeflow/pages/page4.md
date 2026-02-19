# **Chapter 4** - Kubeflow Pipelines

This tutorial has been adapted from :
[Kubeflow Pipelines SDK](https://www.kubeflow.org/docs/components/pipelines/sdk/sdk-overview/)
[Intro to Kubeflow Pipelines](https://www.youtube.com/watch?v=_AY8mmbR1o4)
[Data Science on AWS -> Kubeflow](https://github.com/data-science-on-aws/data-science-on-aws/tree/main/10_pipeline/kubeflow)

The [Kubeflow Pipelines SDK](https://github.com/kubeflow/pipelines/tree/master/sdk) provides a set of Python packages that you can use to specify and run your machine learning (ML) workflows. A pipeline is a description of an ML workflow, including all of the components that make up the steps in the workflow and how the components interact with each other.


Kubeflow website has a very detail expaination of kubeflow components, please go to [Introduction to the Pipelines SDK](https://www.kubeflow.org/docs/pipelines/sdk/sdk-overview/) for details

Here is a sample of Kubeflow pipeline:
![pipeline](../img/pipeline1.JPG)

Every component is responsible for one ML task (e.g. data preprocessing, model training, predicting and etc.). The component is like function has inputs and outputs.

![component](../img/component.JPG)

 Under the hood, every components runs on docker container, which in turns runs on one or more kubernetes pods. 
 
 ![docker_component](../img/docker_component.JPG)

## 4.1 Calculate sum simple Pipeline

### 4.1.1 Install the Kubeflow Pipelines SDK

This guide tells you how to install the [Kubeflow Pipelines SDK](https://github.com/kubeflow/pipelines/tree/master/sdk) which you can use to build machine learning pipelines. You can use the SDK to execute your pipeline, or alternatively you can upload the pipeline to the Kubeflow Pipelines UI for execution.

All of the SDK’s classes and methods are described in the auto-generated [SDK reference docs](https://kubeflow-pipelines.readthedocs.io/en/latest/).


Run the following command to install the Kubeflow Pipelines SDK



```python
!pip install https://storage.googleapis.com/ml-pipeline/release/0.1.29/kfp.tar.gz --upgrade --user
```

### 4.1.2 Build a Simple Pipeline

In this example, we want to calculate sum of three numbers. 

1. Let's assume we have a python image to use. It accepts two arguments and return sum of them. 

2. The sum of a and b will be used to calculate final result with sum of c and d. In total, we will have three arithmetical operators. Then we use another echo operator to print the result. 

### 4.1.3 Create a Container Image for Each Component

Assumes that you have already created a program to perform the task required in a particular step of your ML workflow. For example, if the task is to train an ML model, then you must have a program that does the training,

Your component can create `outputs` that the downstream components can use as `inputs`. This will be used to build Job Directed Acyclic Graph (DAG)


> In this case, we will use a python base image to do the calculation. We skip buiding our own image.

### 4.1.4 Create a Python Function to Wrap Your Component

Define a Python function to describe the interactions with the Docker container image that contains your pipeline component.

Here, in order to simplify the process, we use simple way to calculate sum. Ideally, you need to build a new container image for your code change.


```python
import kfp 
from kfp import dsl

def add_two_numbers(a, b):
    return dsl.ContainerOp(
        name='calculate_sum',
        image='python:3.6.8',
        command=['python', '-c'],
        arguments=['with open("/tmp/results.txt", "a") as file: file.write(str({} + {}))'.format(a, b)],
        file_outputs={
            'data': '/tmp/results.txt',
        }
    )

def echo_op(text):
    return dsl.ContainerOp(
        name='echo',
        image='library/bash:4.4.23',
        command=['sh', '-c'],
        arguments=['echo "Result: {}"'.format(text)]
    )
```

<b>Explanation of the code above:</b>

- kfp is [KubeFlow Pipeline SDK](https://github.com/kubeflow/pipelines/tree/master/sdk)
 
```python
import kfp 
```

- kfp.dsl contains the domain-specific language (DSL) that you can use to define and interact with pipelines and components. Methods, classes, and modules.

```python
from kfp import dsl
```

- dsl.ContainerOp returns a pipeline component.

Arguments that are passed are:

- name - name of the component, can be anything;
- image - provide the name of the image, in this case it's 'python:3.6.8'/'library/bash:4.4.23'
- command and argument that were passed are equivalent to running python and then inputing the piece of code that is in argument

```python
return dsl.ContainerOp(....)
```

### 4.1.5 Define Your Pipeline as a Python Function

Describe each pipeline as a Python function.


```python
@dsl.pipeline(
  name='Calcualte sum pipeline',
  description='Calculate sum of numbers and prints the result.'
)
def calculate_sum(a=7,b=10,c=4,d=7):
    """A four-step pipeline with first two running in parallel."""

    sum1 = add_two_numbers(a, b)
    sum2 = add_two_numbers(c, d)
    sum = add_two_numbers(sum1.output, sum2.output)

    echo_task = echo_op(sum.output)
```

<b>Explanation of the code above:</b>

- @dsl.pipeline(...) is a decorator for Python functions that returns a pipeline.
In this sample we are creating Pipeline that consists of 4 steps. First two steps run in parallel. Third and fourth run sequentially.

![graph](../img/graph1.JPG)


### 4.1.6 Compile the Pipeline

kfp.compiler.Compiler.compile compiles your Python DSL code into a single static configuration (in YAML format) that the Kubeflow Pipelines service can process. The Kubeflow Pipelines service converts the static configuration into a set of Kubernetes resources for execution.


```python
kfp.compiler.Compiler().compile(calculate_sum, 'calculate-sum-pipeline.zip')
```

We are using Option 1 above to highlight the Kubeflow Pipelines Python SDK.

<b>Explanation of the code above:</b>

We are passing pipeline we created (calculate_sum) and the name of the zip we want to have ('calculate-sum-pipeline.zip').
The code above generates zip file that could be downloaded and viewed. 

![zip](../img/zip.JPG)

The content is yaml file with Kubeflow Pipelines service can process.

![zip2](../img/zip2.JPG)

### 4.1.7 Deploy Pipeline

There're two ways to deploy the pipeline. Either upload the generate `.tar.gz` file through the `Kubeflow Pipelines UI`, or use `Kubeflow Pipeline SDK` to deploy it.

We will only show sdk usage here.


```python
client = kfp.Client()
aws_experiment = client.create_experiment(name='aws')
my_run = client.run_pipeline(aws_experiment.id, 'calculate-sum-pipeline', 
  'calculate-sum-pipeline.zip')
```

<b>Explanation of the code above:</b>

- kfp.Client contains the Python client libraries for the Kubeflow Pipelines API.
- kfp.Client.create_experiment creates a pipeline experiment and returns an experiment object.
- kfp.Client.run_pipeline runs a pipeline and returns a run object.

### 4.1.8 You can go back to dashboard and click on runs
See the result of the work.
In the picture below you can see how components are build and run one buy one.

![result](../img/result.JPG)

Once all the components are ready, you can click on each of them and see inputs, outputs and results.

![graph](../img/graph1.JPG)

![graph](../img/graph2.JPG)

![graph](../img/graph3.JPG)

![graph](../img/graph4.JPG)

![graph](../img/graph5.JPG)

