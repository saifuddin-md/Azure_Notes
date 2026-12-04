# AZ-104 Microsoft Azure Administrator Associate — Study Notes

> **Exam alignment:** These notes follow Microsoft's AZ-104 skills measured as of July 20, 2026. Always check the official study guide before booking because Microsoft can update the exam objectives.

---

## AZ-104 Exam Structure

**Exam name:** Microsoft Azure Administrator (AZ-104)

**Certification:** Microsoft Certified: Azure Administrator Associate

**Exam level:** Intermediate

**Exam duration:** 100 minutes

**Passing score:** 700 out of 1000

### Exam Domains and Weightage

| Exam Domain | Weightage |
|---|---:|
| Manage Azure identities and governance | 20–25% |
| Implement and manage storage | 15–20% |
| Deploy and manage Azure compute resources | 20–25% |
| Implement and manage virtual networking | 15–20% |
| Monitor and maintain Azure resources | 10–15% |

---

### 1. Manage Azure Identities and Governance

- Microsoft Entra ID
- Users and Groups
- Azure RBAC
- Azure Policy
- Resource Locks
- Management Groups

### 2. Implement and Manage Storage

- Storage Accounts
- Blob Storage
- Azure Files
- Storage Redundancy
- SAS Tokens
- Storage Lifecycle Management

### 3. Deploy and Manage Azure Compute Resources

- Azure Virtual Machines
- Availability Sets and Availability Zones
- Virtual Machine Scale Sets
- Azure Container Instances
- Azure Container Apps
- Azure App Service
- ARM Templates and Bicep

### 4. Implement and Manage Virtual Networking

- Virtual Networks and Subnets
- VNet Peering
- Network Security Groups (NSG)
- Azure Load Balancer
- Azure DNS
- Azure Bastion
- Private Endpoints and Service Endpoints

### 5. Monitor and Maintain Azure Resources

- Azure Monitor
- Log Analytics
- Alerts and Action Groups
- Network Watcher
- Azure Backup
- Azure Site Recovery

---

## Important Exam Information

- The exam may contain interactive components.
- Questions can include practical scenarios and troubleshooting.
- Hands-on experience with Azure Portal, Azure CLI, and PowerShell is useful.
- The certification requires annual renewal.

---

------------------------------------------------------------------------

# 1. Describe cloud concepts (25--30%)

## 1.1 What is cloud computing?

Cloud computing is the delivery of computing services---such as servers,
storage, databases, networking, and software---over the internet,
usually with usage-based pricing.

**Example:** Instead of buying and maintaining a physical server in an
office, a company can create an Azure Virtual Machine and pay for the
resources it consumes.

### Benefits of cloud computing

-   **High availability:** Services are designed to remain accessible
    with minimal downtime.
-   **Scalability:** Increase or decrease resources to meet demand.
-   **Elasticity:** Automatically or quickly add and remove resources as
    demand changes.
-   **Reliability:** Cloud platforms use redundant infrastructure and
    recovery capabilities to help services continue operating.
-   **Predictability:** Monitoring, analytics, and service design help
    estimate performance and costs.
-   **Security:** Cloud providers offer security capabilities, but
    customers still have security responsibilities.
-   **Governance:** Apply policies, controls, and standards across cloud
    resources.
-   **Manageability:** Manage resources through portals, APIs,
    command-line tools, and automation.

### Scalability vs. elasticity

| Term | Meaning | Example |
|---|---|---|
| **Scalability** | The ability to handle increased or decreased workloads by adding or removing resources. | Increasing a VM's size (CPU/RAM) or adding more VM instances to handle increased traffic. |
| **Elasticity** | The ability to automatically adjust resources dynamically based on workload demand. | Automatically adding VM instances during a traffic spike and removing them when traffic decreases. |


### High availability vs. disaster recovery

-   **High availability (HA):** Minimize service downtime, often by
    using redundant components or availability zones.
-   **Disaster recovery (DR):** Restore services and data after a major
    failure or disaster, often using backups or replicated resources.

### Fault tolerance 
- **Fault tolerance:** Fault tolerance is the ability of a system to continue operating even when a component fails. It generally requires redundancy and careful
architecture.

## 1.2 Cloud expenditure models

### CapEx --- Capital Expenditure

Money spent upfront on physical assets, such as servers, networking
equipment, and data-center facilities.

**Example:** Purchasing 10 physical servers for an organization's data
center.

### OpEx --- Operational Expenditure

Ongoing operating costs, often paid as services are consumed.

**Example:** Paying an Azure bill each month based on virtual machines,
storage, and network usage.

**Remember:** Traditional on-premises infrastructure often involves
significant CapEx. Cloud services commonly shift spending toward OpEx.

## 1.3 Consumption-based model

You pay for the cloud resources you use rather than purchasing all
infrastructure in advance.

**Examples:** - Pay for VM compute while it is allocated or running,
according to the service's billing rules. - Pay for storage based on
capacity and operations. - Pay for certain serverless functions based on
executions and resource consumption.

Always check the specific service's pricing details; billing is not
identical across all Azure services.

## 1.4 Cloud deployment models

| Model | Description | Example Use Case |
|---|---|---|
| **Public Cloud** | Cloud services delivered over the provider's infrastructure and shared platform. | Hosting a public website in Microsoft Azure. |
| **Private Cloud** | A cloud environment dedicated to a single organization. | An organization requires dedicated control or needs to meet specific security and compliance requirements. |
| **Hybrid Cloud** | A combination of private/on-premises infrastructure and public cloud services. | Keeping a legacy database on-premises while hosting an application in Azure. |


**Exam tip:** Hybrid cloud connects environments. It does not simply
mean using two public-cloud providers.

## 1.5 Shared responsibility model

Security and operational responsibilities are divided between the cloud
provider and the customer. The division depends on the service model.

| Responsibility | On-Premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Physical Data Center | Customer | Microsoft | Microsoft | Microsoft |
| Physical Network | Customer | Microsoft | Microsoft | Microsoft |
| Physical Hosts | Customer | Microsoft | Microsoft | Microsoft |
| Operating System | Customer | Customer | Microsoft | Microsoft |
| Applications | Customer | Customer | Customer | Microsoft manages the application; customer manages its usage and configuration. |
| Data and Identities | Customer | Customer | Customer | Customer |


The table is a learning guide; exact responsibilities vary by service
and configuration. Customers remain responsible for protecting their
data, identities, access, and appropriate configuration.

## 1.6 Cloud service models

### IaaS --- Infrastructure as a Service

Provides virtualized infrastructure such as virtual machines, storage,
and networking. The customer manages the operating system, applications,
and much of the configuration.

**Azure examples:** Azure Virtual Machines, virtual networks, and
managed disks.

**Use case:** You need control over the operating system and installed
software.

### PaaS --- Platform as a Service

Provides a managed platform for building, deploying, and running
applications. The provider manages much of the underlying infrastructure
and operating system.

**Azure examples:** Azure App Service, Azure SQL Database, and Azure
Functions (serverless platform capability).

**Use case:** Developers want to deploy code without managing servers
and operating systems.

### SaaS --- Software as a Service

A ready-to-use application delivered over the internet. The provider
manages the application and underlying infrastructure.

**Examples:** Microsoft 365, Outlook.com, and Dynamics 365.

**Use case:** Users need software without installing and maintaining the
application infrastructure.

