# Cloud Computing Assignment
## 1.What are App Services and what are the different types of options available in App Services.
### In Microsoft Azure, App Service is a fully managed platform that allows you to build, deploy, and host web applications, mobile backends, and APIs without managing servers.
## Types of Azure App Service
### 1.Web Apps – Host websites and web applications.
### 2.API Apps – Build and host APIs.
### 3.Mobile Apps – Backend services for mobile applications.
### 4.WebJobs – Run background or scheduled tasks.
### 5.App Service Environment (ASE) – Dedicated, isolated environment for enterprise applications.
## 2.Explain Cloud Availability Set and Availability Zones.
### An Availability Set is a feature in Microsoft Azure that helps protect virtual machines from hardware failures and maintenance downtime by distributing them across multiple Fault Domains and Update Domains.
### Availability Zones are physically separate datacenters within the same region. They provide higher availability by placing resources in different zones.
### Availability Sets improve reliability within a data center, while Availability Zones provide higher resilience by distributing resources across multiple data centers in a region. Both help ensure continuous application availability in cloud environments.
## 3.What are the responsibilities of users when it comes to different cloud offerings like Infrastructure as Service, Platform as Service and Function as Service and mention which Azure resource falls under each option.
## 1. Infrastructure as a Service (IaaS)
### In IaaS, the cloud provider supplies the infrastructure, while the user is responsible for managing the operating system, applications, data, networking configurations, and security settings.
### Azure Resource: Azure Virtual Machines
## 2. Platform as a Service (PaaS)
### In PaaS, the cloud provider manages the infrastructure, operating system, and runtime environment. The user is responsible for developing, deploying, and managing the application and its data.
### Azure Resources: Azure App Service, Azure SQL Database
## 3. Function as a Service (FaaS)
### In FaaS, the cloud provider manages the infrastructure, operating system, and scaling. The user is responsible only for writing and maintaining the function code and business logic.
### Azure Resource: Azure Functions
## 4.In a brief paragraph, explain networking options available in Azure mentioning each service discussed in the class.
### Microsoft Azure provides various networking services to enable secure and efficient communication between resources. Azure Virtual Network (VNet) allows resources to communicate within a private network. Azure Load Balancer distributes incoming traffic across multiple servers to improve availability. Azure VPN Gateway enables secure connections between on-premises networks and Azure. Azure Application Gateway provides web traffic load balancing and application-level routing. Azure DNS helps manage domain names and directs users to the correct resources. Azure ExpressRoute offers a private, high-speed connection between on-premises infrastructure and Azure, improving security and performance. These services work together to create a reliable and scalable networking environment in Azure.
## 5.What are storage accounts and the different options available to access storage accounts.
### A Storage Account in Microsoft Azure is a container that provides secure and scalable cloud storage for data such as files, blobs, queues, tables, and disks. It acts as a unique namespace for storing and managing data in Azure.
## Different options available to access Storage Accounts:
### 1.Azure Portal – Web-based interface for managing storage.
### 2.Azure Storage Explorer – Desktop application for accessing and managing storage data.
### 3.Azure CLI – Command-line tool for managing storage accounts.
### 4.Azure PowerShell – PowerShell commands for administration and automation.
### 5.REST APIs and SDKs – Programmatic access using languages such as Python, Java, .NET, and Node.js.
### These options provide flexibility for managing and accessing Azure Storage Accounts based on user requirements.
## 6.What are different options available to scale up and scale out Azure App Services.
### Azure App Service provides two main scaling options to handle increasing workloads:
## Scale Up (Vertical Scaling):
### Scale up increases the resources of an existing App Service plan, such as CPU, RAM, and storage, by moving to a higher pricing tier. This improves the performance of the application without changing the number of instances.
## Scale Out (Horizontal Scaling):
### Scale out increases the number of App Service instances running the application. Traffic is distributed across multiple instances, improving availability and allowing the application to handle more users and requests.
### Scale Up improves the power of a single instance, while Scale Out increases the number of instances to support higher workloads and better availability.
