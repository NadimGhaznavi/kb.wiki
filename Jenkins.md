### Introduction and Scope

The leading open source automation server, Jenkins provides hundreds of plugins to support building, deploying and automating any project.

This page documents the processes around installing and configuring Jenkins in a container using [Docker](/NadimGhaznavi/kb/wiki/Docker). This page assumes that [Docker](/NadimGhaznavi/kb/wiki/Docker) is up and running on your system.

### Downloading and Intalling Jenkins into a Container

As root issue the command below to pull down the latest, stable Jenkins release in a container.
```
docker pull jenkins/jenkins:lts-jdk17
```

### Links

* [Jenkins Homepage](https://www.jenkins.io/)
* [Jenkins Documentation](https://www.jenkins.io/doc/)
* [Jenkins Container Download Page](https://hub.docker.com/r/jenkins/jenkins)