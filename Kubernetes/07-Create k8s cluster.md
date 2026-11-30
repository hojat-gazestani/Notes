# [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)

```bash
# Pull container images:
    sudo kubeadm config images pull

# initialize cluster
sudo kubeadm init  --apiserver-advertise-address=192.168.56.71 --pod-network-cidr 192.169.0.0/16

mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes

# OR
export KUBECONFIG=/etc/kubernetes/admin.conf

kubectl apply -f https://raw.githubusercontent.com/projectcalico/calico/v3.25.0/manifests/calico.yaml 
kubectl apply -f calico.yaml 
sudo systemctl status kubelet -l
```

```shell
 kubectl completion bash > /etc/bash_completion.d/kubectl

```

```bash
kubectl create -f https://docs.projectcalico.org/manifests/tigera-operator.yaml
wget https://docs.projectcalico.org/manifests/custom-resources.yaml
kubectl create -f custom-resources.yaml
```
[official](https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart)
```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.26.0/manifests/custom-resources.yaml
￼
￼

￼

```

```bash
kubeadm token create --print-join-command
kubeadm join 192.168.56.50:6443 --token hsgmo9.ogxzyianiogtxceq \
	--discovery-token-ca-cert-hash sha256:c53f1aaa3035bb4f122aa6792b607bcc4bf4764c3fd98d3e903d9ab318b110dd

kubectl get pods -n kube-system
```


## Cluster initialization notes

This is a historical kubeadm and Calico setup example. Confirm that the Pod CIDR, API advertise address, node addresses, and Calico IP pool are consistent and do not overlap with host, service, or external networks. Generate a fresh join command with `kubeadm token create --print-join-command`; never publish a live join token or sensitive cluster bootstrap material. The token and certificate hash in the existing transcript should be treated as historical example data, not reused. Review the current Calico installation instructions for the Kubernetes version and networking mode you select.
