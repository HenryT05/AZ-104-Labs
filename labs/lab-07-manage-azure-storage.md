# Lab 7: Manage Azure Storage

[← Back to the lab index](../README.md)

## Objective

Build a secure and cost-aware Azure Storage environment for unstructured objects and shared files. In this lab, I created a geo-redundant storage account, automated Blob tiering, protected a private container with immutable retention, delegated limited Blob access with a SAS, created an Azure file share, and restricted the storage account to an approved virtual network.

## Architecture

![Lab 7 Azure Storage architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab07-architecture.png)

One general-purpose storage account provided two data services:

- A private Blob container for object storage.
- An Azure file share for hierarchical shared-file storage.

The same account-level settings controlled redundancy, encryption, authentication options, and network access for both services.

## Lab environment

| Resource or setting | Configuration |
| --- | --- |
| Resource group | `az104-rg7` |
| Region | East US |
| Storage account | Globally unique Standard account (`az104storageaccounthenry` in my lab) |
| Redundancy | Geo-redundant storage with read access to the secondary region |
| Blob container | `data`, private access |
| Blob virtual directory | `securitytest` |
| Azure file share | `share1`, transaction-optimized tier |
| Virtual network | `vnet1` |
| Storage service endpoint | `Microsoft.Storage` on the `default` subnet |

The redundancy choices made at the storage-account level affect the services in that account. Enabling read access to the secondary region provides RA-GRS capability for supported storage services. Azure Files data can be geo-replicated, but Azure Files does not expose the read-only secondary endpoint available to Blob Storage with RA-GRS.

## What I completed

### Task 1: Create and configure the storage account

I created a Standard storage account in `az104-rg7` and selected Azure Blob Storage as the preferred service. The account used geo-redundant replication, and I enabled read access to the secondary region.

![Creating the Standard geo-redundant storage account](../images/lab-07/create-storage-account.png)

Standard general-purpose storage is a strong default for most workloads because one account can provide Blob, Files, Queue, and Table services. Premium account types are more specialized and are normally selected when the workload requires consistently low latency, higher performance, or service-specific features.

#### Review the protection settings

I reviewed the account's data-protection and encryption settings:

- Soft delete was enabled with the lab's default seven-day retention period.
- Blob versioning was available but not enabled for this exercise.
- Data was encrypted at rest.
- The account-level networking configuration initially had public network access disabled.

These settings address different risks. Encryption protects stored data, soft delete helps recover from accidental deletion, versioning can preserve earlier object states, and network rules control where requests may originate.

#### Allow only the temporary administration path

To continue configuring the account from my workstation, I changed public network access to **Enabled from selected networks** and temporarily added my client IPv4 address.

This did not make the Blob container anonymous. Storage firewall rules and Blob anonymous-access settings are separate controls:

- The storage firewall decides which networks may reach the account endpoint.
- Authentication proves who or what is making the request.
- Authorization decides which data operations that identity may perform.
- A container's anonymous-access level determines whether unauthenticated Blob reads are allowed.

All applicable layers must permit the request.

#### Automate Blob tiering

I created a lifecycle-management rule named `Movetocool`. The rule moves base blobs to the cool tier when their last-modified time is more than 30 days old.

![Moving blobs to cool storage after 30 days](../images/lab-07/lifecycle-move-to-cool.png)

Lifecycle management turns a retention and cost requirement into a repeatable policy. Instead of relying on an administrator to find old objects manually, Azure evaluates the rule and changes eligible blobs to a less expensive capacity tier.

The cool tier reduces storage cost for infrequently accessed data, but read operations and early deletion can cost more than on the hot tier. An experienced administrator bases the threshold on access telemetry and the workload's recovery requirements instead of assuming that every 30-day-old object should be cooled.

### Task 2: Create and secure Blob Storage

#### Create a private container

I created the `data` container with anonymous access disabled. Blob containers provide a logical grouping for unstructured objects such as images, documents, backups, and logs.

The container was private even though the storage account had a reachable public endpoint from selected networks. A valid network path alone does not grant data access.

#### Add a time-based immutable retention policy

I configured a 180-day, time-based retention policy on the `data` container.

![Configuring the 180-day immutable retention policy](../images/lab-07/immutable-retention-policy.png)

Immutable Blob Storage supports write-once, read-many behavior. During the retention period, protected data cannot be modified or deleted in ways that violate the policy. This is useful for audit records, financial data, legal evidence, and other records that must resist alteration.

