# Lab 5: Implement Intersite Connectivity

[← Back to the lab index](../README.md)

## Objective

Connect two segmented Azure virtual networks, verify the change with Azure Network Watcher and PowerShell, and control traffic with a custom route. The lab models a core-services network that must communicate with a separate manufacturing network.

![Lab 5 architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab05-architecture.png)

## Network design

I deployed both networks in the `az104-rg5` resource group. The lab instructions used **East US**, but I used **West US 2** for my deployment.

| Virtual network | Address space | Subnet | Subnet range | Virtual machine |
| --- | --- | --- | --- | --- |
| `CoreServicesVnet` | `10.0.0.0/16` | `Core` | `10.0.0.0/24` | `CoreServicesVM` |
| `ManufacturingVnet` | `172.16.0.0/16` | `Manufacturing` | `172.16.0.0/24` | `ManufacturingVM` |

The address spaces do not overlap. Non-overlapping ranges are required for VNet peering because Azure must be able to identify which virtual network owns each destination IP address.

## What I completed

### Task 1: Create the core-services virtual machine and network

I created `CoreServicesVM` with the following main settings:

| Setting | Value |
| --- | --- |
| Resource group | `az104-rg5` |
| Region | West US 2 |
| Security type | Standard |
| Image | Windows Server 2025 Datacenter - x64 Gen2 |
| Size | `Standard_D2s_v3` |
| Public inbound ports | None |
| Boot diagnostics | Disabled |

![Creating CoreServicesVM](../images/lab-05/create-core-services-vm.png)

During VM creation, I also created `CoreServicesVnet` with the `10.0.0.0/16` address space and added the `Core` subnet as `10.0.0.0/24`.

![Configuring CoreServicesVnet and the Core subnet](../images/lab-05/core-services-vnet-subnet.png)

Creating the VNet during VM deployment is convenient for a lab. In production, an administrator would normally create and review the network foundation first, then place workloads into the approved subnets.

### Task 2: Create the manufacturing virtual machine and network

I created `ManufacturingVM` in the same resource group and region, using the same Windows Server image, VM size, security type, and monitoring settings.

![Creating ManufacturingVM](../images/lab-05/create-manufacturing-vm.png)

I created `ManufacturingVnet` with the `172.16.0.0/16` address space and added the `Manufacturing` subnet as `172.16.0.0/24`.

![Connecting ManufacturingVM to the Manufacturing subnet](../images/lab-05/manufacturing-vnet-networking.png)

At this point, the VMs were in separate, isolated VNets. Sharing a resource group or Azure region does not automatically provide connectivity between virtual networks.

### Task 3: Test connectivity before peering

I used **Network Watcher > Connection troubleshoot** to test TCP port `3389` from `CoreServicesVM` to `ManufacturingVM`.

| Setting | Value |
| --- | --- |
| Source | `CoreServicesVM` |
| Destination | `ManufacturingVM` |
| Preferred IP version | Both |
| Protocol | TCP |
| Destination port | `3389` |

![Configuring the Network Watcher connection test](../images/lab-05/network-watcher-connection-troubleshoot.png)

The overall connectivity test returned **Unreachable**, which was expected because no connection existed between the two VNets.

![Network Watcher reporting the connection as unreachable](../images/lab-05/network-watcher-unreachable.png)

Connection troubleshoot runs several checks, so its detailed rows can report separate routing, NSG, and destination-port findings. The overall connectivity result is the key end-to-end outcome, while the individual checks help identify the layer causing a failure.

### Task 4: Peer the virtual networks

I added bidirectional peering between `CoreServicesVnet` and `ManufacturingVnet`.

| Peering direction | Peering name |
| --- | --- |
| Core services to manufacturing | `CoreServicesVnet-to-ManufacturingVnet` |
| Manufacturing to core services | `ManufacturingVnet-to-CoreServicesVnet` |

For both directions, I allowed virtual-network access and forwarded traffic.

![Adding the VNet peering](../images/lab-05/add-vnet-peering.png)