### IaaS vs. PaaS vs. SaaS

| Model | Customer Mainly Manages | Provider Mainly Manages |
|---|---|---|
| **IaaS** | Operating system, applications, data, and configuration. | Physical infrastructure and virtualization. |
| **PaaS** | Applications, data, and application configuration. | Infrastructure, operating system, runtime, and platform. |
| **SaaS** | Data, users, access, and application configuration. | Application and underlying infrastructure/platform. |


## 1.7 Serverless computing

Serverless lets developers run code or services without managing the
underlying servers. Servers still exist; the cloud provider manages
them.

**Examples:** 
- **Azure Functions:** Run event-driven code.
- **Azure Logic Apps:** Build workflows and integrate services.
- **Azure Container Apps:** Run containerized applications with managed infrastructure and scaling capabilities.

Serverless services often use consumption-based or workload-based pricing, depending on the service and plan.

------------------------------------------------------------------------

# 2. Describe Azure architecture and services (35--40%)

## 2.1 Azure global infrastructure

### Regions

A region is a geographical area containing one or more Azure datacenters
connected through a low-latency network.

**Example:** Central India, South India, and West India are Azure region
names.

Choose a region based on latency, service availability, data residency
requirements, and cost.

### Availability zones

An Availability Zone is a physically separate location within an Azure region.

Each Availability Zone has independent:
- Power supply
- Cooling system
- Networking
- Infrastructure

**Key point:** `Availability Zones` provide protection against datacenter-level failures, whereas `Availability Sets` protect against certain hardware failures within a datacenter.

### Region pairs

Some Azure regions are paired with another region in the same geography
(where possible) to support certain disaster-recovery and
platform-update strategies.

Do not assume every service automatically replicates data to the paired
region. Replication and failover behavior depend on the service and
configuration.

### Sovereign regions

Special Azure cloud environments designed for specific government,
national, or regulatory requirements. They are separate from the
standard public Azure cloud.

### Datacenters

Physical facilities that contain servers, storage, networking, power,
and cooling systems used to deliver cloud services.

## 2.2 Azure resource hierarchy

Understand this hierarchy:

``` text
Microsoft Entra tenant
└── Management Group(s)
    └── Subscription(s)
        └── Resource Group(s)
            └── Resource(s)
```

-   **Resource:** An individual Azure item, such as a VM, virtual
    network, storage account, or database.
-   **Resource group:** A logical container for resources that are
    managed together.
-   **Subscription:** A billing and management boundary. Resources
    belong to a subscription.
-   **Management group:** Organizes multiple subscriptions so governance
    policies and access controls can be applied at scale.
-   **Microsoft Entra tenant:** The identity boundary associated with an
    organization.

**Important:** A resource group belongs to one subscription. A resource
can be moved between resource groups in some supported cases, but
resource-group placement and dependencies matter.

### Resource groups --- practical example

For a three-tier application, a resource group might contain: - Web-tier
virtual machines or App Service resources - Application-tier resources -
A database resource - Supporting networking resources

You can organize resources by application, environment, department, or
lifecycle.

## 2.3 Azure compute services

Compute services provide processing power to run applications,
workloads, and code.

### Azure Virtual Machines (VMs)

An Azure VM is an on-demand virtual server.

Common use cases: 
- Hosting Windows or Linux applications
- Running custom software
- Migrating existing server workloads
- Applications requiring OS-level control

A VM commonly needs: 
- VM size (CPU and memory)
- Operating system image - Disk(s)
- Virtual network and subnet
- Network interface
- Authentication and security configuration


### Types of Azure Virtual Machines

Azure provides different types of Virtual Machines based on workload requirements, such as general-purpose applications, compute-intensive workloads, memory-intensive applications, and GPU-based processing.

| VM Type | Description | Common Use Cases |
|---|---|---|
| **General Purpose** | Provides a balanced ratio of CPU, memory, and networking resources. | Web servers, development environments, small databases, and application servers. |
| **Compute Optimized** | Provides a high CPU-to-memory ratio. | Batch processing, application servers, and compute-intensive workloads. |
| **Memory Optimized** | Provides a high memory-to-CPU ratio. | Large databases, in-memory analytics, and memory-intensive applications. |
| **Storage Optimized** | Provides high disk throughput and I/O performance. | Big data processing, data warehousing, and heavy transactional workloads. |
| **GPU Optimized** | Provides GPU capabilities for parallel processing. | AI/ML workloads, deep learning, graphics rendering, and video processing. |
| **HPC Optimized** | Designed for high-performance computing with powerful CPUs and high-speed networking. | Scientific simulations, engineering workloads, and complex computational tasks. |

### Azure VM Size Families

Azure uses VM size families to identify the hardware configuration and intended workload.

| VM Series | Category | Description |
|---|---|---|
| **A-series** | General Purpose | Entry-level VMs for development, testing, and small workloads. |
| **B-series** | General Purpose (Burstable) | Suitable for workloads with variable CPU usage that can burst when needed. |
| **D-series** | General Purpose | Balanced CPU and memory for enterprise applications and web servers. |
| **F-series** | Compute Optimized | High CPU-to-memory ratio for compute-intensive applications. |
| **E-series** | Memory Optimized | High memory-to-CPU ratio for memory-intensive workloads. |
| **L-series** | Storage Optimized | High disk throughput and I/O performance. |
| **N-series** | GPU Optimized | VMs equipped with GPUs for AI, machine learning, and graphics workloads. |
| **H-series** | HPC Optimized | Designed for high-performance computing workloads. |

### Common Azure VM Components

A VM commonly requires:

- **VM Size:** Defines the number of vCPUs, memory, and other performance characteristics.
- **Operating System Image:** Windows Server or Linux operating system.
- **OS Disk:** Stores the operating system.
- **Data Disks:** Additional disks used to store application data.
- **Virtual Network (VNet):** Provides network connectivity.
- **Subnet:** A logical subdivision of a virtual network.
- **Network Interface (NIC):** Connects the VM to a virtual network.
- **Public IP Address (Optional):** Allows connectivity from the internet when configured.
- **Network Security Group (NSG):** Controls inbound and outbound network traffic.
- **Authentication:** Uses SSH keys, passwords, or supported identity-based methods.

### Important VM Concepts for AZ-900

| Concept | Description |
|---|---|
| **vCPU** | Virtual CPU allocated to a VM. |
| **VM Size** | Determines CPU, memory, storage capabilities, and network performance. |
| **OS Disk** | Disk that contains the operating system. |
| **Data Disk** | Additional disk for application or user data. |
| **Temporary Disk** | Local storage intended for temporary data; data may be lost during certain maintenance or redeployment events. |
| **Managed Disks** | Azure-managed block storage used by virtual machines. |
| **VM Image** | Template containing an operating system and optionally preconfigured software. |

**security types**: Azure virtual machines offer three security types that determine the level of `boot and runtime protection`. Boot protection focuses on "whether the system is clean at startup," while runtime protection focuses on "whether data is safe during operation.

### VM Scale Sets

Azure Virtual Machine Scale Sets let you deploy and manage a group of
load-balanced VMs that can scale based on demand or a defined
configuration.

**Example:** Add VM instances when application traffic increases.

### Availability Sets

An Availability Set is a logical grouping of Azure VMs that helps protect them against hardware failures and planned maintenance.

