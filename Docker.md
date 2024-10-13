# Table of Contents 
* [Installing Docker](#installing-docker)
  * [Setup Access to the Docker Software repository](##setup-access-to-the-docker-software-repository)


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

# Install the Docker Engine
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# Pull a Container Image from Dockerhub
```
sudo docker pull debian
```

# Docker Operations

## Commit a snapshot of a running container and save it a docker image
```
docker commit [container ID] [new image name]
```
E.g.
```
docker commit busy_wiles nadimdg/xmrig:auto4
```

## List all running containers
```
docker ps
```

## List all containers
```
docker ps -a
```

## Delete a container
```
docker rm <container-name>
```

## List all docker images
```
docker images
```

## Delete a docker image
```
docker rmi <image-name>
```
## Login to a running docker container
```
docker exec -it xmrig-dev /bin/sh
```

## Run a container:
```
docker run -di --name flast101 alpine:latest
```
Where:
```
-d: detach
-i: interactive
```

## Create a Dockerfile

TBD THIS DOESN'T WORK!!!!

First create a docker file. An example is shown below:
```
FROM alpine:latest
RUN apk add --no-cache git 
WORKDIR /
CMD ["/bin/sh", "-c", "while true; do sleep 1; done"]
```
Next create an image.
```
mkdir xmrig-run
sudo docker build -t xmrig-run .
```
Create a container and start it up.
```
docker run -d xmrig-run
```

# Push a Docker image to docker.hub
```
docker push nadimdg/xmrig:autostart
```

# Links

* [Root Priviledges and Docker Containers](https://flast101.github.io/docker-privesc/) - Essential reading!
* [Official Docker Images](https://hub.docker.com/search?image_filter=official&_gl=1*1rsl8ng*_ga*MTI2NjYzMTAwNC4xNzI4MzE1NTMx*_ga_XJWPQMJYHQ*MTcyODMxNTUzMC4xLjEuMTcyODMxNTY2MC4zNS4wLjA.)