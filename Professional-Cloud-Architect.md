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
    1. Custom role.
1. "on which resource" part.

## IAM roles
IAM predefined roles offer more fine-grained permissions on particular services,
For example, Compute Engines InstanceAdmin Role lets whoever has that role perform a certain set of actions on virtual machines. The actions are,
1. listing 
1. reading and changing configurations,
1. starting and stopping
* For example, all the users of a certain Google Group have the role, and they have it on all the virtual machines in project_a.
* For more finer-grained roles, there are custom roles.
* Many companies have a "least privileged model" in which each person in your organization has the minimum amount of privilege needed to do his or her job.
* So here we can also define "custom role" like "InstanceOperator" to list, reading, start and stop Compute Engine and virtual machines but not reconfigure them.
### Custom role
* A couple cautions about custom roles,
1. First, you have to decide to use custom roles,
1. You will need to manage their permissions.
1. Some companies decide they'd rather stick with the predefined roles.
1. Second, custom roles can only be used at the project or organization levels and they cant be used at folder levels.

### service account
* service account is a identity and it's also a resource.
* service account enables you to give permissions to a Compute Engine virtual machine to access Google Cloud Platform. For instance, may be you have an application running in a virtual machine that needs to store data in Google Cloud Storage, but you don't want to let just anyone on the Internet have access to that data, only that virtual machine. So you would create a service account to authenticate your VM to cloud storage.
* Service account are named with email address. But instead of passwords they use cryptographic keys to access resources.
* Service accounts authenticate using keys. Google manages keys for Compute Engine and App Engine.
* You can assign a predefined or custom IAM role to the service account. You can also assign InstanceAdmin role to service account. This would allow an application running in a VM with that service account to create, modify and delete other VMs. You can also change the permissions of the service account without having to recreate the VMs.
* It can have IAM policies on its own attached to it. For instance, Alice can have an editor role in a service account and Bob can have the viewer role.
* You can also change the permissions of the service accounts without having to recreate VMs,
* Complex example : Say you have an application that's implemented across group of Compute Engine virtual machines. One component of your application needs to have an editor role on another project, but another component doesnt. So you would create two different service accounts, one for each subgroup of virtual machines. Only the first service account has privilege on the other project. That reduces the potential impact of a miscoded application or a compromised virtual machine.
## Interacting with Google Cloud Platform
There are four ways to interact with GCP,
* Cloud Platform Console
  1. Web-based administrator user interface
  1. Manage and Create projects
  1. It also let's you to enable and disable API's of GCP services.
  1. Offers access to Cloud Shell. A temporary virtual machine with Google Cloud SDK preinstalled. That's a command line interface to GCP that's easily accessed from your browser. From Cloud shell, you can use the tools provided by the Google Cloud Software Development kit SDK, without having to first install them somewhere.
* Cloud Shell and Cloud SDK
  1. Google Cloud SDK is a setup of tools that you can use to manage your resources and your application on GCP.
  1. Include command-line tools for Cloud Platform products and services. gcloud, gsutil(Cloud Storage), bq(BigQuery)
  1. The easiest way to get to the SDK commands is to click the Cloud Shell button on a GCP console.
  1. The SDK is also available as a docker image, which is a really easy and clean way to work with it. 
* Cloud Console Mobile App
  1. There is a mobile App for Android and iOS that lets you examine and manage the resources you are using in GCP. It lets you build dashboards so that you can get the information you need at a glance.
* REST-based API
  1. The services that make up GCP offer application programming interfaces so that the code you write can control them. These APIs are what's called RESTful.
  1. Programmatic access to products and services
  1. Enabled through the Google Cloud Platform Console
  1. Your code can pass information to APIs using JSON.
  1. The GCP console lets you turn on and off APIs. Many APIs are off by default and many are associated with quotas and limits.
  1. The GCP console includes a tool called the APIs Explorer that helps you learn about the APIs interactively. API Explorer to show what APIs are available in what versions. These APIs expect parameters and documentation on them is built in.
  1. Google provides client libraries that take a lot of the drudgery out of the task of calling GCP from your code. There are two kinds of libraries. The "Cloud Client Libraries" are Google clouds latest and recommended libraries for its APIs.
  1. On the other hand, sometimes a Cloud Client Library doesnt support the newest services and features. In that case, you can the "Google API Client Library" for your desired languages. These libraries are designed for generality and completeness. 

## Cloud Marketplace ( formerly Cloud Launcher )
* It's a tool for quickly deploying functional software packages on Google Cloud Platform. There's no need to manually configure the software, virtual machine instances, storage or network settings.
* Most software packages in Cloud Launcher are at no additional charge beyond the normal usage fees for GCP resources. Some Cloud Launcher images charge users fees, particularly those published by third parties which commercially licensed software.
* A note of caution, GCP updates the base images for these software packages to fix critical issues and vulnerabilities. But it doesn't update the software after it's been deployed. Fortunately you'll have access to the deployed systems. so you can maintain them.

# Day 3
## Demonstration : Getting Started with Cloud Launcher
* created one google cloud account and before that created one gmail account as well.
* first login, it gave 300$ credit points to use it for next 12 months.
* Launched LAMP(charges as $5.x)
* After successful deployment, connected to it, created test php file
* Opened the same in browser to test it(with the ip of LAMP deployed VM), it worked!!

## Getting started with Google Cloud and Qwiklabs
