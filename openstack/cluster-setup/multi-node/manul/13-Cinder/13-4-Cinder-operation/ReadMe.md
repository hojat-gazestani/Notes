# Xena - Verify Cinder operation

```sh
. admin-openrc

openstack volume service list
```

## Verification notes

Listing Cinder services is a useful first check, but also verify that the expected volume and backup services are enabled and healthy. For an LVM backend, confirm the volume group has free capacity and create a disposable test volume, attach it to a test instance, then detach and delete it after validation. Test backup and restore separately if the backup service is enabled.
