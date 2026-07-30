# Lab 9: Deploy Serverless Containers with ACI and Azure Container Apps

[← Back to the lab index](../README.md)

## Objective

Evaluate two serverless ways to move a containerized web application from an on-premises virtual machine to Azure without managing servers.

In the first deployment, I used **Azure Container Instances (ACI)** to run a Linux container directly from a public image. In the second, I used **Azure Container Apps (ACA)** to deploy a web application inside a managed Container Apps environment with external ingress.

Both services removed the need to provision a VM, but they solved different operational problems:

- ACI provided a fast, low-level way to run a container.
- Container Apps added application-platform features such as managed ingress, revisions, replicas, and automatic scaling.

## Architecture

### Azure Container Instances

![Azure Container Instances lab architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab09b-aci-architecture.png)

The ACI deployment pulled a Linux image from Microsoft Container Registry and ran it in an Azure-managed container group. Public TCP port `80` and a DNS label exposed the sample web application through an Azure-provided fully qualified domain name (FQDN).

### Azure Container Apps

![Azure Container Apps lab architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab09b-aca-architecture.png)

The Container Apps deployment placed a container app inside a managed environment. External ingress accepted web traffic and routed it to the application's target port. The environment supplied the shared boundary for networking, logging, and other platform capabilities.

## Lab environment

| Resource or setting | Azure Container Instances | Azure Container Apps |
| --- | --- | --- |
| Resource group | `az104-rg9` | `az104-rg9` |
| Region | East US | East US |
| Workload name | `az104-c1` | `my-app` |
| Container image | `mcr.microsoft.com/azuredocs/aci-helloworld:latest` | Simple Hello World quickstart image |
| Operating model | Linux container in an ACI container group | Container app in a managed environment |
| Compute configured in the lab | 1 vCPU and 1.5 GiB memory | Consumption profile with 0.25 vCPU and 0.5 GiB memory |
| Network exposure | Public TCP port `80` with a unique DNS label | External ingress with target port `80` |
| Environment | Not required | `my-environment` |

The sample resources were intentionally public so their web endpoints could be tested. A public endpoint is useful for a lab, but it should not be treated as the default design for every production workload.

## What I completed

### Part 1: Deploy an Azure Container Instance

I created the `az104-c1` container instance in `az104-rg9` and selected the Microsoft quickstart Linux image. ACI let me specify the CPU and memory for the container directly, without selecting a VM size or maintaining a guest operating system.

![Configuring the Azure Container Instance image and compute resources](../images/lab-09/aci-1.png)

The deployment used:

- A public image from Microsoft Container Registry.
- The Standard ACI SKU.
- One vCPU and 1.5 GiB of memory.
- Public networking on TCP port `80`.
- A globally unique DNS label in East US.

The DNS label produced an FQDN in this format:

```text
<dns-label>.eastus.azurecontainer.io
```

This is better than building an application dependency around the container group's IP address. A container group's IP can change after a restart, while the DNS name gives clients a stable name to resolve.

After the deployment completed, I verified that:

1. The container instance reported a **Running** state.
2. The public FQDN resolved and accepted HTTP traffic.
3. The sample application returned the expected welcome page.
4. Repeated browser requests produced HTTP `GET` entries in the container logs.

![Successful Azure Container Instances web endpoint](../images/lab-09/aci-3.png)

The browser test proved more than a successful Azure deployment operation. It validated the complete path from DNS resolution to the public endpoint, exposed port, running container process, and HTTP response.

#### What ACI is managing

ACI schedules the container and supplies its requested compute without requiring me to create or patch a VM. The main deployment unit is a **container group**. Containers in the same group share a lifecycle, local network, and allocated resources.

The container still needs an intentional lifecycle policy:

| Restart policy | Behavior | Typical fit |
| --- | --- | --- |
| `Always` | Restarts whenever the container process exits | Long-running service |
| `OnFailure` | Restarts only after a nonzero exit code | Batch work that should retry failures |
| `Never` | Runs the process at most once | One-time task where completion should stop the container |

`Always` is the default when no restart policy is supplied. For run-to-completion work, `OnFailure` or `Never` avoids repeatedly restarting a successfully completed process.

### Part 2: Deploy an Azure Container App

I next created the `my-app` container app in the same resource group. Before deploying the app, I created `my-environment`, the managed boundary in which one or more container apps can run.

![Creating the managed Container Apps environment](../images/lab-09/aca-1.png)

A Container Apps environment can provide shared networking and observability for related applications. Apps in the same environment can communicate with one another, while ingress settings decide whether each app is reachable externally, only from within the environment, or not through ingress at all.

For this lab, I selected the Simple Hello World quickstart image and configured:

