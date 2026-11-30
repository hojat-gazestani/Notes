# Infrastructure Engineering Notes

A practical knowledge base for infrastructure, cloud platforms, systems engineering, networking, automation, and related technologies.

This repository brings together technical notes, command references, configuration examples, tutorials, troubleshooting records, and hands-on experiments collected while learning and working with infrastructure systems.

The material is organized by technology so that individual topics can be explored independently.

## Topics

| Area | Contents |
|---|---|
| Cloud platforms | [AWS](./AWS/), [Azure DevOps](./AzureDevOps/), [Google Cloud Platform](./GCP/), [OpenStack](./openstack/) |
| Containers and orchestration | [Containers](./Container/), [Kubernetes](./Kubernetes/), [Microservices](./microservice/) |
| Linux and operating systems | [Linux](./linux/), [Backup](./backup/) |
| Infrastructure as Code and automation | [Ansible](./Ansible/), [Puppet](./puppet/), [Terraform](./terraform/), [Vagrant](./vagrant.md) |
| Networking and virtualization | [Networking](./network/), [KVM](./kvm/), [pfSense](./Pfsense/), [HAProxy](./haproxy/) |
| Delivery and collaboration | [Git](./git/), [GitLab](./Gitlab/), [Jenkins](./Jenkins/), [Jira](./Jira/), [Guacamole](./Guacamole/), [Mattermost](./mattermost/) |
| Observability and security | [Observability](./observability/), [ELK](./elk/), [Wazuh](./wazuh/) |
| Data and storage | [Databases](./Database/), [SQL](./SQL/), [Redis](./redis/), [MinIO](./minio/), [Hadoop](./hadoop/) |
| Application and machine learning topics | [Nginx](./nginx/), [DevNet](./DevNet/), [Machine Learning](./machine-learning/), [MLOps](./mlops/) |

## What you will find here

Depending on the topic, the repository contains:

- **Practical procedures** — installation, setup, administration, and maintenance steps.
- **Configuration examples** — service, network, infrastructure, and platform configuration.
- **Command references** — commands and workflows used for day-to-day operations.
- **Troubleshooting notes** — observations, investigation steps, and solutions to technical problems.
- **Concepts and experiments** — explanations and lab work used to understand how systems behave.

## How to use the repository

1. Start with the topic directory in the index above.
2. Open the Markdown files in that directory to explore individual subjects.
3. Follow the examples in a lab or other suitable test environment before applying them to shared or production systems.
4. Check the software version and operating-system assumptions before reusing a command or configuration.

Some directories contain their own README files or more detailed indexes. Where available, use those to navigate deeper into a topic.

## Notes on accuracy and safe use

This repository is a working technical knowledge base, not a claim that every example is a current, production-ready runbook. Notes may reflect the software versions, environments, and learning context in which they were originally written.

Before using an example in a real environment:

- Verify compatibility with the versions you are running.
- Review commands for their impact, especially commands involving storage, networking, access control, and deletion.
- Replace example credentials, addresses, domains, and other environment-specific values with appropriate values for your environment.
- Do not commit passwords, tokens, private keys, or other secrets.

## Maintenance approach

The original notes, manuals, diagrams, and tutorial references are kept as part of the repository's history and learning material. Improvements should make the collection easier to navigate while preserving the original technical context and references.

---

*Organized by technology; maintained as a practical reference for continuous infrastructure engineering learning.*
