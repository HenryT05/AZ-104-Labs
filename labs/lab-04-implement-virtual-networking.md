# Lab 4: Implement Virtual Networking

[← Back to the lab index](../README.md)

## Objective

Build the networking foundation for two Azure workloads. This lab covered IP address planning, subnet segmentation, repeatable deployment with an ARM template, traffic filtering with network and application security groups, and name resolution with public and private Azure DNS zones.

![Lab 4 architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab04-architecture.png)

## Network design

I created two non-overlapping virtual networks in the `az104-rg4` resource group in **East US**:

| Virtual network | Address space | Subnet | Subnet range | Purpose |
| --- | --- | --- | --- | --- |
| `CoreServicesVnet` | `10.20.0.0/16` | `SharedServicesSubnet` | `10.20.10.0/24` | Shared services and common infrastructure |
| `CoreServicesVnet` | `10.20.0.0/16` | `DatabaseSubnet` | `10.20.20.0/24` | Database workloads |
| `ManufacturingVnet` | `10.30.0.0/16` | `SensorSubnet1` | `10.30.20.0/24` | Manufacturing sensors and connected devices |
| `ManufacturingVnet` | `10.30.0.0/16` | `SensorSubnet2` | `10.30.21.0/24` | Additional manufacturing capacity |

A `/16` contains 65,536 total addresses, while a `/24` contains 256. Azure reserves five addresses in every subnet, so each `/24` has 251 addresses available for resources.

The address spaces do not overlap. That matters because overlapping ranges make VNet peering, VPN connectivity, routing, and hybrid networking much harder to implement and troubleshoot.

## What I completed

### Task 1: Create a virtual network and subnets in the Azure portal

1. Created `CoreServicesVnet` with the address space `10.20.0.0/16`.
2. Removed the default subnet.
3. Added `SharedServicesSubnet` as `10.20.10.0/24`.
4. Added `DatabaseSubnet` as `10.20.20.0/24`.
5. Verified that both subnets were inside the VNet address space and did not overlap.
6. Exported the deployed VNet's ARM template and parameter file for reuse.

![CoreServicesVnet address space and its two subnets](../images/lab-04/core-services-address-space.png)

The large VNet address space leaves room for future subnets without requiring the existing workloads to be readdressed.

### Task 2: Create a second virtual network from the exported ARM template

Instead of manually repeating the portal steps, I edited the exported template to create the manufacturing network:

- Replaced `CoreServicesVnet` with `ManufacturingVnet`.
- Replaced `10.20.0.0/16` with `10.30.0.0/16`.
- Replaced `SharedServicesSubnet` with `SensorSubnet1`.
- Replaced `10.20.10.0/24` with `10.30.20.0/24`.
- Replaced `DatabaseSubnet` with `SensorSubnet2`.
- Replaced `10.20.20.0/24` with `10.30.21.0/24`.
- Updated the matching VNet name in `parameters.json`.

#### Edited ARM template

![The exported ARM template edited for ManufacturingVnet](../images/lab-04/manufacturing-arm-template.png)

#### Custom deployment

![Deploying the customized ManufacturingVnet template to az104-rg4](../images/lab-04/manufacturing-custom-deployment.png)

This demonstrated a practical infrastructure-as-code workflow: deploy a known-good resource, export its definition, parameterize the values that change, and redeploy a consistent configuration.

### Task 3: Secure network traffic with an ASG and NSG

#### Create the application security group

I created the `asg-web` application security group in `az104-rg4`.

![Creating the asg-web application security group](../images/lab-04/create-application-security-group.png)

An **application security group (ASG)** is a logical group of virtual-machine network interfaces. It lets an administrator write security rules for workload roles such as *web*, *application*, or *database* instead of maintaining individual IP addresses.

No virtual machines were added to `asg-web` in this lab. In a working environment, the web-server NICs would need to be associated with the ASG before the rule could match their traffic.

#### Create and associate the network security group

I created the `myNSGSecure` network security group and associated it with `CoreServicesVnet/SharedServicesSubnet`.

![Creating the myNSGSecure network security group](../images/lab-04/create-network-security-group.png)

