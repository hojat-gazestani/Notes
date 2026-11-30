## Memcached for Ubuntu

### controller
* 16.04
```shell
sudo apt install memcached python-memcache
```

* 18.04
```shell
sudo apt install memcached python3-memcache etcd   -y 
```
```shell
sudo vim /etc/memcached.conf
-l 172.16.50.41
```
### Finalize installation
```shell
sudo service memcached restart
```

## Compatibility, security, and operational notes

This is a historical Memcached configuration example. Verify the supported package and Python client package for the target Ubuntu and OpenStack versions; package names shown for older releases may no longer be appropriate. Bind Memcached only to a trusted management interface, restrict network access, and avoid exposing it to untrusted clients. Review current OpenStack guidance for cache authentication and transport protection where supported.
