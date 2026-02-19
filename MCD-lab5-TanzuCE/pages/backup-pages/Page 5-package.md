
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

### <font color = red>(This chapter is not done - link at: </font>
https://tanzucommunityedition.io/docs/v0.10/package-creation-step-by-step/

### <font color = red> (This chapter should probably go to the last of the lab as an advanced skill.) </font>


# **Chapter 5** - VMware Tanzu Package Management

Once Kubernetes clusters have been deployed, development teams can start layering further abstractions, or operations teams can start adding monitoring and logging capabilities. All of this is done via Tanzu Community Edition’s package management capabilities. This is implemented by the tanzu package command. On the back end, Tanzu Community Edition has a repository of packages that supports with version, metadata information, etc. On the cluster where you want to add additional packages, Tanzu Community Edition deploys a controller that understands how to install a package from the repository and a Custom Resource Definition (CRD) that stores the state of packages that are available for installation or are already installed. 

In this chapter, we describe the procedure to create a new package and a package repository. This procedure provides the steps necessary to create software packages using OCI images, that can be discovered, installed, and managed using the package manager built into Tanzu Community Edition. The examples in this procedure refer to cert-manager.


## 5.1 Package architecture

A description of the Tanzu Community Edition packages architecture is shown below: 

<p align="center"> <img src="../img/package/package-1.png" width="700px"> </p>

Tanzu Community Edition provides package management to users via the tanzu CLI. Package management is defined as the discovery, installation, upgrading, and deletion of software that runs on Tanzu clusters. Each package is created using carvel tools and following our packaging process. Packages are put into a single bundle, called a package repository and pushed to an OCI-compliant registry. In Tanzu clusters, kapp-controller is constantly watching for package repositories. When a cluster is told about this package repository (likely via the tanzu package repository command), kapp-controller can pull down that repository and make all the packages available to the cluster. This relationship is shown below.

With the packages available in the cluster, users of tanzu can install various packages. Within the cluster, a PackageInstall resource is created and it instructs kapp-controller to download the package and install the software in your cluster. This flow is shown below.

<p align="center"> <img src="../img/package/package-2.png" width="600px"> </p>



<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
	<font size = 3 color = green> <b> Note: </b></font>
	If you deploy an unmanaged cluster, the default Tanzu Community Edition package repository ‘tce-repo’ is automatically installed.	
</blockquote>


## 5.2 How to work with existing packages and package repositories.
Tanzu Community Edition employs the tanzu package command to discover, configure, and manage packages running in a cluster. A package is a bundle of software that translates to one or many Kubernetes primitives such as Deployments, Services, and more. This document covers how to use tanzu package to interact with packages.

### 5.2.1. Package Repositories
A package repository holds references to package(s). By installing a package repository into a cluster, packages become available for installation. A look at this relationship is as follows.

<p align="center"> <img src="../img/package/package-3.png" width="600px"> </p>

The PackageRepository is installed in the default namespace by default.

Packages are installed in the same namespace where the PackageRepository is installed. If you install the PackageRepository into another non-default namespace, you must specify that same namespace as an argument in the tanzu package install command when you install a package from that repository.

If you install the PackageRepository into the tanzu-package-repo-global namespace, then all packages are available globally to the cluster. In this case, the packages can be installed in a different namespace to the PackageRepository, they don’t need to be installed into the tanzu-package-repo-global namespace.

The tanzu-core package repository will pre-exist on every cluster in the tkg-system namespace. Packages in this repository are exclusively for cluster bootstrapping. They should not be reinstalled by users.

#### Adding a Package Repository
To add a package repository to a cluster, run:

```bash
$ tanzu package repository \
  add ${REPO_NAME} \
  --url ${URL} \
  --namespace ${NS}
```

* ${REPO_NAME} is the friendly name that will show up in the cluster.
* ${URL} is the location of the package repository bundle.
	*This must point to a package repository OCI bundle.
