# Lab 6: Implement Network Traffic Management

[← Back to the lab index](../README.md)

## Objective

Distribute inbound traffic across healthy Azure virtual machines and route web requests to different backend pools based on the URL path. This lab used a public **Standard Azure Load Balancer** for Layer 4 traffic distribution and an **Azure Application Gateway** for application-aware routing.

## Architecture

### Public Azure Load Balancer

![Lab 6 Load Balancer architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab06-lb-architecture.png)

The public frontend accepts TCP traffic on port `80`. A load-balancing rule sends each new flow to a healthy VM in the backend pool.

### Azure Application Gateway

![Lab 6 Application Gateway architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab06-gw-architecture.png)

Application Gateway evaluates the HTTP request path. Requests for `/image/*` go to the image backend, while requests for `/video/*` go to the video backend.

## Lab environment

I deployed the foundation from an ARM template into the `az104-rg6` resource group. The template created `az104-06-vnet1`, a network security group, and three web-server VMs.

| Virtual machine | Private IP | Traffic-management role |
| --- | --- | --- |
| `az104-06-vm0` | `10.60.0.4` | Load Balancer backend |
| `az104-06-vm1` | `10.60.1.4` | Load Balancer backend, Application Gateway default backend, and image backend |
| `az104-06-vm2` | `10.60.2.4` | Application Gateway default backend and video backend |

The Load Balancer, Application Gateway, public IP addresses, VNet, and backend VMs must be deployed in compatible locations. My traffic-management resources were configured in **West US 2**.

## What I completed

### Task 1: Deploy the network and virtual machines

I used the supplied ARM template and parameter file to deploy the lab infrastructure. This produced a consistent starting point with the VNet, subnets, NSG, NICs, and virtual machines already connected.

Using a template was especially useful here because both traffic-management services depended on correctly named backend resources and preconfigured web content. In production, the template and parameter values would be stored in source control and deployed through a reviewed pipeline.

### Task 2: Configure a public Standard Load Balancer

I created `az104-lb` as a **Standard**, **Public**, **Regional** Load Balancer.

![Creating the Standard public Load Balancer](../images/lab-06/create-standard-public-load-balancer.png)

The main components were:

| Component | Configuration |
| --- | --- |
| Frontend IP configuration | `az104-fe` |
| Public IP address | `az104-lbpip`, Standard SKU, static allocation |
| Backend pool | `az104-be` |
| Backend members | `az104-06-vm0` and `az104-06-vm1` |
| Load-balancing rule | `az104-lbrule` |
| Health probe | `az104-hp` |

#### Add the backend pool

I added the network interfaces for `az104-06-vm0` and `az104-06-vm1` to `az104-be`.

![Adding vm0 and vm1 to the Load Balancer backend pool](../images/lab-06/load-balancer-backend-pool.png)

A backend pool identifies the resources that can receive traffic. Membership alone does not make a VM eligible for every request; the associated health probe must also report the VM as healthy.

#### Configure the rule and health probe

I created the following rule:

| Setting | Value |
| --- | --- |
| Frontend IP | `az104-fe` |
| Backend pool | `az104-be` |
| Protocol | TCP |
| Frontend port | `80` |
| Backend port | `80` |
| Health probe | `az104-hp` |
| Probe protocol and port | TCP `80` |
| Session persistence | None |
| Idle timeout | 4 minutes |
| Floating IP | Disabled |

The TCP probe checks whether a connection can be established on port `80`. When a backend stops responding, the Load Balancer stops assigning **new** flows to it. Existing connections are handled separately and may continue until they end or time out.

#### Test the public frontend

I browsed to the public frontend IP and received the response:

`Hello World from az104-06-vm0`

![Testing the Load Balancer frontend and reaching vm0](../images/lab-06/load-balancer-vm0-test.png)

This confirmed that the request reached the frontend, matched the rule, passed through the NSG, and arrived at a healthy web server.

Azure Load Balancer does not promise strict round-robin behavior. Its default distribution mode uses a five-tuple hash based on the source IP, source port, destination IP, destination port, and protocol. A browser might reuse an existing connection, so repeated refreshes can continue reaching the same VM. Testing with new connections or separate client flows is a better way to confirm distribution across both backends.

### Task 3: Configure Azure Application Gateway

#### Create a dedicated subnet

I added `subnet-appgw` to `az104-06-vnet1`.

| Setting | Value |
| --- | --- |
| Starting address | `10.60.3.224` |
| Prefix size | `/27` |
| Address range | `10.60.3.224`–`10.60.3.255` |
| Default outbound access | Disabled |

![Creating the dedicated Application Gateway subnet](../images/lab-06/application-gateway-subnet.png)

Application Gateway requires a dedicated subnet. Other resource types should not be placed in that subnet. The subnet must also have enough free addresses for the gateway instances, scaling, maintenance, and Azure-reserved addresses.