Azure distributes VMs across two concepts:
- **Fault Domains (FD):** Protect against physical hardware failures. (max 3 = FD0, FD1, FD2)
- **Update Domains (UD):** Protect against planned maintenance and updates. (max 20 = UD0 UD1..)

**Important:** Availability Sets protect against certain hardware failures and planned maintenance within a datacenter. They do not protect against an entire datacenter outage.

### Azure Virtual Desktop (AVD)

A desktop and application virtualization service that provides users
access to Windows desktops and applications hosted on Azure.

### Containers

Containers package an application and its dependencies so it can run
consistently across environments.

Azure container services include: 
- **Azure Container Instances (ACI):** Run containers without managing VMs or a container orchestrator.
- **Azure Kubernetes Service (AKS):** Managed Kubernetes for orchestrating containerized applications.
- **Azure Container Apps:** Managed platform for containerized applications, with built-in scaling and application capabilities.
- **Azure Container Registry (ACR):** Store and manage container images.

### Azure Functions

A serverless compute service for event-driven code. It can execute in
response to events such as HTTP requests, timers, queue messages, or
storage events.

### Compute comparison

| Service | Best Understood As |
|---|---|
| **Azure Virtual Machines (VMs)** | Full virtual servers with OS-level control. |
| **VM Scale Sets** | Groups of VMs that can automatically scale based on demand. |
| **Azure Kubernetes Service (AKS)** | Managed Kubernetes service for container orchestration. |
| **Azure Container Instances (ACI)** | Run individual container workloads without managing an orchestrator. |
| **Azure Container Apps** | Managed application platform for running containerized applications. |
| **Azure App Service** | Managed hosting service for web applications and APIs. |
| **Azure Functions** | Serverless compute service for running event-driven code. |
| **Azure Virtual Desktop (AVD)** | Cloud-based virtual desktops and applications. |


## 2.4 Application hosting options

-   **Azure App Service:** Host web applications, REST APIs, and mobile
    back ends without managing the underlying servers.
-   **Virtual Machines:** Use when you need OS-level control or have
    legacy requirements.
-   **Containers:** Package and run applications consistently.
-   **AKS:** Use when you need Kubernetes orchestration and control over
    container workloads.
-   **Azure Functions:** Use for event-driven tasks and serverless
    execution.

## 2.5 Azure networking

### Virtual Network (VNet)

An Azure Virtual Network is a logically isolated network in Azure. It enables Azure resources to communicate with each other, the internet, and on-premises networks when connectivity is configured, (Maximum 1000 Vnet we can create in an account).

In all VNet, Starting 4 IPs are reserved and last one is also reserved.

- 10.0.0.0 Network ID
- 10.0.0.1 default gateway
- 10.0.0.2 dns
- 10.0.0.3 dns
- 10.0.0.255 broadcast 


### Subnet

A subnet divides a VNet into smaller IP address ranges. You can place
resources in different subnets and apply network controls,  (Maximum 3000 Subnets we can create in a VNet).

### VNet peering

Connects two Azure virtual networks so resources can communicate using
private IP addresses over the Microsoft backbone.

Peering is not the same as a VPN connection. VNet peering does not
require a VPN gateway.

### Network Security Group (NSG)

An NSG (Network Security Group) is a virtual firewall in Azure that controls inbound and outbound network traffic using security rules.

NSG (Network Security Group) can be associated at both levels:

- 1. Subnet level – Applies to network traffic for resources within that subnet.
- 2. NIC level – Applies to traffic for the specific VM's Network Interface Card.

**AWS vs Azure Networking Comparison**

| Feature | AWS Security Group | AWS NACL | Azure NSG |
|---|---|---|---|
| Allow rules | Yes | Yes | Yes |
| Deny rules | No | Yes | Yes |
| Stateful | Yes | No (Stateless) | Yes |
| Rule evaluation | Aggregated rules | Priority-based | Priority-based |
| Applied to | Network Interface (ENI) | Subnet | Subnet or Network Interface (NIC) |

**Important Difference: Stateful vs Stateless**

**AWS Security Group and Azure NSG (Stateful)**

Both AWS Security Groups and Azure NSGs are stateful.

**Example:**

- You allow inbound SSH traffic on port 22.
- The response traffic is automatically allowed.
- You don't need to create a separate outbound rule for the SSH response traffic.

**AWS NACL (Stateless)**

AWS Network ACLs are stateless.

**Example:**

- You allow inbound SSH traffic on port 22.
- You must also allow the required outbound response traffic through outbound rules.
- NACLs do not automatically allow response traffic.


### Azure DNS

Provides DNS hosting and name resolution services: 
- **Azure DNS:** Host DNS domains and manage DNS records.
- - **Azure Private DNS:** Provide name resolution within virtual networks.

### VPN Gateway

Connects Azure virtual networks to other networks through encrypted
tunnels over the internet.

Common scenarios: 
- Site-to-site VPN: Connect an on-premises network to Azure.
- Point-to-site VPN: Connect an individual client device to Azure.
- VNet-to-VNet VPN: Connect VNets using VPN gateways.

### ExpressRoute

Provides a private connection between an organization's network and
Microsoft cloud services through a connectivity provider. It does not
send traffic over the public internet in the same way as a typical VPN
connection.

**VPN vs. ExpressRoute:** VPN uses encrypted tunnels over the internet;
ExpressRoute uses private connectivity through a provider.

### Public endpoint vs. private endpoint

-   **Public endpoint:** A service is reachable through a public IP
    address or public network endpoint, subject to access controls.
-   **Private endpoint:** Uses a private IP address in your VNet through
    Azure Private Link to access a service privately.

A private endpoint does not automatically disable the service's public
network access; configure that separately when required.

------------------------------------------------------------------------

# 3. Azure storage services

Azure Storage is a cloud storage service used to store different types of data, such as files, documents, images, videos, backups, and virtual machine disks.

For the AZ-104 (Azure Administrator Associate) exam, understand storage services, redundancy options, access tiers, storage accounts, and security configurations.

## 3.1 Azure Storage Account

An Azure Storage Account is a container that provides a unique namespace for storing data in Azure. It provides access to different Azure storage services.

### Main Storage Services

| Service | Purpose | AWS Equivalent |
|---|---|---|
| Blob | Stores unstructured data | Amazon S3 |
| Files | Managed file shares | Amazon EFS / FSx |
| Queue | Stores messages | Amazon SQS |
| Table | NoSQL key-value data | Amazon DynamoDB (conceptually) |
| Disk | VM disks | Amazon EBS |

**Important Points:**
- Each storage account has a globally unique name.
- Storage account names must be lowercase.
- Storage account names must be 3–24 characters.
- Storage accounts are created in a specific Azure region.
- You can configure redundancy, networking, and security.

## 3.2 Types of Azure Storage Services

- Blob
- File
- Queue  (not in 104)
- Table  (not in 104)
- Disk

### A. Azure Blob Storage

Blob Storage is used to store unstructured data such as images, videos, documents, log files, and backups. It is commonly used for large amounts of unstructured data.

Azure Blob Storage is Microsoft's object storage service used to store large amounts of unstructured data, such as:

- Images
- Videos
- Documents
- Backup files
- Log files
- Application data

**AWS Equivalent:** Amazon S3

### Key Features
- Highly scalable and durable.
- Stores unstructured data.
- Accessible through HTTP/HTTPS.
- Supports multiple access tiers.
- Helps optimize storage costs.