* ${NS} is the Kubernetes namespace to deploy the repository into.
	* This is the namespace packages will be discoverable within. It does not define the target namespace software is eventually run within. This is typically defined as configuration to the package.
	* To make packages available globally in the cluster, use tanzu-package-repo-global as namespace.
	* If you’d like to create the namespace as part of the command, append --create-namespace.

##### Example(s)

* Installing the Tanzu Community Edition package repository globally. This will make all the packages in the repository available in every namespace:

	```bash
	$ tanzu package repository add tce-repo \
	  --url projects.registry.vmware.com/tce/main:0.11.0 \
	  --namespace tanzu-package-repo-global
	```

* Installing the Tanzu Community Edition package repository to the default namespace. This will make all the packages in the repository available only in the default namespace:
  
### <font color="red"> --- This step does not work!!! </font> 

	```bash
	$ tanzu package repository add tce-repo \
	  --url projects.registry.vmware.com/tce/main:0.11.0
	```

	Example output:
<p align="center"> <img src="../img/package/package-7.png" width="700px"> </p>

#### Discovering Package Repositories
To discover package repositories installed in a cluster, run:

```bash
$ tanzu package repository list --all-namespaces
```
Package repositories are namespace scoped, thus without using --all-namespaces, you’ll only receive a list of repositories deployed to the default namespace.

<p align="center"> <img src="../img/package/package-8.png" width="700px"> </p>

#### Deleting a Package Repository
To remove an installed package repository, run:

```bash
$ tanzu package repository delete ${REPO_NAME} --namespace ${NS}
```

* ${REPO_NAME} is the friendly name used when adding the repository.
* ${NS} is Kubernetes namespace the repository was installed in.
	* If this is not set, the deletion command assumes the repository is in the default namespace.

##### Example(s)
* Removing the Tanzu Community Edition package repository from the global (tanzu-package-repo-global) namespace:

	```bash
	$ tanzu package repository delete tce-repo --namespace tanzu-package-repo-global
	```
* Removing the Tanzu Community Edition package repository from the default namespace:
	
	```bash
	$ tanzu package repository delete tce-repo
	```
Example output: 
<p align="center"> <img src="../img/package/package-9.png" width="700px"> </p>

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> If you ran the above delete commands, please re-run the add command to add the package repository back to continue with the below steps.
</blockquote>

