# Container :
A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. Available for both Linux and Windows-based applications, containerized software will always run the same, regardless of the infrastructure. 

* Mostly containers are built/created in Linux. 
* It is basically a sand box which has its own process namespace, cgroup() 
* It allows developer to develop products without worrying about the target infrastructure to run it.
* This is a generic approach which helps to develop, assemble & ship, deploy & run your software.
  - Develop : Implement in any language and use standarized interface to the infrastructure.
  - Assemble & Ship - Build with all dependencies on any compatible kernel and share the immutable result.
  - Deploy & Run - Focus on running an application - not the infrastructure.
## Linux Primitives
A Container is just a process bound by Linux Primitives. The linux primitives used by container - chroot, namespace, cgroup, seccomp, 
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/linux_primitives_used_by_container.jpg" width="500" height="250">
<br>

### chroot

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/chroot.jpg" width="500" height="250">
<br>

### namespace

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/namespaces.jpg" width="500" height="250">
<br>

### cgroups

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/cgroups.jpg" width="500" height="250">
<br>

This framework provides resource limiting like,
* memory/processors/specific peripheral devices, 
* prioritization of resource utilization, 
* accounting resource usage, 
* control groups of process frozen/stopped/restarted. <br>

Control group provides the functionality and by leveraging it, you can enforce strict hardware and software limitations to some of your most vital or uncontrollable applications. If one application doesn't set an upper threshold or limit the amount of memory it can consume on a system, cgroups can address that. If another application tends to be a bit of a CPU hog, again, cgroups has got you covered,. You can accomplish so much with cgroups, and with a little time invested, you will restore the stability, security and sanity back into your operating environment.

cgroups commands :

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/cgroups_sample_command.jpg" width="500" height="250">
<br>

 
### seccomp

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/seccomp.jpg" width="500" height="250">
<br>

## Creation of a container

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/create_container.jpg" height="250">
<br>


# Docker Overview
* Docker is a container build engine and runtime. This is used to build containers and it provides runtime for creating container.
* Docker offers portability, so that you can build your software/container once and run on any supporting platforms.
* It offers reproducability, the same package/image can be used on multiple machines and multiple resources also possible with same image.
* Container/Docker is a perfect fit for the Continuous Integration and Continuous Delivery.
## Why not simply use some automation tools and run VMs ?
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/container/images/comparision_vms_dockerd.jpg" width="500" height="250">
<br>

* Container technology gives a flexibility for your application to run directly on Host OS kernel and additional software like hypervisor to split OS is not required instead our application directly use Host OS kernel to run containers. 
* Container is just another process which helps our application to run on host OS.
* The libraries in container will use Host OS kernal to run. Host OS doesnt know that there is a container, it understands like there is another process. 
* When containers are created with Docker Runtime, it takes care of providing filesystem, memory, etc.,
* There are cases when microservices get containerized but database if huge it need not to be containerized and still containerized microservices can access it.
* CICD helps to continuously deploy tested and running applications.
* A microservice can put into a Container
* Cloud native technology - Container technology, DevOps, Microservices, CICD 

## Disadvantages in VM model,
* Guest OS patching needs to be done on regular basis. Whereas in container runtime, if host OS is taken care we need to not do anything specifically for the application to run.
* For the application to come up, first OS needs to be started and it's heavier. In container runtime model, as Host OS is already up and running, application would come instantenously.


# Kubernetes Overview
* It's a powerful orchestration tool on top of your docker or any container runtime engine.
* Service discovery, network, more into logging, scaling, monitoring, storage,extensibility - done better with Kubernetes.
* Kubernetes takes care of workload distribution.
* Kubernetes constantly keeps checking the health of the application, if it goes down and it comes back up again.
<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/kubernetes/images/kubernetes_overview.jpg" width="500" height="250">
<br>

## Cloud foundry

<img src="https://github.com/balakrishnanm/mybook/blob/master/docker_and_kubernetes/kubernetes/images/cloud_foundry_vs_kubernetes.jpg" width="500" height="250">
<br>

# Microservice
* Small loosely coupled service is called microservice.