---

### * Azure Blob Storage Hierarchy

Blob Storage has three main levels:

1. **Storage Account:** Top-level resource that provides a unique namespace for storage data.
2. **Container:** Logical grouping of blobs, similar to a folder.
3. **Blob:** Actual object or file stored inside a container.

### Example

```text
Storage Account: mystorageaccount
    |
    |--- Container: images
    |       |--- photo1.jpg
    |       |--- photo2.png
    |
    |--- Container: backups
            |--- backup.zip
            |--- database.bak
```

---

### * Types of Azure Blobs

Azure Blob Storage supports three types of blobs.

| Blob Type | Purpose | Example |
|---|---|---|
| Block Blob | Stores text and binary data | Images, videos, PDFs |
| Append Blob | Optimized for append operations | Application logs |
| Page Blob | Supports random read/write operations | Virtual machine disks (VHDs) |

**Remember for AZ-104:**

- Block Blob → General file storage.
- Append Blob → Log files.
- Page Blob → Virtual hard disks.

---

### * Blob Access Tiers

Access tiers help optimize storage costs based on how frequently data is accessed.

| Tier | Usage | Storage Cost | Access |
|---|---|---|---|
| Hot | Frequently accessed data | High | Immediate |
| Cool | Infrequently accessed data | Lower | Immediate |
| Cold | Rarely accessed data | Lower than Cool | Immediate |
| Archive | Long-term backup | Lowest | Requires rehydration |

### * Minimum Retention Periods

- Hot: No minimum.
- Cool: 30 days.
- Cold: 90 days.
- Archive: 180 days.

### Important Exam Points

- Hot, Cool and Cold are online tiers.
- Archive is an offline tier.
- Archive data must be rehydrated before reading or downloading.
- Archive retrieval can take up to 15 hours.
- Moving or deleting data before the minimum retention period may cause early deletion charges.

### Example

- Current application files → Hot.
- Monthly backups → Cool.
- Old backups → Cold.
- Five-year-old backups → Archive.

---

### * Lifecycle Management

Lifecycle Management automatically moves or deletes blobs based on predefined rules.

### Example

```text
If blob is not modified for 30 days
        |
        v
     Move to Cool

If blob is not modified for 90 days
        |
        v
    Move to Archive

If blob is older than 365 days
        |
        v
       Delete
```

### * Benefits

- Reduces storage costs.
- Automatically moves old data to cheaper tiers.
- Deletes unnecessary data.
- Avoids manual management.

**Example:** Move application logs to Cool after 30 days and delete them after 365 days.

---

### * Blob Versioning

Blob Versioning automatically maintains previous versions of a blob when it is modified.

### Example

```text
file.txt
   |
   |--- Version 1
   |--- Version 2
   |--- Version 3 (Current)
```

### Benefits

- Maintains previous versions.
- Helps recover from accidental modifications.
- Allows restoration of earlier versions.

**Note:** Versioning can increase storage costs because previous versions consume storage.

---

### * Soft Delete

Soft Delete protects blobs from accidental deletion.

### Example

1. You upload `backup.zip`.
2. Someone accidentally deletes it.
3. Azure retains the deleted blob for the configured retention period.
4. You can restore it during that period.

**Remember:** Soft Delete = Recover accidentally deleted data.

---

### * Blob Snapshots

A snapshot is a read-only point-in-time copy of a blob.

### Example

```text
Original Blob
    |
    |--- Snapshot 1
    |--- Snapshot 2
    |--- Snapshot 3
```

### * Difference Between Versioning and Snapshots

| Versioning | Snapshot |
|---|---|
| Automatically creates versions when supported data is modified | Created manually or programmatically |
| Maintains previous versions | Maintains point-in-time copies |
| Can restore previous versions | Can restore from snapshots |

---

### * Accessing Azure Blob Storage

You can access and manage blobs using:

- Azure Portal
- Azure Storage Explorer
- AzCopy	
- Azure CLI
- PowerShell
- REST API
- SDKs (Python, .NET, Java, etc.)

**Note:** 
- `Azure Storage Explorer` is a free, standalone desktop application from Microsoft that allows you to manage Azure Storage resources through a GUI.
- `AzCopy` is a command-line utility provided by Microsoft for transferring data to and from Azure Storage. It is mainly used to upload, download, and copy data (large amounts of data) between storage accounts and containers.

### * Allow Blob Anonymous Access

**A. Storage Account Level**
- Allow Blob Anonymous Access: Enabled / Disabled.
- Controls whether containers can allow public anonymous access.

**B. Container Level**

When anonymous access is enabled at the storage account level, configure the container's public access level:

| Access Level | Description |
|---|---|
| Private | No anonymous access |
| Blob | Anyone can read individual blobs if they know the URL |
| Container | Anyone can list and read blobs in the container |

**Important:**
- Account level = Allows or blocks anonymous access.
- Container level = Defines the public access level.
- Best practice = Disable anonymous access unless required.
         
---

### * Security in Blob Storage

| Feature | Purpose |
|---|---|
| Microsoft Entra ID | Identity-based authentication |
| Azure RBAC | Controls who can access storage resources |
| SAS (Shared Access Signature) | Provides limited, time-bound access |
| Storage Account Key | Provides access using account keys |
| Encryption at Rest | Protects stored data |
| Private Endpoint | Allows private network access |

### Important Points

- Prefer Microsoft Entra ID and RBAC for identity-based access.
- SAS provides restricted access without sharing the storage account key.
- Private Endpoint allows private connectivity to storage services.
- Azure Storage encrypts data at rest.

**SAS** is a security mechanism that provides temporary and limited access to Azure Storage resources without sharing the storage account key.

It allows you to control:

- `Permissions`: What users can do (Read, Write, Delete, List).
- `Expiry time`: How long access is allowed.
- `Resource`: Which blob, container, or storage service can be accessed.
- `IP restrictions`: Optionally restrict access to specific IP addresses.
- `Protocol`: Restrict access to HTTPS.

---

### * Blob Storage vs Azure Files

| Feature | Blob Storage | Azure Files |
|---|---|---|
| Storage Type | Object Storage | File Storage |
| Data Organization | Containers and Blobs | Shares and Files |
| Access | HTTP/HTTPS APIs | SMB / NFS |
| Use Case | Images, videos, backups | Shared folders, file servers |
| AWS Equivalent | Amazon S3 | Amazon EFS / FSx (depending on use case) |


### B. Azure Files

Azure Files is a fully managed file-sharing service in Microsoft Azure that allows you to create shared folders in the cloud.

You can access these shared folders from multiple machines using standard file-sharing protocols such as:
- `SMB (Server Message Block)` – commonly used for Windows.
- `NFS (Network File System)` – commonly used for Linux.
-  Azure Files supports both SMB and NFS.
**AWS Equivalent:** Amazon EFS (for shared file storage), although their protocols and capabilities differ.

**Example:**
Suppose you have three Azure Virtual Machines:
- VM1 (Windows)
- VM2 (Windows)
- VM3 (Linux)
You can create one Azure File Share and mount it on supported machines so they can access shared files.

**Use Cases:**
- Shared files between multiple virtual machines.
- Migrating on-premises file servers to Azure.
- Sharing files between applications.

