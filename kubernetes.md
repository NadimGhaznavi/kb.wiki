# Setting up a Kubernetes Cluster

## Update config.toml 
In the file `/etc/containerd/config.toml`, you need to make sure the *cri* plugin is not disabled. Additionally, as of the writing of this document, the installer references `registry.k8s.io/pause:3.8` and throws a warning about inconsistency of that version with that used by kubeadm. To resolve this, add the following lines to the same file:
```
# disabled_plugins = ["cri"]
[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"
```

## Update 10-kubeadm.conf 

Modify the `/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf` file. 

Old line:
```
ExecStart=/usr/bin/kubelet $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
```
New line:
```
ExecStart=/usr/bin/kubelet --fail-swap-on=False $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
```

## Reload systemd
```
sudo systemctl daemon-reload
```

## Restart kubelet
Restart kubelet:
```
sudo systemctl stop kubelet
sudo systemctl start kubelet
```

## Restart containerd
```
sudo systemctl stop containerd
sudo systemctl start containerd
```

## Set the KUBECONFIG environment variable
Add the following line to the end of the root user's .bashrc file (`/root/.bashrc`):
```
export KUBECONFIG=/etc/kubernetes/admin.conf
```
Execute the same `export` command on the command line to make sure the environment variable is set for the current session.

## Disable swap on all nodes
```
swapoff -a
```

## Disable swap in the fstab file
Comment out the line for the *swap* partion in the `/etc/fstab` file e.g. 
```
#/dev/mapper/sally--vg-swap_1 none            swap    sw              0       0
```
Note that the actual name will vary depending on your unique deployment.

## Reset the cluster
```
kubeadm reset
rm -rf /etc/cni/net.d
```

## Initialize the cluster
```
sudo kubeadm init --pod-network-cidr=10.10.0.0/16 --apiserver-advertise-address=192.168.0.86
```
You should see something like the output below:
```

```

The next step involves choosing a networking framework for K8. I've chosen *calico*. You need to grab the `calico.yaml` file and then use it to select *calico* as the networking framework. Execute the commands below as the root user:
```
curl https://raw.githubusercontent.com/projectcalico/calico/v3.28.2/manifests/calico.yaml -O
kubectl apply -f calico.yaml 
```


# Links

## Official Kubernetes Documentation
* [Official Kubernetes Documentation Homepage](https://kubernetes.io/docs/home/)
  * [Bootstrapping clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
    * [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
  * Setup
    * [Configuring each kubelet in your cluster using kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)
  * Tasks
    * [Set Kubelet Parameters Via A Configuration File](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
    * Run Application
      * [Run a Single-Instance Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/)
    * Managing Secrets
      * [Managing Secrets using kubectl](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl)
  * Reference
    * [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)

## 3rd Party Kubernetes Resources

* [Kubernetes Networking Explained – Guide for Beginners](https://spacelift.io/blog/kubernetes-networking)