### 5.2.2. Packages
Packages hold reference to a configuration bundle. The configuration bundle provides instructions for how to run the software in a cluster. Source code for Tanzu Community Edition’s configuration bundles can be found in [GitHub](https://github.com/vmware-tanzu/community-edition/tree/main/addons/packages)

<p align="center"> <img src="../img/package/package-5.png" width="600px"> </p>

When running tanzu package commands, there are two types of resources:

* Packages: Definitions of available software to install. Represented as a Package object in the cluster.
* Installed Packages: Declared desire to install an instance of a package. Represented as a PackageInstall object in the cluster.

You will see the above surfaced when running tanzu package available vs tanzu package installed, respectively.

#### Discovering Available Packages
To list available packages, run:

```bash
$ tanzu package available list --namespace ${NS}
```

* ${NS} is the namespace the package repository was installed in. If this is not set, the list command assumes the repository is in the default namespace.

<blockquote style = "background-color: #e5f5e0 ; margin: 0 ; font-family: calibri;border: 2px solid #00441b; border-left: 6px solid #00441b; padding : 0.5em; border-radius: 8px; background-style:discrete">
	<font size = 3 color = green> <b> Note: </b></font>
	NOTE: If the PackageRepository has been installed in the global namespace (tanzu-package-repo-global) the previous command will show the list of available packages on any namespace. This will return a table featuring a display name, name (fully qualified), and short description.	
</blockquote>

To resolve the available versions of a package, run:

```bash
$ tanzu package available list ${PACKAGE_FQN}
```

* $\{PACKAGE\_FQN\} is the full name of the package.
	* Typically follows the format of $\{PACKAGE\_NAME\}.community.tanzu.vmware.com
	
To install a package, the \$\{PACKAGE\_FQN\} and $\{PACKAGE\_VERSION\} is required.

#### Example(s)

* Getting a list of all packages when PackageRepository has been installed in the global namespace (tanzu-package-repo-global). You can provide a --namespace argument to this command but results should be the same.

	```bash
	$ tanzu package available list
	```
Example output: 
<p align="center"> <img src="../img/package/package-10.png" width="700px"> </p>

* Getting a list of all packages from package repositories in the my-apps namespace.
	
	```bash
	$ tanzu package available list --namespace my-apps
	```
Example output: 
<p align="center"> <img src="../img/package/package-11.png" width="700px"> </p>

* Getting the versions of external-dns available from the external-dns package in the default namespace.

	```bash
	$ tanzu package available list external-dns.community.tanzu.vmware.com
	```


### 5.2.3. Installing a Package

A package may have its own unique installation steps or requirements, and may have dependencies on other software, for example, Contour has a dependency on Cert Manager. Before installing a package, be sure to review its documentation. Documentation for each package can be found in the left navigation (Packages > \${PACKAGE_NAME}) of this site.

To install a package, run:

```bash
$ tanzu package install ${NAME} \
  --package-name ${PACKAGE_FQN} \
  --version ${PACKAGE_VERSION} \
  --namespace ${NS}
```

* ${NAME} is the friendly name of the installed software.
* $\{PACKAGE\_FQN\} is the full name of the package.
	* Typically follows the format of $\{PACKAGE\_NAME\}.community.tanzu.vmware.com
* $\{PACKAGE\_VERSION\} is the semantic version of the package to deploy.
	* Available versions can be retrieved via tanzu package available list $\{PACKAGE\_FQN\}.
* ${NS} is the namespace the package can be located in. It also will determine where the PackageInstall Kubernetes object is placed.
	* When Packages are available globally, they will be available in every namespace.
	* This does not determine which namespace(s) the software will run in.


At the point of install, there are multiple objects that may exist in different Kubernetes namespaces. The breakdown of how objects end up in different namespaces is as follows. 

<p align="center"> <img src="../img/package/package-5.png" width="700px"> </p>

The Packages, or software available for install, are always available in the same namespace as the PackageRepository. When you run a tanzu package install, you must specify the same namespace as the Package, unless the PackageRepository is setup to be a global package repository. To understand global package repositories and package namespacing in general, visit the kapp-controller documentation. When it comes time for kapp-controller to install the software representing the package’s configuration bundle, the namespace declaration in the rendered manifests is used to determine where the software is installed. See the Configuring a Package section below for an example on how to customize this.

### 5.2.5. Configuring a Package
Packages usually offer configuration to customize how their software is deployed in a cluster. To understand the configuration for a package, visit its documentation. 

Along with a package’s documentation, a values file is stored along with the package bundle for ease of access. Package configurations are available at github.com/vmware-tanzu/community-edition/tree/main/addons/packages/\$\{PACKAGE\_NAME\}/\${PACKAGE_VERSION}/bundle/config/values.yaml. You can download the values.yaml file and customize it. For example, see this Prometheus values file.

You can also get a description of the possible configuration for a package in a human readable format:

```bash
$ tanzu package available get ${PACKAGE_FQN}/${PACKAGE_VERSION} \
  --namespace ${NS} \
  --values-schema
```

* $\{PACKAGE\_FQN\} is the full name of the package.
	* Typically follows the format of $\{PACKAGE\_NAME\}.community.tanzu.vmware.com
* $\{PACKAGE\_VERSION\} is the semantic version of the package to deploy.
	* Available versions can be retrieved via tanzu package available list $\{PACKAGE\_FQN\}.
* ${NS} is the namespace the package can be located in.

#### Example(s)
Getting a configuration for package contour.community.tanzu.vmware.com version 1.18.1.

```bash
$ tanzu package available get contour.community.tanzu.vmware.com/1.18.1 --values-schema
```
	
To install a package with a customized configuration file, run:

```bash
tanzu package install ${NAME} \
  --package-name ${PACKAGE_FQN} \
  --values-file ${VALUES_FILE_PATH} \
  --version ${PACKAGE_VERSION} \
  --namespace ${NS}
```

* ${NAME} is the friendly name of the installed software.
* $\{PACKAGE_FQN\} is the full name of the package.
	* Typically follows the format of $\{PACKAGE\_NAME\}.community.tanzu.vmware.com
* $\{PACKAGE_VERSION\} is the semantic version of the package to deploy.
	* Available versions can be retrieved via tanzu package available list $\{PACKAGE\_FQN\}.
* $\{VALUES\_FILE\_PATH\} is the location of the values (.yaml) file for customizing the package.
* ${NS} is the namespace the package can be located in. It also will determine where the PackageInstall Kubernetes object is placed.
	* This does not determine which namespace(s) the software will run in. This is typically defined as configuration to the package.

#### Example

1. Customizing the namespace a package’s (contour) software will run in.

	a. Retrieve the list of possible values using the --values-schema flag.
		
	```bash
	$ tanzu package available get contour.community.tanzu.vmware.com/1.18.1 --values-schema
	```
		
	* KEY denotes the yaml access key that can be populated in a values.yaml file. Nested keys are denoted by a .
	* DEFAULT denotes the default value if not configured in a provided values.yaml file
	* TYPE tells us what yaml type is expected from the key/value pair in a values.yaml file
	* DESCRIPTION is a short hand description of what the value configures for the package

	b. Create a values.yaml file and define the namespace and logLevel values based on the --values-schema.
		
	```bash
	$ nano values.yaml
	```

	In the values.yaml file, add the following code:
	
	```yaml 
	
	namespace: custom-namespace
	contour:
	  logLevel: debug
	```
	
	c. Apply the value.yaml file during installation. (This has not worked for me so far!!!)
	
	```bash
	$ tanzu package install contour \
		--package-name contour.community.tanzu.vmware.com \
		--version 1.18.1 \
		--values-file values.yaml
	```

<blockquote style = "background-color: #fee0d2 ; margin: 0 ; font-family: calibri;border: 2px solid  #67000d; border-left: 6px solid #67000d; padding : 0.5em; border-radius: 8px; background-style:discrete" >
<font size = 3 color =  red> <b> Warning: </b></font>
<font color = 'black'> Value files are expected to be plain YAML and not YTT Data Values files.
</blockquote>

### 5.2.5. Listing Installed Packages
To list installed packages, run:

```bash
$ tanzu package installed list --namespace ${NS}
```

* ${NS} is the namespace the PackageInstall was added to.
	* This is not the namespace(s) the software is running in.		
	
### 5.2.6 Deleting a Package	
To delete an installed package, run

```bash
$ tanzu package installed delete ${NAME} --namespace ${NS}
```

* ${NAME} is the name of the package installed.
* ${NS} is the namespace the package can be located in. Specifically, it where the PackageInstall object was created.
	* This is not always the namespace where the software is running.

When deleting a package, this removes the PackageInstall object. From there, the components that make up the software will be terminated by kapp-controller.

#### Example(s)

1. Deleting the installed package contour-teamb from the default namespace.
	
	```bash
	$ tanzu package installed delete contour-teamb
	```

### 5.2.7 Updating a Package
To update an installed package, run

```bash 
$ tanzu package installed update ${NAME} \
  --package-name ${PACKAGE_FQN} \
  --values-file ${VALUES_FILE_PATH} \
  --version ${PACKAGE_VERSION} \
  --namespace ${NS}
```

* ${NAME} is the friendly name of the installed software.
* $\{PACKAGE\_FQN\} is the full name of the package.
	* Typically follows the format of ${PACKAGE\_NAME}.community.tanzu.vmware.com
* ${PACKAGE\_VERSION} is the semantic version of the package to deploy.
	* Available versions can be retrieved via tanzu package available list ${PACKAGE\_FQN}.
* $\{VALUES\_FILE\_PATH\} is the location of the values (.yaml) file for customizing the package.
* ${NS} is the namespace the package can be located in. It also will determine where the PackageInstall Kubernetes object is placed.
	* This does not determine which namespace(s) the software will run in. This is typically defined as configuration to the package.

The package will be updated to satisfy the new arguments provided. Arguments are optional and only those that will need to change need to be provided


#### Example
1. Updating the installed package contour-teamb from the default namespace to a newer version and updated configuration.

	```bash
	$ tanzu package installed update contour-teamb \
	  --version 1.18.2 \
	  --values-file contour-config.yaml
	```

### 5.2.8 Troubleshooting Packages
This section covers common ways to troubleshoot packages. Before reading, review the following diagram that shows what is created when a package is installed.

<p align="center"> <img src="../img/package/package-6.png" width="600px"> </p>


##### Installation Troubleshooting
If packages are failing to install, you can view the following resources:

```bash
$ kubectl get packageinstall,app --namespace ${NS}
```

* **packageinstall** is the object created by tanzu package install, it declares intent to install a package.
* **app** is a CRD the defines installation details around software kapp-controller should install.
	* This is an object you’ll typically not mutate, it’s a lower-level detail helpful for troubleshooting.

Running a kubectl describe against the objects returned from the above may also provide some helpful troubleshooting details.


#### Configuration Troubleshooting
Package configurations are rendered by kapp-controller to produce manifests that are installed in the cluster. If you’re having trouble understanding why manifests are being deployed as they are, you can render manifests locally.

To do this, you can:

1. Clone the community-edition repository.

	```bash
	$ git clone github.com/vmware-tanzu/community-edition
	```

2. Open the directory of a specific package version, for example, contour.

	```bash
	$ cd community-edition/addons/packages/contour/1.17.1
	```

3. You can now render the manifest using the ytt tool.

	```bash
	$ ytt -f bundle/config
	```

Additionally, you can provide a values file (a sample values.yaml is in bundle/config/values.yaml) by appending the -f flag.

## 5.3 Create a Package and Package Repository Example

This example creates a package and a package repository.

Tanzu Community Edition provides the necessary components to create and run application platforms by leveraging a declarative packaging system that uses Kubernetes primitives to discover, install, and manage versioned packages in a running cluster.

While most common use cases will reuse an existing package, this example explores how cluster operators can create their own package. It provides the steps to create a package using an OCI image, that can be discovered, installed, and managed using the package manager built into Tanzu Community Edition.

### 5.3.1. Prerequisites

* Tanzu Community Edition is installed and a cluster is running.
* The [Carvel](https://carvel.dev/) suite of tools is installed. Before you begin the package creation process you should be familiar with the following Carvel tools: [ytt](https://tanzucommunityedition.io/docs/v0.10/glossary/#ytt), [imgpkg](https://tanzucommunityedition.io/docs/v0.10/glossary/#imgpkg), [vendir](https://tanzucommunityedition.io/docs/v0.10/glossary/#vendir), and [kbld](https://tanzucommunityedition.io/docs/v0.10/glossary/#kbld).
* You have access to an [OCI](https://tanzucommunityedition.io/docs/v0.10/glossary/#oci-registry) registry, and you have authenticated locally so that you can push images.
* This examples uses GitHub Container Registry.
* Ensure you can access the following application which is used in this package creation example: "ghcr.io/vladimirvivien/services/timeapp@sha256:898ad0977be31b2c16952a825e9505eb72328ec797351c8f634ace8cb02e5c5c"
	* It is a simple Go application which runs a webserver that returns the current time. The application is compiled and published using ko as a container image on GitHub Container Registry. The application can be configured using the following two environment variables:
		* TIME_FORMAT - specifies the time layout using the Go’s time package layout idioms
		* PORT - specifies the port value on which the server will listen for requests

### 5.3.2 Create a Package
Define the package bundle, this will reference the published container image shown in the Prerequisites. There are four steps required here:

* Create a directory structure.
* Create a ytt-annotated Kubernetes configuration file.
* Use kbld to resolve the referenced container image.
* Use imgpkg to unify the Kubernetes configuration file and its referenced container image into a versioned OCI image and push it to an image registry.

#### Create a directory structure to store the artifacts needed for the package bundle:

```bash
$ mkdir -p timeapp-package/config timeapp-package/.imgpkg
```

Following the kapp-controller convention for package bundle format, the structure for the artifacts that make up the package will look like the following:

<p align="center"> <img src="../img/package/package-.png" width="600px"> </p>

#### Create a ytt-annotated Kubernetes configuration, package.yaml file for the application as follows:

```yaml
#@ load("@ytt:data", "data")

#@ def labels():
time-app: ""
#@ end

---
apiVersion: v1
kind: Service
metadata:
  namespace: default
  name: time-app
spec:
  ports:
  - port: #@ data.values.**svc_port**
    targetPort: #@ data.values.**app_port**
  selector: #@ labels()
---
apiVersion: apps/v1
kind: Deployment
metadata:
  namespace: default
  name: time-app
spec:
  selector:
    matchLabels: #@ labels()
  template:
    metadata:
      labels: #@ labels()
    spec:
      containers:
      - name: time-app
        image: ghcr.io/vladimirvivien/services/timeapp@sha256:898ad0977be31b2c16952a825e9505eb72328ec797351c8f634ace8cb02e5c5c
        env:
        - name: TIME_FORMAT
          value: #@ data.values.**time_format**
```

This file contains three value placeholders of interest:

* svc\_port for the service’s port value
* app\_port for the service’s targetPort
* time\_format for the application’s TIME_FORMAT environment variable.

The actual values used in the ytt template, are stored in a file named values.yaml, which defines the default values that will be injected in the Kubernetes configuration above:

```yaml
#@data/values
---
svc_port: 80
app_port: 80
time_format: ANSIC
```

#### Now that the content for the package bundle is complete, it is almost ready to be compiled and published as an OCI container image. Use kbld to resolve the referenced container image before publishing the package as an OCI image. This step will generate a lock file that ensures build fidelity whenever the bundle is built. Run the following command:

```bash
$ kbld -f timeapp-package/config/ --imgpkg-lock-output timeapp-package/.imgpkg/images.yml
```

#### At this time, the package bundle is ready to be compiled and published to an OCI image registry. To do this, use another Carvel tool, imgpkg, to unify the Kubernetes configuration file and its referenced container image into a versioned OCI image and push it to an image registry. Run the following command:

```bash
$ imgpkg push -b ghcr.io/"Your-ghcr-username"/tanzu-packages/timeapp-pkg:1.0.0 -f timeapp-package/
``` 
This command will push the OCI image timeapp-pkg:1.0.0 to the ghcr.io image registry as a versioned package bundle ready to be installed and consumed by a Tanzu Community Edition cluster.

At this point, the application binary is published as a Tanzu package bundle, and is accessible via GitHub’s package repository. However, it is not ready to be discovered and consumed by your cluster yet. For that to happen, it must be associated with a package repository.

### 5.3.3 Create a Package Repository
Before a Tanzu package can be deployed in a cluster, it must be made discoverable via a package repository. In most cases, a new package is added to an existing package repository so that users can easily discover and install it. As an illustrative exercise, however, this example walks through the creation and deployment of a Tanzu package repository. There are two steps required:

* Create a directory structure.
* Create the package repository content.

#### Create a directory structure.
Create a directory structure to store the artifacts needed for the package repository. Run the following command to create the directory structure for the package repository:

```bash
$ mkdir -p pkg-repo/.imgpkg pkg-repo/packages/timeapp-pkg.vladimirvivien.github.com
``` 
This command creates a directory named packages. This is where metadata configuration content for packages associated with the repository will be stored. Following the kapp-controller naming convention for package repositories, the configuration files for the package associated with this repository are placed in a directory with a fully-qualified name of timeapp-pkg.vladimimirvivien.github.com.

The directory structure for the artifacts in the package repository should look like the following:

<p align="center"> <img src="../img/package/package-8.png" width="600px"> </p>

#### Create the package repository content
Create the package repository content. The content of the package repository consists of configuration YAMLs that represent a published package. Create Kubernetes custom resources to document the available packages so that the kapp-controller can surface that information for package discovery.

* The first CR is of type PackageMetadata, is a namespaced resource that is used to provide overall descriptive information about its associated published package. The information in the PackageMetadata CR is intended to be high-level and is consistent across many published versions of the package. The following source snippet shows the YAML, saved in metadata.yaml, and describes the package:

```yaml 

apiVersion: data.packaging.carvel.dev/v1alpha1
kind: PackageMetadata
metadata:
  # This will be the name of our package
  name: timeapp-pkg.vladimirvivien.github.com
spec:
  displayName: "Time App"
  longDescription: "Simple application that returns time"
  shortDescription: "Simple time service"
```

* The next CR, of type Package, is a namespaced resource that is used to represent a published version of a package. In addition to descriptive information, this CR contains a reference to the OCI image of the package and configuration information that is used by the Tanzu package manager (kapp-controller) to install the package on the cluster

Following the naming convention for kapp-controller YAMLs, the custom resource is saved in file v1.0.0.yaml (below) to indicate that it is for a specific version. Note that the name attribute references the same qualified name in the previous Metadata CR.

```yaml

apiVersion: data.packaging.carvel.dev/v1alpha1
kind: Package
metadata:
  name: timeapp-pkg.vladimirvivien.github.com.1.0.0
spec:
  refName: timeapp-pkg.vladimirvivien.github.com
  version: 1.0.0
  releaseNotes: |
    First release of the time service
  valuesSchema:
    openAPIv3:
      title: Values schema
      examples:
        - svc_port: 80
          app_port: 80
          time_format: ANSIC
      properties:
        svc_port:
          type: integer
          description: Port number for the service.
          default: 8080
          examples:
            - 8080
        app_port:
          type: integer
          description: Target port for the application.
          default: 8080
          examples:
            - 8080
        time_format:
          type: string
          description: Go language time package format (name or explicit format).
          default: ANSIC
          examples:
            - stranger
  template:
    spec:
      fetch:
        - imgpkgBundle:
            image: ghcr.io/vladimirvivien/tanzu-packages/timeapp-pkg@sha256:3b22b78f32f72642daea927a98588887d5fc74a9281599a7caf56925b7d63f26
      template:
        - ytt:
            paths:
              - "config/"
        - kbld:
            paths:
              - "-"
              - ".imgpkg/images.yml"
      deploy:
        - kapp: {}
```
For each new published version of the package, a new custom resource YAML file can be added to the package repository, for example, v1.0.1.yml, v1.0.2.yml. This makes it possible for a package repository to surface multiple versions of the same software and for the package manager to facilitate version upgrade or downgrade.

### 5.3.4 Publish the Package Repository Image
Now that the content for the package repository is complete, it is ready to be compiled and published as an OCI container image. There are two steps required:

* Use kbld to resolve the referenced container image.
* Use imgpkg to compile and publish the package repository as an image to an OCI registry.


#### Use kbld to resolve the referenced container image
Use kbld to resolve the referenced container image before publishing the package as an OCI image. Kbld will resolve the referenced OCI image of the package, based on its digest and generate a lock file that ensures the same image version is used in future builds:

```bash
$ kbld -f pkg-repo/packages/ --imgpkg-lock-output pkg-repo/.imgpkg/images.yml
```

#### Use imgpkg to compile and publish the package repository as an image to an OCI registry
Use imgpkg to compile and publish the package repository as an image to an OCI registry. Imgpkg will unify the Kubernetes CR configuration files and the referenced container image into a package repository bundle (which itself is an OCI image):


```bash
$ imgpkg push -b ghcr.io/vladimirvivien/tanzu-packages-repo:1.0.0 -f pkg-repo
```
This command will push tanzu-packages-repo:1.0.0 to the ghcr.io image registry as a versioned OCI image that represents a package bundle repository that can be installed by the Tanzu Community Edition internal package manager. You can now install the package onto a running cluster.


### 5.3.5 Add the Package Repository to Tanzu Community Edition
Before a package can be accessed in Tanzu Community Edition, the package manager must be made aware of its availability. There are two steps required:


* Use the tanzu package repository add command to register a new package.
* Use the tanzu package repository list to validate the repository

#### Use the tanzu package repository add command to register a new package

```bash
$ tanzu package repository add my-app-repo \
  --url ghcr.io/vladimirvivien/tanzu-packages-repo:1.0.0 \
  --namespace app-ns \
  --create-namespace
```
This command adds the ghcr.io/vladimirvivien/tanzu-packages-repo:1.0.0 image as a package repository to the my-app-repo cluster. Notice that the package manager will associate namespace app-ns with this repository and future interactions will need to specify the namespace.

Internally, the package manager deploys the PackageRepository custom resource (defined above) allowing its packages to be discovered.

#### Use the tanzu package repository list to validate the repository 
Validate the installation of the package repository using the following command:

```bash
$ tanzu package repository list --all-namespaces
```
The output should look similar to the following:

<p align="center"> <img src="../img/package/package-9.png" width="800px"> </p>

This output shows that the package repository has been successfully installed and is ready to be used to install applications on the cluster:


#### (Optional) Because Tanzu packages are implemented using native Kubernetes primitives, you can also use the following kubectl command to validate the installation of the package repository:

```bash
$ kubectl get packagerepositories -A
```
The output should look similar to the following:

<p align="center"> <img src="../img/package/package-10.png" width="800px"> </p>


### 5.3.6 Install the Package
After the repository has been successfully installed, you can install a package from it.

#### Use the following command to inspect the repository and get a list of available packages:

```bash
$ tanzu package available list --namespace app-ns
```

The output should look similar to:
<p align="center"> <img src="../img/package/package-11.png" width="800px"> </p>


#### Use the following command to install version 1.0.0 of the timeapp package in app-ns namespace

```bash
$ tanzu package install timeapp \
  --package-name timeapp-pkg.vladimirvivien.github.com \
  --version 1.0.0 \
  --namespace app-ns
```

#### Verify the package was installed correctly with the following command:

```bash
$ tanzu package installed list --namespace app-ns
```

The output should look similar to the following:
<p align="center"> <img src="../img/package/package-12.png" width="800px"> </p>



#### (Optional) Internally, the package manager created a PackageInstall custom resource to represent the installation of the package on the cluster. To further understand the process, use the following kubectl command on the cluster:

```bash
$ kubectl get pkgi --namespace app-ns
```
The output should look similar to this:
<p align="center"> <img src="../img/package/package-13.png" width="800px"> </p>

### 5.3.7 Validate the Application Deployment
After the package manager successfully deploys the content of the package, the cluster should contain a Kubernetes deployment, along with its associated pods (as defined in the package YAML earlier).

* Validate the Kubernetes deployment and its pods with the following commands:

	```bash
	$ kubectl get deployments
	```

	The output should look similar to:
	<p align="center"> <img src="../img/package/package-15.png" width="800px"> </p>
	
	
	The cluster now has a deployment as was specified in the package.

* Additionally, the following command shows the pods associated with the package are deployed successfully on the cluster:

	```bash
	$ kubectl get pods -o wide
	```

	The output should look similar to:
	<p align="center"> <img src="../img/package/package-15.png" width="800px"> </p>

### 5.3.8 Debug errors
Creating your own package involves multiple steps and you can easily encounter errors. Because Tanzu packages are expressed as pure Kubernetes primitives, you can use kubectl commands to debug.

* The following shows an error message stating that the PackageRegistry resource is failing during deployment:
	
	```bash
	$ kubectl get pkgr -A
	```

	<p align="center"> <img src="../img/package/package-16.png" width="800px"> </p>


* Another simple way to debug Tanzu package errors is to use the describe subcommand in kubectl to retrieve information about the failed resource:

	```bash
	$ kubectl describe pkgr/my-app-repo --namespace app-ns
	```
	<p align="center"> <img src="../img/package/package-17.png" width="800px"> </p>







