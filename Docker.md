The following are just some notes as I played with Docker (in no particular order).

Before moving onto the installation, it's worth noting a few concepts that I encountered and admittedly had a difficult time wrapping my head around...

 -- The Docker platform is not synonymous to virtual instance architecture.  The app code runs in "containers" which is more of a layer, an extension of the image that exists on the host.  This was the one single concept I struggled with the most.  In a VM, all of the code and libraries are encapsulated in the instance itself.

 -- With Docker, there are a few primary components that make up the platform

   a) images - read only template; contains critical files that make up the desired OS and installed applications

   b) containers - contains everything needed to make the application run; an instantiation of the image 

   c) registries - a central repo(s) that house the images for re-use (eg hub.docker.com)

 -- When you launch a container, Docker uses the Union FS to combine the image and all the subsequent layers to build a functional, writable image.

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

If one an image name is particularly long, tag it with an alias to make it shorter and easier to use:

    docker tag registry.hub.docker.com/zaiste/jenkins jenkins-image

To start a daemonized container,

    docker run --name test -d centos tail -f /dev/null

To start the container with a forwarded port and map the data directory from the container to a directory on the host (from a jenkins tutorial)

docker run -d -p 49001:8080 -v $PWD/jenkins:/var/lib/jenkins -t jenkins-image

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

References (credit where it's due):

    Jenkins container installation: [http://linoxide.com/linux-how-to/install-jenkins-docker-container/](http://linoxide.com/linux-how-to/install-jenkins-docker-container/)