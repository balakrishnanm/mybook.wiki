# Container :
A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. Available for both Linux and Windows-based applications, containerized software will always run the same, regardless of the infrastructure. 

* Mostly containers are built/created in Linux. 
* It is basically a sand box which has its own process namespace, cgroup() 
* It allows developer to develop products without worrying about the target infrastructure to run it.
* This is a generic approach which helps you to develop, assemble & ship, deploy & run your software.
  - Develop : Implement in any language and use standarized interface to the infrastructure.
  - Assemble & Ship - Build with all dependencies on any compatible kernel and share the immutable result.
  - Deploy & Run - Focus on running an application - not the infrastructure.

## cgroups :
This framework provides resource limiting like,
* memory/processors/specific peripheral devices, 
* prioritization of resource utilization, 
* accounting resource usage, 
* control groups of process frozen/stopped/restarted. <br>

Control group provides the functionality and by leveraging it, you can enforce strict hardware and software limitations to some of your most vital or uncontrollable applications. If one application doesn't set an upper threshold or limit the amount of memory it can consume on a system, cgroups can address that. If another application tends to be a bit of a CPU hog, again, cgroups has got you covered,. You can accomplish so much with cgroups, and with a little time invested, you will restore the stability, security and sanity back into your operating environment.

# Docker 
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
# Kubernetes
* It's a powerful orchestration tool on top of your docker or any container runtime engine.
* Service discovery, network, more into logging, scaling, monitoring, storage,extensibility - done better with Kubernetes.



# Microservice
* Small loosely coupled service is called microservice.