**Important Exam Points:**
- Supports SMB and NFS.
- Can be mounted by multiple VMs.
- Supports hybrid access using Azure File Sync.
- Azure File Sync synchronizes on-premises Windows Server file shares with Azure Files.

**AWS Equivalent:** Amazon EFS (conceptually; Azure Files also supports SMB workloads).

### C. Azure Queue Storage

Queue Storage stores messages that applications can process asynchronously.

**Example:**
1. Application sends a message to a queue.
2. Queue stores the message.
3. Another application reads the message.
4. The application processes the task.

**Use Cases:**
- Background processing.
- Decoupling application components.
- Asynchronous communication.

**AWS Equivalent:** Amazon SQS.

### D. Azure Table Storage

Azure Table Storage is a NoSQL key-value storage service used to store structured, non-relational data.

**Important Points:**
- Does not require a fixed relational database schema.
- Stores data as entities.
- Uses PartitionKey and RowKey to identify entities.
- Suitable for large amounts of semi-structured data.

**AWS Equivalent:** Amazon DynamoDB (conceptually).

### E. Azure Managed Disks

Azure provides `Managed Disks` for Azure Virtual Machines. These disks act like physical hard drives attached to a server, but they are hosted and managed by Azure. Azure `Managed Disks` are block-level storage volumes that you can attach to Azure Virtual Machines.

There are two important concepts to understand:
**1. Managed Disk:** Storage attached to an Azure VM, generally used by one VM at a time, (**AWS Equivalent:** Amazon EBS).
**2. Shared Disk:** A managed disk that can be attached to multiple VMs simultaneously, (**AWS Equivalent:** Amazon EBS Multi-Attach).


### Types of Managed Disks

| Disk Type | Technology | Use Case |
|---|---|---|
| Ultra Disk | SSD | Extremely high-performance workloads |
| Premium SSD v2 | SSD | High-performance workloads |
| Premium SSD | SSD | Production workloads |
| Standard SSD | SSD | General-purpose workloads |
| Standard HDD | HDD | Low-cost, less demanding workloads |

**AZ-104 Point:** Disk selection depends on performance requirements, cost and workload.
Remember:
- SSD = Faster performance.
- HDD = Lower cost.
- Ultra Disk = Extremely high performance.
- Standard HDD = Budget-friendly storage.

**Important Points:**
- Used as OS disks and data disks.
- Azure manages the underlying storage infrastructure.
- Supports different performance tiers.
- Can create snapshots and disk backups.

## 3.3 Azure Blob Storage Access Tiers

Access tiers help optimize storage costs based on how frequently data is accessed.

| Tier | Usage | Storage Cost | Access Cost |
|---|---|---|---|
| Hot | Frequently accessed data | Higher | Lower |
| Cool | Infrequently accessed data | Lower | Higher |
| Cold | Rarely accessed data | Even lower | Higher |
| Archive | Rarely accessed, long-term data | Lowest | Highest |

**Important Exam Points:**
- Hot → Frequently accessed data.
- Cool → Infrequently accessed data; minimum 30-day retention.
- Cold → Rarely accessed data; minimum 90-day retention.
- Archive → Long-term storage; minimum 180-day retention.
- Archive data is offline and must be rehydrated before reading.
- Rehydration can take hours depending on priority and data size.

**Examples:**
- Website images accessed frequently → Hot.
- Monthly reports → Cool.
- Old business records → Cold.
- Long-term compliance backups → Archive.

## 3.4 Storage Redundancy

| Type | Description |
|---|---|
| LRS | 3 copies in one data center |
| ZRS | 3 copies across availability zones |
| GRS | LRS + secondary region |
| GZRS | ZRS + secondary region |

**Additional Options:**
- RA-GRS → Read access to secondary region.
- RA-GZRS → Read access to secondary region.

**Remember:**
- LRS = Local
- ZRS = Zones
- GRS = Regions
- GZRS = Zones + Regions

## 3.5 Performance Tiers

| Type | Description |
|---|---|
| Standard | General-purpose storage |
| Premium | SSD-based, high performance |

## 3.6 Storage Account Types

| Type | Purpose |
|---|---|
| Standard GPv2 | Blob, Files, Queue, Table |
| Premium Block Blobs | High-performance blobs |
| Premium File Shares | High-performance files |
| Premium Page Blobs | High-performance page blobs |

## 3.7 Storage Security

**Access Methods:**
- Access Keys → Two keys providing broad storage account access.
- SAS → Temporary, restricted access to storage resources.
- Entra ID / RBAC → Identity-based access.

### SAS Types

- User Delegation SAS → Entra ID.
- Service SAS → Specific storage resource.
- Account SAS → Multiple supported storage services.

### RBAC Roles

- Reader → Read blob data.
- Contributor → Read, write, delete.
- Owner → Full blob data control.

**Additional Security Features:**
- Encryption → Enabled by default; supports customer-managed keys.
- Network Security → Firewall, VNet rules, Private Endpoint.

## 3.8 Lifecycle Management

Automatically moves or deletes blobs based on rules.

**Example:** Hot → Cool → Archive → Delete.

**Purpose:** Reduce storage costs.

## 3.9 Azure File Sync

Synchronizes on-premises Windows Server files with Azure Files.

**Important Components:**
- Cloud Endpoint → Azure file share.
- Server Endpoint → On-premises folder.
- Sync Group → Synchronization relationship.
- Cloud Tiering → Keeps frequently used files locally.

## 3.10 Quick Service Comparison

| Requirement | Service |
|---|---|
| Images, videos, documents | Blob Storage |
| Shared files | Azure Files |
| Messages | Queue Storage |
| NoSQL data | Table Storage |
| VM disks | Managed Disks |
| File synchronization | Azure File Sync |
| Temporary access | SAS |
| Identity-based access | RBAC |
| Automatic blob movement | Lifecycle Management |
| Zone protection | ZRS |
| Regional protection | GRS |
| Zone + regional protection | GZRS |
| Secondary region read access | RA-GRS / RA-GZRS |





------------------------------------------------------------------------

# 4. Azure identity, access, and security

## 4.1 What is Microsoft Entra ID?

Microsoft Entra ID (formerly Azure AD) is Microsoft's cloud-based **Identity and Access Management (IAM)** service.

It helps organizations manage:
- Users and groups.
- Authentication and authorization.
- Application access.
- Multi-Factor Authentication (MFA).
- Identity security and access policies.

**Example:** When an employee logs in to the Azure Portal, Microsoft Entra ID verifies their identity and manages their access.

**AWS equivalent:** AWS IAM (conceptually similar).

## 4.2 What is a Tenant?

A **Tenant** is a dedicated instance of Microsoft Entra ID created for an organization.

It acts as an identity boundary where an organization manages its users, groups, applications and security policies.

**Example:** ABC Technologies creates a Microsoft Entra ID tenant to manage its employees and applications.

Each tenant has:
- Unique Tenant ID (GUID).
- Tenant name.
- Default domain (for example, `company.onmicrosoft.com`).
- Users and groups.
- Applications and service principals.
- Identity and security policies.

## 4.3 Tenant vs Azure Subscription

| Feature | Entra ID Tenant | Azure Subscription |
|---|---|---|
| Purpose | Identity management | Resource and billing management |
| Contains | Users, groups, applications | VMs, Storage, VNet, etc. |
| Manages | Authentication and identities | Azure resource deployment |
| Identifier | Tenant ID | Subscription ID |
| Example | Company employee accounts | Company's Azure infrastructure |