- The Consumption workload profile.
- 0.25 vCPU and 0.5 GiB memory.
- External ingress.
- Traffic accepted from anywhere.
- Target port `80`.

![Configuring the Container Apps image, resources, and external ingress](../images/lab-09/aca-3.png)

Ingress is the platform entry point. The **target port** must match the port on which the application listens inside the container. If these values do not match, the app can deploy successfully while users still receive a failed or unavailable response.

After deployment, I opened the Azure-provided application URL and verified the expected Hello World page.

![Successful Azure Container Apps web endpoint](../images/lab-09/aca-5.png)

This test validated the managed application URL, external ingress, routing to the active revision, and the container's listener on port `80`.

#### Environment, revision, and replica

These three Container Apps terms describe different scopes:

| Term | Meaning |
| --- | --- |
| **Environment** | The secure boundary shared by one or more container apps; it provides platform capabilities such as networking and logging integration |
| **Revision** | An immutable version of a container app created from revision-scope configuration, such as a new image or resource setting |
| **Replica** | A running instance of a revision; Container Apps adds or removes replicas when it scales |

The initial deployment created the app's first revision. Future image or template changes can create new revisions. In single-revision mode, the new revision replaces the old one after it becomes ready. Multiple-revision mode can keep more than one revision active and divide traffic between them for blue-green releases, canary testing, or A/B testing.

## Azure Container Instances versus Azure Container Apps

| Decision area | Azure Container Instances | Azure Container Apps |
| --- | --- | --- |
| Service level | Direct serverless container compute | Managed serverless application platform |
| Main deployment unit | Container group | Container app, revision, and replicas inside an environment |
| Best fit | Isolated containers, short-lived tasks, burst work, build/test jobs, or a simple building block | Web apps, APIs, microservices, background processors, and event-driven apps |
| Scaling model | A single container group does not provide application-level autoscaling; orchestration must be added or multiple groups managed | Built-in horizontal scaling through HTTP, TCP, or KEDA-supported rules |
| Ingress | Public IP/FQDN and exposed ports; application-level load balancing and certificates are not part of the basic container-group model | Managed HTTP/HTTPS or TCP ingress, TLS termination, load balancing, and traffic splitting |
| Application versions | Replace or redeploy the container group | Immutable revisions with single- or multiple-revision traffic management |
| Service discovery | Must be designed separately | Built-in DNS-based discovery for apps in the environment |
| Kubernetes access | Can be used as serverless compute behind AKS virtual nodes | Kubernetes-based platform, but the Kubernetes API and control plane are hidden |
| Operational effort | Very low infrastructure effort, but more application-platform features must be assembled separately | Higher-level platform features are included, reducing work for app hosting and microservices |

The easiest memory trick is:

> **ACI runs a container. Container Apps runs a containerized application.**

ACI is the more direct building block. Container Apps is the stronger default when the workload needs managed ingress, horizontal scaling, versioned deployments, or multiple cooperating services without the team operating Kubernetes.

If the team needs direct access to Kubernetes APIs, custom controllers, cluster-level extensions, or deeper control of scheduling and networking, **Azure Kubernetes Service (AKS)** is the more appropriate choice.

## Key takeaways

- A container packages an application and its dependencies, while Azure supplies the compute on which the container runs.
- ACI and Container Apps are serverless in the operational sense: neither requires the administrator to provision or patch a workload VM.
- ACI supports Linux and Windows containers and can launch them quickly with custom CPU and memory allocations.
- An ACI container group is the lifecycle and resource boundary for one or more closely related containers.
- A public ACI deployment can receive an Azure FQDN, but its public IP should not be treated as fixed after restarts.
- Container Apps environments provide a boundary for related apps and shared platform capabilities.
- A Container Apps revision is an immutable application version; a replica is one running instance of that revision.
- Container Apps ingress connects an external or internal endpoint to the target port used by the application.
- Container Apps can horizontally scale replicas from HTTP traffic, TCP connections, CPU, memory, or supported event sources.
- A successful deployment notification is not enough; administrators should test DNS, ingress, the application response, logs, and health.
- ACI is usually the simpler choice for direct or short-lived container execution. Container Apps is usually the stronger fit for long-running web apps, APIs, microservices, and event-driven services.

## AZ-104 exam notes

