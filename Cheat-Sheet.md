# Introduction
Collection of commands creating/removing docker images and containers and working with them.

# Preparation
To create a image a configuration file (a simple textfile) named `Dockerfile` is needed. Mostly it is in the same directory working on.
This includes commands to build an image.

    FROM ubuntu:16.04

    MAINTAINER Marcel Jänicke <inpercima@gmail.com>

    ARG port=80

    RUN echo "Europe/Berlin" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata

    EXPOSE $port

    COPY file.txt /newfile.txt

    ENTRYPOINT ["/path/to/runfile"]

    CMD ["/path/to/runfile"]

* `FROM` load a base image from the docker hub
* `MAINTAINER` name the author with contact of the image
* `ARG` defines a variable for build-time
* `RUN` run a command in the image, use a separate line for each command with `&& \`
* `EXPOSE` define a port the container listen
* `COPY` copy files or directory from the host system into the image
* `ENTRYPOINT` defines a file which run with the container
* `CMD` defines a file which run with the container

# Images
* `docker build -t <NAME> /path/to/Dockerfile` creates a docker image
 * `-t <NAME>` name the image
 * `/path/to/Dockerfile` the location of the Dockerfile, is it in the same directory `/path/Dockerfile` can replaced
with `.`

    docker build -t ubuntu-base .

* `docker run [-i, -d, -t, -p <PORTS>] <IMAGE-ID/NAME>` run a docker image
 * `-i` starts the images as an interactive container
 * `-d` starts the images as an deamon container
 * `-p <PORTS>` bind ports from local to the container
 * `-t` maps the console to to the container


    docker run -it -d -p 8080:8081 ubuntu-base

* `docker images` list all images
* `docker rmi <IMAGE-ID/NAME>` delete an image

# Containers
* `docker start <CONTAINER-ID/NAME>` starts a container
* `docker stop <CONTAINER-ID/NAME>` stops a container
* `docker logs <CONTAINER-ID/NAME>` gets mapped logs from the container
* `docker inspect <CONTAINER-ID/NAME>` gets some information about the container
    
    docker ps [-a]

* **-a** list all containers, started and also stoped

## Remove

    docker rm [-f] <CONTAINERID>/<CONTAINERNAME>

* **-f** removes the container forced, usefull if the container should be removed while running

## Attach

    docker attach <CONTAINERID>/<CONTAINERNAME>

With this command interacting with a started shell is possible. It uses the existing instance. To detach use `Ctrl`+`P`+`Q`.

## Exec

    docker exec -i -t <CONTAINERID>/<CONTAINERNAME> /bin/bash

Similar to attach with exec it is possible to interact with a shell. The difference is that a new instance is created. To detach use `Ctrl`+`P`+`Q`.

* **-i** interactive container
* **-t** maps the console to to the container