I verified that each side showed a **Connected** peering status.

![CoreServicesVnet peering connected](../images/lab-05/core-services-peering-connected.png)

![ManufacturingVnet peering connected](../images/lab-05/manufacturing-peering-connected.png)

VNet peering uses the Microsoft backbone instead of the public internet. The networks remain separate Azure resources, but their private IP addresses can communicate as permitted by routes, NSGs, firewalls, and the destination operating system.

Peering must exist in both directions. Creating only one peering link does not produce a fully connected relationship.

### Task 5: Test the peered connection with PowerShell

I recorded the private IP address of `CoreServicesVM`, which was `10.0.0.4` in my deployment.

On `CoreServicesVM`, I used **Run command > RunPowerShellScript** to enable the Windows Firewall rule for Remote Desktop:

```powershell
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

![Enabling the Remote Desktop firewall rule](../images/lab-05/enable-rdp-firewall-rule.png)

From `ManufacturingVM`, I tested TCP port `3389` on the core-services VM:

```powershell
Test-NetConnection 10.0.0.4 -Port 3389
```

The test returned `TcpTestSucceeded : True`. The source address was `172.16.0.4`, and the remote address was `10.0.0.4`.

![Successful Test-NetConnection result across the peering](../images/lab-05/test-net-connection-success.png)

This result confirmed the complete path:

1. The peering links were connected.
2. Azure had a route to the remote VNet.
3. Azure security controls allowed the traffic.
4. Windows Firewall allowed inbound RDP traffic.
5. The destination listened on TCP port `3389`.

### Task 6: Create a custom route

I added a `perimeter` subnet to `CoreServicesVnet` with the range `10.0.1.0/24`.

I then created the `rt-CoreServices` route table in `az104-rg5` and disabled gateway-route propagation.

![The rt-CoreServices route table before adding routes and subnet associations](../images/lab-05/route-table-overview.png)

I added the `PerimetertoCore` user-defined route:

| Setting | Value |
| --- | --- |
| Destination type | IP addresses |
| Destination prefix | `10.0.0.0/16` |
| Next-hop type | Virtual appliance |
| Next-hop address | `10.0.1.7` |

![Adding the PerimetertoCore user-defined route](../images/lab-05/add-perimeter-to-core-route.png)

The next-hop address represents a future network virtual appliance (NVA). An NVA can be a firewall, router, or inspection appliance that forwards traffic according to the organization's security policy.

Finally, I associated `rt-CoreServices` with the `perimeter` subnet.

![Associating the route table with the perimeter subnet](../images/lab-05/associate-route-table-perimeter-subnet.png)

A route table has no effect until it is associated with one or more subnets. After the association, matching traffic originating from the `perimeter` subnet is sent to the virtual appliance at `10.0.1.7`.

The NVA would also need:

- A network interface using `10.0.1.7`.
- IP forwarding enabled on its Azure NIC.
- Packet forwarding enabled in its operating system or appliance configuration.
- Security rules that permit the intended traffic.
- A valid return route to prevent asymmetric routing.

## VNet peering versus user-defined routes

| Feature | VNet peering | User-defined route |
| --- | --- | --- |
| Main purpose | Creates private connectivity between VNets | Controls the next hop for matching traffic |
| Does it filter traffic? | No | No |
| Common use | Connect application networks, regions, or hub-and-spoke VNets | Send traffic through a firewall, NVA, VPN gateway, or other path |
| Important dependency | Non-overlapping address spaces and connected peering links | Subnet association and a working next hop |
| Security still needed | NSGs, firewalls, and workload controls | NSGs, firewalls, and workload controls |

Peering answers **“Can these networks reach one another?”** A route table answers **“Which path should matching traffic take?”**

## Key takeaways

- Resources in separate VNets cannot communicate by default.
- VNet peering connects Azure VNets over the Microsoft backbone and supports private-IP communication.
- Peered VNets must have non-overlapping IP address spaces.
- Peering is not transitive. If VNet A peers with VNet B and VNet B peers with VNet C, VNet A does not automatically reach VNet C.
- VNet peering does not replace NSGs, Azure Firewall, an operating-system firewall, or application-level authorization.
- Network Watcher Connection troubleshoot tests an end-to-end path and provides diagnostic details for routing, NSGs, and destination reachability.
- `Test-NetConnection` confirms whether a specific TCP port is reachable from a Windows host.
- Azure creates system routes automatically, but a user-defined route can add a route or override a matching system route.
- A route table affects traffic only after it is associated with a subnet.
- The `Virtual appliance` next-hop type sends matching traffic to an NVA, which must be configured to forward packets.

## AZ-104 exam notes

- Know the VNet peering settings:
  - **Allow virtual network access** permits direct traffic between the peered address spaces.
  - **Allow forwarded traffic** permits traffic that did not originate in the directly peered VNet, such as traffic forwarded by an NVA.
  - **Allow gateway transit** lets a peered VNet advertise its VPN or ExpressRoute gateway.
  - **Use remote gateways** lets the other VNet use the advertised gateway. A VNet cannot use both its own gateway and a remote gateway at the same time.
- Peering status should be **Connected** on both virtual networks.
- Peering is non-transitive, including in hub-and-spoke designs. Routing through a hub requires an NVA or Azure Route Server design and the correct forwarded-traffic settings.
- Azure selects routes using longest-prefix match first. When routes have the same prefix length, user-defined routes generally take precedence over BGP and system routes.
- Common route next-hop types are **Virtual network**, **Internet**, **Virtual appliance**, **Virtual network gateway**, and **None**.
- A `None` next hop drops matching traffic.
- Disabling **propagate gateway routes** prevents routes learned through a VPN or ExpressRoute gateway from being added to that subnet's effective routes.
- Network Watcher tools to recognize for the exam include **Connection troubleshoot**, **IP flow verify**, **Next hop**, **NSG diagnostics**, **Packet capture**, and **VPN troubleshoot**.

## Real-world administrator perspective

An experienced Azure administrator plans connectivity before deploying workloads. They reserve non-overlapping address spaces across subscriptions, regions, on-premises networks, partner networks, and disaster-recovery environments. They also decide whether a simple peering mesh or a hub-and-spoke topology will scale better.

In a hub-and-spoke design, shared services such as Azure Firewall, DNS, Bastion, VPN Gateway, and ExpressRoute Gateway usually live in the hub. Application and business-unit workloads live in separate spokes. Peering provides hub-to-spoke connectivity, while route tables direct spoke traffic through the central firewall when inspection is required.

Before approving a route or peering change, an administrator would review:

1. Source and destination address spaces for overlap.
2. Peering access, forwarded-traffic, and gateway-transit settings.
3. Effective routes on the source network interface.
4. NSGs on both the source and destination NICs and subnets.
5. Azure Firewall, NVA, and operating-system firewall policies.
6. Return-path routing to avoid asymmetric traffic.
7. Diagnostic logging and Network Watcher results.

The administrator would define peerings and route tables in Bicep or Terraform, review changes through a pull request, and deploy them through a controlled pipeline. Azure Policy could enforce approved regions, diagnostic settings, and required route-table or NSG associations.

## Cleanup

To avoid unnecessary compute charges, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg5
```

or:

```bash
az group delete --name az104-rg5
```

Deleting `az104-rg5` removes the VMs, NICs, disks, VNets, peerings, route table, and related lab resources in that resource group.

## Microsoft Learn resources

- [Virtual network peering](https://learn.microsoft.com/azure/virtual-network/virtual-network-peering-overview)
- [Diagnose a communication problem between networks](https://learn.microsoft.com/azure/network-watcher/diagnose-communication-problem-between-networks)
- [Azure virtual network traffic routing](https://learn.microsoft.com/azure/virtual-network/virtual-networks-udr-overview)
- [Create, change, or delete an Azure route table](https://learn.microsoft.com/azure/virtual-network/manage-route-table)
- [Network virtual appliances](https://learn.microsoft.com/azure/networking/network-virtual-appliance)
