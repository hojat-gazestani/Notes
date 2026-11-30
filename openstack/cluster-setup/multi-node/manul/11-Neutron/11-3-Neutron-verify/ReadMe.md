# Xena - neutron Verify operation

```sh
. admin-openrc

openstack extension list --network
```

## Networking Option 1: Provider networks
```sh
openstack network agent list
```

## Networking Option 2: Self-service networks
```sh
openstack network agent list
```

## Verification notes

Listing extensions and agents is only an initial Neutron health check. Confirm that required agents are alive, report the expected host and configuration, and that provider or self-service network workflows work end to end. For a test network, validate DHCP, metadata, routing, security groups, and external connectivity as applicable. Use disposable resources and record the results.
