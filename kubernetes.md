Modify the `/usr/lib/systemd/system/kubelet.service.d/10-kubeadm.conf` file. Here's the updated, complete, file:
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

Make sure the 

```
cat /etc/containerd/config.toml
```

# Links

* [Official Kubernetes Documentation](https://kubernetes.io/docs/home/)
  * [Bootstrapping clusters with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/)
    * [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
  * Setup
    * [Configuring each kubelet in your cluster using kubeadm)[https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/kubelet-integration/)
  * Tasks
    * [Set Kubelet Parameters Via A Configuration File](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)
  * Reference
    * [Command line tool (kubectl)](https://kubernetes.io/docs/reference/kubectl/)