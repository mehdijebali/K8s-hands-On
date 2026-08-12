# Container Initialization in K8s
In this Lab, we will study container initialization in K8s.
Init Containers are specialized containers that run before app containers in a Pod. Init Container runs only once during the start-up process of Pod. It can contain utilities or setup scripts not present in an app image. in fact, user can define N Number of Init Containers in Pod so we offer a mechanism to block or delay app container startup until a set of preconditions are met. 
Init containers can securely run utilities or custom code that would otherwise make an app container image less secure.
## Instructions
In fact, we will create initcontainer **busybox** that checks whether the associate service is active or not.
1. Clone the project 
```
git clone https://github.com/mehdijebali/K8s_Container_Init_Lab.git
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
The **<pod_name>, <service_name>** are the values of the key `metadata.name` in each k8s manifest yaml file.