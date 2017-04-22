## About

Raspberry Pi Cluster is a project to create a simple cluster to use as a home micro-server, a distributed development platform, or for any number of other possible applications.

## Why Raspberry Pi?

I have come across a lot of information that points to the fact that building a cluster using Raspberry Pi's is more of an academic exercise than a realistic application.

However, there are a few good reasons to use the Raspberry Pi as the basis for a cluster, and one major reason why this makes sense is if you plan on using a Raspberry Pi as the basis for your system.

For students and hobbyists, this can be a real draw due to the low cost of the Raspberry Pi, and the fact that the Raspberry Pi has a wide support base. Doing things like setting up a home automation system, or, in my case, a robotics testbed, makes a lot of sense when you bundle in the possibility of doing it all with Docker swarm mode.

Docker has made it easy to distribute containers across nodes in a cluster using swarm mode, and with the ability to target specific nodes in the system, it is possible to push specific images to the robots while maintaining the cluster as a build and testing platform for development/CI.

Beyond this, there are a number of other useful applications you can use a cluster like this for.

For more information, see:

- [Control GPIO with Docker Swarm](http://blog.alexellis.io/gpio-on-swarm/)
- [Let's get physical with Docker on the Raspberry Pi](https://blog.hypriot.com/post/lets-get-physical/)

## Tutorial

There is a tutorial on setting up the cluster at [Getting Started](https://github.com/ajthor/rpi-cluster/wiki/Getting-Started).

For more information on using specific parts of the system, see the various pages located in the sidebar to the right.