![Associating myNSGSecure with SharedServicesSubnet](../images/lab-04/associate-nsg-to-subnet.png)

Because the NSG is associated with the subnet, its rules apply to network interfaces in that subnet. An NSG can also be associated with an individual NIC when a resource needs a more specific policy.

#### Allow web traffic from the ASG

I added the inbound `AllowASG` rule:

| Setting | Value |
| --- | --- |
| Source | Application security group: `asg-web` |
| Source ports | `*` |
| Destination | Any |
| Destination ports | `80,443` |
| Protocol | TCP |
| Action | Allow |
| Priority | `100` |

![AllowASG inbound rule for TCP ports 80 and 443](../images/lab-04/allow-asg-inbound-rule.png)

#### Deny outbound internet access

I added the outbound `DenyInternetOutbound` rule:

| Setting | Value |
| --- | --- |
| Source | Any |
| Destination | `Internet` service tag |
| Destination ports | `*` |
| Protocol | Any |
| Action | Deny |
| Priority | `4096` |

![DenyInternetOutbound rule using the Internet service tag](../images/lab-04/deny-internet-outbound-rule.png)

The NSG already contained the default `AllowInternetOutBound` rule at priority `65001`. Azure evaluates a lower priority number first, so the custom deny rule at `4096` takes precedence. Default NSG rules cannot be deleted, but custom rules can override their behavior.

NSGs are stateful. If an inbound connection is allowed, its response traffic is automatically allowed and does not require a separate outbound rule.

### Task 4: Configure public and private Azure DNS

#### Public DNS zone

I created the public DNS zone `henryaz104lab.com` and added a `www` A record that resolved to the lab address `10.1.1.4`.

![Creating the henryaz104lab.com public DNS zone](../images/lab-04/create-public-dns-zone.png)

I tested the record directly against one of the authoritative Azure DNS name servers:

```bash
nslookup www.henryaz104lab.com ns1-03.azure-dns.com.
```

![nslookup resolving www.henryaz104lab.com to 10.1.1.4](../images/lab-04/public-dns-nslookup.png)

The successful lookup confirmed that Azure DNS was serving the record. The `10.1.1.4` value was only a lab placeholder. A production public DNS record would normally point to a public endpoint, and a domain purchased from a registrar would need its name-server delegation updated to the Azure DNS name servers.

#### Private DNS zone

I created the private DNS zone `private.contoso.com`, linked it to `ManufacturingVnet` with the `manufacturing-link` virtual network link, and left auto-registration disabled.

![Linking the private DNS zone to ManufacturingVnet](../images/lab-04/private-dns-vnet-link.png)

I then configured the `sensorvm` A record with the lab address `10.1.1.4`.

![Adding the sensorvm record to private.contoso.com](../images/lab-04/private-dns-record-set.png)

The full record name is `sensorvm.private.contoso.com`. Unlike a public zone, the private zone is not resolvable from the internet. Its records are available only through linked VNets and any correctly configured connected DNS infrastructure. In production, the record would point to the actual private IP address of the manufacturing VM or service.

## Public DNS versus private DNS

| Feature | Public Azure DNS | Private Azure DNS |
| --- | --- | --- |
| Main audience | Internet clients | Resources in linked VNets |
| Internet-resolvable | Yes, after domain delegation | No |
| Typical record target | Public IP address or public service | Private IP address |
| VNet link required | No | Yes |
| Example from this lab | `www.henryaz104lab.com` | `sensorvm.private.contoso.com` |

## Key takeaways

