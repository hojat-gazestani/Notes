
This directory contains a Docker Compose-based Apache Guacamole setup reference.

The original deployment source and commands are retained below.

[git](https://github.com/boschkundendienst/guacamole-docker-compose)
```shell
git clone "https://github.com/boschkundendienst/guacamole-docker-compose.git"
cd guacamole-docker-compose
./prepare.sh
docker-compose up -d
```

## Deployment notes

Before running the stack, review the Compose file, exposed ports, authentication configuration, database settings, and persistent volumes. Confirm that default or example credentials are replaced and that remote access is protected by appropriate network controls and TLS.

The commands may need adjustment for the Docker Compose version installed on your host. Validate the deployment in a test environment before exposing it to users.
