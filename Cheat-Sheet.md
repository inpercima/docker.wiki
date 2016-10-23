# Introduction

Collection of commands and information creating docker images and containers and working with them.

# Preparing a image
## create a Dockerfile

To create a image a simple textfile named `Dockerfile` is needed.
This includes commands to build an image.

    FROM ubuntu:16.04

    MAINTAINER Marcel Jänicke <inpercima@gmail.com>

    RUN echo "Europe/Berlin" > /etc/timezone && dpkg-reconfigure -f noninteractive tzdata

## commands

| command | description | 
| --------|-------------|
| FROM | load an image from the docker hub with |
| MAINTAINER | name the maintainer of the image |
| RUN | run a command to set some configuration or do anything else, use a separate line for every command |

# Creating an image

To create a docker image from a Dockerfile.

    docker build -t ubuntu-base /path/Dockerfile

With `-t` the image gets an name. Is the Dockerfile in the same directory then `/path/Dockerfile` can replaced
with `.`.

To create a docker image from a Dockerfile in an other directory.

    docker build /path/Dockerfile
    
To create a docker image from a Dockerfile in an other directory.

    docker build /path/Dockerfile

To create a docker image with a name from a Dockerfile in the same directory.

    docker build -t ubuntu-base .

# Working with images

List all existing images.

    docker images

Run a image as an container.

    docker run <IMAGEID>/<IMAGENAME>

By default after this command the container is stopped. Run a images as a deamon

    docker run -d <IMAGEID>/<IMAGENAME>

Remove a image.

    docker rmi <IMAGEID>/<IMAGENAME>

# Working with containers

List all running containers.
    
    docker ps

List all containers, also stopped.

    docker ps -a

