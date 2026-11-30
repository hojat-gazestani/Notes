## Message queue

### controller
```shell

sudo apt install -y rabbitmq-server

sudo rabbitmqctl add_user openstack openstack

sudo  rabbitmqctl set_permissions openstack ".*" ".*" ".*"
```

## Compatibility, security, and operational notes

This example configures RabbitMQ for OpenStack using a demonstration account and grants broad permissions to that account. Do not reuse the sample password. Use a unique strong secret, restrict RabbitMQ listeners to trusted service networks, enable appropriate transport security, and review user permissions. Validate the RabbitMQ version and configuration against the selected OpenStack release.
