# Lab 8: Manage Virtual Machines

[← Back to the lab index](../README.md)

## Objective

Build resilient and scalable compute in Azure. In this lab, I deployed two virtual machines across separate availability zones, changed a VM's compute size, managed an independent data disk, created a zone-spanning Virtual Machine Scale Set (VMSS), placed its instances behind an Azure Load Balancer, and configured metric-based autoscaling.

The lab showed the difference between **vertical scaling**, which changes the resources assigned to one VM, and **horizontal scaling**, which changes how many VM instances serve the workload.

## Architecture

### Zone-resilient virtual machines

![Lab 8 virtual machine architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab08-vm-architecture.png)

Two VMs were placed in different availability zones within the same Azure region. Each VM had its own operating-system disk and network interface. Spreading at least two instances across at least two zones protects the application tier from a datacenter-level failure and qualifies the VM deployment for Azure's 99.99% connectivity SLA to at least one instance.

### Virtual Machine Scale Set

![Lab 8 Virtual Machine Scale Set architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab08-vmss-architecture.png)

The scale set used one VM model to create multiple instances across availability zones. An Azure Load Balancer distributed traffic to the instances, while Azure Monitor Autoscale changed the instance count according to CPU demand and enforced minimum and maximum limits.

## Lab environment

| Resource or setting | Configuration |
| --- | --- |
| Resource group | `az104-rg8` |
| Individual VMs | `az104-vm1` and `az104-vm2` |
| VM region and zones | East US; zones `1` and `2` |
| VM image | Windows Server 2025 Datacenter, Gen2 |
| VM access | Local administrator; no public IP or public inbound port |
| OS disk | Premium SSD |
| Data disk | `vm1-disk1`, 32 GiB, changed from Standard HDD to Standard SSD |
| Scale set | `vmss1`, Uniform orchestration |
| Scale-set region and zones | West US 2; zones `1`, `2`, and `3` |
| Virtual network | `vmss-vnet`, `10.82.0.0/20` |
| Subnet | `subnet0`, `10.82.0.0/24` |
| Network security group | `vmss1-nsg` with inbound HTTP allowed at priority `1010` |
| Load balancer | `vmss-lb`, public TCP frontend |
| Autoscale limits | Minimum `2`, maximum `10`, default `2` instances |

Azure regions and VM sizes were adjusted where required by subscription quota and regional availability. This is a normal Azure administration constraint: the design requirement stays the same, but the exact SKU or region sometimes has to change.

## What I completed

### Task 1: Deploy zone-resilient virtual machines

The worksheet demonstrated VM creation through the portal, but I completed this task with Azure CLI commands in Bash. I created:

- `az104-vm1` in availability zone `1`.
- `az104-vm2` in availability zone `2`.
- Premium SSD operating-system disks.
- No public IP addresses.
- No automatically created network security group.

After deployment, I used `az vm list` to verify both the power state and the zone assignment:

```bash
az vm list \
  --resource-group az104-rg8 \
  --show-details \
  --query "[].{Name:name,Zone:zones[0],State:powerState,Size:hardwareProfile.vmSize,PublicIP:publicIps}" \
  --output table
```

![Azure CLI showing the two running VMs in zones 1 and 2](../images/lab-08/zone-resilient-vms-cli.png)

This validation mattered because a successful deployment notification alone does not prove that the VMs landed in different zones. Querying the resource properties confirmed the intended fault isolation.

#### Why availability zones matter

An availability zone is a physically separate group of datacenters within an Azure region, with independent power, cooling, and networking. If one zone has an outage, an instance in another zone can continue running.

The VMs do not automatically become a highly available application just because they are in separate zones. The application still needs:

- A load balancer or another traffic-routing layer.
- Health checks that stop sending requests to an unhealthy instance.
- Replicated or externalized application state.
- A data tier designed for the same failure scope.

Availability is an end-to-end property of the workload, not a checkbox on one resource.

### Task 2: Manage compute and storage scaling

#### Resize the VM

I stopped and deallocated `az104-vm1`, opened the **Size** page, and selected an available D-series size.

![Reviewing an available D-series size for az104-vm1](../images/lab-08/resize-vm-size.png)

Changing a VM size is **vertical scaling**:

- **Scale up** adds vCPUs, memory, disk throughput, network bandwidth, or supported data-disk capacity.
- **Scale down** reduces resources and cost when the workload is overprovisioned.