**Important points:**
- One tenant can be associated with multiple Azure subscriptions.
- A subscription is associated with one Entra ID tenant at a time.
- A subscription uses its associated tenant for identity and access management.

**Remember:**
- Tenant = Identity boundary.
- Subscription = Resource and billing boundary.

## 4.4 Microsoft Entra ID vs Active Directory (AD DS)

| Feature | Microsoft Entra ID | Windows AD DS |
|---|---|---|
| Type | Cloud-based identity service | Traditional directory service |
| Authentication | Modern authentication | Kerberos, NTLM |
| Protocols | OAuth 2.0, OpenID Connect, SAML | LDAP, Kerberos |
| Management | Cloud-based | Domain Controller |
| Main purpose | Cloud identity management | Windows domain management |

**Exam point:** Microsoft Entra ID is not simply a cloud version of Windows Server Active Directory.

## 4.5 Microsoft Entra ID Users

A user account represents an individual who needs access to organizational resources.

| User Type | Description |
|---|---|
| Member | Internal organization user |
| Guest | External user invited to collaborate |

**Examples:**
- Company employee → Member.
- External consultant → Guest.

Guest users are commonly used for external collaboration through Microsoft Entra B2B.

## 4.6 Microsoft Entra ID Groups

Groups help administrators manage multiple users together instead of assigning permissions individually.

### Group types

| Group Type | Description |
|---|---|
| Security Group | Used to assign access and permissions |
| Microsoft 365 Group | Used for collaboration with Teams, Outlook and SharePoint |

### Membership types

| Type | Description |
|---|---|
| Assigned | Administrator manually adds members |
| Dynamic User | Membership based on user attributes |
| Dynamic Device | Membership based on device attributes |

**Example:** Create a `DevOps-Team` security group and assign Contributor permissions to the group.

## 4.7 Authentication Methods

Authentication verifies the identity of a user.

Common methods:
- **Password:** Traditional username and password.
- **MFA:** Requires multiple verification methods.
- **Microsoft Authenticator:** Mobile-based verification.
- **FIDO2 Security Key:** Hardware-based passwordless authentication.
- **Passwordless:** Sign-in without a traditional password.

### Multi-Factor Authentication (MFA)

MFA requires users to provide multiple verification factors.

Examples:
- Something you know – Password.
- Something you have – Mobile phone or security key.
- Something you are – Fingerprint or face recognition.

**Example:** A user enters a password and approves a sign-in request through Microsoft Authenticator.

## 4.8 Conditional Access

Conditional Access controls access based on specific conditions.

**Basic idea:** If specified conditions are met, apply the configured access controls.

### Common conditions
- User or group.
- Location.
- Device platform.
- Device compliance.
- Application.
- Sign-in risk.

### Common access controls
- Require MFA.
- Block access.
- Require a compliant device.
- Require an approved client application.

**Example:** An employee signing in from an unfamiliar location may be required to complete MFA.

**Exam point:** Conditional Access is an important part of Microsoft's Zero Trust security approach.

## 4.9 Azure Role-Based Access Control (Azure RBAC)

Azure RBAC controls what users can do with Azure resources.

### Three important components

1. **Security Principal:** Who receives permission?
2. **Role Definition:** What permissions are granted?
3. **Scope:** Where do permissions apply?

### Common built-in roles

| Role | Permissions |
|---|---|
| Owner | Full access, including role assignment |
| Contributor | Create and manage resources, but cannot assign roles |
| Reader | View resources only |
| User Access Administrator | Manage user access to Azure resources |
| Storage Blob Data Reader | Read blob data |
| Storage Blob Data Contributor | Read, write and delete blob data |

### RBAC scopes

Azure RBAC can be assigned at four levels:

1. Management Group
2. Subscription
3. Resource Group
4. Individual Resource

**Important:** Permissions assigned at a higher scope are inherited by lower scopes.

**Example:** If a user gets the Reader role at Resource Group level, they can view the resources inside that Resource Group.

## 4.10 Azure RBAC vs Microsoft Entra Roles

These are different concepts.

| Azure RBAC | Entra Roles |
|---|---|
| Controls Azure resource access | Controls identity and tenant administration |
| Manages Azure resources | Manages users, groups and tenant settings |
| Example: Contributor | Example: Global Administrator |
| Scope: Azure resources | Scope: Tenant or supported administrative units |

**Examples:**
- **Contributor:** Manage Azure resources, but cannot assign Azure RBAC roles.
- **Global Administrator:** Broad administrative control over the Entra tenant.
- **User Administrator:** Manage users and groups within the role's permissions.

**Exam point:** Global Administrator is not automatically the same as Azure Subscription Owner.

## 4.11 Managed Identities

Managed Identity provides an Azure resource with an identity in Microsoft Entra ID.

It allows Azure services to authenticate to other services without storing usernames, passwords or application secrets in code.

### Types of Managed Identities

| Type | Description |
|---|---|
| System-assigned | Created and tied to one Azure resource |
| User-assigned | Created independently and can be assigned to multiple resources |

### Example: VM accessing Azure Key Vault

Without Managed Identity:
- Store credentials or secrets.
- Maintain and rotate credentials.
- Risk exposing credentials in code or configuration.

With Managed Identity:
1. Enable Managed Identity on the VM.
2. Assign the required Key Vault permissions.
3. The VM authenticates using its identity.

**Important exam points:**
- System-assigned identity is deleted when its associated resource is deleted.
- User-assigned identity has an independent lifecycle.
- Managed Identity uses Microsoft Entra ID for authentication.
- Authentication alone does not grant access; the identity must also be assigned the required permissions.

## 4.12 App Registrations and Service Principals

These concepts are used when applications need to authenticate with Microsoft Entra ID.

| Term | Description |
|---|---|
| App Registration | Registers an application's definition in Entra ID |
| Service Principal | The application's identity in a tenant |
| Client Secret | A credential used by an application |
| Certificate | Another credential used for application authentication |

**Example:** An application needs to access Microsoft Graph or Azure resources.

1. Register the application in Entra ID.
2. A service principal represents the application in the tenant.
3. Configure the required permissions and grant consent where needed.
4. Authenticate using an appropriate credential, such as a certificate or client secret, where applicable.

**Remember:**
- App Registration = Application definition.
- Service Principal = Application identity in a tenant.

## 4.13 Self-Service Password Reset (SSPR)

SSPR allows users to reset their own passwords without contacting an IT administrator.

### Example
1. Employee forgets their password.
2. Selects **Forgot Password**.
3. Verifies identity using registered authentication methods.
4. Resets the password.

**Benefits:**
- Reduces IT support workload.
- Allows users to recover accounts independently.
- Improves productivity.

## 4.14 External Users – Microsoft Entra B2B

Microsoft Entra B2B allows organizations to invite external users such as partners, vendors and consultants.

**Example:** A company invites an external DevOps consultant as a Guest user to access permitted resources.

1. Guest receives an invitation.
2. Guest accepts the invitation.
3. Guest uses their identity to access authorized resources.

## 4.15 Important AZ-104 Exam Revision Table

