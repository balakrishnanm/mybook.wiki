This wiki page would explain about Docker and how that helps to build containers, images, etc.,
# Docker
* Docker available both enterprise and community edition and this software would be installed on docker host. This provides a platform to create containers.
* Docker enables more effective use of system resources
* Docker uses all Linux primitives to help creating containers,
* dockerd daemon is a service runs on your host operating system to check for client requests and communicates with Docker components.

Docker is an open source OS-level virtualization software platform primarily designed for Linux, Windows and MacOS. Sometimes moving software from one host machine to another will lead to issues because of any dependencies the software may have had. A container that moves from one Docker environment to another with the same OS will work without any changes, since the image includes all of the dependencies needed to execute the code. 

Docker will use resource isolation feature in the OS kernel such as cgroups in Linux, to run multiple independent containers on the same OS. 

A Docker host can be either a virtual or physical machine running the host operating system. The building and running of containers on the host is handled by a Docker daemon.

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_overview.jpg" width="600" height="450">
<br>

## docker run
Docker uses all linux primitives and provides us the environment and file system to create container,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_run.jpg" width="600" height="450">
<br>

## docker images

Docker image is a file, comprised of multiple layers, that is used to execute code in a Docker container. An image is essentially built from the instructions for a complete and executable version of an application, which relies on the host OS kernel. When the Docker user runs an image, it can become one or multiple instances of that container.

A Docker image includes the elements needed to run an application as a container -- such as code, config files, environment variables, libraries and run time. If the image is deployed to a Docker environment it can then be executed as a Docker container. The docker run command will create a container from a given image.

Docker images are also a reusable asset that can be deployed on any host.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_images.jpg" width="600" height="450">
<br>

## Docker eco-system
When `docker run` executed, the client talks to Docker daemon to pull the given image to docker host, Docker daemon checks if exists in local repository of Docker host otherwise it pulls the image from Docker registry to Docker host and creates the container with that image.

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_eco-system.jpg" width="600" height="450">
<br>

## Docker's client/server architecture

Docker client instructs the Docker daemon what to do, Docker daemon performs the real operations.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_client-server_architecture.jpg" width="600" height="450">
<br>

## Docker engine

dockerd receives the requests passes it to containerd which is responsible for Container runtime to handle container life cycle based on OCI specs. runc is actually creating the container by forking once receives the instruction from containerd. once container is created, the responsibility is handed over to containerd-shim which takes over parent ownership of a running container.


<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_engine.jpg" width="600" height="450">
<br>

Note : A container can be created with only one Docker image. A image can be used to create indefinite number of Docker containers.

### Open Container Initiative

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/open_container_initiative.jpg" width="600" height="450">
<br>

# Working with Containers
## Lifecycle of a container

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/life_cycle_of_a_container.jpg" width="600" height="450">
<br>

`docker create` - creates the writable layer over the specified image and prepares it for running the specified command
`docker start` - command to activate the writable layer or to start the container
`docker run` - combination of create & start which directly creates writable layer and start the container.
`docker stop` - to deactivate the writable layer wherein the container remain exist but it's down. To activate again run docker start
`docker rm` - to delete the container.
`docker container list` - to view the list of containers available.

### docker run
```
$ docker run -it docker/whalesay cowsay boo
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_run.jpg" width="500" height="200">
<br>


This command will check for image `docker/whalesay` locally, if not it will be pulled from registry. Then container gets started and runs the command `cowsay` with argument `boo`.

### list container
```
$ docker container list -a
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_container_list.jpg" width="500" height="50">
<br>

The above would list all container with status including the stopped containers.

### docker inspect
```
$ docker inspect docker/whalesay
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_inspect.jpg" width="500" height="200">
<br>

This would details like image id, create time, command, 

### docker logs
```
$ docker container logs <container id>
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_logs.jpg" width="500" height="200">
<br>

The container id is available in the output of `docker container list` command.

### docker image
To list the images that are downloaded,
```
$ docker image list
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_images.jpg" width="500" height="70">
<br>

### docker container remove
To remove the stopped/exited containers,
```
$ docker rm <container_name or container_id>
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_rm.jpg" width="500" height="70">
<br>
The container name is displayed in the `docker container list -a` command.

Use `docker container prune` to remove all stopped containers,
```
$ docker container prune
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_rm_prune.jpg" width="500" height="200">
<br>

Note that this would just remove containers and nothing happens to the image.

## docker image remove
To remove the images which are downloaded,
```
$ docker image rm <image_name>
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_image_rm.jpg" width="500" height="150">
<br>

