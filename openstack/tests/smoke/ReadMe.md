# OpenStack smoke tests

This directory is the entry point for smoke-test notes used to perform basic validation after an OpenStack deployment.

A smoke test should verify that the core cloud services are reachable and that a simple end-to-end workflow works. The exact checks depend on the OpenStack release, enabled services, and lab configuration.

## Suggested validation areas

- Authentication: obtain a token with the intended project and user.
- Images: list available images and verify image metadata.
- Compute: check service status and, where appropriate, launch a small test instance.
- Networking: verify networks, subnets, routers, and connectivity for the test instance.
- Block storage: check volume service health and perform a disposable volume workflow if Cinder is enabled.
- Dashboard and APIs: confirm the configured endpoints respond as expected.

Record the environment, command output, expected result, and any failure symptoms. Use disposable resources for tests and clean them up only after confirming they are not needed for further investigation.
