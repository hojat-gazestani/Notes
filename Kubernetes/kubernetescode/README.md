# kubernetescode

This directory contains Kubernetes-related code examples and supporting material.

Use the files here to explore how Kubernetes resources and application components are represented or managed through code. Check the Kubernetes API version and the cluster version before applying manifests or running examples.

## Safe workflow

- Inspect the target namespace and cluster context before making changes.
- Review permissions and service-account access.
- Validate configuration before applying it to a shared cluster.
- Prefer a disposable development cluster for experiments that create, modify, or delete resources.