#### Create the gateway

I created `az104-appgw` with the following configuration:

| Setting | Value |
| --- | --- |
| Tier | Standard V2 |
| Instance count | `2` |
| IP address type | IPv4 only |
| HTTP/2 | Disabled |
| Virtual network | `az104-06-vnet1` |
| Subnet | `subnet-appgw` |
| Frontend | Public IPv4 |
| Public IP | `az104-gwpip` |

![Creating the Standard V2 Application Gateway](../images/lab-06/create-application-gateway.png)

The lab used a fixed instance count to make the configuration easy to observe. For a production workload, an administrator would normally evaluate autoscaling, availability zones, capacity limits, and expected traffic patterns.

#### Configure backend pools

I created three backend pools:

| Backend pool | Target | Purpose |
| --- | --- | --- |
| `az104-appgwbe` | `10.60.1.4` and `10.60.2.4` | Default requests |
| `az104-imagebe` | `10.60.1.4` | `/image/*` requests |
| `az104-videobe` | `10.60.2.4` | `/video/*` requests |

![The three Application Gateway backend pools](../images/lab-06/application-gateway-backend-pools.png)

The same VM can appear in more than one pool. That is why the later health report contains four entries even though only two unique VMs serve Application Gateway traffic.

#### Configure the listener and path-based routing

I created the basic listener `az104-listener` on public TCP port `80`, then connected it to the routing rule `az104-gwrule` with priority `10`.

The default backend was `az104-appgwbe`, using the `az104-http` backend setting. I then added these path rules:

| Request path | Target name | Backend pool |
| --- | --- | --- |
| `/image/*` | `images` | `az104-imagebe` |
| `/video/*` | `videos` | `az104-videobe` |

![Routing image requests to the image backend pool](../images/lab-06/image-path-rule.png)

The default backend is important. It receives requests that match the listener but do not match a more specific path rule.

#### Verify backend health

Application Gateway reported all four backend-pool entries as **Healthy** and showed successful HTTP `200` responses on port `80`.

![All Application Gateway backend entries reporting Healthy](../images/lab-06/application-gateway-backend-health.png)

Backend health is one of the first places to check when troubleshooting an Application Gateway. A target can be present in a pool but still receive no traffic if its probe reports **Unhealthy** or **Unknown**.

#### Test content routing

I tested both URL paths through the Application Gateway public frontend:

- `/image/` returned `Image from: az104-06-vm1`.
- `/video/` returned `Video from: az104-06-vm2`.

<p>
  <img src="../images/lab-06/image-route-test.png" alt="The image path reaching vm1" width="300">
  <img src="../images/lab-06/video-route-test.png" alt="The video path reaching vm2" width="300">
</p>

These results proved that the listener accepted the requests, the path map selected different pools, the probes considered the targets healthy, and each backend served its assigned content.

## Azure Load Balancer versus Application Gateway

| Feature | Azure Load Balancer | Azure Application Gateway |
| --- | --- | --- |
| Main lab role | Distribute TCP port `80` flows | Route web requests by URL path |
| Traditional OSI focus | Layer 4 | Layer 7 for HTTP application delivery |
| Routing information used in this lab | IP address, port, protocol, and flow hash | Listener, host, HTTP path, and routing-rule priority |
| Connection behavior | Pass-through load balancing; the backend terminates the connection | Proxy service; the gateway receives the request and opens a backend connection |
| Health check in this lab | TCP probe on port `80` | HTTP probe expecting a successful response |
| Web-specific features | No URL-path inspection or TLS offload | URL-path routing, TLS termination, redirects, rewrites, session affinity, and optional WAF |
| Public or private frontend | Both | Both |
| Best fit | High-performance TCP/UDP distribution and internal services | Regional web applications that need application-aware routing or WAF |

Current Application Gateway versions also support TCP and TLS proxy scenarios, but this lab focused on its HTTP Layer 7 capabilities. The service choice should be based on the required protocol, routing intelligence, security controls, scope, and connection behavior rather than on the word “load balancer” alone.

## Key takeaways

- A Load Balancer needs a frontend IP, backend pool, health probe, and rule before it can distribute traffic.
- A public Load Balancer accepts internet traffic; an internal Load Balancer uses a private frontend for clients that can reach the VNet.
- Azure Load Balancer distributes new flows by hash. It is not a guaranteed request-by-request round-robin service.
- Health probes protect availability by preventing new traffic from being assigned to unhealthy backends.
- Standard Load Balancer is secure by default, so NSGs must explicitly allow the required inbound traffic.
- Application Gateway requires a dedicated subnet.
- An Application Gateway configuration connects a frontend IP, listener, routing rule, backend pool, backend setting, and health probe.
- Path-based routing sends different URL paths to different backend pools while preserving a default backend for unmatched requests.
- A backend-pool member must be healthy before Application Gateway routes production traffic to it.
- WAF is provided by the WAF tier, not by the Standard tier used in this lab.

