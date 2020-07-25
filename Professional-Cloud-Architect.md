# Day 1
## GCP Fundamentals
GCP offers four kinds of main services,
* Compute
* Storage
* Big data
* Machine learning

This course focuses on first 2 together with Networking.

## What is cloud computing ?
cloud computing is a way of using I.T that has these five equally important traits,
* First, you get computing resources on-demand and self-service.
* Second, you access these resources over the net from anywhere you want.
* Third, the provider of those resources has a big pool of them and allocates them to customers out of that pool.
* Fourth, the resources are elastic. Get more resources quickly as needed
* Last, the customers pay only for what they use or reserve as they go.

## How did we get here ?

## Every company is a data company
Google believes that in the future every company, regardless of size or industry, will differentiate itself from its competitors through technology largely in the form of software, great software centered on data. Thus, every company will become a data company, if it isnt already one now. Google provides a wide variety of services for managing and getting value from data from doing that at scale.

## GCP computing architectures
GCP offerings,
* IaaS - Infrastructure as a Service provides raw compute, storage and network organized in ways that are familiar from data centers.
* PaaS - Platform as a Service bind application code you write to libraries that give access to the infrastructure your application needs. That way, you can just focus on your application logic. In IaaS model, you pay for what you allocate. In PaaS model, you pay for what you use.
* SaaS - Software as a Service -> Google's popular application like Search, Gmail, Docs and Drive are Software as a Service applications in that they are consumed directly over the internet by end users.

## The Google network
Google's network carries as much as 40 percent of the world's internet traffic every day. When an internet user sends traffic to a Google resource, Google responds to the user's request from an edge network location that will provide the lowest latency. Google's Edge-catching network sites content close to end users to minimize latency.

## GCP regions and zones
Zone - A zone is a deployment are for Google Cloud Platform Resources. For example when you launch a virtual machine in GCP using Compute Engine, it runs in a zone you specify. Zones are grouped into regions, independent geographic areas, and you can choose what regions your GCP resources are in. All the zones within a have fast network connectivity among them.

GCP has 15 regions in 2019. Visit cloud.google.com for current status.

## Environmental responsibility
The virtual world is build on physical infrastructure. Together all existing data centers use roughly 2 percent of the world's electricity, so Google works to make data centers run as efficiency as possible. Google's data centers were the first to achieve ISO 14001 certification, which is a standard that maps out a framework for improving resource efficiency and reducing waste. Google's data center in Hamina Finland, one of the most advanced and efficient data centers in the Google fleet. Its cooling system uses seawater from the bay of Finland to reduce energy use. Google has been a 100 percent carbon neutral since 2007, and will shortly reach a hundred percent renewable energy sources for it data centers. 

## Google offers customer-friendly pricing

Google was the first major Cloud provider to deliver per second billing for its infrastructure as a Service Compute offering, Google Computer Engine. 
* Many of the best-known GCP services billed by the second, including Compute Enginer and Kubernetes Engine.
* Compute Engine offers automatically applied sustained use discounts which are automatic discounts that you get for running a virtual machine instance for a significant portion of the billing month.

## Open APIs
Google gives customers the ability to run their applications elsewhere, if Google becomes no longer the best provider for their needs. 
Examples of how Google helps its customers avoid feeling locked in,
* GCP services are compatible with open source products. For example, Cloud Dataproc offers the open source big data environment Hadoop as a managed service.
* Google publishes key elements of technology using open source licenses to create ecosystems that provide cusotmers with options other than Google.

## Why choose Google Cloud Platform


# Day 2

## The Google Cloud Platform resource hierarchy
## security
Google Cloud Platform manages the lower layers of the security stack, such as physical security, and gives customers tools for managing the higher layers.
### projects
* All Google Cloud Platform resources(virtual machines, cloud storage buckets, tables and big query) belong to a project.
* Project are the basis for enabling and using GCP services like managing APIs, enabling billing and adding and removing collaborators and enabling other Google services.
* 
### folders
* Folders group projects under an organization.
* Folders can contain projects, other folders or both.
* Use folders to assign policies.
### organization node
* the organization node is the root node for Google Cloud resources.
* Organization Policy Administrator: Broad control over all cloud resources.
* Project Creator: Fine-grained control of project creation.
### IAM resource hierarchy
* A policy is set on a resource. Each policy contains a set of roles and role members.
* Resources inherit policies from parent. Resource policies are a union of parent and resource.
* A less restrictive parent policy overrides a more restrictive resource policy.
* There's one important rule to keep in mind. The policies implemented at a higher level in this hierarchy can't take away access that's granted at a lower level.

##  Identity and Access Management ( IAM )
* IAM lets administrators authorize who can take action on specific resources. An IAM policy has a,
1. "who" part - the part names the user or users. The "who" part of an IAM policy can be defined either by Google account, a Google group, a Service account, an entire G Suite, or a Cloud Identity domain.
1. "can do what" part - it is defined by an IAM role. Most of the time, to do any meaningful operations, you need more than one permission. For example, to manage instances in a project, you need to create, delete, start, stop and change an instance. So the permissions are grouped together into a role that makes them easier to manage. There are three types of IAM roles
    1. IAM primitive roles apply across all GCP services in a project - 
       1. Owner(Invite members, Remove members, Delete projects), 
       1. Editor(Deploy applications, Modify code, Configure services), 
       1. Viewer(Read-only access), 
       1. Billing administrator(Manage billing, Add and remove administrators). 
       A project can have multiple owners, editors, viewers and billing administrators.
    1. IAM predefined roles apply to a particular GCP service in a project.
1. "on which resource" part.

## IAM roles
* Compute Engines InstanceAdmin Role lets whoever has that role perform a certain set of actions on virtual machines. The actions are,
1. listing 
1. reading and changing configurations,
1. starting and stopping
* For example, all the users of a certain Google Group have the role, and they have it on all the virtual machines in project_a.
* For more finer-grained roles, there are custom roles.