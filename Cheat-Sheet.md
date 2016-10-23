# Introduction
## General
Collection of commands and information creating docker images and containers and working with them.

## Explanation
* **\<IMAGEID>/\<IMAGENAME>** id or name of the image which want to interact
* **\<CONTAINERID>/\<CONTAINERNAME>** id or name of the container which want to interact

# Images
## Dockerfile
To create a image a simple textfile named `Dockerfile` is needed.
This includes commands to build an image.

    FROM ubuntu:16.04

    MAINTAINER Marcel Jänicke <inpercima@gmail.com>

    RUN echo "Europe/Berlin" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata

    EXPOSE 80

    ADD file.txt /newfile.txt

* **FROM** load an image from the docker hub with
* **MAINTAINER** name the maintainer of the image
* **RUN** run a command to set some configuration, use a separate line for each command
* **EXPOSE** define a port to watch
* **ADD** add files or directory from the local system into the container

## Build

    docker build -t ubuntu-base /path/to/Dockerfile
    docker build -t ubuntu-base .

* **-t \<NAME>** name the image
* **/path/to/Dockerfile** the location of the Dockerfile, is it in the same directory `/path/Dockerfile` can replaced
with `.`

## List

    docker images

## Run

    docker run -i -d -t -p 8080:8081 <IMAGEID>/<IMAGENAME>

* **-i** [optional] starts the images as an interactive container
* **-d** [optional] starts the images as an deamon container
* **-p \<PORTS>**[optional]  bind ports from local to the container
* **-t** [optional] maps the console to to the container

## Remove

    docker rmi <IMAGEID>/<IMAGENAME>

# Containers
## List
    
    docker ps -a

* **-a** [optional] list all containers, started and stoped, without started are listed only

## Start

    docker start <CONTAINERID>/<CONTAINERNAME>

## Stop

    docker stop <CONTAINERID>/<CONTAINERNAME>

## Remove

    docker rm -f <CONTAINERID>/<CONTAINERNAME>

* **-f** [optional] removes the container forced, usefull if the container should be removed while running