
## Azure Certification details
* AZ-103 -> Azure Administrator Associate
* AZ-203 -> Azure Developer Associate
* AZ-500 -> Azure Security Engineer Associate

Expert level Certifications :
* DevOps Engineer Expert ( for this certification you have to pass AZ-103 or AZ 203 and AZ 400)
* Azure Solutions Architect Expert (for this certification you have to AZ-300 and AZ-301)

# AZ-900 Azure Fundamentals : 

## Azure Fundamentals Overview :
* Understand Cloud Concepts
* Understand Core Azure Services
* Understand Azure Pricing
* Understand Security, Privacy, Compliance and Trust

## Benefits and Considerations of Using Cloud Services

### High Availability
* Ensure system availability
* Little or no service disruptions
* What HA is not:
   1. Backup or disaster recovery
   1. High performance
   1. Load balancing
### Scalability
* Scale resources up
* Increase workload on current resources
* Decrease workload on the current resources
### Elasticiy
Adding additional resources is called elasticity
* Scale out
* Additional resources provisioned
* Remove additional resources
### Agility
It is the ability to quickly response to changes. For example if we need to provision or decommission a cloud service, we can do the in a minute and using self service. Also if you need a virtual machine, it can be provisioned in 3 minutes.
* Great fit for cloud computing
* Quickly adapt to changing needs
### Fault Tolerance
* Services are always up and running
* Cloud services have fault tolerance built in
one way is that regions contains multiple data-center so if any one fails to resources in one data center the other can take over. Also built-in is available within services itself.

### Disaster Recovery
It is the ability to recover from a failure
* Recovering from a failure
* Cloud services have disaster recovery built in
* Disaster recovery options for various services

## Econmoies of Scale
* Allows to do more efficiently at a lower cost
* Operate large scale more efficiently than smaller scale
* Cloud provider purchase large amount of storage, virtual machine, etc and offer slices of those resources at a lower cost.

## CapEx - Capital Expenses
* Upfront costs - For example if you are building your own data centre you are going to buy your own server, storage, networking devices, backup and you need to pay persona etc.,
* Creates challenges for a new company or division
* Predictable fixed costs
* Value decreases over time
* Resources can be a loss

## OpEx - Operational Expenditure
* Ongoing billing costs
* Pay for the product or service as it is used. For exapmple we pay for Office365, Azure services, google account, 
* Test before committing. This is the advantage of this model such as test server application or new program etc without the upfront costs of buying all those equipments.
* Great for agile environments.
* Delete the resource when the task is done

## Consumption Based Model
* Used by cloud service providers
* Only pay for what is used
* No upfront costs
* Stop pyaing for services that are no longer required.

## Terms

* IaaS - Infrastructure as a Service
* PaaS - Platform as a service
* SaaS - Software as a service

### Other Terms
* BaaS -  Backup as a service
* DaaS - Database as a service
* IDaaS - Identify as a service

### IaaS 
* Hosted by a cloud service provider
* Service provider is responsible for the infrastructure
* Customer is responsible for the operating systems, configuration and backups
* Pay for what is used

### PaaS
* Prebuilt services provided by the service provider
* Web apps, databases and analytics,
* Service provider is responsible for infrastructure, operating systems, management and backups
* Customers are responsible for their applications

### SaaS 
* Centrally hosted software by the cloud service provider. Example Office 365 and Gmail
* Typically requires subscription

### When to use which level
Take SaaS and check if that meets your requirement, if answer is No go to PaaS and check for the same, if answer is No then go to IaaS.

## Public, Private and Hybrid Cloud Models

### Private Cloud ( For example, it's like a House )
* We own and maintain the data center
* We are responsible for everything
* Single client(the organization)
* Single client
* Access over a private network
* Higher cost
* Dedicated Infrastructure
* Skilled personal
* Responsible for the entire infrastructure
* Highly secure

