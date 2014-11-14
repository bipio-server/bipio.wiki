If you'd like to get up and running quickly with a BipIO server, another option is to use [Docker](https://www.docker.com/whatisdocker/).   From docker's website, docker "is an open platform for developers and sysadmins to build, ship, and run distributed applications."   In other words, docker makes it super easy to setup & run applications.

If you're familiar with docker and just want to get rollin' with an automated build, go ahead and type:
    
    docker pull wotio/bipio
    docker run -i -p 5000:5000 wotio/bipio


The first time you run the bipio docker, you'll be prompted through a series of configuration settings.  They are:

1) Hostname:

2) ...

3) ...

4) ...


Otherwise, here's the steps needed to get your own BipIO server up and running smoothly.  Note, this guide assumes you have a working installation of Docker. To check your Docker install, run the following command:

    # Check that you have a working install
    $ sudo docker info

You will need to also [get the files directly here on the Docker Hub Registry.](https://registry.hub.docker.com/u/wotio/bipio/)