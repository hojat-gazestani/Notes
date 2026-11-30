### Ubuntu 20.04
```shell
sudo add-apt-repository cloud-archive:xena
sudo add-apt-repository cloud-archive:wallaby
sudo add-apt-repository cloud-archive:victoria
```

### 18.04 LTS 
```shell
sudo add-apt-repository cloud-archive:ussuri
```

### Ubuntu 16.04
```shell
sudo add-apt-repository cloud-archive:queens
sudo add-apt-repository cloud-archive:pike
```

### test
```shell
sudo apt install nova-compute -y
sudo apt install python3-openstackclient -y
```


## Compatibility, security, and operational notes

These package repository examples refer to older Ubuntu releases and OpenStack Cloud Archive series. Treat them as historical Xena-era notes, not as instructions for a current Ubuntu release. Before adding a repository, verify the OpenStack release support matrix and archive availability for your exact Ubuntu version. Avoid mixing multiple Cloud Archive series on one host. Test package installation on a disposable system first.
