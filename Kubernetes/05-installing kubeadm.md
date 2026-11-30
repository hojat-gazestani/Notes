# [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)

## Before you begin

+ 2 GB or more of RAM
+ 2 CPUs 
+ Full network connectivity between all machines
+ Unique hostname, MAC address, and product_uuid for every node
+ Certain ports are open `nc 127.0.0.1 6443`
+ Swap disabled.

## Installing kubeadm, kubelet and kubectl

+ install these packages on all of your machines:

+ `kubeadm`: bootstrap the cluster.

+ `kubelet`: runs on all of the machines in your cluster and does things like **starting pods** and containers.

+ `kubectl`: the command line util to talk to your cluster.

```bash
sudo apt-get update
sudo apt-get install -y apt-transport-https ca-certificates curl

#curl -fsSL https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-archive-keyring.gpg
#echo "deb [signed-by=/etc/apt/keyrings/kubernetes-archive-keyring.gpg] https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo apt-key add -
echo "deb https://apt.kubernetes.io/ kubernetes-xenial main" | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
```

## Version and installation notes

The package repository commands in this guide are from an older Kubernetes packaging workflow. Kubernetes package repositories and signing-key procedures have changed over time. Before installing, follow the official kubeadm installation documentation for the exact Kubernetes minor version and operating system. Keep `kubeadm`, `kubelet`, and `kubectl` versions compatible, and plan upgrades deliberately rather than allowing package updates to change cluster components unexpectedly.
