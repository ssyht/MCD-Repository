
<a name = "Pg6"></a>

# **Chapter 7** - Monitoring stack with Grafana, Prometheus and Contour  
<!--https://tanzucommunityedition.io/docs/v0.10/docker-monitoring-stack/ 
-->


The purpose of this document is to guide the reader through the deployment of a monitoring stack using the community packages that are available with Tanzu Community Edition. These packages are Contour, Cert Manager, local-path-storage, Prometheus and Grafana. Cert Manager provides secure communication between Contour and Envoy. Contour projectcontour.io is a control plane for an Envoy Ingress controller. Local-path-storage allows Kubernetes to consume local storage for persistent volumes. Prometheus records real-time metrics in a time series database, and Grafana, an analytics and interactive visualization web application which provides charts, graphs, and alerts when connected to a supported data source, such as Prometheus.

From a dependency perspective, Prometheus and Grafana need an Ingress, or a HTTPProxy to be more precise, which is included in the Contour package. The ingress controller is Envoy, with Contour acting as the control plane to provide dynamic configuration updates and delegation control. In this deployment, Contour will have a dependency on a Certificate Manager, which is also provided by the Cert Manager package.

Both Prometheus and Grafana also have a requirement to use persistent volumes (PV). To facilitate the creation of persistent volumes on local storage, the local-path-storage package is installed. Thus, the order of package deployment will be, Certificate Manager, followed by Contour, then local-path-storage, followed by Prometheus and then finally Grafana.

We will make the assumption that a Tanzu Community Edition workload cluster is already provisioned. For more information about workload clusters, see Deploying workload clusters. The Load Balancer services are being provided by metallb. The metallb deployment can be considered a three step process if deploying via manifests, and the procedure is well documented on the metallb web site.

Create a namespace for MetalLB
Deploy the components of MetalLB
Create a ConfigMap which contains the list of addresses to use for VIPs / Load Balancer IP Addresses.
Deployment of the Tanzu Community Edition cluster and metallb are beyond the scope of this document.

It is also recommended that readers familiarise themselves with the working with packages documentation as we will be using packages extensively in this procedure.

## Add the Tanzu Community Edition Package Repository
By default, only the tanzu core packages are available on the Tanzu cluster. The package install resources for core packages are typically found in the tkg-system namespace. Add the -A option to this command to check all namespaces.

```sh
tanzu package repository list -A
```

```sh
tanzu package available list
```

```sh
tanzu package available list -A
```

To access the community packages, you will first need to add the tce repository.

```sh
tanzu package repository add tce-repo --url projects.registry.vmware.com/tce/main:0.10.0
```

Monitor the repo until the STATUS changes to Reconcile succeeded. The community packages are now available to the cluster.

% tanzu package repository list -A



% tanzu package repository list -A




Additional packages from the newly added repository should now be available.

% tanzu package available list -A


## Deploy Certificate Manager ¶

Cert-manager cert-manager.io is an optional package, but shall be installed to make the monitoring app stack more secure. We will use it to secure communications between Contour and the Envoy Ingress. Thus, Contour has a dependency on Certificate Manager, so we will need to install this package first.

Cert-manager automates certificate management in cloud native environments. It provides certificates-as-a-service capabilities. You can install the cert-manager package on your cluster through a community package.

In this example, version 1.5.1 of the Cert Manager is being deployed with its default configuration values. Other versions of the package are available and can also be used should there be a need to do so. To check which versions of a package are available, the tanzu package available list command is used:

```bash
tanzu package available list cert-manager.community.tanzu.vmware.com -n default
```


For some packages, bespoke changes to the configuration may be required. There is no requirement to supply any bespoke data values for the Cert Manager packages, unless you would like to install the certificate manager components to a different target namespace (the target namespace is set to tanzu-certificates by default). These configuration values can be queried through the use of the --values-schema option to the tanzu package available get, as shown below.

```bash
tanzu package available get cert-manager.community.tanzu.vmware.com/1.5.1 -n default --values-schema
```

Once the version has been identified, it can be installed using the following command:

```bash
$ tanzu package install cert-manager --package-name cert-manager.community.tanzu.vmware.com --version 1.5.1
```

These commands verify that the package has been installed successfully. As can be seen, the objects for cert-manager have been placed in the tanzu-certificates namespace by default.

```bash
$ tanzu package installed list
```

```bash
% kubectl get pods -A | grep cert-manager
```


With the Certificate Manager successfully deployed, the next step is to deploy the Contour community package.



## Deploy Contour (Ingress)
Later we shall deploy Prometheus and Grafana, which have a requirement on an Ingress/HTTPProxy. Contour projectcontour.io provides this functionality via an Envoy Ingress controller. Contour is an open source Kubernetes Ingress controller that acts as a control plane for the Envoy edge and service proxy.

For our purposes of standing up a monitoring stack, we can provide a very simple data values file, in YAML format, when deploying Contour. In this manifest, the Envoy Ingress controller is requested to use a Load Balancer service which will be provided by metallb. It also requests that Contour leverage the previously deployed Cert-Manager to provision TLS certificates rather than using the upstream Contour cert-gen job to provision certificates. This secures communication between Contour and Envoy.

```yaml
envoy:
  service:
    type: LoadBalancer
certificates:
  useCertManager: true
```

This is only a subset of the configuration parameters available in Contour. To display all configuation parameters, use the --values-schema option to display the configuration settings against the appropriate version of the package:

```bash
% tanzu package available list contour.community.tanzu.vmware.com
```
```bash
% tanzu package available get contour.community.tanzu.vmware.com/1.17.1 --values-schema
```

Note that there is currently no mechanism at present to display the configuration parameters in yaml format, but YAML examples can be found in the official package documentation.

With the above YAML manifest stored in contour-data-values.yaml, the Contour/Envoy Ingress can now be deployed:

```bash
% tanzu package install contour -p contour.community.tanzu.vmware.com --version 1.17.1 --values-file contour-data-values.yaml
```

Check Contour configuration values have taken effect ¶


The following commands can be used to verify that the Contour configuration values provided at deployment time have been implemented.

```bash
% tanzu package installed list
```

```bash
% tanzu package installed get contour -f /tmp/yyy
```

```bash
% cat /tmp/yyy
```








# **Chapter 8** - Clean up your lab resources

Once you have completed the lab, please make sure all the objects that you have created in your namespace in the previous sections are all deleted!

<font color = 'blue'><b>Congratulations!</b></font> You have successfully deployed example stateless/stateful applications in the Kubernetes cluster on Nautilus platform.
