# OpenStack single-node deployment

This directory is the entry point for the single-node OpenStack installation notes.

A single-node deployment is useful for learning, functional testing, and small lab environments. It does not provide the failure isolation or capacity of a multi-node production architecture.

## Before deployment

- Check the supported operating system and OpenStack release combination.
- Confirm that the host has sufficient CPU, memory, and storage for the selected services.
- Plan management and provider networking, including bridge and interface requirements.
- Verify DNS and time synchronization.
- Use unique credentials and protect configuration files containing secrets.

After installation, validate service health and basic workflows. Do not assume that a successful lab deployment is suitable for production without a separate availability, security, backup, and capacity design.
