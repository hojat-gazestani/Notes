Network Time Protocol (NTP)
============================

### Controller node
```shell
sudo apt install chrony -y
sudo yum install chrony -y

sudo vim /etc/chrony/chrony.conf
server _NTP_SERVER_ iburst
allow 172.16.50.0/24
```

```shell
sudo systemctl enable chronyd.service
sudo systemctl start chronyd.service
```

### Other nodes
```shell
sudo apt install chrony -y

sudo vim /etc/chrony/chrony.conf
server _controller01_ iburst
```

```shell
sudo systemctl enable chronyd.service
sudo systemctl start chronyd.service
```

### Verify operation
```shell
sudo chronyc sources
```



## Compatibility, security, and operational notes

This is a historical Xena-era NTP setup example. Confirm the supported Ubuntu release, Chrony package, and service unit name for your operating system. Replace the sample NTP server, controller name, and subnet with your actual time source and management network. Ensure all OpenStack nodes use a consistent, reliable time source; clock drift can disrupt authentication and distributed service coordination. Validate synchronization with `chronyc tracking` and `chronyc sources`.
