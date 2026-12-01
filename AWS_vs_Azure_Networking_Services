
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
