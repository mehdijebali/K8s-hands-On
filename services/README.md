# K8s Service Lab
In this Lab, we will manipulate the basics of K8s service.
Service is used to Access the Application Running on Pods because they can't be accessed directly due to its dynamic spec (pods are created and terminated on demand using Replication Controller or Deployments).
Creating a Service will create and End-Point for Pods. In fact, the set of pods targeted by a Service is usually determined by a selector in manifest file.
There are multiple types of K8s services:
## ClusterIP
This type exposes pods on a cluster-internal IP. Choosing this value makes the Service only reachable from within the cluster.
## NodePort
We can exposes the Service on each Node’s IP at a static port. You’ll be able to contact the NodePort Service, from outside the cluster, by requesting **<NodeID>:<NodePort>**
## Load Balancer
We can expose the Service externally using a cloud provider’s load balancer (AWS). NodePort and ClusterIP Services, to which the external load balancer routes, are automatically created.
## Instructions
1. Clone the project 
```
git clone https://github.com/mehdijebali/K8s_Services_Lab.git
```
2. Apply manifest using **kubectl**
```
kubectl apply -f /path/to/manifest.yml
```
3. You can check the status of pod/service with the following command
```
kubecl get pods | grep <pod_name>
kubectl get svc | grep <service_name>
```
4. You can also list additional information of pod (service) for any debugging issue
```
kubectl describe pod <pod_name>
kubectl describe svc <service_name>
```
The **<pod_name>, <service_name>)** are the values of the key `metadata.name` in each k8s manifest yaml file.