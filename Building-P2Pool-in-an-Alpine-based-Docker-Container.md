# Introduction and Scope

This page provides a step-by-step procedure for building and running P2Pool in a Docker container. I happen to use `/opt/prod/docker` as the directory name on my machine that runs docker. You'll see that directory name throughout this procedure, it's arbitrary. You can use any base directory name you want. Just be consistent! :)

The table below shows the build and deployment directory structure that I used.

| Host        | Directory                   | Description
|-------------|-----------------------------|-------------------
| Docker host |`/opt/prod/docker/p2pool/src`| The P2Poool source code is installed here
| Container   |`/opt/p2pool/src`            | The P2Poool source code is installed here
| Docker host |`/opt/prod/docker/utils`     | Scripts to help configure the container environment
| Container   |`/opt/utils`                 | Scripts to help configure the container environment
| Docker host |`/opt/prod/docker/scriopts   | Scripts to start docker containers

When a container is started, the `-v docker_host_dir:container_dir` switch is used to map the *P2Pool source code* and the *P2Pool runtime binaries* from the Docker host to the Docker container. So the Docker runtime containers will have read/write acccess to that directory.

# Pre-Requisites

* This procedure assumes you have the Docker software up and running and that you are able to create, start, stop and remove containers.
* Create the directory structure shown below
```
mkdir -p /opt/prod/docker
mkdir -p /opt/prod/docker/scripts
```

# Download the Alpine:Linux Docker image
On the Docker host machine:
```
sudo docker pull alpine-latest
```

# Download the P2Pool Source Code from GitHub
As the *root* user on the Docker host machine.
```
cd /opt/prod/docker
git clone git@github.com:SChernykh/p2pool
```
You should see output like this:
```
Cloning into 'p2pool'...
remote: Enumerating objects: 10701, done.
remote: Counting objects: 100% (70/70), done.
remote: Compressing objects: 100% (54/54), done.
remote: Total 10701 (delta 19), reused 47 (delta 14), pack-reused 10631 (from 1)
Receiving objects: 100% (10701/10701), 230.49 MiB | 5.17 MiB/s, done.
Resolving deltas: 100% (6776/6776), done.
```
Rename the *p2pool* directory to *src* to reflect the fact that it  contains P2Pool source code, **not** runtime P2Pool binaries.
```
mv /opt/prod/docker/p2pool /opt/prod/docker/src
mkdir /opt/prod/docker/p2pool
mv /opt/prod/docker/src /opt/prod/docker/p2pool
```
# Create a Shell Script to start the P2Pool Dev Container
As the root user, create a shell script called `start-p2pool-dev.sh` in the `/opt/prod/docker/scripts` directory. The contents is shown below:
```
#!/bin/bash
docker run \
	-rm \
	-it \
	--name="p2pool-dev" \
	-v /opt/prod/docker/p2pool:/opt/p2pool \
	-v /opt/prod/docker/utils:/opt/utils \
	alpine:latest
```
Mark the script you just created as executible:
```
sudo chmod 0755 /opt/prod/docker/scripts/start-p2pool-dev.sh
```
# Start the container
Execute the command below, as the root user on the Docker host:
```
/opt/prod/docker/scripts/start-p2pool-dev.sh
```