
# Azure Networking – AZ-104 Complete Notes

**Certification:** Microsoft Azure Administrator Associate (AZ-104)  
**Topic:** Implement and Manage Virtual Networking

---

## Table of Contents

1. [Azure Virtual Network (VNet)](#1-azure-virtual-network-vnet)
2. [Subnets and IP Addressing](#2-subnets-and-ip-addressing)
3. [Public IP vs Private IP](#3-public-ip-vs-private-ip)
4. [Network Security Group (NSG)](#4-network-security-group-nsg)
5. [Application Security Group (ASG)](#5-application-security-group-asg)
6. [VNet Peering](#6-vnet-peering)
7. [User Defined Routes (UDR)](#7-user-defined-routes-udr)
8. [Azure Bastion](#8-azure-bastion)
9. [Service Endpoints](#9-service-endpoints)
10. [Private Endpoints](#10-private-endpoints)
11. [Azure DNS](#11-azure-dns)
12. [Azure Load Balancer](#12-azure-load-balancer)
13. [Application Gateway](#13-application-gateway)
14. [Azure Firewall](#14-azure-firewall)
15. [VPN Gateway and ExpressRoute](#15-vpn-gateway-and-expressroute)
16. [Network Watcher](#16-network-watcher-and-troubleshooting)
17. [AWS vs Azure Networking](#17-aws-vs-azure-networking)
18. [AZ-104 Quick Revision](#18-az-104-quick-revision)

---

## 1. Azure Virtual Network (VNet)

- VNet is a logically isolated private network in Azure.
- Allows Azure resources to communicate with each other.
- Supports communication between Azure resources, the internet and on-premises networks.
- Azure VMs connect to a VNet through Network Interfaces (NICs).

### Example Architecture

```text
VNet: 10.0.0.0/16

    |
    |-- Web Subnet: 10.0.1.0/24
    |      |
    |      |-- Web VM
    |
    |-- App Subnet: 10.0.2.0/24
    |      |
    |      |-- App VM
    |
    |-- DB Subnet: 10.0.3.0/24
           |
           |-- Database VM
```

**AWS Equivalent:** VPC

---

## 2. Subnets and IP Addressing

- Subnet divides a VNet into smaller network segments.
- Each subnet has its own IP address range (CIDR).
- Resources are deployed into subnets.
- NSGs can be associated with subnets or NICs.

### Example

| Resource | CIDR |
|---|---|
| VNet | 10.0.0.0/16 |
| Subnet 1 | 10.0.1.0/24 |
| Subnet 2 | 10.0.2.0/24 |
| Subnet 3 | 10.0.3.0/24 |

**Important:**
- Azure reserves 5 IP addresses in every subnet.
- First 4 and last IP addresses are reserved.
- A /24 subnet has 256 total IP addresses and 251 usable addresses.

**AWS Equivalent:** VPC Subnet

---

## 3. Public IP vs Private IP

| Public IP | Private IP |
|---|---|
| Used for internet communication | Used for internal communication |
| Can be accessed from the internet if permitted | Not directly accessible from the internet |
| Assigned to supported Azure resources | Assigned within VNet |
| Can be Static or Dynamic (where supported) | Can be Static or Dynamic |

### Public IP SKUs

- Standard: Supports static allocation.
- Basic: Retired for new deployments.

### Private IP Allocation

- Dynamic
- Static

---

## 4. Network Security Group (NSG)

- NSG controls inbound and outbound network traffic.
- Works using security rules.
- Rules are based on source, destination, port, protocol and priority.
- Can be associated with a subnet or network interface (NIC).

### Example NSG Rules

| Priority | Port | Protocol | Action |
|---|---|---|---|
| 100 | 22 | TCP | Allow |
| 110 | 80 | TCP | Allow |
| 120 | 443 | TCP | Allow |
| 200 | Any | Any | Deny |

**Important:**
- Lower priority number = Higher priority.
- NSG is stateful.
- Return traffic is automatically allowed for established connections.
- Default rules are present in every NSG.
- Custom rules take precedence over default rules when their priority is higher.

**AWS Equivalent:** Security Group (SG), with some differences.

---

## 5. Application Security Group (ASG)

- ASG groups VMs based on application roles.
- Simplifies NSG rule management.
- Instead of specifying individual VM IP addresses, use ASGs as source or destination in NSG rules.

### Example

```text
ASG-Web
  |
  |-- Web VM 1
  |-- Web VM 2

ASG-DB
  |
  |-- Database VM

NSG Rule:
Allow ASG-Web → ASG-DB
Port: 1433
```

**Important:**
- ASG does not filter traffic independently.
- ASG works with NSG rules.

---

## 6. VNet Peering

- Connects two Azure VNets privately.
- Allows resources in both VNets to communicate using private IP addresses.
- Traffic travels over Microsoft's backbone network.
- Peering is not transitive by default.

### Types

1. **VNet Peering:** Connect VNets in the same Azure region.
2. **Global VNet Peering:** Connect VNets in different Azure regions.

**Important:**
- Both VNets need peering configurations.
- VNet address spaces must not overlap.
- Peered VNets remain separate networks.
- Peering does not automatically provide internet connectivity.

**AWS Equivalent:** VPC Peering

---

## 7. User Defined Routes (UDR)

- UDR allows administrators to control network traffic routing.
- Custom routes are created in route tables.
- Route tables are associated with subnets.

### Example

```text
Web Subnet
    |
    | Traffic
    |
Route Table (UDR)
    |
    |-- 0.0.0.0/0
    |
Azure Firewall
    |
Internet
```

**Important:**
- System routes are created automatically by Azure.
- UDR can direct traffic through a firewall or Network Virtual Appliance (NVA).
- Route selection depends on the most specific matching prefix and route precedence.

**AWS Equivalent:** Custom routes in VPC Route Tables

---

## 8. Azure Bastion

- Provides secure RDP/SSH access to Azure VMs through the Azure Portal.
- No need for a public IP on the target VM.
- Connections are made using a browser.
- Helps avoid exposing RDP port 3389 and SSH port 22 directly to the internet.

### Example

```text
Administrator
     |
     | HTTPS (443)
     |
Azure Bastion
     |
     | RDP / SSH
     |
Private VM
```

**Important:**
- Bastion requires a dedicated subnet named `AzureBastionSubnet`.
- Standard deployment requires at least /26 subnet address space.
- Target VMs can use private IP addresses.

**AWS Equivalent:** AWS Systems Manager Session Manager (similar purpose, different implementation).

---

## 9. Service Endpoints

- Provides secure connectivity from a VNet/subnet to supported Azure PaaS services.
- Traffic travels over the Azure backbone.
- The PaaS service can restrict access to selected VNets and subnets.
- The PaaS service still uses its public endpoint.

### Example

```text
Azure VM
   |
VNet Subnet
   |
Service Endpoint
   |
Azure Storage
```

**Important:**
- Does not provide a private IP address for the PaaS service inside your VNet.
- Configure the service firewall to allow the selected subnet.

---

## 10. Private Endpoints

- Provides private connectivity to supported Azure PaaS services.
- Uses Azure Private Link.
- Creates a private IP address inside your VNet.
- Traffic reaches the service through the private network.

### Example

```text
Azure VM
   |
VNet
   |
Private Endpoint
   |
Private IP: 10.0.1.5
   |
Azure Storage
```

**Important:**
- Uses a private IP from your VNet.
- Supports private connectivity to Azure PaaS services.
- Private DNS zones can be used for name resolution.
- Public network access can be disabled separately on the target service.

### Service Endpoint vs Private Endpoint

| Service Endpoint | Private Endpoint |
|---|---|
| Uses service public endpoint | Uses private IP |
| Does not create NIC in your VNet | Creates a network interface |
| Restricts service access by subnet | Provides private connectivity |
| Uses service firewall VNet rules | Uses Private Link |

---

## 11. Azure DNS

- Azure DNS hosts DNS domains and manages DNS records.
- Translates domain names into IP addresses.
- Supports public and private DNS zones.

### Types

| Type | Purpose |
|---|---|
| Public DNS Zone | Resolves public domain names |
| Private DNS Zone | Resolves names within connected VNets |

**Important:**
- Azure DNS is a DNS hosting service.
- Azure Private DNS supports internal name resolution.
- VNet links connect private DNS zones to VNets.

**AWS Equivalent:** Amazon Route 53

---

## 12. Azure Load Balancer

- Distributes incoming network traffic across multiple backend VMs.
- Works at Layer 4 (TCP/UDP).
- Supports high availability and scalability.

### Types

| Type | Purpose |
|---|---|
| Public Load Balancer | Handles internet-facing traffic |
| Internal Load Balancer | Handles private/internal traffic |

### Important Components

- Frontend IP configuration
- Backend pool
- Health probes
- Load-balancing rules
- Inbound NAT rules

**AWS Equivalent:** Network Load Balancer (NLB) for Layer 4 functionality.

---

## 13. Application Gateway

- Web traffic load balancer.
- Works at Layer 7 (HTTP/HTTPS).
- Provides URL-based routing.
- Supports SSL/TLS termination.
- Supports Web Application Firewall (WAF).

### Example

```text
             Internet
                |
        Application Gateway
                |
         ----------------
         |              |
       /app1           /app2
         |              |
      Backend 1       Backend 2
```

**AWS Equivalent:** Application Load Balancer (ALB), with differences in features.

---

## 14. Azure Firewall

- Managed, cloud-based network security service.
- Controls inbound and outbound network traffic.
- Provides centralized network security.
- Supports network rules, application rules and NAT rules.

### Rule Types

| Rule Type | Purpose |
|---|---|
| Network Rules | IP addresses, ports and protocols |
| Application Rules | FQDN-based filtering |
| NAT Rules | Network address translation |

**Important:**
- UDR can route traffic through Azure Firewall.
- Provides centralized traffic filtering.
- Supports threat intelligence-based filtering.

**AWS Equivalent:** AWS Network Firewall (not a direct one-to-one equivalent).

---

## 15. VPN Gateway and ExpressRoute

| VPN Gateway | ExpressRoute |
|---|---|
| Uses encrypted VPN tunnels | Uses private dedicated connectivity |
| Typically uses the public internet | Does not traverse the public internet |
| Supports site-to-site connectivity | Supports private connectivity |
| Generally lower cost | Generally higher cost |

### Common Connectivity Types

1. **Site-to-Site VPN:** Connects an on-premises network to Azure VNet.
2. **Point-to-Site VPN:** Connects individual computers to Azure VNet.
3. **VNet-to-VNet:** Connects Azure VNets through VPN Gateway.

### AWS Equivalent

| Azure | AWS |
|---|---|
| VPN Gateway | AWS Site-to-Site VPN |
| ExpressRoute | AWS Direct Connect |

---

## 16. Network Watcher and Troubleshooting

Azure Network Watcher helps monitor, diagnose and troubleshoot network connectivity.

### Important Tools

| Tool | Purpose |
|---|---|
| IP Flow Verify | Checks whether traffic is allowed or denied by NSG rules |
| NSG Diagnostics | Helps troubleshoot NSG configuration |
| Next Hop | Identifies the next hop for network traffic |
| Connection Troubleshoot | Tests connectivity between resources |
| Connection Monitor | Monitors connectivity over time |
| Packet Capture | Captures network traffic for analysis |
| VPN Troubleshoot | Diagnoses VPN Gateway connectivity issues |

**Remember:** Network Watcher is important for AZ-104 troubleshooting questions.

---

## 17. AWS vs Azure Networking

| AWS | Azure |
|---|---|
| VPC | VNet |
| Subnet | Subnet |
| Security Group | NSG (similar, not identical) |
| Security Group-based grouping | Application Security Group |
| VPC Peering | VNet Peering |
| Route Table | Route Table |
| Internet Gateway | Internet connectivity through Azure networking |
| NAT Gateway | NAT Gateway |
| AWS Bastion Host / SSM | Azure Bastion |
| VPC Endpoint | Service Endpoint / Private Endpoint |
| Route 53 | Azure DNS |
| Application Load Balancer | Application Gateway |
| Network Load Balancer | Azure Load Balancer |
| AWS Network Firewall | Azure Firewall |
| Site-to-Site VPN | VPN Gateway |
| Direct Connect | ExpressRoute |
| VPC Flow Logs | NSG Flow Logs / Virtual Network flow logs |

---

## 18. AZ-104 Quick Revision

| Question | Answer |
|---|---|
| What is VNet? | Private network in Azure |
| What divides a VNet? | Subnets |
| How many IPs does Azure reserve per subnet? | 5 |
| What controls inbound/outbound traffic? | NSG |
| What groups VMs by application role? | ASG |
| What connects two VNets privately? | VNet Peering |
| Is VNet Peering transitive? | No, not by default |
| What controls custom network routes? | UDR |
| How to access private VMs securely? | Azure Bastion |
| Which service provides private IP to PaaS? | Private Endpoint |
| Which service allows subnet-based PaaS access? | Service Endpoint |
| Which service manages DNS? | Azure DNS |
| Which service works at Layer 4? | Azure Load Balancer |
| Which service works at Layer 7? | Application Gateway |
| Which service provides centralized network security? | Azure Firewall |
| Which service monitors network connectivity? | Network Watcher |
| Which service provides dedicated connectivity? | ExpressRoute |

---

## Official Microsoft Resources

1. [AZ-104 Official Exam Study Guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-104)
2. [Configure and Manage Virtual Networks](https://learn.microsoft.com/en-us/training/paths/implement-manage-virtual-networking/)
3. [Microsoft Azure Administrator Certification](https://learn.microsoft.com/en-us/credentials/certifications/azure-administrator/)

---

## Recommended Study Order

1. VNet and Subnets
2. NSG and ASG
3. VNet Peering
4. UDR and Route Tables
5. Azure Bastion
6. Service Endpoints and Private Endpoints
7. Azure DNS
8. Load Balancer and Application Gateway
9. Azure Firewall
10. VPN Gateway and ExpressRoute
11. Network Watcher

**Exam Tip:** Focus especially on NSG, VNet Peering, UDR, Service Endpoints vs Private Endpoints, Load Balancer vs Application Gateway, and Network Watcher troubleshooting.




# AWS vs Azure Networking – Quick Cheat Sheet (AZ-104)

## 1. AWS vs Azure Networking Services

| No. | AWS Service | Azure Equivalent |
|---:|---|---|
| 1 | VPC | Virtual Network (VNet) |
| 2 | Subnet | Subnet |
| 3 | Internet Gateway (IGW) | No direct equivalent |
| 4 | NAT Gateway | NAT Gateway |
| 5 | Route Table | Route Table (UDR) |
| 6 | Security Group | Network Security Group (NSG) |
| 7 | Network ACL (NACL) | NSG (not an exact equivalent) |
| 8 | Elastic IP | Static Public IP |
| 9 | VPC Peering | VNet Peering |
| 10 | Transit Gateway | Azure Virtual WAN |
| 11 | VPC Endpoint | Private Endpoint / Service Endpoint |
| 12 | AWS PrivateLink | Azure Private Link |
| 13 | Site-to-Site VPN | VPN Gateway |
| 14 | Client VPN | Point-to-Site VPN |
| 15 | Direct Connect | ExpressRoute |
| 16 | Route 53 | Azure DNS |
| 17 | Private Hosted Zone | Azure Private DNS Zone |
| 18 | AWS Network Firewall | Azure Firewall |
| 19 | AWS WAF | Azure Web Application Firewall |
| 20 | AWS Shield | Azure DDoS Protection |
| 21 | Application Load Balancer (ALB) | Application Gateway |
| 22 | Network Load Balancer (NLB) | Azure Load Balancer |
| 23 | Gateway Load Balancer | Azure Gateway Load Balancer |
| 24 | CloudFront | Azure Front Door / CDN |
| 25 | Global Accelerator | Azure Front Door / Cross-region Load Balancer |
| 26 | VPC Flow Logs | Virtual Network Flow Logs |
| 27 | Reachability Analyzer | Network Watcher Connection Troubleshoot |
| 28 | EC2 Instance Connect Endpoint | Azure Bastion (similar purpose) |
| 29 | Route 53 Resolver | Azure DNS Private Resolver |
| 30 | AWS IPAM | Azure Virtual Network Manager IPAM |

> **Note:** These are conceptual equivalents. Some services have different features and are not exact one-to-one replacements.

---

## 2. Important Differences for AZ-104

| AWS | Azure |
|---|---|
| IGW must be attached to a VPC | No separate IGW resource |
| NAT Gateway is deployed in a public subnet | NAT Gateway is associated with one or more subnets |
| Security Group attaches to ENI | NSG attaches to subnet or NIC |
| NACL is stateless | NSG is stateful |
| VPC is regional | VNet is regional |
| Subnet belongs to one Availability Zone | Subnet can span Availability Zones |
| Gateway Endpoint uses route tables | Private Endpoint uses a private IP |

---

## 3. Five Important Azure Networking Services

1. **VNet** – AWS VPC equivalent.
2. **NSG** – AWS Security Group equivalent.
3. **NAT Gateway** – Provides outbound internet connectivity.
4. **UDR (User Defined Route)** – Used for custom routing.
5. **Private Endpoint** – Provides private connectivity to Azure services.

---

## 4. Quick Revision

| Azure Service | Purpose |
|---|---|
| VNet | Private network in Azure |
| Subnet | Divides a VNet into smaller networks |
| NSG | Controls inbound and outbound traffic |
| NAT Gateway | Provides outbound internet connectivity |
| Route Table (UDR) | Controls network traffic routing |
| Azure Firewall | Centralized network traffic filtering |
| VPN Gateway | Connects on-premises networks to Azure |
| ExpressRoute | Private connection between on-premises and Azure |
| VNet Peering | Connects two VNets |
| Private Endpoint | Connects privately to Azure PaaS services |
| Azure Bastion | Securely connects to VMs without public IPs |