| Concept | Remember |
|---|---|
| Microsoft Entra ID | Cloud identity and access management |
| Tenant | Identity boundary |
| Tenant ID | Unique tenant identifier |
| Subscription | Resource and billing boundary |
| Member User | Internal organization user |
| Guest User | External user |
| Security Group | Manage access for multiple users |
| Dynamic Group | Automatically manages membership |
| MFA | Multiple authentication factors |
| Conditional Access | Access based on conditions |
| Azure RBAC | Azure resource permissions |
| Owner | Full access + role assignment |
| Contributor | Manage resources, cannot assign roles |
| Reader | Read-only access |
| SSPR | Users reset their own passwords |
| Managed Identity | Azure resource identity without stored credentials |
| App Registration | Application definition |
| Service Principal | Application identity in a tenant |

## 4.16 Important AZ-104 Exam Scenarios

| Question | Answer |
|---|---|
| Allow a developer to manage VMs but not assign permissions? | Contributor |
| Allow a VM to access Key Vault without stored credentials? | Managed Identity |
| Give five developers access to a Resource Group? | Security Group + Azure RBAC |
| Invite an external consultant? | Guest User |
| Require MFA from unfamiliar locations? | Conditional Access |
| Allow users to reset forgotten passwords? | SSPR |
| Assign one identity to multiple Azure VMs? | User-assigned Managed Identity |
| Manage Entra users and groups? | User Administrator role |
| Manage almost all aspects of an Entra tenant? | Global Administrator |

## 4.17 AZ-104 Study Priority

### High Priority
- Create and manage users.
- Create and manage groups.
- Member vs Guest users.
- Understand tenants and subscriptions.
- Assign Azure RBAC roles.
- Understand RBAC scopes and inheritance.
- Understand built-in Azure roles.

### Additional Concepts
- MFA and Conditional Access.
- Managed Identities.
- App Registrations and Service Principals.
- Entra Roles vs Azure RBAC.
- SSPR and external collaboration.

## Official Microsoft Resources

