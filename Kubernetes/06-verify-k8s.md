kubectl version --client && kubeadm version

## Verification

The command shown checks the client and kubeadm versions. For a running cluster, also inspect `kubectl get nodes -o wide`, `kubectl get pods -A`, and `kubectl cluster-info`. Confirm that nodes become `Ready`, system pods are healthy, and the CNI is functioning before deploying workloads.
