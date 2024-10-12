# Introduction and Scope

This page provides a step-by-step procedure for building and running P2Pool in a Docker container. I happen to use `/opt/prod/docker` as the directory name on my machine that runs docker. You'll see that directory name throughout this procedure, it's arbitrary. You can use any base directory name you want. Just be consistent! :)

Some directory names are arbitrary. The table below shows the build and deployment directory structure used.

| Host        | Directory       | Description
|-------------|-----------------|-------------------
* The `/opt/p2pool/src` directory will hold the P2Poool source code.
* The `/opt/p2pool/prod` directory will hold the P2Poool source code. 



This procedure assumes you have the Docker software up and running and that you are able to create, start, stop and remove containers.

# Download the Alpine:Linux Docker image
On the Docker host machine:
```
sudo docker pull alpine-latest.
```

# Download the P2Pool Source Code from GitHub
On the Docker host machine:
```
sudo mkdir -p /opt/prod/docker
sudo cd /opt/prod/docker
sudo git clone git@github.com:SChernykh/p2pool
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


# Create a Directory on the Docker Host to house the P2Pool software

On the Docker host machine:
```
sudo mkdir /opt/prod/docker/p2poool
```