- [AZ-104 Exam Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Microsoft Entra ID Documentation](https://learn.microsoft.com/en-us/entra/identity/)

**Study Tip:** Practise creating users, groups, assigning RBAC roles and enabling Managed Identity in the Azure Portal. These practical exercises are useful for understanding AZ-104 scenario-based questions.
"""
path = "/mnt/data/Microsoft_Entra_ID_AZ-104_Study_Notes_README.md"
with open(path, "w", encoding="utf-8") as f:
    f.write(content)
print(path)


------------------------------------------------------------------------

# 5. Describe Azure management and governance (30--35%)

## 5.1 Azure cost management

Azure costs can be affected by: - Resource type and size - Region -
Usage duration - Storage capacity and access tier - Network data
transfer - Licensing - Pricing model - Redundancy and availability
choices

### Azure Pricing Calculator

Use the Pricing Calculator to estimate the expected cost of Azure
services before deployment.

It is useful for planning and comparing configurations. It is an
estimate, not a guarantee of the final bill.

### Azure Cost Management

Use Cost Management capabilities to analyze, monitor, and manage cloud
spending.

Common capabilities include: - Cost analysis - Budgets - Alerts - Cost
recommendations - Cost exports and reporting

### Azure tags

Tags are key-value pairs applied to resources to help organize and
report on them.


**Example:** Azure Resource Tags

| Tag | Value |
|---|---|
| **Environment** | Production |
| **Department** | Finance |
| **Owner** | PlatformTeam |
| **Application** | OnlineStore |


Tags can help with cost allocation, ownership, and automation. Tags do
not automatically reduce costs or enforce governance by themselves.

## 5.2 Governance and compliance

### Microsoft Purview

A family of data governance, risk, and compliance capabilities that
helps organizations discover, understand, govern, and protect data
across supported environments.

For AZ-900, remember its purpose at a high level: data governance and
compliance.

### Azure Policy

Helps create, assign, and manage rules that enforce organizational
standards and assess compliance.

**Example:** Require resources to be deployed only in approved Azure
regions.

Policy can audit, deny, or deploy related configuration depending on the
policy effect and scenario.

### Resource locks

Help prevent accidental deletion or modification of Azure resources.

-   **CanNotDelete:** Authorized users can read and modify the resource,
    but cannot delete it while the lock applies.
-   **ReadOnly:** Authorized users can read the resource but cannot
    modify or delete it while the lock applies.

Locks do not replace RBAC. A lock and permissions solve different
problems.

## 5.3 Managing and deploying Azure resources

### Azure portal

A web-based graphical interface for creating, configuring, monitoring,
and managing Azure resources.

### Azure Cloud Shell

A browser-accessible shell for managing Azure resources. It supports
Azure CLI and Azure PowerShell and provides an authenticated
environment.

### Azure CLI

A cross-platform command-line tool for managing Azure resources.
Commands commonly begin with `az`.

Example:

``` bash
az login
az group list
az vm list
```

### Azure PowerShell

A PowerShell-based set of modules for managing Azure resources.

Example:

``` powershell
Connect-AzAccount
Get-AzResourceGroup
Get-AzVM
```

### Azure Arc

Extends Azure management and governance capabilities to resources
outside Azure, including on-premises and supported multicloud
environments.

**Example:** Apply governance and monitoring approaches to servers that
are not hosted in Azure.

### Infrastructure as Code (IaC)

IaC means defining infrastructure through code or declarative
configuration files instead of creating every resource manually.

Benefits: - Repeatable deployments - Version control - Consistency -
Automation - Easier review and collaboration

### Azure Resource Manager (ARM)

Azure Resource Manager is the deployment and management service for
Azure. It provides a consistent management layer for creating, updating,
and deleting resources.

### ARM templates

JSON files that declaratively describe Azure infrastructure and
configuration to deploy.

**Exam distinction:** ARM is the management/deployment layer; ARM
templates are files that describe the resources to deploy.

------------------------------------------------------------------------

# 6. Azure monitoring tools

## 6.1 Azure Advisor

Provides personalized recommendations to help improve Azure environments
across areas such as: - Reliability - Security - Performance -
Operational excellence - Cost

**Example:** Advisor may recommend resizing an underutilized VM to
reduce cost.

## 6.2 Azure Service Health

Provides information about Azure service issues, planned maintenance,
and health advisories that may affect your resources.

It helps answer: "Is an Azure platform issue affecting my services?"

## 6.3 Azure Monitor

A monitoring service for collecting, analyzing, and acting on telemetry
from Azure and supported environments.

It includes metrics, logs, alerts, and related monitoring capabilities.

### Metrics

Numerical measurements collected over time, such as CPU percentage,
network throughput, and request count.

### Logs and Log Analytics

Logs contain records and events that can be queried and analyzed. Log
Analytics workspaces store log data for analysis using Kusto Query
Language (KQL).

### Azure Monitor alerts

Notify or trigger actions when a monitored condition is met.

**Example:** Create an alert when VM CPU usage remains above a defined
threshold.

### Application Insights

An application performance monitoring (APM) feature of Azure Monitor. It
helps monitor application availability, performance, failures,
dependencies, and user-related telemetry.

### Monitoring tools --- quick comparison

| Tool | Main Purpose |
|---|---|
| **Azure Monitor** | Collects, analyzes, and monitors telemetry data from Azure resources and applications. |
| **Log Analytics** | Queries and analyzes log data using Kusto Query Language (KQL). |
| **Azure Monitor Alerts** | Sends notifications or triggers automated actions when defined conditions are met. |
| **Application Insights** | Monitors application performance, availability, dependencies, and failures. |
| **Azure Advisor** | Provides personalized recommendations for cost, security, reliability, performance, and operational excellence. |
| **Azure Service Health** | Provides information about Azure service incidents, planned maintenance, and health advisories. |


------------------------------------------------------------------------

# 7. High-value exam comparisons

  
# 7. High-Value Exam Comparisons

| Compare | Key Difference |
|---|---|
| **Region vs. Availability Zone** | A Region is a geographical area containing Azure datacenters, while an Availability Zone is a physically separate location within a region. |
| **Availability Set vs. Availability Zone** | Availability Sets distribute VMs across fault and update domains, while Availability Zones provide datacenter-level separation. |
| **Scalability vs. Elasticity** | Scalability means increasing or decreasing capacity, while elasticity automatically adjusts capacity based on demand. |
| **High Availability (HA) vs. Disaster Recovery (DR)** | HA minimizes service downtime, while DR focuses on restoring services after a major disruption. |
| **IaaS vs. PaaS vs. SaaS** | Provider management increases from IaaS to SaaS, while customer infrastructure management decreases. |
| **VNet Peering vs. VPN Gateway** | VNet Peering connects VNets over Microsoft's backbone, while VPN Gateway connects networks using encrypted VPN tunnels. |
| **VPN Gateway vs. ExpressRoute** | VPN Gateway uses encrypted tunnels over the internet, while ExpressRoute provides private connectivity through a connectivity provider. |
| **Public Endpoint vs. Private Endpoint** | A Public Endpoint uses a public network endpoint, while a Private Endpoint uses a private IP address through Azure Private Link. |
| **Blob Storage vs. Azure Files** | Blob Storage is object storage for unstructured data, while Azure Files provides managed file shares. |
| **Azure Migrate vs. Azure Data Box** | Azure Migrate helps assess and migrate workloads to Azure, while Data Box transfers large amounts of data using physical devices. |
| **Microsoft Entra ID vs. Entra Domain Services** | Entra ID provides cloud identity and access management, while Entra Domain Services provides managed domain capabilities such as LDAP, Kerberos, and Group Policy. |
| **Authentication vs. Authorization** | Authentication verifies identity, while Authorization determines what an identity is allowed to access or do. |
| **Azure RBAC vs. Azure Policy** | Azure RBAC controls who can perform actions on resources, while Azure Policy enforces and evaluates organizational standards. |
| **Resource Lock vs. RBAC** | Resource Locks help prevent accidental deletion or modification, while RBAC controls user permissions. |
| **Azure Advisor vs. Azure Service Health** | Azure Advisor provides personalized recommendations, while Service Health provides information about Azure service incidents and planned maintenance. |
| **Azure Monitor vs. Application Insights** | Azure Monitor provides broad monitoring capabilities, while Application Insights focuses on application performance, availability, and failures. |


------------------------------------------------------------------------

# 8. Scenario-based practice questions

1.  **A company wants to run a custom Linux server and install its own
    packages. Which service?**\
    Azure Virtual Machines (IaaS).

2.  **A developer wants to deploy a web application without managing the
    operating system. Which service?**\
    Azure App Service (PaaS).

3.  **A company wants code to execute when a queue message arrives,
    without managing servers. Which service?**\
    Azure Functions.

4.  **A company wants to connect its office network to Azure over an
    encrypted internet connection. Which service?**\
    VPN Gateway.

5.  **A company needs private, dedicated connectivity to Microsoft cloud
    services through a connectivity provider. Which service?**\
    ExpressRoute.

6.  **Two Azure VNets need private connectivity over the Microsoft
    backbone. Which feature?**\
    VNet peering.

7.  **A company wants to restrict deployments to approved regions. Which
    service?**\
    Azure Policy.

8.  **An administrator wants to prevent accidental deletion of a
    production database. Which feature?**\
    A `CanNotDelete` resource lock, together with appropriate RBAC
    permissions.

9.  **A company wants recommendations to reduce Azure spending. Which
    service?**\
    Azure Advisor, especially its cost recommendations.

10. **An application team wants to investigate failed requests and slow
    dependencies. Which service?**\
    Application Insights.

11. **A company wants to analyze log records using queries. Which
    service?**\
    Log Analytics.

12. **A company wants to transfer a very large dataset using a physical
    device. Which service?**\
    Azure Data Box.

13. **A company wants to assess and migrate on-premises servers to
    Azure. Which service?**\
    Azure Migrate.

14. **A company wants to manage servers in on-premises and multicloud
    environments through Azure. Which service?**\
    Azure Arc.

15. **A company wants to group subscriptions and apply governance across
    them. Which feature?**\
    Management groups.

------------------------------------------------------------------------

# 9. Short revision checklist

Before taking the exam, make sure you can explain:

-   [ ] Public, private, and hybrid cloud
-   [ ] CapEx, OpEx, and consumption-based pricing
-   [ ] IaaS, PaaS, SaaS, and serverless
-   [ ] Shared responsibility model
-   [ ] Scalability, elasticity, availability, reliability, and disaster
    recovery
-   [ ] Regions, region pairs, availability zones, and sovereign regions
-   [ ] Management groups, subscriptions, resource groups, and resources
-   [ ] VMs, VM Scale Sets, Availability Sets, AVD, containers, AKS, App
    Service, and Functions
-   [ ] VNets, subnets, peering, NSGs, DNS, VPN Gateway, ExpressRoute,
    and endpoints
-   [ ] Blob, Files, Queue, Table, and managed disks
-   [ ] Hot, Cool, Cold, and Archive tiers
-   [ ] LRS, ZRS, GRS, GZRS, RA-GRS, and RA-GZRS
-   [ ] AzCopy, Storage Explorer, Azure File Sync, Azure Migrate, and
    Data Box
-   [ ] Microsoft Entra ID, Entra Domain Services, SSO, MFA, Conditional
    Access, and external identities
-   [ ] Azure RBAC, Zero Trust, defense in depth, and Defender for Cloud
-   [ ] Pricing Calculator, Cost Management, budgets, and tags
-   [ ] Microsoft Purview, Azure Policy, and resource locks
-   [ ] Azure portal, Cloud Shell, CLI, PowerShell, Arc, IaC, ARM, and
    ARM templates
-   [ ] Azure Advisor, Service Health, Monitor, Log Analytics, alerts,
    and Application Insights

------------------------------------------------------------------------

# 10. Suggested study plan

A practical 7-day revision plan:

  -----------------------------------------------------------------------
  Day                                 Focus
  ----------------------------------- -----------------------------------
  1                                   Cloud concepts, deployment models,
                                      service models, shared
                                      responsibility

  2                                   Azure global infrastructure and
                                      resource hierarchy

  3                                   Compute and networking

  4                                   Storage and migration tools

  5                                   Identity, access, and security

  6                                   Cost management, governance,
                                      deployment, and monitoring

  7                                   Revise comparisons, take a practice
                                      assessment, and review weak areas
  -----------------------------------------------------------------------

Try to create a few resources in the Azure portal if you have access to
an Azure subscription. Set a budget and delete test resources when
finished to avoid unexpected charges.

------------------------------------------------------------------------

## Official Microsoft Resources

- [AZ-104 Official Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
- [Azure Administrator Associate Certification](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)
- [Microsoft Learn – Azure Training](https://learn.microsoft.com/en-us/training/azure/)

