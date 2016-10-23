# Introduction
## General
Collection of commands and information creating docker images and containers and working with them.

## Explanation
* **<IMAGEID>/<IMAGENAME>** id or name of the image which want to interact
* **<CONTAINERID>/<CONTAINERNAME>** id or name of the container which want to interact

# All about images
## Prepare
### Dockerfile
To create a image a simple textfile named `Dockerfile` is needed.
This includes commands to build an image.

    FROM ubuntu:16.04

    MAINTAINER Marcel Jänicke <inpercima@gmail.com>

    RUN echo "Europe/Berlin" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata

    EXPOSE 80

    ADD file.txt /newfile.txt

### Commands
* **FROM** load an image from the docker hub with
* **MAINTAINER** name the maintainer of the image
* **RUN** run a command to set some configuration, use a separate line for each command
* **EXPOSE** define a port to watch
* **ADD** add files or directory from the local system into the container

## Build
### Command

    docker build -t ubuntu-base /path/to/Dockerfile
    docker build -t ubuntu-base .

### Options
* **-t <NAME>** name the image like `-t ubuntu-base`
* **/path/to/Dockerfile** the location of the Dockerfile, is it in the same directory `/path/Dockerfile` can replaced
with `.`

## List

    docker images

## Run
### Command

    docker run -i -d -t -p 8080:8081 <IMAGEID>/<IMAGENAME>

## options
* **-i** starts the images as an interactive container
* **-d** starts the images as an deamon container
* **-p <PORTS>** bind ports from local to the container, like `-p 8080:8081`
* **-t** maps the console to to the container

## Remove

    docker rmi <IMAGEID>/<IMAGENAME>

# All about containers
## List
### Command
    
    docker ps -a

### Options
* **without options** list all running containers
* **-a** list all containers

## Start

    docker start <CONTAINERID>/<CONTAINERNAME>

## Stop

    docker stop <CONTAINERID>/<CONTAINERNAME>

## Remove
### Command

    docker rm -f <CONTAINERID>/<CONTAINERNAME>

### Options
* **-f** removes the container forced, usefull if the container should be removed while runnuig