# Xena - nova Verify operation

```sh
. admin-openrc

openstack compute service list

openstack catalog list

openstack image list

sudo nova-status upgrade check
```

## Verification notes

These commands provide a basic service and catalog check, not a complete Nova acceptance test. Also verify that compute services are up, hypervisors are visible, cells and hosts are mapped correctly, and a disposable test instance can be scheduled and reached. Record command output and environment details so that failures can be diagnosed reproducibly. Confirm the status command and options supported by your installed Nova release.
