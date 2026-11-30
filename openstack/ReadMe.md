# OpenStack

This section collects OpenStack deployment notes, setup procedures, and validation material. It includes both single-node and multi-node deployment paths, along with a smoke-test reference.

- [Cluster Setup](cluster-setup)
    - [Single Node](cluster-setup/single-node/ReadMe.md)
    - [Multi Node](cluster-setup/multi-node/ReadMe.md)
- [Openstack tests](tests)
    - [Smoke Test](tests/smoke/ReadMe.md)



## 🔗 My connection

**Follow me :)**

[![Site](https://img.shields.io/badge/Hojat-Gazestani-0A66C2?style=for-the-badge&logo=docker&logoColor=white)](https://hojat-gazestani.github.io/) [![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hojat-gazestani/) [![Telegram](https://img.shields.io/badge/telegram-0A66C2?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/+wlNFMHHOQsYyZWJk) [![YouTube](https://img.shields.io/badge/youtube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/channel/UCmYCnN9mmHEcSvfP6ytbnGA)

## Using this section

Start with the deployment path that matches the lab you want to understand. The multi-node material is divided into service-specific steps; follow its own README files for the detailed sequence. Use the smoke-test notes after deployment to check basic service functionality.

## Operational considerations

OpenStack deployments depend on coordinated configuration across identity, database, messaging, compute, networking, image, and storage services. Before adapting a procedure, verify release compatibility, node roles, network interfaces, credentials, and storage assumptions.

Treat these documents as environment-specific technical notes. Validate each step in a test environment and consult the documentation for the OpenStack release you are deploying.
