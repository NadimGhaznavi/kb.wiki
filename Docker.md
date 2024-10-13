# Table of Contents 
* [Installing Docker](#installing-docker)
  * [Setup Access to the Docker Software repository](#setup-access-to-the-docker-software-repository)
  * [Install the Docker Engine](#install-the-docker-engine)
* [Pull a Container Image from DockerHub](#pull-a-container-image-from-dockerhub)
* [Create a Docker Image from a Running Container](#create-a-docker-image-from-a-running-container)
* [List All Running Containers](#List-all-running-containers)
* [List All Containers](#list-all-containers)
* [Delete a Container](#delete-a-container)
* [List all Docker Images](#List-all-docker-images)
* [Delete a Docker Image](#delete-a-docker-image)
* [Login to a Running Docker Container](#login-to-a-running-docker-container)
* [Run a Container](#run-a-container)
* [Create a Container from a Dockerfile](#Create-a-Container-from-a-dockerfile)
  * [Create a Dockerfile](#create-a-dockerfile)
* [Push a Docker image to DockerHub](#push-a-docker-image-to-dockerhub)
* [Links](#links)

# Installing Docker
## Setup Access to the Docker Software repository
```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

## Install the Docker Engine
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# Pull a Container Image from DockerHub
```
sudo docker pull debian
```

# Create a Docker Image from a Running Container
```
docker commit [container ID] [new image name]
```
E.g.
```
docker commit busy_wiles nadimdg/xmrig:auto4
```

# List All Running Containers
```
docker ps
```

## List All Containers
```
docker ps -a
```

## Delete a Container
```
docker rm <container-name>
```

## List all Docker Images
```
docker images
```

## Delete a Docker Image
```
docker rmi <image-name>
```
## Login to a Running Docker Container
```
docker exec -it xmrig-dev /bin/sh
```

## Run a Container
This starts the container and detaches the process from it. 
```
docker run -di --name flast101 alpine:latest
```
Where:
```
-d: detach
-i: interactive
```

# Create a Container from a Dockerfile

## Create a Dockerfile

First create a docker file. An example is shown below:
```
FROM alpine:latest
RUN apk add --no-cache git 
WORKDIR /
CMD ["/bin/sh", "-c", "while true; do sleep 1; done"]
```
Next create an image.
```
sudo mkdir xmrig-run
sudo docker build -t xmrig-run .
```
Create a container and start it up.
```
sudo docker run -di xmrig-run
```

# Push a Docker image to DockerHub
```
docker push nadimdg/xmrig:autostart
```

# Links

* [Official Docker Documentation](https://docs.docker.com/reference/)
  * [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
  * [Docker CLI Reference](https://docs.docker.com/reference/cli/docker/)
* [Official Docker Engine Networking Overview](https://docs.docker.com/engine/network/)
* [Root Priviledges and Docker Containers](https://flast101.github.io/docker-privesc/) - Essential reading!
* [Official Docker Images](https://hub.docker.com/search?image_filter=official&_gl=1*1rsl8ng*_ga*MTI2NjYzMTAwNC4xNzI4MzE1NTMx*_ga_XJWPQMJYHQ*MTcyODMxNTUzMC4xLjEuMTcyODMxNTY2MC4zNS4wLjA.)