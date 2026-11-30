# Kubernetes Notes

A practical collection of Kubernetes learning notes, cluster setup procedures, workload examples, platform concepts, and operational experiments.

This directory brings together foundational Kubernetes material and deeper topics such as GitOps, networking, Helm, Ceph-backed disaster recovery, and Velero-based backup workflows.

## Learning path

The numbered guides provide a progression from preparing a lab to deploying and operating workloads.

| Topic | Notes |
|---|---|
| Lab environment | [Vagrant environment](<01-Vagrant.md>), [prerequisites](<02- prerequisites.md>), [container runtimes](<03-Container Runtimes.md>) |
| Troubleshooting and installation | [Debugging container runtime issues](<04-Debugging crtcli.md>), [installing kubeadm](<05-installing kubeadm.md>), [cluster verification](<06-verify-k8s.md>), [creating a cluster](<07-Create k8s cluster.md>) |
| Workloads | [Pods](<08-pods.md>), [ReplicaSets](<09-replicaset.md>), [Deployments](<10-deploy.md>), [Guestbook example](<guessbook.md>) |
| Registry | [Local registry notes](<XX-localRegistery.md>) |
| Access control | [RBAC notes](<xx.rbac.md>) |

## Platform concepts and ecosystem

- [GitOps concepts](<concepts/GitOps.md>)
- [Cilium networking](<concepts/cilium.md>)
- [Flux addon](<addons/flux.md>)
- [Helm introduction](<helm/01-helm.md>) and [additional Helm notes](<helm/02-helm.md>)
- [Kubernetes camp notes](<kubeCamps.md>)

## Backup, disaster recovery, and storage

These notes cover Kubernetes data protection and recovery scenarios:

- [Kubernetes disaster recovery with Ceph RGW and Velero](<11-DR-Kube-CephRGW-Velero.md>)
- [Ceph RGW multisite active-passive](<12-ceph-rgw-multisite-active-passive.md>)
- [Velero backup script](<13-velero-backup-script.md>)

## Manifests and code examples

- [Kubernetes code examples](<kubernetescode/README.md>)
- [Kubernetes manifest examples](<kubernetesmanifest/README.md>)

## Diagrams and lab images

The `Pic/` directory contains the original lab and concept images used by the notes. Keep the existing image files and references together when moving or reorganizing documentation.

## How to use this material

1. Start with the environment and cluster setup guides.
2. Work through the workload notes before moving to platform add-ons.
3. Use the concepts and Helm sections when exploring cluster operations and application packaging.
4. Treat backup and disaster-recovery notes as lab procedures: validate restore workflows, not just backup creation.
5. Check Kubernetes, container runtime, CNI, Helm, Velero, and Ceph version compatibility before reusing commands.

## Operational caution

These documents are accumulated learning notes and lab procedures, not a guarantee that every command is current for every Kubernetes release. Before applying an example to a shared or production cluster, review the target context, namespace, API versions, RBAC permissions, network changes, storage impact, and rollback plan.

Commands that delete resources, change cluster networking, modify storage, or alter access control deserve particular care. Test them in a disposable environment first and keep recoverable configuration backups.