Lifecycle management and immutability solve different problems:

| Control | Main purpose | Lab configuration |
| --- | --- | --- |
| Lifecycle management | Control cost and automate data aging | Move blobs to cool after 30 days |
| Immutable retention | Protect records against modification or deletion | Retain container data for 180 days |
| Soft delete | Recover data after an allowed deletion | Seven-day account default |

A lifecycle delete action cannot override an active immutable-retention requirement. Protection and deletion policies must therefore be designed together.

#### Assign data-plane roles

I assigned these built-in roles to my lab user at the storage-account scope:

| Role | Purpose in the lab |
| --- | --- |
| Storage Blob Data Contributor | Read, write, and delete Blob data and create the user delegation access needed for the Blob workflow |
| Storage File Data Privileged Contributor | Perform privileged Azure Files data operations for the file-share workflow |

Azure management permissions and Azure Storage data permissions are different. Being able to view or configure a storage account does not automatically mean an identity can read every blob or file through Microsoft Entra authorization. Data-plane roles should be assigned explicitly and at the narrowest practical scope.

#### Upload and test a block blob

I uploaded the lab architecture image as a block blob with these settings:

| Setting | Value |
| --- | --- |
| Container | `data` |
| Virtual directory | `securitytest` |
| Blob type | Block blob |
| Block size | 4 MiB |
| Access tier | Hot |
| Encryption scope | Default container scope |

I then opened the Blob URL in a private browser window without supplying credentials. Azure returned `PublicAccessNotPermitted`, which was the expected result.

![Anonymous access to the private blob is denied](../images/lab-07/private-blob-access-denied.png)

This was an important negative test. A successful security configuration should be verified by proving that an unauthorized path fails, not only by proving that an administrator can access the data.

#### Delegate time-limited read access with a SAS

I generated a Blob SAS with:

| Setting | Value |
| --- | --- |
| Signing method | User delegation key |
| Permission | Read only |
| Protocol | HTTPS |
| Validity | Limited start and expiry window |

![Generating a read-only user delegation SAS](../images/lab-07/user-delegation-sas.png)

The SAS URL successfully displayed the object in a private browser window. The test showed that the blob remained private by default while a holder of the signed URL received only the delegated permission for the configured time window.

A user delegation SAS is signed with a key obtained through Microsoft Entra credentials rather than directly with a storage account key. This is preferred when SAS access is required because the permission to generate the delegation key can be controlled through Azure RBAC.

A SAS URL is still a credential. Anyone who obtains a valid token can use the permissions encoded in it, so tokens should not be placed in source control, chat logs, screenshots, or application telemetry.

### Task 3: Create and secure Azure Files

#### Create the file share

I created the classic Azure file share `share1` and kept the **Transaction optimized** access tier. Backup was disabled only to simplify the temporary lab environment.

![Creating the transaction-optimized Azure file share](../images/lab-07/create-azure-file-share.png)

Azure Files provides fully managed shared storage that applications and users can access with standard file-sharing protocols. Unlike Blob Storage's object model, a file share exposes familiar directories and files. This makes Azure Files useful for lift-and-shift applications, team shares, and hybrid file-server scenarios.

For a production file share, an administrator would evaluate identity-based SMB authentication, Azure Backup, soft delete, snapshots, Azure File Sync, protocol requirements, and whether clients can reach TCP port `445`.

#### Manage the share with Storage Browser

In the Azure portal's Storage Browser, I selected `share1`, confirmed that directories could be created, and uploaded a file. When the portal needed a different authentication context, the storage browser could be switched to the Microsoft Entra user account.

Storage Browser is convenient for an administrator, but production applications should use an appropriate supported protocol, SDK, REST API, or automation tool rather than depend on interactive portal uploads.

#### Add a Storage service endpoint

I created `vnet1` and enabled the `Microsoft.Storage` service endpoint on its `default` subnet.

![Enabling the Microsoft.Storage service endpoint](../images/lab-07/storage-service-endpoint.png)

I then added `vnet1/default` to the storage account's allowed virtual networks.

![Allowing the selected virtual network on the storage firewall](../images/lab-07/allow-selected-vnet.png)

Finally, I removed the temporary client-IP firewall rule. The account's public endpoint was now restricted to the approved subnet. When I refreshed Storage Browser from my workstation outside that subnet, Azure returned HTTP `403` and reported that the operation was not authorized.

