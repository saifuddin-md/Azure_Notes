# Microsoft Azure Fundamentals (AZ-900) — Study Notes

> Beginner-friendly exam notes covering the official AZ-900 skills
> measured as of **July 20, 2026**. Microsoft can update exam
> objectives; verify the [official study
> guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
> before your exam.

------------------------------------------------------------------------

## Exam Overview

- **Exam:** AZ-900 — Microsoft Azure Fundamentals
- **Certification:** Microsoft Certified: Azure Fundamentals
- **Level:** Beginner
- **Passing score:** 700/1000
- **Exam duration:** Check the current exam appointment details; the
  time available for answering questions can differ from total
  appointment time.
- **Exam domains:**

| Domain                                   | Weight |
|:-----------------------------------------|-------:|
| Describe cloud concepts                  | 25–30% |
| Describe Azure architecture and services | 35–40% |
| Describe Azure management and governance | 30–35% |

**Study tip:** Understand what each service does, when to use it, and
how it differs from similar services. AZ-900 is a fundamentals exam, not
an implementation or command memorization exam.

------------------------------------------------------------------------

# 1. Describe Cloud Concepts (25–30%)

## 1.1 What is Cloud Computing?

Cloud computing is the delivery of computing services—such as servers,
storage, databases, networking, and software—over the internet, usually
with on-demand access and usage-based pricing.

Instead of buying and maintaining all physical infrastructure, an
organization can rent services from a cloud provider such as Microsoft
Azure.

**Example:** Instead of purchasing a physical server for an application,
create an Azure Virtual Machine and pay for the resources used.

### Benefits of cloud computing

| Benefit           | Meaning                                                                        | Example                                         |
|:------------------|:-------------------------------------------------------------------------------|:------------------------------------------------|
| High availability | Services remain accessible with minimal downtime                               | Deploy an application across availability zones |
| Scalability       | Increase or decrease resources to meet demand                                  | Add VM capacity as traffic grows                |
| Elasticity        | Automatically scale resources up or down as demand changes                     | Autoscale application instances                 |
| Reliability       | Cloud services are designed to recover and continue operating                  | Use redundant infrastructure                    |
| Predictability    | Better ability to estimate performance and costs using monitoring and planning | Forecast monthly spending                       |
| Security          | Cloud providers offer security capabilities and infrastructure protections     | Identity controls, encryption, firewalls        |
| Governance        | Apply rules and controls across cloud resources                                | Azure Policy                                    |
| Manageability     | Manage resources through portals, APIs, CLI, templates, and automation         | Azure Portal or Azure CLI                       |
| Agility           | Provision resources quickly                                                    | Create a VM in minutes                          |
| Disaster recovery | Restore services after a major failure                                         | Replicate workloads to another region           |

**Scalability vs. Elasticity** - **Scalability:** Capacity can be
increased or decreased to handle workload changes. - **Elasticity:**
Capacity can automatically adjust as demand changes, often dynamically.

**Vertical vs. horizontal scaling** - **Vertical scaling (scale
up/down):** Change the size of one machine, such as adding CPU or RAM. -
**Horizontal scaling (scale out/in):** Add or remove instances, such as
adding more VMs behind a load balancer.

## 1.2 Capital Expenditure vs. Operational Expenditure

| CapEx                                                       | OpEx                                                  |
|:------------------------------------------------------------|:------------------------------------------------------|
| Upfront spending on physical assets                         | Ongoing spending on services                          |
| Often involves purchasing hardware and datacenter equipment | Pay for cloud resources as consumed                   |
| Organization owns and maintains the purchased equipment     | Provider operates the underlying cloud infrastructure |
| Example: Buy servers and networking equipment               | Example: Pay monthly for Azure VM usage               |

Cloud computing commonly shifts spending from large upfront capital
purchases toward operational, consumption-based costs. It does not mean
every cloud expense is automatically lower.

## 1.3 Consumption-Based Model

You pay based on the services and resources you consume.

Examples: - A VM running for more hours generally incurs more compute
charges. - Storage costs depend on stored data, redundancy, tier, and
operations. - Network data transfer can incur charges depending on
direction and service.

**Advantages** - No need to purchase all infrastructure upfront. - Scale
usage based on demand. - Pay for what you use, subject to the service’s
pricing rules.

## 1.4 Cloud Pricing Models

Common pricing approaches include: - **Pay-as-you-go:** Pay for usage
without a long-term commitment. - **Reserved capacity/commitment
options:** Commit to eligible usage for a period in exchange for
discounted pricing. - **Spot pricing:** Use spare provider capacity at a
discount, but workloads can be interrupted. - **Consumption-based
services:** Charges depend on actual executions, requests, or resource
consumption.

Always check service-specific terms. Not every pricing model is
available for every Azure service.

## 1.5 Cloud Deployment Models

### Public Cloud

Cloud infrastructure is operated by a cloud provider and services are
delivered over the internet.

- Shared provider infrastructure, with logical isolation between
  customers.
- Fast provisioning and broad service availability.
- No need for the customer to own the provider’s datacenters.

**Use case:** Hosting a public website or a new application in Azure.

### Private Cloud

Cloud infrastructure is dedicated to one organization. It may be hosted
in the organization’s own datacenter or by a service provider.

- Greater control over infrastructure.
- Can support specific regulatory or technical requirements.
- Organization/provider has responsibility for operating the private
  environment.

**Use case:** An organization that needs dedicated infrastructure for
specific workloads.

### Hybrid Cloud

Combines private infrastructure with public cloud services, allowing
workloads and data to operate across both environments.

**Use case:** Keep a legacy application on-premises while extending
capacity or deploying new services in Azure.

| Model   | Infrastructure                                | Typical use                           |
|:--------|:----------------------------------------------|:--------------------------------------|
| Public  | Provider-operated shared cloud infrastructure | General workloads, rapid scaling      |
| Private | Dedicated to one organization                 | Specific control or compliance needs  |
| Hybrid  | Combination of private and public             | Gradual migration, mixed environments |

## 1.6 Shared Responsibility Model

The cloud provider and customer share security and operational
responsibilities. The exact division depends on the service model.

The provider is always responsible for the physical datacenter, physical
network, and physical hosts in its cloud. The customer remains
responsible for areas such as data, identities, access permissions, and
correct configuration.

| Responsibility                | On-premises | IaaS     | PaaS     | SaaS     |
|:------------------------------|:------------|:---------|:---------|:---------|
| Physical datacenter           | Customer    | Provider | Provider | Provider |
| Physical network              | Customer    | Provider | Provider | Provider |
| Physical hosts                | Customer    | Provider | Provider | Provider |
| Operating system              | Customer    | Customer | Provider | Provider |
| Application                   | Customer    | Customer | Customer | Provider |
| Data and access configuration | Customer    | Customer | Customer | Customer |

This is a simplified learning view. SaaS customers still configure
users, permissions, data sharing, and service settings. IaaS customers
manage more of the stack than PaaS or SaaS customers.

## 1.7 Cloud Service Types

### Infrastructure as a Service (IaaS)

Provides virtualized infrastructure such as virtual machines, storage,
and networking.

- Customer manages the operating system, applications, and data.
- Provider manages physical infrastructure.
- Offers high control and flexibility.

**Azure example:** Azure Virtual Machines.

**Use case:** Lift and shift a server-based application that needs
OS-level access.

### Platform as a Service (PaaS)

Provides a managed platform for building, deploying, and running
applications.

- Provider manages infrastructure and much of the platform.
- Customer focuses on application code, data, and configuration.
- Reduces OS and infrastructure administration.

**Azure examples:** Azure App Service, Azure SQL Database.

**Use case:** Deploy a web application without managing the underlying
VM.

### Software as a Service (SaaS)

Provides ready-to-use software over the internet.

- Provider manages the application and underlying infrastructure.
- Customer uses and configures the software and manages its data/access.
- Usually accessed through a browser or application.

**Examples:** Microsoft 365, Dynamics 365.

**Use case:** Use hosted email, collaboration, or business software.

| Feature                               | IaaS           | PaaS           | SaaS                 |
|:--------------------------------------|:---------------|:---------------|:---------------------|
| Ready-to-use application              | No             | Usually no     | Yes                  |
| Customer manages OS                   | Yes            | No             | No                   |
| Customer manages application code     | Yes            | Yes            | Usually no           |
| Infrastructure management by provider | Physical layer | Broad platform | Entire service stack |
| Control for customer                  | Highest        | Medium         | Lowest               |

**Memory tip:** IaaS = rent infrastructure; PaaS = rent a platform; SaaS
= use finished software.

## 1.8 Serverless Computing

Serverless lets developers run code or use managed services without
managing the underlying servers.

- The provider manages the infrastructure.
- Capacity can scale automatically.
- Billing is often based on executions, requests, or consumption.
- Serverless does not mean servers do not exist.

**Azure example:** Azure Functions.

**Use case:** Run code when an HTTP request arrives, a file is uploaded,
or a scheduled event occurs.

------------------------------------------------------------------------

# 2. Describe Azure Architecture and Services (35–40%)

## 2.1 Azure Global Infrastructure

### Datacenters

Physical facilities containing servers, storage, and networking
equipment. Azure services run on Microsoft’s global datacenter
infrastructure.

### Regions

A geographic area containing one or more Azure datacenters connected
through a low-latency network.

- Resources are deployed into supported regions.
- Service availability and pricing can vary by region.
- Choose a region based on latency, compliance, service availability,
  and cost.

### Region Pairs

Some Azure regions are paired with another region in the same geography
(subject to Microsoft’s regional design).

Benefits can include: - Support for certain disaster recovery
strategies. - Platform update sequencing in paired regions. - Data
residency considerations, subject to service-specific rules.

Not every Azure service automatically replicates data to a paired
region.

### Sovereign Regions

Special Azure environments designed for specific government or national
requirements, with additional compliance, residency, or operational
controls.

### Availability Zones

Physically separate locations within an Azure region. Each zone has
independent power, cooling, and networking.

- Protect applications from certain datacenter-level failures.
- Deploy supported resources across multiple zones for higher
  availability.
- Not every region or service supports availability zones.

**Region vs. Availability Zone** - Region = geographic area. -
Availability Zone = isolated location within a region.

## 2.2 Azure Resource Hierarchy

Azure resources are organized into a management hierarchy.

``` text
Microsoft Entra Tenant
└── Management Groups
    └── Subscriptions
        └── Resource Groups
            └── Resources
```

### Resource

An individual Azure service or component, such as a VM, storage account,
virtual network, or database.

### Resource Group

A logical container for resources that share a lifecycle or management
purpose.

- A resource belongs to one resource group at a time.
- A resource group can contain resources from different Azure services.
- Resources in a resource group can be in different regions.
- Deleting a resource group can delete its contained resources.

### Subscription

A logical boundary for billing, access management, and resource
deployment.

- Contains resource groups and resources.
- Provides a billing and management boundary.
- An organization can have multiple subscriptions.

### Management Group

A container used to organize multiple subscriptions.

- Apply governance and policy across subscriptions.
- Useful for large organizations.

**Exam point:** Management groups sit above subscriptions; subscriptions
contain resource groups; resource groups contain resources.

## 2.3 Azure Compute Services

Compute services provide processing power to run applications and
workloads.

### Azure Virtual Machines (VMs)

On-demand virtual servers running Windows or Linux.

Use VMs when: - You need OS-level control. - You need to install custom
software. - You are migrating an existing server workload. - Your
application needs specific OS configuration.

A VM commonly uses: - VM size (CPU and memory) - Operating system
image - OS and data disks - Virtual network and subnet - Network
interface - Authentication and security settings

### Virtual Machine Scale Sets (VMSS)

Manage and scale a group of load-balanced VMs.

- Increase or decrease VM instances.
- Useful for applications with changing demand.
- Can integrate with autoscaling and availability options.

### Availability Sets

Help protect VMs from planned maintenance and certain hardware failures
by distributing them across fault domains and update domains.

- **Fault domain:** Separate physical hardware grouping, such as power
  and network resources.
- **Update domain:** Logical grouping updated during planned
  maintenance.

Availability sets are not the same as availability zones.

### Azure Virtual Desktop (AVD)

A desktop and application virtualization service that delivers Windows
desktops and applications to users remotely.

Use case: Provide employees with centrally managed desktops.

### Containers

Package an application and its dependencies into a portable unit.

- Lightweight compared with full VMs.
- Share the host operating system kernel.
- Useful for microservices and consistent application deployment.

Azure container services: - **Azure Container Instances (ACI):** Run
containers without managing VMs or a container orchestrator. - **Azure
Kubernetes Service (AKS):** Managed Kubernetes for orchestrating
containerized applications. - **Azure Container Apps:** Managed
environment for containerized applications, including microservices and
event-driven workloads.

### Azure Functions

Serverless compute for event-driven code.

Examples: - Process a file when it is uploaded. - Run a scheduled
task. - Respond to an HTTP request.

### Azure App Service

Managed platform for hosting web applications, REST APIs, and mobile
back ends.

- Supports common application runtimes.
- Microsoft manages the underlying infrastructure.
- Supports deployment slots and scaling features depending on plan.

### Compute comparison

| Service               | Main purpose                           | Infrastructure management                                                |
|:----------------------|:---------------------------------------|:-------------------------------------------------------------------------|
| Azure VM              | Full virtual server                    | Customer manages OS and apps                                             |
| VM Scale Sets         | Group of scalable VMs                  | Customer manages OS and apps                                             |
| ACI                   | Run individual containers              | No VM management                                                         |
| AKS                   | Orchestrate containers with Kubernetes | Azure manages the control plane; customer manages workload configuration |
| Container Apps        | Managed container applications         | Platform manages much of the infrastructure                              |
| Azure Functions       | Event-driven serverless code           | Platform manages infrastructure                                          |
| App Service           | Host web apps and APIs                 | Platform manages infrastructure                                          |
| Azure Virtual Desktop | Deliver virtual desktops/apps          | Managed service with customer configuration responsibilities             |

## 2.4 Azure Networking

### Azure Virtual Network (VNet)

A private network in Azure that allows Azure resources to communicate
securely.

Common uses: - Connect VMs and other supported resources. - Segment
networks using subnets. - Control traffic using network security
groups. - Connect to on-premises networks.

### Subnets

Divide a VNet into smaller network segments.

Example: - Web subnet: frontend resources. - Application subnet:
application servers. - Database subnet: database resources.

### VNet Peering

Connect two Azure virtual networks so resources can communicate using
Microsoft’s private backbone network.

- Peering can connect VNets in the same or different regions.
- VNets remain separate network resources.
- Peering is not automatically transitive.

### Azure DNS

Provides DNS hosting and name resolution.

- **Public DNS:** Host DNS domains and records accessible from the
  internet.
- **Private DNS:** Provide name resolution for private Azure networks.

### VPN Gateway

Connects Azure VNets to other networks through encrypted VPN tunnels
over the internet.

Common scenarios: - Site-to-site: Connect an on-premises network to
Azure. - Point-to-site: Connect an individual device to Azure. -
VNet-to-VNet: Connect Azure virtual networks through VPN.

### ExpressRoute

Provides a private connection between an organization’s network and
Microsoft cloud services through a connectivity provider.

- Does not use the public internet for the private connection.
- Useful for predictable connectivity and enterprise network
  requirements.
- It is not automatically encrypted; encryption requirements must be
  considered separately.

### Public and Private Endpoints

- **Public endpoint:** Service is accessed through a public IP address
  or public DNS endpoint.
- **Private endpoint:** Uses a private IP address from a VNet to connect
  privately to a supported Azure service through Azure Private Link.

### Load Balancer

Distributes network traffic across multiple backend resources to improve
availability and scalability.

### Application Gateway

A web traffic load balancer that operates at the application layer and
can provide features such as TLS termination and web application
firewall (WAF), depending on configuration.

### Network Security Group (NSG)

Contains rules that allow or deny inbound and outbound network traffic
for supported Azure network interfaces and subnets.

**Remember:** NSG rules use priorities; lower numbers have higher
priority.

## 2.5 Azure Storage Services

Azure Storage provides durable, scalable cloud storage.

### Storage Services

| Service       | Purpose                   | Common use                         |
|:--------------|:--------------------------|:-----------------------------------|
| Blob Storage  | Object storage            | Images, videos, backups, logs      |
| Azure Files   | Managed file shares       | Shared files using SMB/NFS options |
| Queue Storage | Message storage           | Simple asynchronous messaging      |
| Table Storage | NoSQL key/attribute store | Large semi-structured datasets     |
| Managed Disks | Block storage for VMs     | VM operating system and data disks |

### Blob Storage

Stores unstructured object data.

Common examples: - Images and videos - Documents - Backups - Application
logs - Static website content

Blob access tiers: - **Hot:** Frequently accessed data. - **Cool:**
Infrequently accessed data, with a minimum storage duration and
retrieval considerations. - **Cold:** Rarely accessed data, with a
longer minimum storage duration and retrieval considerations. -
**Archive:** Offline storage for rarely accessed data; rehydration is
required before reading.

**Exam point:** Lower-cost tiers can have higher access/retrieval costs
and minimum storage duration rules. Check current service terms.

### Azure Files

Fully managed file shares accessible through standard file-sharing
protocols such as SMB and, for supported configurations, NFS.

Use case: Shared files for multiple servers or users.

### Storage Redundancy

| Option  | Copies and location                                                       | Main purpose                                  |
|:--------|:--------------------------------------------------------------------------|:----------------------------------------------|
| LRS     | Multiple copies within one datacenter in one region                       | Local hardware failure protection             |
| ZRS     | Copies across availability zones in one region                            | Zone-level resilience                         |
| GRS     | LRS in primary region plus asynchronous replication to a secondary region | Regional disaster protection                  |
| GZRS    | ZRS in primary region plus asynchronous replication to a secondary region | Zone and regional resilience                  |
| RA-GRS  | GRS plus read access to secondary region                                  | Read from secondary when available            |
| RA-GZRS | GZRS plus read access to secondary region                                 | Read access with zone and regional resilience |

**Memory tip:** - L = Locally redundant - Z = Zone redundant - G = Geo
redundant - RA = Read access to secondary

Availability and supported redundancy options depend on storage account
type and region.

### Storage Account

A top-level Azure resource that provides a unique namespace and settings
for supported storage services.

Storage account configuration can affect: - Performance - Redundancy -
Access tier - Security - Networking - Pricing

### Moving and Managing Data

| Tool                   | Purpose                                                                                          |
|:-----------------------|:-------------------------------------------------------------------------------------------------|
| AzCopy                 | Command-line utility to copy data to, from, and between supported Azure Storage locations        |
| Azure Storage Explorer | GUI tool for managing Azure Storage data                                                         |
| Azure File Sync        | Synchronizes Windows Server file shares with Azure Files                                         |
| Azure Migrate          | Discover, assess, and migrate workloads to Azure                                                 |
| Azure Data Box         | Physical appliance/service for moving large amounts of data when network transfer is impractical |

## 2.6 Azure Identity, Access, and Security

### Microsoft Entra ID

Cloud-based identity and access management service (formerly Azure
Active Directory).

Provides: - User and group identities - Authentication - Single
sign-on - Multifactor authentication - Conditional Access - Application
identity integration

### Microsoft Entra Domain Services

Provides managed domain services such as domain join, Group Policy,
LDAP, and Kerberos/NTLM authentication for compatible workloads, without
requiring customers to deploy and manage domain controllers themselves.

### Authentication

Verifies who a user or service is.

Common methods: - Password - Multifactor authentication (MFA) -
Passwordless authentication - Single sign-on (SSO)

### Single Sign-On (SSO)

Allows a user to authenticate once and access multiple authorized
applications without repeatedly signing in.

### Multifactor Authentication (MFA)

Requires more than one type of verification, such as: - Something you
know (password) - Something you have (phone or security key) - Something
you are (biometric)

### Passwordless Authentication

Authenticates users without a traditional password, using methods such
as passkeys, security keys, or supported authenticator methods.

### External Identities

Allows people outside an organization, such as partners or customers, to
access resources under controlled identity and access policies.

### Conditional Access

Uses signals such as user, location, device, and risk to make access
decisions.

Example: Require MFA when a user signs in from an unfamiliar location.

### Azure Role-Based Access Control (RBAC)

Controls what actions users, groups, or identities can perform on Azure
resources.

RBAC assignment includes: - **Security principal:** Who receives
access. - **Role definition:** What permissions are granted. -
**Scope:** Where permissions apply.

Common built-in roles: - **Owner:** Full access, including granting
access to others. - **Contributor:** Can manage resources but cannot
grant access to others. - **Reader:** Can view resources but cannot make
changes. - **User Access Administrator:** Can manage user access to
Azure resources.

**RBAC scope hierarchy:** Management group → Subscription → Resource
group → Resource.

Permissions assigned at a higher scope can be inherited by lower scopes.

### Zero Trust

Security model based on the principle: **Never trust, always verify.**

Core ideas: - Verify explicitly. - Use least-privilege access. - Assume
breach.

### Defense in Depth

Uses multiple security layers so that if one layer fails, other layers
can help protect resources.

Common layers: 1. Physical security 2. Identity and access 3. Perimeter
4. Network 5. Compute 6. Application 7. Data

### Microsoft Defender for Cloud

Cloud security posture management and workload protection capabilities.

Helps organizations: - Assess security posture. - Identify
recommendations and vulnerabilities. - Improve security
configurations. - Detect threats for supported workloads and plans.

------------------------------------------------------------------------

# 3. Describe Azure Management and Governance (30–35%)

## 3.1 Azure Cost Management

### Factors Affecting Azure Costs

- Resource type and size.
- Region.
- Usage duration.
- Storage amount and redundancy.
- Network data transfer.
- Number of requests or transactions.
- Licensing and support options.
- Pricing model and commitment discounts.

### Azure Pricing Calculator

Used to estimate the expected cost of Azure services before deployment.

Use it when: - Planning a new Azure environment. - Comparing VM sizes or
storage options. - Estimating monthly costs.

### Total Cost of Ownership (TCO) Calculator

Helps estimate potential cost savings when moving workloads from
on-premises infrastructure to Azure.

It can compare costs such as: - Servers - Storage - Networking -
Datacenter operations - Electricity - IT labor

| Pricing Calculator                      | TCO Calculator                             |
|:----------------------------------------|:-------------------------------------------|
| Estimates Azure service costs           | Compares on-premises costs with Azure      |
| Useful before deploying Azure resources | Useful when evaluating migration economics |

### Microsoft Cost Management

Helps monitor, analyze, and control cloud spending.

Common capabilities: - Cost analysis - Budgets - Alerts - Cost
recommendations - Cost exports

**Budget alert:** Notifies stakeholders when spending reaches configured
thresholds. A budget does not automatically stop resources.

### Tags

Key-value metadata applied to supported Azure resources.

Example: - `Environment = Production` - `Department = Finance` -
`Owner = DevOps` - `Project = Website`

Benefits: - Organize resources. - Filter and group cost reports. -
Identify ownership. - Support governance and reporting.

Tags do not automatically inherit to every resource unless inheritance
is configured through appropriate tools or processes.

## 3.2 Governance and Compliance

### Microsoft Purview

A family of data governance, risk, and compliance solutions that helps
organizations discover, understand, govern, and protect data across
supported environments.

### Azure Policy

Helps enforce organizational standards and assess compliance.

Examples: - Restrict deployments to approved regions. - Require tags on
resources. - Audit whether storage accounts meet security
requirements. - Deny creation of resources that violate a policy.

Common policy effects include: - **Deny:** Blocks a non-compliant
request. - **Audit:** Records non-compliance without blocking. -
**Append/Modify:** Adds or changes supported properties. -
**DeployIfNotExists:** Deploys related configuration when required
conditions are met.

### Resource Locks

Protect Azure resources from accidental deletion or modification.

Types: - **CanNotDelete:** Authorized users can read and modify the
resource but cannot delete it while the lock applies. - **ReadOnly:**
Authorized users can read the resource but cannot modify or delete it
while the lock applies.

Locks can be applied at subscription, resource group, or resource scope
and inherited by applicable child resources.

**Important:** A resource lock is not a replacement for RBAC. A
sufficiently privileged user may manage locks, and some operations can
be affected by locks even when RBAC allows them.

### Azure Blueprints

Older exam materials may mention Azure Blueprints. For current learning,
focus on Azure Policy, templates, and deployment stacks where
applicable; check Microsoft’s current exam objectives rather than
relying on outdated Blueprint tutorials.

## 3.3 Azure Management Tools

### Azure Portal

A web-based graphical interface for creating, configuring, monitoring,
and managing Azure resources.

### Azure Cloud Shell

A browser-accessible shell environment for managing Azure resources.

Provides: - Bash or PowerShell environments. - Azure CLI and Azure
PowerShell. - Authenticated access to the Azure account. - Persistent
file storage through an associated file share when configured.

### Azure CLI

Cross-platform command-line tool for managing Azure resources.

Example:

``` bash
az login
az account show
az group list --output table
```

### Azure PowerShell

PowerShell modules for managing Azure resources.

Example:

``` powershell
Connect-AzAccount
Get-AzSubscription
Get-AzResourceGroup
```

| Tool             | Interface           | Typical use                                      |
|:-----------------|:--------------------|:-------------------------------------------------|
| Azure Portal     | Browser GUI         | Visual resource management                       |
| Azure CLI        | Command line        | Scripts and automation                           |
| Azure PowerShell | PowerShell          | PowerShell-based administration                  |
| Cloud Shell      | Browser-based shell | Run CLI or PowerShell without local installation |

## 3.4 Azure Arc

Extends Azure management capabilities to resources outside Azure,
including on-premises and supported multicloud servers and Kubernetes
environments.

Use cases: - Manage servers across environments. - Apply governance
policies. - Monitor supported resources. - Organize hybrid and
multicloud infrastructure.

**Exam point:** Azure Arc helps manage resources beyond Azure’s own
cloud.

## 3.5 Infrastructure as Code (IaC)

IaC means defining and deploying infrastructure using machine-readable
configuration files instead of manually creating each resource.

Benefits: - Repeatable deployments. - Consistent environments. - Version
control. - Automation. - Reduced manual errors.

### ARM (Azure Resource Manager)

Azure’s deployment and management service. It provides a consistent
management layer for creating, updating, and deleting resources.

### ARM Templates

JSON files that describe Azure resources and their configuration
declaratively.

### Bicep

A declarative language for deploying Azure resources. Bicep is simpler
to author than raw ARM JSON and is compiled into ARM templates.

| ARM Template                 | Bicep                       |
|:-----------------------------|:----------------------------|
| JSON syntax                  | More concise syntax         |
| Native ARM deployment format | Compiles to ARM JSON        |
| Can become verbose           | Easier to read and maintain |

## 3.6 Azure Monitoring Tools

### Azure Advisor

Provides personalized recommendations to help improve Azure
environments.

Common recommendation categories: - Cost - Security - Reliability -
Operational excellence - Performance

Example: Recommend resizing an underutilized VM to reduce cost.

### Azure Service Health

Provides information about Azure service incidents, planned maintenance,
and health advisories that may affect your resources or services.

### Azure Monitor

A monitoring platform for collecting, analyzing, and acting on telemetry
from Azure and supported environments.

Includes: - Metrics - Logs - Alerts - Dashboards and workbooks -
Integration with other monitoring services

### Log Analytics

A tool in Azure Monitor for querying and analyzing log data using Kusto
Query Language (KQL).

### Azure Monitor Alerts

Notify or trigger actions when monitoring conditions are met.

Examples: - CPU usage exceeds a threshold. - A VM becomes unavailable. -
An application produces an error condition.

### Application Insights

An application performance monitoring feature in Azure Monitor.

Helps developers monitor: - Request rates - Response times - Failures -
Exceptions - Application dependencies - Application availability

### Monitoring tool comparison

| Tool                 | Main purpose                                  |
|:---------------------|:----------------------------------------------|
| Azure Advisor        | Recommendations to improve resources          |
| Azure Service Health | Azure service issues and planned maintenance  |
| Azure Monitor        | Collect and analyze telemetry                 |
| Log Analytics        | Query and analyze logs                        |
| Azure Monitor Alerts | Notify or trigger actions based on conditions |
| Application Insights | Monitor application performance and failures  |

------------------------------------------------------------------------

# 4. Important Azure vs. AWS Comparisons

These comparisons are learning aids. The services may not have identical
features or pricing.

| Microsoft Azure                | Amazon Web Services                                                |
|:-------------------------------|:-------------------------------------------------------------------|
| Azure Virtual Machines         | Amazon EC2                                                         |
| Azure Blob Storage             | Amazon S3                                                          |
| Azure Files                    | Amazon EFS / FSx (depending on use case)                           |
| Azure Virtual Network (VNet)   | Amazon VPC                                                         |
| Network Security Group (NSG)   | Security Groups (some use cases overlap with network ACLs)         |
| Microsoft Entra ID             | AWS IAM Identity Center / IAM (not a direct one-to-one equivalent) |
| Azure Functions                | AWS Lambda                                                         |
| Azure Kubernetes Service (AKS) | Amazon EKS                                                         |
| Azure Container Instances      | Amazon ECS tasks / AWS Fargate use cases                           |
| Azure Monitor                  | Amazon CloudWatch                                                  |
| Azure Policy                   | AWS Organizations policies / AWS Config (different capabilities)   |
| Azure Resource Manager         | AWS CloudFormation (different roles and capabilities)              |
| Azure Cost Management          | AWS Cost Explorer and AWS Budgets                                  |
| Azure Site Recovery            | AWS Elastic Disaster Recovery (similar disaster recovery use case) |
| Azure ExpressRoute             | AWS Direct Connect                                                 |
| Azure VPN Gateway              | AWS Site-to-Site VPN                                               |
| Azure DNS                      | Amazon Route 53                                                    |
| Azure Load Balancer            | Elastic Load Balancing (specific load balancer types)              |

------------------------------------------------------------------------

# 5. High-Value Exam Comparisons

## Region vs. Availability Zone

| Region                           | Availability Zone                              |
|:---------------------------------|:-----------------------------------------------|
| Geographic area                  | Isolated datacenter location within a region   |
| Contains one or more datacenters | Has independent power, cooling, and networking |
| Used for geographic deployment   | Used for zone-level resilience                 |

## Resource Group vs. Subscription vs. Management Group

| Component        | Purpose                                        |
|:-----------------|:-----------------------------------------------|
| Resource Group   | Logical container for resources                |
| Subscription     | Billing and management boundary                |
| Management Group | Organizes subscriptions and applies governance |

## Azure Policy vs. RBAC vs. Resource Locks

| Service        | Answers the question                         |
|:---------------|:---------------------------------------------|
| Azure Policy   | What configurations are allowed or required? |
| RBAC           | Who can perform which actions?               |
| Resource Locks | Can this resource be deleted or modified?    |

## VPN Gateway vs. ExpressRoute

| VPN Gateway                                    | ExpressRoute                                            |
|:-----------------------------------------------|:--------------------------------------------------------|
| Encrypted VPN connectivity over the internet   | Private connectivity through a connectivity provider    |
| Common for site-to-site and point-to-site VPNs | Common for enterprise private connectivity              |
| Uses internet transport                        | Does not use public internet for the private connection |

## Azure Monitor vs. Service Health vs. Advisor

| Service        | Remember it as                                 |
|:---------------|:-----------------------------------------------|
| Azure Monitor  | Monitor your resources and applications        |
| Service Health | Check Azure platform incidents and maintenance |
| Azure Advisor  | Get recommendations                            |

## Azure Migrate vs. Azure Data Box

| Azure Migrate                             | Azure Data Box                                                 |
|:------------------------------------------|:---------------------------------------------------------------|
| Assess and migrate workloads              | Transfer large amounts of data using a physical device/service |
| Used for migration planning and execution | Useful when network transfer is impractical                    |

------------------------------------------------------------------------

# 6. Quick Revision — Must-Know Points

1.  IaaS provides infrastructure; PaaS provides a managed application
    platform; SaaS provides ready-to-use software.
2.  Public cloud is provider-operated; private cloud is dedicated to one
    organization; hybrid combines private and public environments.
3.  CapEx is upfront capital spending; OpEx is ongoing operational
    spending.
4.  Scalability changes capacity; elasticity dynamically adjusts
    capacity with demand.
5.  Azure region is a geographic area; availability zones are isolated
    locations within a region.
6.  Resource groups contain resources; subscriptions contain resource
    groups; management groups organize subscriptions.
7.  Azure VM provides OS-level control; App Service provides managed
    application hosting.
8.  AKS is managed Kubernetes; ACI runs containers without managing VMs
    or an orchestrator.
9.  Azure Functions is serverless compute.
10. VNet is a private network in Azure; subnet divides a VNet.
11. VNet peering connects VNets; peering is not automatically
    transitive.
12. VPN Gateway provides VPN connectivity; ExpressRoute provides private
    connectivity through a provider.
13. Blob Storage stores objects; Azure Files provides managed file
    shares; Queue Storage stores messages; Table Storage is NoSQL.
14. LRS = local; ZRS = zones; GRS = geo; RA = read access to secondary.
15. Microsoft Entra ID handles cloud identity and access.
16. MFA requires multiple verification factors; SSO enables access to
    multiple apps after authentication.
17. RBAC controls who can perform actions; Azure Policy enforces or
    audits configuration rules.
18. Resource locks help prevent accidental deletion or modification.
19. Pricing Calculator estimates Azure costs; TCO Calculator compares
    on-premises and Azure costs.
20. Tags organize resources and support cost reporting.
21. Azure Advisor gives recommendations; Service Health reports Azure
    service issues; Azure Monitor collects telemetry.
22. Log Analytics queries logs; Application Insights monitors
    application performance.
23. Azure Arc extends Azure management to supported resources outside
    Azure.
24. ARM templates use JSON; Bicep provides a simpler declarative syntax.
25. Azure Data Box helps transfer large data volumes using a physical
    device/service.

------------------------------------------------------------------------

# 7. Suggested Study Plan

| Day    | Topics                                                          |
|:-------|:----------------------------------------------------------------|
| Day 1  | Cloud computing, benefits, CapEx vs. OpEx                       |
| Day 2  | Cloud models, shared responsibility, IaaS/PaaS/SaaS, serverless |
| Day 3  | Azure global infrastructure and resource hierarchy              |
| Day 4  | Compute services and hosting options                            |
| Day 5  | Azure networking                                                |
| Day 6  | Azure Storage and redundancy                                    |
| Day 7  | Identity, access, and security                                  |
| Day 8  | Cost management, governance, and compliance                     |
| Day 9  | Management tools, IaC, and monitoring                           |
| Day 10 | Full revision and practice assessment                           |

------------------------------------------------------------------------

# 8. Official Microsoft Study Resources

- [Official AZ-900 Study
  Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-900)
- [Microsoft Azure Fundamentals
  Certification](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/)
- [Microsoft Learn — Azure
  Training](https://learn.microsoft.com/en-us/training/azure/)
- [Azure Documentation](https://learn.microsoft.com/en-us/azure/)
- [Microsoft Learn Practice
  Assessment](https://learn.microsoft.com/en-us/credentials/certifications/azure-fundamentals/practice/assessment)

**Important:** Use Microsoft’s current skills-measured guide as the
final authority. This document is a study aid, not a guarantee of the
exact questions that will appear on the exam.

