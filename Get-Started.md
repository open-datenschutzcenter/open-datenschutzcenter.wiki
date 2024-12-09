# Docker Compose Installation of the Open Datenschutzcenter

The easiest way to install the ODC is by using the pre-configured Dockerimages and the provided config files.
The Dockerfile will setup the Application together with a __Treafik Load Balancer__, __MySQL Database__, and __Keycloak__

The Repo for the Docker-Compose Configuration can be found here: [Docker-Compose Repo](https://git.h2-invent.com/Datenschutzcenter/Docker-Compose)

## Installation of Open Datenschutzcenter
Use the root user to setup docker and the Open Datenschutzcenter
```sh
su root
```

First, this code will configure an apt repository and install docker and docker-compose. You need to install Docker and Docker-Compose in the latest version.
```sh
wget https://git.h2-invent.com/Meetling/Docker-Compose/raw/branch/main/installDocker.sh 
bash installDocker.sh
rm installDocker.sh
```

Second, this code will setup the configs for docker-compose and deploys the container
```sh
wget https://git.h2-invent.com/Datenschutzcenter/Docker-Compose/raw/branch/main/setup.sh
bash setup.sh
rm setup.sh
```

Third, this code will move you into the config directory and compose the container
```sh
cd /opt/odc
docker-compose up -d
```

Fourth, you must setup your DNS or local Hosts file to point the Domain to your server. You can use your DNS Server to add the URL for the Open Datenschutzcenter or add your DNS entry in the local computer, server
```sh
# /etc/hosts
127.0.0.1       dev.domain.de
```

## External Load Balancer
To use an external Load Balancer, you can use the following Docker-Compose file which configures the Containers to use Host Ports, so you can use the published ports in the Upstream Config of e.g. NGINX or HaProxy
* [docker-compose.cluster.yml](https://git.h2-invent.com/Datenschutzcenter/Docker-Compose/src/branch/main/.docker-compose.cluster.yml)

## Working directory
The setup script will clone and add files into the directory /opt/odc.

You can run the composer command inside this directory again to update the containers or check the variables which are used to setup the containers.

```sh
cd /opt/odc
```
Following Files are important and have been changed and setup with the script:
* .env.local
* docker.config
* docker-compose.yml


## Add additional custom configs

To add additional custom environment variables, you can add a file .env.custom and add your variables there.
This file will not be changed from the setup script and will be used inside all containers to overwrite the existing .env and .env.local.
All environment variables can be found inside the Git Repository: [Open Datenschutzcenter](https://github.com/H2-invent/open-datenschutzcenter/blob/master/.env)
```sh
# cat .env.custom

MAILER_DSN='smtps://<username>:<password>@<smtpHost>:<smtpPort>'
registerEmailAdress=register@local.local
registerEmailName=Datenschutzcenter
defaultEmailAdress=test@test.com
defaultEmailName=test
AKADEMIE_EMAIL=akademie@lokal.lokal
DEFAULT_EMAIL=notification@lokal.lokal
DEV_EMAIL=dev@lokal.lokal
SUPPORT_MAIL=support@lokal.lokal

imprint=https://h2-invent.com/imprint
dataPrivacy=https://h2-invent.com/gdpr
superAdminRole=odc-super-admin

CRON_TOKEN=token
```