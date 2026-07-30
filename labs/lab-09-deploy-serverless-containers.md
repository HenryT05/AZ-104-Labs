# Lab 9: Azure Container Instances and Container Apps

[← Back to the lab index](../README.md)

## Project overview

For this project, I deployed a simple web container using two Azure services:

- **Azure Container Instances (ACI)**
- **Azure Container Apps**

The goal was to see how both services can run containers without needing a virtual machine. I also wanted to understand when I would choose one service over the other.

Both labs used the same resource group, `az104-rg9`, in the East US region.

## Part 1: Azure Container Instances

I started by creating an Azure Container Instance named `az104-c1`.

For the container image, I used Microsoft's Linux Hello World image:

```text
mcr.microsoft.com/azuredocs/aci-helloworld:latest
```

I gave the container 1 vCPU and 1.5 GiB of memory. I also opened port `80` and created a public DNS name so I could reach the web page from a browser.

![Creating the Azure Container Instance](../images/lab-09/aci-1.png)

After the deployment finished, I checked that the container status was **Running**. I then opened its fully qualified domain name (FQDN) and confirmed that the welcome page loaded.

![Azure Container Instance running successfully](../images/lab-09/aci-3.png)

I also refreshed the page a few times and checked the container logs. The HTTP `GET` requests showed that traffic was reaching the application.

### What I learned from ACI

ACI is a quick way to run a container in Azure. I only needed to provide the image, CPU, memory, port, and networking settings. Azure handled the server underneath it.

I would use ACI for:

- Testing a container image
- Running a small or short-lived task
- Running a container without needing orchestration
- Quickly deploying a simple application

ACI is easy to set up, but it does not provide the same built-in scaling and application management features as Azure Container Apps.

## Part 2: Azure Container Apps

Next, I created an Azure Container App named `my-app`.

Before creating the app, I created a Container Apps environment named `my-environment`. The environment is where one or more container apps can run and share features such as networking and logging.

For this deployment, I used the Simple Hello World quickstart image. I configured:

- 0.25 vCPU
- 0.5 GiB of memory
- External ingress
- Target port `80`

![Configuring the Azure Container App](../images/lab-09/aca-3.png)

External ingress made the app available from the internet. The target port had to match the port used by the application inside the container.

After the deployment completed, Azure gave the app its own URL. I opened it and confirmed that the Hello World page loaded successfully.

![Azure Container App running successfully](../images/lab-09/aca-5.png)

### What I learned from Container Apps

Azure Container Apps feels more like a complete application platform. It still runs containers, but it also includes features that are useful for web apps and microservices.

These features include:

- Automatic scaling
- Managed ingress
- Application revisions
- Traffic splitting
- Multiple container replicas

Container Apps uses Kubernetes behind the scenes, but I did not have to create or manage a Kubernetes cluster.

## ACI vs. Azure Container Apps

| Azure Container Instances | Azure Container Apps |
| --- | --- |
| Best for quickly running a container | Best for running a containerized application |
| Simple setup with fewer platform features | Includes scaling, ingress, and revisions |
| Useful for testing and short-lived jobs | Useful for web apps, APIs, and microservices |
| You manage each container group directly | Azure manages the app's replicas and revisions |

The easiest way for me to remember the difference is:

> **ACI runs a container. Azure Container Apps runs a containerized application.**

If I only needed to run one container quickly, I would choose ACI. If the application needed automatic scaling, safer deployments, or multiple services, I would choose Azure Container Apps.

## Real-world administrator perspective

In a real environment, I would make a few changes before using either deployment in production:

- Store the container image in Azure Container Registry instead of relying on a public image.
- Use a managed identity instead of saving usernames, passwords, or registry credentials.
- Use HTTPS and limit public access when the application does not need to be open to everyone.
- Send logs and metrics to Azure Monitor and create alerts for failures.
- Deploy the resources with Bicep or Terraform so the setup can be repeated.
- Configure scaling rules and health checks based on the needs of the application.

I would also make sure that important data is stored outside the container. Containers can be replaced or restarted, so the application should not depend on files stored only inside the container.

## AZ-104 exam notes

- A **container image** is the packaged application. A **container** is a running copy of that image.
- Azure Container Instances can run Linux or Windows containers without a VM.
- ACI can provide a public IP address and FQDN for a container group.
- ACI restart policies include `Always`, `OnFailure`, and `Never`.
- A Container Apps **environment** can contain multiple container apps.
- A **revision** is a version of a container app.
- A **replica** is a running instance of a revision.
- Container Apps ingress controls how traffic reaches the application.
- Azure Container Apps can scale based on HTTP traffic, CPU, memory, and supported events.
- Choose ACI for simple container execution and Container Apps for a managed application platform.

## Cleanup

Both labs used the `az104-rg9` resource group. After finishing the project, I deleted the resource group to avoid unnecessary charges.

```bash
az group delete --name az104-rg9
```

## Resources

- [AZ-104 Lab 09b: Implement Azure Container Instances](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09b-Implement_Azure_Container_Instances.html)
- [AZ-104 Lab 09c: Implement Azure Container Apps](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_09c-Implement-Azure-Container-Apps.html)
- [Azure Container Instances overview](https://learn.microsoft.com/azure/container-instances/container-instances-overview)
- [Azure Container Apps overview](https://learn.microsoft.com/azure/container-apps/overview)