### Public Cloud-  Apartment
* Service provider owns and maintains the data center
* They are responsible for everything
* Public access is allowed via the internet
* Shared infrastructure
* Easy to deploy
* Reliable
* Multiple clients
* Low cost
Hybrid Cloud - Condo unit
* Combination of private and public cloud
* We can leverage the benefits of a public offering, including reduced costs and overhead.
* Specify the location of resources
* Combines public and private cloud
* Separate workloads between public and private

## Core Azure Architectural Components

### Geographies
* Ensures data residency and compliance boundaries are met
* Contains two or more regions
* Customers can select where data is stored
* Five geographies: Americas, Europe, Asia Pacific, Middle East and Africa.

### Regional pairs
* Only one region is updated at a time
* Data resides in the same geography

### Special regions
* Us government
 Various US government regions
* 21Vianet controlled
 China East and China North
* T-Systems German data trustee

### Availability Zones
* Physically separate location within an Azure region
* Each zone has independent cooling, power and networking
* Three zones per region
* Protects against data center failures
* Optional service

### Availability Sets
* Ensure that a virtual machine is online during maintenance or failure
* A virtual machine is assigned to an update domain and a fault domain
* Only one update domain would be updated at a time
* Fault domains provide physical isolation in the data center
* 
### Resource Groups
Deploy, manage and monitor resources in a group

### Azure Resource Manager
* Management layer is used to access and manage azure resources
* Create, update, delete, organize, manage, control, and tag resources in the Azure subscription.
* Accessed using the Azure portal, Azure PowerShell, Azure Command Line Interface(CLI), or REST clients

### Azure Marketplace
* Partners, Solution, providers, and independent software vendors can offer customized solutions
* 800+ solutions are currently available

## Azure compute ( core product )

Azure compute is the backbone of any Azure infrastructure implementation and details are provided below,
### Four common services
* VMs
* VM scale sets
* Azure app services
* Serverless computing

### Common resources
* Disks
* Processors
* Memory
* Operating systems
* Networking

Azure compute provides an on-demand service for running cloud-based apps.

### Virtual Machines
* Infrastructure as a service
* Physical computer that is virtualized
* Includes an operating system, virtual processor, storage and networking.
* Managed the same as a physical machine.
* Great option for customized software

### Virtual Machine Scale Sets ( bunch of virtual machines running at the same time )
* Identical virtual machines
* Provide high quality
* Automatic scalability and load balancing
* Used in large-scale instances
* Seasonal or sporting events

### Azure app service
* Platform as a service
* Build enterprise-grade web, mobile and API app on any platform
* Azure provides a fully managed secure and scalable platform

### Azure functions - app service
* Run small pieces of code instead of a full app
* Event, timer, message, or another trigger driven event
* Typical usage scenarios: IoT, processing data and more

### Containers
* Slimmed down version of a virtual machine
* Do not include an operating system that can be managed, but the operating system files can be referenced to run an application.
* Include libraries to run an application

### Azure services for containers
* Azure container instances
* Upload your container to azure for execution
* Platform as a service offering
* Azure kubernette service
* An orchestrator used to manage and update large numbers of containers

## Azure Networking ( Core product )

### Virtual Network ( VNet )
* Isolate and segments Azure resources
* VNet securely connects various Azure-resources and on-premises
* Provides filtering and routing of network traffic
* By default a virtual network is contained to one region
* Virtual network peering can be used to connect different regions

### VPN Gateway
* Used to connect on-premises resources to Azure over the public internet or to another Azure network
* Traffic is encrypted
* Only one VPN gateway is allowed per virtual network 

### Load Balancer
* Load balancer distributes the traffic in, out and within the network
* Provides low latency and high throughput
* Public and private :
  1. Public is exposed to internet and manages internet traffic
  1. Private is internal and manages internal traffic only

#### Application Gateway - Another type of Load balancer
* Load balances web traffic only to web applications
* Routes traffic based on source/destination IP address and port
* Supports URL based routing
  1. Traffic routed based on the url
* Plus much more

### Content Delivery Network ( CDN )
* Globally distributed servers used to efficiently deliver web content in the users region
* Content is cached to minimize latency
* Typically used when high bandwidth is required. For example multimedia content, 


