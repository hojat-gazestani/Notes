# kubernetesmanifest

This directory contains Kubernetes manifest examples.

Kubernetes manifests describe resources such as Pods, Deployments, Services, ConfigMaps, Secrets, and other cluster objects. Treat each manifest as an example to inspect and adapt to the target cluster rather than applying it blindly.

## Suggested validation workflow

```bash
kubectl config current-context
kubectl diff -f <manifest-or-directory>
kubectl apply --dry-run=server -f <manifest-or-directory>
```

Review namespaces, image references, resource requests and limits, probes, security contexts, RBAC permissions, and storage settings before applying manifests. Avoid committing real credentials or secret values.