The target SKU must be available in the region and on compatible infrastructure. A resize can require deallocation, and the VM may restart on a different host. Before resizing a production VM, an administrator should check quota, expected downtime, temporary-disk behavior, accelerated-networking support, maximum NIC and data-disk counts, and whether the application can tolerate a restart.

#### Create, detach, modify, and reattach a managed disk

I created `vm1-disk1` as a 32-GiB Standard HDD and attached it to `az104-vm1`. I then detached the disk, changed it to Standard SSD, and reattached it as an existing data disk.

![The 32-GiB data disk reattached as Standard SSD](../images/lab-08/standard-ssd-data-disk.png)

Detaching a managed disk removes the VM-to-disk association; it does **not** delete the disk or its data. The disk remains a separate Azure resource and continues generating storage charges until it is deleted.

The disk-type change demonstrated that compute and storage can be managed independently:

| Disk type | General fit |
| --- | --- |
| Standard HDD | Lowest-cost workloads with infrequent access and flexible latency |
| Standard SSD | General-purpose workloads that need more consistent performance |
| Premium SSD | Production and I/O-sensitive workloads requiring lower latency and higher performance |
| Premium SSD v2 or Ultra Disk | Workloads that need independently tunable, high IOPS and throughput |

In a real environment, an administrator should also initialize and format a new data disk inside the guest operating system. Before detaching a disk, the administrator should stop applications using it and take the volume offline or unmount it to protect the file system. When expanding a disk, the partition or volume normally must be extended in the OS before the application can use the extra capacity. Managed disks can be expanded but are not directly shrunk.

### Task 3: Create and configure a Virtual Machine Scale Set

I created `vmss1` with **Uniform orchestration** and selected availability zones `1`, `2`, and `3`.

![Creating vmss1 across three availability zones](../images/lab-08/create-zone-spanning-vmss.png)

Uniform orchestration uses a shared VM profile so the instances have a consistent image, size, storage configuration, and network model. This is a strong fit for interchangeable, stateless application servers. Azure currently recommends **Flexible orchestration** for many new high-availability deployments because it manages standard Azure VMs and supports a broader range of VM configurations, but Uniform remains important for large groups of identical instances and for AZ-104 scenarios.

The orchestration mode is selected when the scale set is created and cannot be changed later. That makes it a design decision rather than a temporary setting.

#### Configure the virtual network

I created the following network:

| Setting | Value |
| --- | --- |
| VNet | `vmss-vnet` |
| VNet address space | `10.82.0.0/20` |
| Subnet | `subnet0` |
| Subnet address range | `10.82.0.0/24` |

The `/20` VNet leaves room for additional subnets, while the `/24` subnet provides a dedicated address range for the scale-set instances.

#### Allow the application port with an NSG

I created `vmss1-nsg` and added the `allow-http` inbound rule:

| Setting | Value |
| --- | --- |
| Source | Any |
| Source port | `*` |
| Destination | Any |
| Service | HTTP |
| Destination port | `80` |
| Protocol | TCP |
| Action | Allow |
| Priority | `1010` |

![Creating the inbound HTTP rule for the scale set](../images/lab-08/allow-http-nsg-rule.png)

The rule permitted the lab's web traffic. For production, an experienced administrator would usually narrow the source to the Azure Load Balancer service tag, an Application Gateway subnet, Azure Front Door, or another approved ingress path instead of allowing port `80` from the entire internet. HTTPS on port `443` would normally replace unencrypted HTTP for user traffic.

#### Add the Azure Load Balancer

I created the public Load Balancer `vmss-lb` from the VMSS networking workflow. The configuration included a public frontend, a backend pool for the scale-set instances, TCP port `80`, a load-balancing rule, and an inbound NAT rule.

![Creating the public load balancer for vmss1](../images/lab-08/create-vmss-load-balancer.png)

The Load Balancer and the scale set solve different parts of the problem:

- The **VMSS** creates, updates, and removes application instances.
- The **Load Balancer** distributes new network flows across healthy backend instances.
- The **NSG** decides whether the traffic is allowed to reach the NIC or subnet.
- A **health probe** decides which backend instances are eligible for new traffic.

Scaling out without a working load-balancing and health model can create more VMs without improving application availability.

### Task 4: Configure metric-based autoscaling

I changed the scale mode to **Scale based on a metric** and used the host-level **Percentage CPU** metric.

The completed autoscale profile used:

| Direction | Trigger | Evaluation window | Action | Cooldown |
| --- | --- | --- | --- | --- |
| Scale out | Average CPU greater than `70%` | 10 minutes | Increase instance count by `1` | 5 minutes |
| Scale in | Average CPU less than `30%` | 10 minutes | Decrease instance count by `50%` | 5 minutes |

I also set the instance limits:

| Limit | Value |
| --- | --- |
| Minimum | `2` |
| Maximum | `10` |
| Default | `2` |

![The completed scale-out, scale-in, and instance-limit configuration](../images/lab-08/vmss-autoscale-rules-limits.png)

The minimum preserves two instances for baseline availability. The maximum creates a cost and quota guardrail. If Azure cannot read the metric and the current capacity is below the default, autoscale increases the instance count to the default; it does not use the default to scale in when the current count is already higher.

The gap between the 70% scale-out threshold and 30% scale-in threshold helps prevent **flapping**, where the service repeatedly adds and removes instances. The 10-minute evaluation window ignores brief CPU spikes, and the cooldown gives newly created instances time to boot, join the backend pool, and begin handling traffic before another scale action is evaluated.

CPU is easy to use in a lab, but it is not always the best production signal. A web application might scale more accurately from request rate, queue depth, response time, active connections, or a custom application metric.

### Optional tasks

The optional PowerShell and additional Azure CLI VM-creation exercises were not completed. Task 1 already provided hands-on Azure CLI practice by deploying the two zonal VMs from Bash, while the required VM, disk, VMSS, load-balancing, and autoscale objectives were completed.

## Vertical scaling versus horizontal scaling

| Design | Vertical scaling | Horizontal scaling |
| --- | --- | --- |
| Change made | Resize one VM | Add or remove VM instances |
| Lab example | Select another D-series SKU | Autoscale `vmss1` between 2 and 10 instances |
| Main advantage | Simple way to give one server more resources | Improves elasticity and can improve availability |
| Main limit | Constrained by the largest available SKU; often requires restart or deallocation | Application must support multiple interchangeable instances |
| State handling | Local state remains tied to one VM | State should be externalized or replicated |
| Cost behavior | Pay for a larger or smaller VM | Pay for the number of active instances |

Many production workloads use both approaches. An administrator first chooses a VM size that efficiently handles one unit of work, then horizontally scales the number of instances as demand changes.

## Key takeaways

- Azure VMs provide IaaS control, so the customer remains responsible for the guest OS, patching, configuration, applications, and most workload-level security.
- Two or more VMs across two or more availability zones protect against a zonal failure and support the 99.99% multi-VM connectivity SLA.
- A VM is composed of related but independently managed resources, including its NIC, OS disk, data disks, and optional public IP.
- Deallocation releases the VM's compute allocation and stops compute billing, but attached disks and other resources continue to incur charges.
- Resizing a VM is vertical scaling; adding or removing instances is horizontal scaling.
- A detached managed disk keeps its data and remains billable until deleted.
- A VMSS provides a repeatable model for creating and managing multiple VM instances.
- Uniform orchestration is designed around identical scale-set instances; Flexible orchestration manages standard Azure VMs and is recommended for many new workloads.
- Load balancing, health probing, NSG rules, and application design are all required for an effective scaled service.
- Autoscale rules need sensible thresholds, evaluation windows, cooldowns, and instance limits.
- Scaling out is useful only when the application can actually distribute work across multiple instances.

## AZ-104 exam notes

- Know the availability choices: no infrastructure redundancy, availability set, availability zone, and Virtual Machine Scale Set.
- Availability sets use **fault domains** and **update domains** within a region. Availability zones protect against a broader datacenter-level failure.
- For the VM SLA based on availability zones, remember **two or more VMs across two or more zones** in the same region.
- Stopping a VM inside the guest operating system is not the same as Azure showing **Stopped (deallocated)**. Compute billing stops when the VM is deallocated, but storage and other attached services remain billable.
- A VM SKU controls vCPU, memory, temporary storage, maximum data disks and NICs, and expected network and disk throughput.
- Resizing may require deallocation and can be limited by regional capacity, subscription quota, the current hardware cluster, and VM feature compatibility.
- Managed disks are independent resources. Detach does not mean delete.
- Increasing an Azure disk does not automatically extend the guest OS partition or file system.
- Uniform VMSS instances are based on one scale-set model and are managed with scale-set instance APIs.
- Flexible VMSS instances are standard Azure VMs and can use a wider range of individual VM features and configurations.
- The orchestration mode cannot be changed after the VMSS is created.
- Autoscale can be manual, scheduled, metric-based, or predictive where supported.
- **Scale out** adds capacity; **scale in** removes capacity. Scale-in policies should account for session draining, long-running work, and instance protection.
- Minimum, maximum, and default capacity values are safety controls, not just starting values.
- Cooldown prevents the autoscale engine from reacting again before the previous change has had time to affect the metric.
- Autoscale acts on measured conditions; it does not prove that the application on each new VM is healthy. Configure application deployment, health probes, and monitoring too.

