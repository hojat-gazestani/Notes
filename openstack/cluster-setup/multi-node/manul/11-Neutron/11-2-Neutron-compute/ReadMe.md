# Xena - Install and configure neutron compute node

```sh
sudo apt install neutron-linuxbridge-agent -y

sudo vim /etc/neutron/neutron.conf 
[DEFAULT]
transport_url = rabbit://openstack:openstack@controller01
auth_strategy = keystone

[keystone_authtoken]
www_authenticate_uri = http://controller01:5000
auth_url = http://controller01:5000
memcached_servers = controller01:11211
auth_type = password
project_domain_name = default
user_domain_name = default
project_name = service
username = neutron
password = openstack

[oslo_concurrency]
lock_path = /var/lib/neutron/tmp
```

## Networking Option 1: Provider networks
```sh
sudo vim /etc/neutron/plugins/ml2/linuxbridge_agent.ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = false

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver

sudo sysctl net.bridge.bridge-nf-call-iptables
sudo sysctl  net.bridge.bridge-nf-call-ip6tables
```

## Networking Option 2: Self-service networks
```sh
sudo vim /etc/neutron/plugins/ml2/linuxbridge_agent.ini
[linux_bridge]
physical_interface_mappings = provider:PROVIDER_INTERFACE_NAME

[vxlan]
enable_vxlan = true
local_ip = OVERLAY_INTERFACE_IP_ADDRESS
l2_population = true

[securitygroup]
enable_security_group = true
firewall_driver = neutron.agent.linux.iptables_firewall.IptablesFirewallDriver

sudo sysctl net.bridge.bridge-nf-call-iptables
sudo sysctl net.bridge.bridge-nf-call-ip6tables
```

## Security and compatibility notes

This compute-node guide must match the controller's Neutron mechanism drivers, network types, physical interface mappings, and security-group configuration. Replace example credentials and interface names, confirm kernel bridge and forwarding settings, and restrict management traffic to trusted networks. Validate the exact configuration options and agent packages for the selected OpenStack release before restarting networking services.
