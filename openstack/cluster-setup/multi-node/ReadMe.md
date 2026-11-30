# OpenStack multi-node deployment

This directory is the entry point for the multi-node OpenStack deployment notes.

The procedure is organized into service-specific steps under the `manul` directory, with a separate Kolla-Ansible area. Follow the relevant deployment path consistently and keep the OpenStack release, operating-system version, node roles, network layout, and configuration values aligned across controllers and compute or storage nodes.

## Before deployment

- Define controller, compute, network, and storage responsibilities.
- Plan management, provider, and API network connectivity before configuring services.
- Verify DNS, time synchronization, host resolution, and name consistency across nodes.
- Protect service credentials and configuration files; do not reuse tutorial passwords in a real environment.
- Confirm compatibility between the OpenStack release, deployment tooling, operating system, and container runtime.

Treat the service instructions as a sequence: validate each stage before moving to dependent services. Test the resulting cloud with the smoke-test material after deployment.
