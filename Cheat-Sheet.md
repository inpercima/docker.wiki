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
* `docker build [-t <NAME>] /path/to/Dockerfile`
 * `-t <NAME>` name the image
 * `/path/to/Dockerfile` the location of the Dockerfile, is it in the same directory `/path/Dockerfile` can replaced
with `.`
* `docker run [-i, -d, -t, -p <PORTS>] <IMAGE-ID/NAME>`
 * `-i` starts the images as an interactive container
 * `-d` starts the images as an deamon container
 * `-p <PORTS>` bind ports from local to the container
 * `-t` maps the console to to the container
* `docker images` list all images
* `docker rmi <IMAGE-ID/NAME>` delete an image

# Containers
## List
    
    docker ps [-a]

* **-a** list all containers, started and also stoped

## Start

    docker start <CONTAINERID>/<CONTAINERNAME>

## Stop

    docker stop <CONTAINERID>/<CONTAINERNAME>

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

## Logs

    docker logs <CONTAINERID>/<CONTAINERNAME>

Some logs are mapped to the docker logs.

## Inspect

    docker inspect <CONTAINERID>/<CONTAINERNAME>

Get some informtion about a container.