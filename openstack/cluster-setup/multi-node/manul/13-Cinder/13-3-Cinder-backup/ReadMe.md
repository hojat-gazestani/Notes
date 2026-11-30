# Xena - Install and configure cinder on backup service on Block Storage node
```sh
sudo apt install cinder-backup -y

sudo vim  /etc/cinder/cinder.conf
[DEFAULT]
backup_driver = cinder.backup.drivers.swift.SwiftBackupDriver
backup_swift_url = SWIFT_URL

openstack catalog show object-store

service cinder-backup restart
```

## Backup and compatibility notes

This example configures the Cinder backup service to use Swift. Verify that the object-store service is deployed, its endpoint and credentials are configured securely, and the backup driver is supported by the selected OpenStack release. Replace `SWIFT_URL` with the correct endpoint and protect backup credentials. Test restoration, not just backup creation; a successful backup job alone does not prove recoverability.
