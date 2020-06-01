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

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/docker/images/docker_eco-system.jpg" width="600" height="450">
<br>
