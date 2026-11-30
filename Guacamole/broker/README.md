# broker

## Install docker

```shell
sudo apt install docker.io

sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version

```


## Quick connection broker start 
Clone the GIT repository :

~~~bash
git clone "https://github.com/hojat-gazestani/broker.git"
cd broker
./prepare.sh
docker-compose up -d
~~~

Your server should now be available at `https://ip of your server:8443/`. The default username is `guacadmin` with password `guacadmin`.


## Security and deployment notes

The default `guacadmin` credentials shown above are for initial access only. Change them immediately before making the service available to other users. Do not expose the management interface directly to the public internet without appropriate access controls, TLS, firewall restrictions, and a reviewed authentication configuration.

The Docker Compose and installation commands are retained as tutorial material. Check the compatibility and maintenance status of the referenced Compose release and repository before using them on a new host. Review published container images, persistent volumes, exposed ports, and backup requirements before deployment.