## Real-world administrator perspective

An experienced Azure administrator starts with the workload rather than with a VM size:

1. Is a VM actually required, or would App Service, Azure Container Apps, AKS, Functions, or another managed service reduce operating work?
2. Is the workload stateless, stateful, or dependent on local sessions and files?
3. What uptime target and failure scope must the design survive?
4. Which CPU, memory, disk, network, GPU, or confidential-computing characteristics are required?
5. Can the application scale horizontally, and what metric represents real demand?
6. How will the OS and application be patched, backed up, monitored, and recovered?
7. How will administrators connect without exposing RDP or SSH directly to the internet?

For a production VM or scale-set deployment, the administrator would normally:

- Use Bicep, Terraform, or another reviewed infrastructure-as-code workflow instead of manually repeating portal steps.
- Use Azure Compute Gallery, VM applications, extensions, cloud-init, or a configuration-management system to create reproducible instances.
- Prefer managed identities over stored credentials.
- Use Azure Bastion, private connectivity, or Just-in-Time access for administration.
- Apply Trusted Launch, Secure Boot, virtual TPM, disk encryption, Defender for Cloud recommendations, and endpoint protection according to the workload.
- Use zone-redundant load-balancing components and confirm that the data tier is also resilient.
- Store application state outside disposable VMSS instances.
- Configure Azure Monitor metrics, logs, VM insights, alerts, autoscale notifications, and activity-log retention.
- Enable Azure Backup or an application-aware recovery design where the recovery requirements call for it.
- Review VM reservations, Savings Plans, Azure Hybrid Benefit, Spot instances, right-sizing, and shutdown schedules for cost control.
- Test a zone failure, unhealthy backend, image rollout, scale-out event, scale-in event, and restore procedure before relying on the design.

When a VM or VMSS instance is unavailable, a practical troubleshooting order is:

1. Check Azure Service Health, Resource Health, deployment operations, and the activity log.
2. Confirm power state, provisioning state, zone, size availability, and quota.
3. Review the NIC, effective NSG rules, effective routes, DNS, and load-balancer probe status.
4. Use Boot diagnostics, serial console, Run Command, or Azure Bastion when the guest OS is not reachable.
5. Check extensions, image version, application startup, certificates, and listening ports.
6. For autoscale, inspect the metric chart, aggregation, time window, threshold, cooldown, instance limits, and autoscale run history.
7. Confirm that new instances finish provisioning and become healthy before traffic reaches them.

## Cleanup

To avoid unnecessary charges, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg8
```

or:

```bash
az group delete --name az104-rg8
```

Deleting `az104-rg8` removes the VMs, VMSS, managed disks, NICs, public IP addresses, virtual network, NSG, Load Balancer, autoscale settings, and related lab resources in the group.

## Microsoft Learn resources

- [Official AZ-104 Lab 08: Manage Virtual Machines](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_08-Manage_Virtual_Machines.html)
- [Azure Virtual Machines overview](https://learn.microsoft.com/azure/virtual-machines/overview)
- [Create VMs in availability zones](https://learn.microsoft.com/azure/virtual-machines/create-portal-availability-zone)
- [Azure availability zones overview](https://learn.microsoft.com/azure/reliability/availability-zones-overview)
- [Azure Managed Disks overview](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
- [Detach a data disk from a Windows VM](https://learn.microsoft.com/azure/virtual-machines/windows/detach-disk)
- [Virtual Machine Scale Sets overview](https://learn.microsoft.com/azure/virtual-machine-scale-sets/overview)
- [VMSS orchestration modes](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-orchestration-modes)
- [VMSS autoscale overview](https://learn.microsoft.com/azure/virtual-machine-scale-sets/virtual-machine-scale-sets-autoscale-overview)
- [Autoscale best practices](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-best-practices)
- [Flapping in Azure Monitor Autoscale](https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-flapping)
