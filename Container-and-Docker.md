# Container :
A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. Available for both Linux and Windows-based applications, containerized software will always run the sane, regardless of the infrastructure. 

# Container internals
* These days most containers are in Linux. 
* Containers is basically a sand box which has its own process namespace, cgroup() 
## cgroups :
This framework provides resource limiting like memory/processors/specific peripheral devices, prioritization of resource utilization, accounting resource usage, control groups of process frozen/stopped/restarted.</br>
Control group provides the functionality and by leveraging it, you can enforce strict hardware and software limitations to some of your most vital or uncontrollable applications. If one application doesn't set an upper threshold or limit the amount of memory it can consume on a system, cgroups can address that. If another application tends to be a bit of a CPU hog, again, cgroups has got you covered,. You can accomplish so much with cgroups, and with a little time invested, you will restore the stability, security and sanity back into your operating environment.

