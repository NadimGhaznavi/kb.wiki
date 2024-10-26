# Setting up a Kubernetes Cluster

In the file `/etc/containerd/config.toml`, make sure the line:
```
# disabled_plugins = ["cri"]
```
-is commented out (as shown above). As of the writing of this document, the installer references `registry.k8s.io/pause:3.8` and throws a warning about inconsistency of that version with that used by kubeadm. To resolve this, add the following lines to the same file:
```
[plugins."io.containerd.grpc.v1.cri"]
  sandbox_image = "registry.k8s.io/pause:3.10"
```

Modify the `/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf` file. Here's the updated and complete file:
```
# Note: This dropin only works with kubeadm and kubelet v1.11+
[Service]
Environment="KUBELET_KUBECONFIG_ARGS=--bootstrap-kubeconfig=/etc/kubernetes/bootstrap-kubelet.conf --kubeconfig=/etc/kubernetes/kubelet.conf"
Environment="KUBELET_CONFIG_ARGS=--config=/var/lib/kubelet/config.yaml"
# This is a file that "kubeadm init" and "kubeadm join" generates at runtime, populating the KUBELET_KUBEADM_ARGS variable dynamically
EnvironmentFile=-/var/lib/kubelet/kubeadm-flags.env
# This is a file that the user can use for overrides of the kubelet args as a last resort. Preferably, the user should use
# the .NodeRegistration.KubeletExtraArgs object in the configuration files instead. KUBELET_EXTRA_ARGS should be sourced from this file.
EnvironmentFile=-/etc/default/kubelet
ExecStart=
ExecStart=/usr/bin/kubelet --fail-swap-on=False $KUBELET_KUBECONFIG_ARGS $KUBELET_CONFIG_ARGS $KUBELET_KUBEADM_ARGS $KUBELET_EXTRA_ARGS
```
Note the `--fail-swap-on=False` addition to the last line.

Reload systemd:
```
sudo systemctl daemon-reload
```
Restart kubelet:
```
sudo systemctl stop kubelet
sudo systemctl start kubelet
```

Re-initialize the kubernetes cluster:
```
sudo kubeadm reset
```

Deploy your kubernetes cluster:
```
sudo kubeadm init
```
You should see something like the output below:
```
Your Kubernetes control-plane has initialized successfully!

To start using your cluster, you need to run the following as a regular user:

  mkdir -p $HOME/.kubeIn the file `/etc/containerd/config.toml`, make sure the line:
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config

Alternatively, if you are the root user, you can run:

  export KUBECONFIG=/etc/kubernetes/admin.conf

You should now deploy a pod network to the cluster.
Run "kubectl apply -f [podnetwork].yaml" with one of the options listed at:
  https://kubernetes.io/docs/concepts/cluster-administration/addons/

Then you can join any number of worker nodes by running the following on each as root:

kubeadm join 192.168.0.86:6443 --token 2vydns.rfgis26uvqjpa5w0 \
	--discovery-token-ca-cert-hash sha256:e7b36ec017e36e6fb6cf2829bfd4122c0877ba82cf4c62a08d5eac8036de96d3 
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
    * [Configuring each kubelet in your cluster using kubeadm)[https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)
  * Tasks
    * [Set Kubelet Parameters Via A Configuration File](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
  * Reference
    * [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)

## 3rd Party Kubernetes Resources

* [Kubernetes Networking Explained – Guide for Beginners](https://spacelift.io/blog/kubernetes-networking)