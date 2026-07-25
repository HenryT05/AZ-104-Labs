# Lab 3: Manage Azure Resources with ARM Templates and Bicep

[← Back to the lab index](../README.md)

## Objective

Automate repeatable Azure resource deployments by exporting, editing, and redeploying an Azure Resource Manager (ARM) template. Deploy the same type of resource through the Azure portal, Azure PowerShell, Azure CLI, and Bicep.

![Lab 3 architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab03-architecture.png)

## What I completed

### Task 1: Create and export an ARM template

1. Created the `az104-rg3` resource group in **East US**.
2. Created `az104-disk1`, a 32-GiB Standard HDD managed disk with no source data.
3. Opened the disk's **Export template** page under **Automation**.
4. Reviewed and downloaded the generated `template.json` and `parameters.json` files.
5. Identified the template's parameter, resource type, API version, location, SKU, and disk properties.

#### Managed-disk configuration

![Creating az104-disk1 in az104-rg3](../images/lab-03/create-managed-disk.png)

#### Exported ARM template

![Reviewing the ARM template exported from az104-disk1](../images/lab-03/export-arm-template.png)

### Task 2: Edit and redeploy the ARM template

1. Opened **Deploy a custom template** and loaded the exported JSON template.
2. Replaced the generated parameter name with the clearer `disk_name`.
3. Updated the matching key in the parameter file.
4. Changed the parameter value to `az104-disk2`.
5. Deployed the edited template to `az104-rg3`.
6. Verified that both `az104-disk1` and `az104-disk2` existed.
7. Reviewed the deployment history, inputs, and template recorded by Azure Resource Manager.

#### Custom deployment completed

![The custom ARM-template deployment completing successfully](../images/lab-03/custom-deployment-succeeded.png)

#### Repeatable deployment result

![az104-rg3 containing the original and template-deployed disks](../images/lab-03/resource-group-two-disks.png)

#### Deployment record

![Reviewing the stored template for the custom deployment](../images/lab-03/review-deployment-template.png)

### Task 3: Deploy the ARM template with Azure PowerShell

I uploaded the template and parameter files to Azure Cloud Shell, confirmed the correct subscription context, changed the disk name to `az104-disk3`, and ran:

```powershell
Get-AzContext
Set-AzContext -Subscription <your-subscription-id>

New-AzResourceGroupDeployment `
  -ResourceGroupName az104-rg3 `
  -TemplateFile template.json `
  -TemplateParameterFile parameters.json
```

I then verified the deployment and disk state:

```powershell
Get-AzDisk |
  Format-Table Name, ResourceGroupName, Location, DiskSizeGb, ProvisioningState
```

![A successful ARM-template deployment through Azure PowerShell](../images/lab-03/powershell-arm-deployment.png)

### Task 4: Deploy the ARM template with Azure CLI

I switched Cloud Shell to Bash, confirmed the active subscription, changed the disk name to `az104-disk4`, and deployed the same ARM template through Azure CLI:

```bash
az account show
az account set --subscription <your-subscription-id>

az deployment group create \
  --resource-group az104-rg3 \
  --template-file template.json \
  --parameters parameters.json
```

I confirmed the fourth disk with:

```bash
az disk list --resource-group az104-rg3 --output table
```

![Azure CLI confirming four successfully provisioned managed disks](../images/lab-03/cli-arm-deployment.png)

### Task 5: Deploy a resource with Bicep

I uploaded `azuredeploydisk.bicep` to Cloud Shell and reviewed its resource declaration. I updated the file to create:

- Disk name: `az104-disk5`
- Disk size: `32` GiB
- SKU: `StandardSSD_LRS`

I deployed the Bicep file at resource-group scope:

```bash
az deployment group create \
  --resource-group az104-rg3 \
  --template-file azuredeploydisk.bicep
```

#### Bicep deployment

![Deploying azuredeploydisk.bicep through Azure CLI](../images/lab-03/bicep-deployment.png)

#### Final result

![az104-rg3 containing all five managed disks](../images/lab-03/resource-group-five-disks.png)

## Deployment methods compared

| Method | What it demonstrated | Best fit |
| --- | --- | --- |
| Azure portal | Exporting and manually redeploying a template | Learning, exploration, and one-time deployments |
| Azure PowerShell | Deploying JSON templates with `New-AzResourceGroupDeployment` | PowerShell-based administration and automation |
| Azure CLI | Deploying JSON templates with `az deployment group create` | Cross-platform scripts and CI/CD pipelines |
| Bicep | Defining the same Azure resource with cleaner declarative syntax | Maintainable Azure infrastructure as code |

All four methods send a deployment request through Azure Resource Manager. The interface changes, but ARM remains the management layer that validates the request, handles dependencies, deploys resources, and records the deployment.

## Key takeaways

- An **ARM template** is a declarative JSON file that describes the desired Azure resources. I define the intended result, and Azure Resource Manager determines how to create it.
- Common ARM-template sections include `$schema`, `contentVersion`, `parameters`, `variables`, `resources`, and `outputs`.
- **Parameters** make templates reusable. A separate parameter file can provide environment-specific values without changing the main resource definition.
- ARM deployments are repeatable and support consistent infrastructure across development, testing, and production environments.
- Resource-group deployments can be started from the portal, PowerShell, Azure CLI, or an automated pipeline.
- Azure stores deployment history at the target scope, making it possible to review submitted inputs, templates, outputs, and failures.
- The deployments in this lab used **incremental mode**, which adds or updates resources defined by the template without deleting unrelated resources from the resource group.
- **Bicep** is a more concise, strongly typed language for Azure infrastructure as code. Azure converts Bicep into ARM JSON before deployment.
- ARM templates and Bicep are **idempotent** when designed correctly: redeploying the same desired configuration should keep the environment in that state instead of creating random duplicates.

## Real-world administrator perspective

An experienced Azure administrator keeps infrastructure-as-code files in source control and treats them like application code. Changes are reviewed through pull requests, validated before deployment, and promoted through environments with separate parameter values.

Before deploying to production, an administrator would typically:

1. Run `az deployment group validate` or the equivalent PowerShell validation command.
2. Preview changes with ARM's **what-if** operation.
3. Use Bicep modules to reuse tested resource patterns.
4. Avoid storing passwords, keys, or other secrets in template or parameter files.
5. Use a managed identity or workload identity for pipeline authentication.
6. Review deployment history and Azure Activity Log entries after a change.

For example, instead of manually creating a disk for every virtual machine, an administrator could maintain a Bicep module that standardizes the disk SKU, encryption, tags, diagnostic settings, and naming convention. A deployment pipeline could then apply that same tested configuration to multiple subscriptions and environments with far less manual work and fewer configuration mistakes.

## Cleanup

To avoid unnecessary charges, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg3
```

or:

```bash
az group delete --name az104-rg3
```

Deleting the resource group removes all five managed disks and the related deployment history contained at that scope.

## Microsoft Learn resources

- [What are ARM templates?](https://learn.microsoft.com/azure/azure-resource-manager/templates/overview)
- [Deploy resources with ARM templates and Azure PowerShell](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-powershell)
- [Deploy resources with ARM templates and Azure CLI](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-cli)
- [What is Bicep?](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)
- [ARM template deployment what-if operation](https://learn.microsoft.com/azure/azure-resource-manager/templates/deploy-what-if)