## AZ-104 exam notes

- Know the difference between a **load-balancing rule** and an **inbound NAT rule**. A load-balancing rule distributes a flow across a pool; an inbound NAT rule maps a frontend IP and port to one specific backend instance.
- With the default Load Balancer distribution mode, the five-tuple is source IP, source port, destination IP, destination port, and protocol. Session-persistence modes reduce the tuple inputs to keep a client associated with a backend.
- A probe failure removes a backend from new Load Balancer flow selection; it does not automatically terminate every existing connection.
- **Basic Load Balancer was retired on September 30, 2025.** Use Standard Load Balancer for current designs and exam scenarios.
- Standard public IP addresses use static allocation and are secure by default.
- For Application Gateway, remember the flow: **frontend IP → listener → routing rule → backend pool + backend setting**.
- A basic listener accepts traffic for the configured IP, port, and protocol. A multi-site listener can also make decisions based on host names.
- Rule priority determines evaluation order. A lower numeric value represents a higher priority.
- URL-path routing can send `/images/*`, `/video/*`, or other patterns to specialized backend pools.
- Application Gateway backend states include **Healthy**, **Unhealthy**, and **Unknown**.
- A custom Application Gateway probe can define its protocol, host, path, port, interval, timeout, unhealthy threshold, and accepted response codes.
- Use **WAF_v2** when the workload needs managed web-application protection in addition to Application Gateway routing.

## Real-world administrator perspective

An experienced Azure administrator starts with the application requirements:

1. Is the traffic HTTP(S), TCP, UDP, or TLS?
2. Is the application regional or global?
3. Does routing depend on a URL path, host name, header, or other application data?
4. Is TLS termination, end-to-end TLS, or WAF required?
5. Should the frontend be public or private?
6. What availability-zone, scaling, latency, and throughput targets apply?

For a production web platform, the administrator might place Azure Front Door at the global edge, Application Gateway with WAF in each region, and a Load Balancer in front of internal non-HTTP services. Not every environment needs all three services; each extra hop adds cost and operational complexity.

The administrator would also:

- Use VM scale sets, App Service, or another scalable backend instead of relying on individual VMs.
- Configure an application-specific HTTP health endpoint instead of checking only whether a TCP port opens.
- Use HTTPS listeners, certificates from an approved source, and end-to-end TLS when required.
- Store certificates and secrets securely and monitor their expiration.
- Enable autoscaling and zone-redundant frontends where the availability design requires them.
- Apply least-privilege NSGs and review effective routes between the gateway subnet and backends.
- Enable diagnostic settings, metrics, alerts, and logs before the service is needed during an incident.
- Define the gateway, pools, probes, listeners, and rules in Bicep or Terraform and deploy them through a controlled pipeline.

When traffic fails, a practical troubleshooting order is:

1. Confirm DNS and the frontend IP.
2. Confirm the listener and matching rule.
3. Check backend-pool membership and the backend port.
4. Review probe status and the backend application response.
5. Check NSGs, effective routes, Azure Firewall or NVA rules, and the operating-system firewall.
6. Review Application Gateway backend health, access logs, performance metrics, and Network Watcher results.

## Cleanup

To avoid unnecessary charges, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg6
```

or:

```bash
az group delete --name az104-rg6
```

Deleting `az104-rg6` removes the VMs, disks, NICs, VNet, public IP addresses, Load Balancer, Application Gateway, and related lab resources in the group.

## Microsoft Learn resources

- [What is Azure Load Balancer?](https://learn.microsoft.com/azure/load-balancer/load-balancer-overview)
- [Azure Load Balancer components](https://learn.microsoft.com/azure/load-balancer/components)
- [Azure Load Balancer algorithm](https://learn.microsoft.com/azure/load-balancer/concepts)
- [Manage Azure Load Balancer health probes](https://learn.microsoft.com/azure/load-balancer/manage-probes-how-to)
- [Azure Load Balancer best practices](https://learn.microsoft.com/azure/load-balancer/load-balancer-best-practices)
- [Azure Application Gateway documentation](https://learn.microsoft.com/azure/application-gateway/)
- [Application Gateway infrastructure configuration](https://learn.microsoft.com/azure/application-gateway/configuration-infrastructure)
- [URL path-based routing overview](https://learn.microsoft.com/azure/application-gateway/url-route-overview)
- [Application Gateway backend health](https://learn.microsoft.com/azure/application-gateway/application-gateway-backend-health)
- [Azure load-balancing options](https://learn.microsoft.com/azure/architecture/guide/technology-choices/load-balancing-overview)