### docker run container in interactive mode
To create and start container with interactive input on a pseudo tty, use option -i -t,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_run_option_it.jpg" width="500" height="400">
<br>

### docker run container in detached mode
To run command in detached mode so that command would run in the background and no interactive tty, useful for running services,
```
Note that -i -t option should be used in combination, using either of option individually doesnt work in intended way.
$ docker run -d ubuntu /bin/httpd
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_run_option_d.jpg" width="500" height="400">
<br>

### docker run with specific version of image,
Docker would allow you to download image with specific version (<image_name>:<version>),
```
$ docker run -it ubuntu:18.04 /bin/bash
```
```
$ docker run -it alpine:3.8
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_image_specific_version.jpg" width="500" height="200">
<br>
Note that -i -t `$docker run -it nginx:mainline` option will not work with images such as `nginx:mainline` as it's a web service.

### interactive terminal for existing running containers
To docker exec you need to pass existing running container id and with `/bin/sh` so that it provides you tty,
```
$ docker exec -it <container_id> /bin/sh
```
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_exec.jpg" width="500" height="70">
<br>

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_exec_it.jpg" width="500" height="400">
<br>

### docker container logs
```
$ docker container logs <container_id>
```
```
```
### docker stats
This is used to know the container resource usage,
```
$ docker stats
```

### docker remove
First way :
```
$ docker stop <container_id>
$ docker rm <container_id>
```
Second way :
```
$ docker rm -f <container_id>
```
## Information about containers

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_container_info.jpg" width="500" height="400">
<br>

# Ports and Volumes
## Docker networking
When you run a application inside container, to get it used by external world you need to expose it, external world it could be internet public, within sap,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_networking.jpg" width="500" height="400">
<br>

## Port forwarding

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/port_forwarding.jpg" width="500" height="400">
<br>

Basically containers would be running in private network, to access the service the containers needs to exposed to your desktop, so for that there are two method one is fixed port and second way is to ask docker to find free ports in your desktop and map that to container port,
expose your container service to fixed port of local host using -p,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_run_p_port_forwarding.jpg" width="500" height="70">
<br>

dynamic port forwarding,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_run_P_dynamic_port_forwarding.jpg" width="500" height="90">
<br>

## Volumes
As container is ephemeral, the contents written to files will not be available in localhost from where you run your containers, once the container is killed/removed, volumes helps to keep the data available.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/volumes.jpg" width="500" height="400">
<br>

### Bind mounts 
Hides everything in destination directory, let say if C:\Downloads\ binds to /root/abc, then existing contents in /root/abc will be hidden and we could see the files only that are belongs to C:\Downloads\

```
$ docker run -it --mount type=bind,source=/home/vagrant,target=/mnt/home alphine:3.8
```
You should always use absolute path for bind type.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_mount_bind-type.jpg" width="500" height="50">
<br>
### Named volumes
This way both source and target contents are merged and visible inside containers in the mounted location.
```
$ echo $jenkins_home
$ docker run -d -p 8081:8080 --name jenkins --mount source=jenkins_home,target=/var/jenkins_home jenkins/jenkins:lts-alphine
```
Here the path is from variable and docker identifies mount type based on path - absolute path is bind type, path from variable is named type.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/commands/docker_mount_named-type.jpg" width="500" height="150">
<br>

# Docker Images
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/layers_of_images_and_containers.jpg" width="500" height="400">
<br>
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_image_layers.jpg" width="500" height="400">
<br>
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_image_history.jpg" width="500" height="150">
<br>
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_advantages_of_layers.jpg" width="500" height="400">
<br>
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_images_info.jpg" width="500" height="400">
<br>
In above, if images downloaded from docker hub, then it will be listed without any prefix with image name, but the last docker image(nginx) entry displayed with url(registry.ingres...) is the SAP custom registry installed on  kubernetes cluster. The images gets pushed with tag so the users would know what version of images and using it.

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_registries.jpg" width="500" height="400">
<br>
You need to login to the custom registry for any pull or push operation on images.

There are two registries - Docker-Hub, SAP JFrog Artifactory,

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/registries_for_images.jpg" width="500" height="400">
<br>

Below is the way to create images with tags,
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_images_and_tags.jpg" width="500" height="400">
<br>