- A **VNet** is an isolated, software-defined network in Azure. Its address space is divided into subnets.
- CIDR planning should happen before resources are deployed. Non-overlapping ranges preserve options for peering, VPNs, ExpressRoute, and hybrid DNS.
- Subnets organize resources by workload or security boundary, but subnets are not automatically isolated from one another. NSGs or another security control are needed to filter traffic.
- Azure reserves the first four and last IP address in every subnet.
- An **NSG** filters inbound and outbound traffic by source, destination, port, protocol, action, and priority.
- A lower NSG priority number is evaluated first. Custom rules use priorities from `100` through `4096`.
- **ASGs** make NSG rules easier to maintain by representing application roles instead of fixed IP addresses.
- **Service tags**, such as `Internet`, represent Azure-managed groups of IP prefixes and reduce the need to maintain address lists manually.
- Exported ARM templates can turn a successful portal deployment into a repeatable, reviewable deployment artifact.
- Public DNS zones host internet-facing records. Private DNS zones provide internal name resolution to linked virtual networks.
- A DNS record returning an IP address proves name resolution, not end-to-end connectivity. Routing, NSGs, firewalls, and the destination service must also permit the connection.

## AZ-104 exam notes

- Know the difference between an **NSG** and an **ASG**: the NSG contains the rules, while the ASG provides a logical source or destination that those rules can reference.
- Remember the default outbound rule order: `AllowVnetOutBound` at `65000`, `AllowInternetOutBound` at `65001`, and `DenyAllOutBound` at `65500`.
- NSG rule evaluation is **first match wins**, starting with the lowest number.
- Private DNS resolution requires a VNet link. Auto-registration is optional and automatically manages VM records only for registration-enabled links.
- A `/24` contains 256 total addresses but provides 251 usable addresses in Azure because five are reserved.
- VNet address spaces can be expanded later, but avoiding overlap at design time is much easier than renumbering a connected production network.

## Real-world administrator perspective

An experienced Azure administrator starts with an organization-wide IP address plan instead of choosing random private ranges in the portal. The plan accounts for current on-premises networks, future Azure regions and subscriptions, disaster recovery, peering, VPN connectivity, private endpoints, and dedicated subnets required by services such as Azure Firewall, Application Gateway, and VPN Gateway.

The administrator would normally define this network in Bicep or Terraform, store it in source control, and deploy it through a reviewed pipeline. Azure Policy could enforce allowed regions, required tags, approved NSG patterns, and diagnostic settings across many subscriptions.

For security, workloads would be segmented by role and sensitivity. Subnet-level NSGs provide a shared baseline, while ASGs express rules such as **web tier to application tier on TCP 443** or **application tier to database tier on TCP 1433**. Internet access would be deliberately routed through a controlled egress path such as Azure Firewall or NAT Gateway when the design requires inspection, logging, or a stable outbound IP.

For DNS, the administrator would:

1. Confirm who owns the public domain and update registrar delegation carefully.
2. Use public records only for endpoints intended to be internet-facing.
3. Link private zones only to VNets that need them.
4. Plan conditional forwarding or Azure DNS Private Resolver for hybrid name resolution.
5. Avoid duplicate private zones with the same name unless the isolation is intentional.

When troubleshooting, an experienced administrator checks the full path in layers:

1. Confirm the source and destination IP addresses and DNS result.
2. Review the VNet, subnet, peering, route table, and next hop.
3. Check effective NSG rules on the NIC and subnet.
4. Use Network Watcher tools such as **IP flow verify**, **Connection troubleshoot**, and **Next hop**.
5. Review VNet flow logs, firewall logs, and the destination operating-system firewall.

That process separates a DNS problem from a routing problem, an Azure security-rule problem, or a service problem instead of treating every failed connection as “the network.”

## Cleanup

To avoid unnecessary charges and keep the subscription organized, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg4
```

or:

```bash
az group delete --name az104-rg4
```

Deleting `az104-rg4` removes the VNets, subnets, ASG, NSG, DNS zones, records, and related deployment history at that resource-group scope.

## Microsoft Learn resources

- [Azure virtual networks and subnets](https://learn.microsoft.com/azure/networking/design-guide/vnets-subnets)
- [Plan Azure virtual networks](https://learn.microsoft.com/azure/virtual-network/virtual-network-vnet-plan-design-arm)
- [Azure network security groups overview](https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview)
- [Network security groups and application security groups](https://learn.microsoft.com/azure/networking/design-guide/network-application-security-groups)
- [Azure DNS overview](https://learn.microsoft.com/azure/dns/dns-overview)
- [Azure Private DNS zone overview](https://learn.microsoft.com/azure/dns/private-dns-privatednszone)