The failure confirmed that the network restriction was working. My identity still had RBAC permissions, but the request did not come from an allowed network path. Authorization cannot bypass a storage firewall denial.

## Service endpoint versus private endpoint

This lab used a virtual network service endpoint. For the AZ-104 exam, it is important not to confuse that design with Azure Private Link.

| Feature | Service endpoint used in this lab | Private endpoint |
| --- | --- | --- |
| Storage endpoint address | Storage service's public endpoint | Private IP address in a VNet subnet |
| DNS behavior | Normally continues resolving the public service name to a public address | Requires private-endpoint DNS resolution to the private IP |
| Network rule | Allow the source VNet and subnet on the storage firewall | Approve/use the private endpoint and optionally disable public access |
| Main identity for network filtering | Selected subnet | Specific private network interface and private IP |
| Typical fit | Simple subnet-to-PaaS restriction | Private IP connectivity, on-premises private access, and stronger endpoint isolation |

A service endpoint does not place the storage account inside the VNet and does not assign the account a private IP address. It lets the storage firewall recognize traffic from the selected subnet. A private endpoint creates a network interface with a private IP for a specific storage service subresource, such as Blob or File.

## Defense-in-depth model demonstrated

| Security layer | What I configured | What it protected against |
| --- | --- | --- |
| Network access | Selected IP temporarily, then selected VNet only | Requests from unapproved network locations |
| Authentication | Microsoft Entra identity and a user delegation key | Unknown callers |
| Authorization | Blob and File data-plane RBAC roles | Excessive data operations |
| Anonymous access | Private Blob container | Unauthenticated public reads |
| Delegation | Read-only, time-limited SAS | Permanent or overprivileged sharing |
| Data protection | Soft delete and 180-day immutability | Accidental deletion and prohibited record changes |
| Resiliency | Geo-redundant replication with secondary read capability | Loss of availability in the primary region |
| Cost management | Move-to-cool lifecycle rule | Keeping inactive objects in a higher-cost tier |

## Key takeaways

- A general-purpose v2 storage account can provide Blob, File, Queue, and Table services under one globally unique namespace.
- Redundancy, networking, encryption, and some protection settings are configured at the storage-account level.
- GRS replicates data to a paired secondary region. Read-access geo-redundant capability also exposes supported data through a read-only secondary endpoint.
- Blob lifecycle rules automate tier transitions or deletion based on conditions such as age, creation time, modification time, prefixes, or tags.
- Immutable storage provides WORM protection and is different from soft delete and lifecycle management.
- A private Blob container rejects anonymous requests even when its endpoint can be reached.
- Azure RBAC data roles control Blob and File operations separately from management-plane access.
- A user delegation SAS provides narrowly scoped, time-limited access without directly signing the SAS with an account key.
- Azure Files provides managed hierarchical file shares, while Blob Storage provides object storage.
- Storage firewall rules and identity authorization are both evaluated. Passing one layer does not bypass the other.
- A service endpoint identifies an allowed subnet to the storage service; it does not give the storage account a private IP.
- Negative tests such as an anonymous-access failure or firewall `403` are useful evidence that security controls are active.

## AZ-104 exam notes

- Storage account names must be globally unique, use lowercase letters and numbers, and contain 3–24 characters.
- Know the main redundancy options: **LRS**, **ZRS**, **GRS**, **RA-GRS**, **GZRS**, and **RA-GZRS**. Choose based on failure scope, read requirements, regional support, and cost.
- Geo-replication to the secondary region is asynchronous, so a regional failover can involve a recovery-point gap.
- Azure Files does not provide read access to the geo-redundant secondary endpoint, even when other services in the account support RA-GRS or RA-GZRS.
- The Blob hierarchy is **storage account → container → blob**. Virtual directories are part of the blob name; Blob Storage does not create a traditional file-system directory for them.
- The Azure Files hierarchy is **storage account → file share → directory → file**.
- **Storage Blob Data Contributor** grants Blob data access. A generic management-plane Contributor role is not a substitute for an appropriate data-plane role.
- The least-privileged built-in role focused on obtaining a user delegation key is **Storage Blob Delegator**. The action must be assigned at storage-account, resource-group, or subscription scope because the key is requested at the account level.
- A SAS should restrict the resource, permissions, start and expiry time, protocol, and IP range whenever the scenario permits.
- A SAS is a bearer credential. Possession of the token is enough to exercise its allowed operations until it expires or is otherwise invalidated.
- Disabling Shared Key authorization reduces dependence on account keys. Prefer Microsoft Entra authorization and managed identities when the workload supports them.
- Anonymous Blob access, storage firewall rules, and **Allow storage account key access** are separate settings.
- A time-based immutability policy protects data for a defined interval; a legal hold protects data until the hold is explicitly cleared.
- Storage service endpoints work with storage firewall virtual-network rules. Private endpoints use Azure Private Link and require correct private DNS planning.
- Network rules apply to the storage account's public endpoint. Clients must still authenticate and be authorized after they pass the firewall.

