# Lab 10: Implement Data Protection

[← Back to the lab index](../README.md)

## Project overview

In this lab, I protected an Azure virtual machine with two different services:

- **Azure Backup** for recovering data or the VM after accidental deletion, corruption, or another data-loss event.
- **Azure Site Recovery** for replicating the VM to another Azure region and preparing for a regional outage.

I also configured backup monitoring so that the Recovery Services vault could send diagnostic data to a storage account.

The main lesson was that backup and disaster recovery are related, but they solve different problems. A backup gives me recovery points from the past. Site Recovery gives me a replicated copy of the workload that can be failed over to another location.

## Architecture

![Lab 10 data protection architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab10-architecture.png)

The lab used one region for the virtual machine and its backups, plus another region for disaster recovery. I used West US 2 for the primary resources because Azure regions and available features can vary by subscription.

## Lab environment

| Resource | Purpose |
| --- | --- |
| `az104-rg-region1` | Resource group for the primary VM and backup resources |
| `az104-10-vm0` | Virtual machine protected during the lab |
| `az104-rsv-region1` | Recovery Services vault used for Azure Backup |
| `az104-backup` | Standard VM backup policy |
| Storage account | Archive destination for backup and Site Recovery diagnostic data |
| `az104-rsv-region2` | Recovery Services vault used for Site Recovery in a second region |

## What I completed

### 1. Deployed the test virtual machine

I started by using an ARM template and parameter file to deploy the lab infrastructure. This created the virtual machine and virtual network that I needed for the backup and replication tasks.

Using a template made the deployment repeatable. In a real environment, this would also make it easier to review the configuration and rebuild the same infrastructure when needed.

### 2. Created a Recovery Services vault

Next, I created `az104-rsv-region1` in the same region as the virtual machine.

The Recovery Services vault is the central place where I managed:

- Protected virtual machines
- Backup policies
- Recovery points
- Backup jobs and alerts
- Site Recovery items

I kept **geo-redundant storage (GRS)** enabled for the vault. GRS copies backup data to a secondary Azure region, which provides more protection than keeping every copy in one location.

I also reviewed the vault's soft-delete settings. Soft delete provides a recovery window if backup data is deleted accidentally or maliciously.

### 3. Configured VM backup

I created a Standard backup policy named `az104-backup` with the following settings:

| Setting | Value |
| --- | --- |
| Frequency | Daily |
| Backup time | 12:00 AM Pacific time |
| Instant recovery snapshots | 2 days |
| Daily recovery-point retention | 30 days |

![Creating the az104-backup policy](../images/lab-10/backup-policy.png)

I then added `az104-10-vm0` to the policy and enabled backup. The final configuration showed the VM assigned to the new policy.

![The VM assigned to the completed backup configuration](../images/lab-10/vm-backup-configuration.png)

After protection was enabled, I started an on-demand backup and reviewed its job details. This was useful because enabling a policy does not mean I should assume that the first backup worked. An administrator should check the backup pre-check, job status, and available recovery points.

### 4. Configured backup monitoring

I created a storage account and added a diagnostic setting named `Logs and Metrics to storage`.

The vault was configured to archive several categories, including:

- Azure Backup reporting data
- Azure Backup job data
- Azure Backup alert data
- Azure Site Recovery jobs
- Azure Site Recovery events

![Archiving backup and Site Recovery diagnostics to a storage account](../images/lab-10/diagnostic-settings.png)

Sending diagnostic data outside the vault makes it available for longer-term storage and analysis. In a production environment, I could also send this data to Log Analytics and create alerts for failed backups, unhealthy replication, or other important events.

### 5. Enabled cross-region VM replication

For disaster recovery, I created the second Recovery Services vault, `az104-rsv-region2`, in another Azure region.

From the VM's **Disaster recovery** page, I reviewed the target resources, created the required automation account, and started replication. The VM then appeared under **Replicated items** with a healthy replication status while the initial synchronization began.

![The VM listed as a healthy replicated item](../images/lab-10/site-recovery-replication.png)

Replication is only the start of a disaster recovery plan. Before relying on it, I would also run a test failover, confirm that the VM starts correctly in the target region, check networking and DNS, and document how to fail back after the primary region is available again.

## Azure Backup vs. Azure Site Recovery

| Azure Backup | Azure Site Recovery |
| --- | --- |
| Creates recovery points | Continuously replicates a workload |
| Helps recover deleted, damaged, or older data | Helps recover from a larger outage |
| Restore can use a selected point in time | Failover starts the replica in another location |
| Focuses on data recovery and retention | Focuses on workload availability and disaster recovery |

The easiest way for me to remember the difference is:

> **Backup helps me go back in time. Site Recovery helps me run somewhere else.**

For an important production VM, I may need both. Replication does not replace backup because unwanted changes or corrupted data can also be copied to the replica. Backup provides older recovery points that can still be restored.

## What I learned

- A Recovery Services vault organizes VM backups, policies, jobs, recovery points, and replicated items.
- The backup policy controls when backups run and how long recovery points are kept.
- Geo-redundant vault storage provides another copy of backup data in a secondary region.
- Soft delete helps protect backup data from accidental or malicious deletion.
- A successful deployment is not enough; backup jobs and recovery points should be checked.
- Diagnostic settings can send backup and Site Recovery data to storage, Log Analytics, or other destinations.
- Azure Site Recovery prepares a VM for failover to another region.
- A disaster recovery setup should be tested before an actual outage.

## Real-world administrator perspective

In a real environment, I would begin with the business requirements:

1. **Recovery point objective (RPO):** How much recent data can the business afford to lose?
2. **Recovery time objective (RTO):** How quickly must the workload be running again?
3. **Retention:** How long must recovery points be kept?
4. **Failure scope:** Am I protecting against file deletion, VM failure, or a full regional outage?

I would then choose the backup frequency, retention policy, storage redundancy, and Site Recovery design that meet those requirements. I would also configure alerts, limit access to the vault, protect backup operations with strong security controls, and regularly test both restores and failovers.

The most important real-world habit is to test recovery. A green backup job is helpful, but a successful restore proves that the data can actually be used.

## Cleanup

After the lab, I removed the resource groups to avoid unnecessary charges:

```bash
az group delete --name az104-rg-region1
az group delete --name az104-rg-region2
```

A Recovery Services vault cannot be deleted while it still has protected or replicated items. Backup protection and Site Recovery replication must be stopped, and the related vault dependencies must be removed first.

## Resources

- [Official AZ-104 Lab 10: Implement Data Protection](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_10-Implement_Data_Protection.html)
- [Create and configure a Recovery Services vault](https://learn.microsoft.com/azure/backup/backup-create-recovery-services-vault)
- [Back up Azure VMs in a Recovery Services vault](https://learn.microsoft.com/azure/backup/backup-azure-arm-vms-prepare)
- [Soft delete for Azure VM backups](https://learn.microsoft.com/azure/backup/soft-delete-virtual-machines)
- [Set up Azure VM disaster recovery with Azure Site Recovery](https://learn.microsoft.com/azure/site-recovery/azure-to-azure-tutorial-enable-replication)
