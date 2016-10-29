# Introduction
## General
Collection of commands creating/removing docker images and containers and working with them.

## Explanation
* `\<IMAGEID>/\<IMAGENAME>` id or name of the image want to use
* `\<CONTAINERID>/\<CONTAINERNAME>` id or name of the container want to use

# Images
## Dockerfile
To create a image a simple textfile named `Dockerfile` is needed.
This includes commands to build an image.

    FROM ubuntu:16.04

    MAINTAINER Marcel Jänicke <inpercima@gmail.com>

    RUN echo "Europe/Berlin" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata

    EXPOSE 80

    COPY file.txt /newfile.txt

    ENTRYPOINT ["/path/to/file"]

    CMD ["/path/to/file"]

* `FROM` load an image from the docker hub
* `MAINTAINER` name the maintainer with contact of the image
* `RUN` run a command in the image, use a separate line for each command with `&& \` on the end
* `EXPOSE` define a port t expose
* `COPY` copy files or directory from the host system into the image

## Build

    docker build [-t <NAME>] /path/to/Dockerfile
    docker build -t ubuntu-base .

* `-t \<NAME>` name the image
* `/path/to/Dockerfile` the location of the Dockerfile, is it in the same directory `/path/Dockerfile` can replaced
with `.`

## List

    docker images

## Run

    docker run [-i, -d, -t, -p <PORTS>] <IMAGEID>/<IMAGENAME>
    docker run -i -d -t -p 8080:8081 ubuntu-base

* **-i** starts the images as an interactive container
* **-d** starts the images as an deamon container
* **-p \<PORTS>** bind ports from local to the container
* **-t** maps the console to to the container

## Remove

    docker rmi <IMAGEID>/<IMAGENAME>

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