The following are just some notes as I played with Docker (in no particular order).

ENV Setup: Docker was installed on a linux CentOS 6.7 instance kickstarted on VMWare.

The installation was pretty straightforward, using one of either methods:

1a) sudo yum update

1b) vi /etc/yum.repos.d/docker.repo

     [dockerrepo]
     name=Docker Repository
     baseurl=https://yum.dockerproject.org/repo/main/centos/6
     enabled=1
     gpgcheck=1
     gpgkey=https://yum.dockerproject.org/gpg

1c) sudo yum install docker-engine

1d) sudo service docker start

2a) sudo yum update

2b) curl -sSL https://get.docker.com/ | sh

2c) sudo servie docker start

Either solution works, but don't forget to add the service to run on boot:

    sudo chkconfig docker on

Once the service is running, it's onto pulling an image for use. 

Choose an available image from the docker hub repo:

http://hub.docker.com/explore

To pull an image, either invoke it indirectly by launching a container, or pull it explicitly:

explicit pull:

    docker pull centos:centos7

call it indirectly:

    docker run -t centos:centos7 .... 

To start an interactive container, 

    docker run -i -t centos:centos7 /bin/bash

To list all images:

    docker images

To start a daemonized container,

    docker run --name test -d centos tail -f /dev/null

*without --name, you'll end up with a random name tag for the instance or worse, you'll need to use the container ID to attach to it.
*the "tail -f /dev/null" is necessary as Docker will stop a daemonized container if it idles.

To check that all running containers:

    docker ps

To connect to an existing container

    docker exec -it test /bin/bash 

To stop an existing container,

    docker stop <name or ID>

To review logs, 

    docker logs <id>

To run commands inside the container without the need for an interactive shell:

    docker exec -it <name> ls -la


