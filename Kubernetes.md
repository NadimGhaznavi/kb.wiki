# Table of Contents

* [Clusters](#clusters)
  * [View Cluster Configuration](#view-cluster-configuration)
  * [View Cluster Events](#view-cluster-events)
* [Deployments](#deployments)
  * [Create a New Deployment](#create-a-new-deployment)
  * [View Deployments](#view-deployments)
  * [Delete a Deployment](#delete-a-deployment)
* [Pods](#pods)
  * [View Pods](#view-pods)
* [Containers](#containers)
  * [View Application Logs for a Container](#view-application-logs-for-a-container)
* [Services](#services)
  * [Expose a Pod Service](#expose-a-pod-service)
  * [View Existing Services](#view-existing-services)
  * [Delete a Pod Service](#delete-a-pod-service)
* [Links](#links)
  * [Official Kubernetes Documentation](#official-kubernetes-documentation)
  * [Third Party Kubernetes Resources](#third-party-kubernetes-resources)

# Clusters

## View Cluster Configuration
```
kubectl config view
```

## View Cluster Events
```
kubectl get events
```
Sample output is shown below:
```
LAST SEEN   TYPE     REASON              OBJECT                             MESSAGE
16m         Normal   Scheduled           pod/hello-node-66d457cb86-s4kcw    Successfully assigned default/hello-node-66d457cb86-s4kcw to minikube
16m         Normal   Pulling             pod/hello-node-66d457cb86-s4kcw    Pulling image "registry.k8s.io/e2e-test-images/agnhost:2.39"
16m         Normal   Pulled              pod/hello-node-66d457cb86-s4kcw    Successfully pulled image "registry.k8s.io/e2e-test-images/agnhost:2.39" in 14.459s (14.459s including waiting). Image size: 126872991 bytes.
16m         Normal   Created             pod/hello-node-66d457cb86-s4kcw    Created container agnhost
16m         Normal   Started             pod/hello-node-66d457cb86-s4kcw    Started container agnhost
16m         Normal   SuccessfulCreate    replicaset/hello-node-66d457cb86   Created pod: hello-node-66d457cb86-s4kcw
16m         Normal   ScalingReplicaSet   deployment/hello-node              Scaled up replica set hello-node-66d457cb86 to 1
```
# Deployments

## Create a New Deployment
The command below shows how to run a test container image that includes a web server.
```
kubectl create deployment hello-node --image=registry.k8s.io/e2e-test-images/agnhost:2.39 -- /agnhost netexec --http-port=8080
```

## View Deployments
```
kubectl get deployments
```
Sample output is shown below:
```
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
hello-node   1/1     1            1           1m
```
## Delete a Deployment
```
kubectl delete deployment hello-node
```

# Pods

## View Pods
```
kubectl get pods
```
Sample output is shown below:
```
NAME                          READY   STATUS    RESTARTS   AGE
hello-node-66d457cb86-s4kcw   1/1     Running   0          14m
```

# Containers

## View Application Logs for a Container
```
kubectl logs <pod-name>
```
E.g.
```
$ kubectl get pods
NAME                          READY   STATUS    RESTARTS   AGE
hello-node-66d457cb86-s4kcw   1/1     Running   0          23m

$ kubectl logs hello-node-66d457cb86-s4kcw
I1226 09:27:52.095289       1 log.go:195] Started HTTP server on port 8080
I1226 09:27:52.096278       1 log.go:195] Started UDP server on port  8081
$ 
```

# Services

## Expose a Pod Service

By default, a Pod is only accessible by its internal IP address within the Kubernetes cluster. To make a container accessible from outside the Kubernetes virtual network, you have to expose the Pod as a Kubernetes [service](https://kubernetes.io/docs/concepts/services-networking/service/).

E.g.
```
kubectl expose deployment hello-node --type=LoadBalancer --port=8080
```
The `--type=LoadBalancer` flag indicates that you want to expose your service outside of the cluster.

In the example above, the application code inside the test image listens on TCP port 8080.

## View Existing Services
```
kubectl get services
```
Sample output is shown below:
```
NAME         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
hello-node   LoadBalancer   10.97.165.202   <pending>     8080:30713/TCP   47s
kubernetes   ClusterIP      10.96.0.1       <none>        443/TCP          10h
```
On cloud providers that support load balancers, an external IP address would be provisioned to access the Service. On minikube, the LoadBalancer type makes the Service accessible through the minikube service command.

Run the following command:
```
minikube service hello-node
```
This opens up a browser window that serves your app and shows the app's response.

## Delete a Pod Service
```
kubectl delete service hello-node
```

# Links

## Official Kubernetes Documentation

* [Official Kubernetes Documentation Homepage](https://kubernetes.io/docs/home/)

* [Bootstrapping clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
  * [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

* [Glossary](https://kubernetes.io/docs/reference/glossary)

* Setup
  * [Configuring each kubelet in your cluster using kubeadm](https://kubernetes.io/docs/setup/production-
environment/tools/kubeadm/kubelet-integration/)

* Tasks
  * [Set Kubelet Parameters Via A Configuration File](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
  * Configure Pods and Containers
    * [Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
  * Managing Secrets
    * [Managing Secrets using kubectl](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl)
  * Run Application
    * [Run a Single-Instance Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/)
  * [Getting started](https://kubernetes.io/docs/setup/)
    * [Production environment](https://kubernetes.io/docs/setup/production-environment/)
      * [Installing Kubernetes with deployment tools](https://kubernetes.io/docs/setup/production-environment/tools/)
        * [Bootstrapping clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
          * [Creating Highly Available Clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/high-availability/)

* Reference
  * [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)

* [Tutorials](https://kubernetes.io/docs/tutorials/)
  * [Hello MiniKube](https://kubernetes.io/docs/tutorials/hello-minikube/)

## Third Party Kubernetes Resources

* [Kubernetes Networking Explained – Guide for Beginners](https://spacelift.io/blog/kubernetes-networking)