## Real-world administrator perspective

An experienced Azure administrator would begin with the data requirements rather than with portal defaults:

1. What data service does the application need: Blob objects, SMB/NFS files, queues, or key-value tables?
2. What failures must the design survive: disk, zone, or entire-region loss?
3. Who or what needs data access, and can managed identities be used?
4. Should the service be reachable through selected public networks, service endpoints, or private endpoints?
5. Are retention, legal hold, versioning, backup, or recovery controls required?
6. How often is the data accessed, and which tier provides the right cost profile?
7. What logs, alerts, and evidence are required for operations and compliance?

For a production deployment, the administrator would normally:

- Prefer Microsoft Entra authentication and managed identities over embedded account keys.
- Disable Shared Key authorization when application compatibility allows it.
- Store no SAS token in source control and issue short-lived, least-privilege tokens only when delegation is necessary.
- Use a private endpoint when the workload requires private addressing from Azure or an on-premises network connected by VPN or ExpressRoute.
- Configure private DNS carefully for Blob and File private endpoints.
- Apply RBAC to groups or managed identities at the narrowest practical scope.
- Select redundancy from business recovery objectives instead of automatically choosing the most expensive option.
- Validate lifecycle thresholds against access patterns, retrieval charges, and minimum-retention charges.
- Enable Azure Backup, soft delete, snapshots, or versioning according to the required recovery model.
- Review and lock immutable policies only after the retention design has been approved.
- Enable diagnostic settings, metrics, alerts, Defender for Storage where required, and activity-log monitoring.
- Define storage accounts, containers, file shares, network rules, and lifecycle policies in Bicep or Terraform and deploy them through a reviewed pipeline.

When storage access fails, a practical troubleshooting order is:

1. Confirm the account, service endpoint, container or share, and object path.
2. Check public network access, firewall IP rules, allowed subnets, private endpoints, and DNS.
3. Confirm the authentication method: Microsoft Entra, SAS, account key, or anonymous.
4. Review RBAC role, scope, deny assignments, and role-propagation time.
5. Inspect SAS permissions, service/resource type, start time, expiry time, HTTPS requirement, and optional IP restriction.
6. Check the container's anonymous-access setting and the account's Blob public-access setting.
7. Review immutable policies, leases, soft delete, and versioning if writes or deletes fail.
8. Use Azure Monitor and Storage resource logs to find the request status and authentication details.

## Cleanup

To avoid unnecessary charges, delete the lab resource group after completing the exercises:

```powershell
Remove-AzResourceGroup -Name az104-rg7
```

or:

```bash
az group delete --name az104-rg7
```

Deleting `az104-rg7` removes the storage account, Blob container, Azure file share, virtual network, and related lab resources in the group.

## Microsoft Learn resources

- [Official AZ-104 Lab 07: Manage Azure Storage](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_07-Manage_Azure_Storage.html)
- [Storage account overview](https://learn.microsoft.com/azure/storage/common/storage-account-overview)
- [Azure Storage redundancy](https://learn.microsoft.com/azure/storage/common/storage-redundancy)
- [Azure Storage firewall rules](https://learn.microsoft.com/azure/storage/common/storage-network-security)
- [Azure Blob Storage lifecycle management](https://learn.microsoft.com/azure/storage/blobs/lifecycle-management-overview)
- [Immutable storage for Blob data](https://learn.microsoft.com/azure/storage/blobs/immutable-storage-overview)
- [Authorize Blob access with Microsoft Entra ID](https://learn.microsoft.com/azure/storage/blobs/authorize-access-azure-active-directory)
- [Create a user delegation SAS](https://learn.microsoft.com/azure/storage/blobs/storage-blob-user-delegation-sas-create-cli)
- [Introduction to Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-introduction)
- [Plan for an Azure Files deployment](https://learn.microsoft.com/azure/storage/files/storage-files-planning)