- Know the difference between **container image**, **running container**, and **container registry**. The image is the packaged artifact, the container is its running instance, and the registry stores and distributes images.
- ACI removes VM management but does not automatically provide all the application-platform features of Container Apps.
- ACI supports the `Always`, `OnFailure`, and `Never` restart policies.
- ACI can expose containers through a public IP and FQDN. The DNS label must be unique within the Azure region.
- ACI can mount Azure Files when a workload needs persistent shared storage. The container's writable layer should be treated as disposable.
- Containers in an ACI container group share the host, network namespace, storage volumes, and lifecycle.
- A managed identity can let ACI or Container Apps access Azure resources without storing credentials in code.
- A managed identity can also be used to pull private images from Azure Container Registry when the correct role is assigned.
- Container Apps **ingress** controls inbound access; the **target port** is the port exposed by the application inside the container.
- External ingress makes an app reachable from outside its environment. Internal ingress limits reachability to the environment and connected network paths.
- A Container Apps **environment** can contain multiple apps. Each app can have one or more **revisions**, and each active revision can have multiple **replicas**.
- Single-revision mode is the default. Multiple-revision mode supports weighted traffic splitting between active versions.
- Container Apps scaling is horizontal: the platform changes the replica count. It does not vertically resize an existing replica in response to load.
- Most Container Apps workloads can scale to zero. CPU- or memory-only scaling rules cannot wake an app from zero because no replica exists to emit those metrics.
- Setting a minimum replica count of at least one reduces cold-start risk but keeps compute active.
- Container Apps uses KEDA-based scaling for supported event sources and can also scale from HTTP or TCP demand.
- Choose ACI for direct container execution, Container Apps for a managed application platform, and AKS when Kubernetes control is required.

## Real-world administrator perspective

An experienced Azure administrator would make the platform choice from the workload requirements rather than simply choosing the newest service:

1. Does the process run continuously, on a schedule, or only when an event occurs?
2. Does it need automatic scaling, traffic splitting, or zero-downtime revisions?
3. Is the endpoint public, internal, or reachable only through a private network?
4. Does the workload require persistent storage or can every container instance be disposable?
5. Which identity needs to pull the image and access downstream Azure services?
6. What are the availability, recovery, latency, and cold-start requirements?
7. Does the team truly need Kubernetes control, or would that add unnecessary operations?

For a production deployment, the administrator would normally:

- Store private images in Azure Container Registry and use immutable tags or image digests.
- Use managed identities and Azure role assignments instead of registry passwords or application secrets.
- Scan images, minimize the base image, avoid running as root, and patch by rebuilding and redeploying the image.
- Use internal ingress, virtual network integration, private endpoints, an application gateway, or Azure Front Door when the security design calls for them.
- Enforce HTTPS, use approved custom domains and certificates, and avoid publishing unnecessary container ports.
- Keep application state in an external data service or supported persistent volume rather than the container filesystem.
- Configure readiness, liveness, and startup probes so traffic reaches only healthy replicas.
- Set intentional minimum and maximum replicas, scaling rules, timeouts, and concurrency targets.
- Send platform and application logs to an approved monitoring destination, build alerts, and retain enough data for troubleshooting.
- Deploy with Bicep, Terraform, or another reviewed infrastructure-as-code workflow instead of repeating portal clicks.
- Enable zone redundancy where supported and justified by the workload's availability target.
- Test a failed image pull, unhealthy container, revision rollback, scale-out event, dependency outage, and regional recovery procedure.

When a containerized workload fails, a practical troubleshooting order is:

1. Check the deployment operations, activity log, provisioning state, and Azure Service Health.
2. Verify the image name, tag, registry reachability, architecture, and pull authorization.
3. Review container logs, exit codes, startup commands, environment variables, and secrets.
4. Confirm that the process listens on the configured target port and on the expected network interface.
5. Test DNS, ingress exposure, TLS, effective network controls, and downstream dependency access.
6. For Container Apps, inspect the active revision, replica health, probes, traffic weights, and scale limits.
7. Roll back to a known-good revision or image while the root cause is investigated.

## Cleanup

Both labs used `az104-rg9`, so deleting that resource group removes the lab's container instance, container app, Container Apps environment, and related resources.

Using Azure PowerShell:

```powershell
Remove-AzResourceGroup -Name az104-rg9
```

Using Azure CLI:

```bash
az group delete --name az104-rg9
```

Deleting a resource group is destructive. In a shared environment, confirm that it contains only disposable lab resources before running either command.

## Microsoft Learn resources

- [Official AZ-104 Lab 09b: Implement Azure Container Instances](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09b-Implement_Azure_Container_Instances.html)
- [Official AZ-104 Lab 09c: Implement Azure Container Apps](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09c-Implement-Azure-Container-Apps.html)
- [Azure Container Instances overview](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [Run containerized tasks with ACI restart policies](https://learn.microsoft.com/azure/container-instances/container-instances-restart-policy)
- [Azure Container Apps overview](https://learn.microsoft.com/azure/container-apps/overview)
- [Configure ingress in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/ingress-overview)
- [Scaling in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/scale-app)
- [Manage revisions in Azure Container Apps](https://learn.microsoft.com/azure/container-apps/revisions-manage)
- [Compare Azure container options](https://learn.microsoft.com/azure/aks/compare-container-options-with-aks)
