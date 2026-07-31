# Lab 11: Implement Monitoring

[← Back to the lab index](../README.md)

## Project overview

In this lab, I used Azure Monitor to watch for an important change in my Azure environment: the deletion of a virtual machine.

I created an alert rule, connected it to an action group that could send email notifications, deleted the test VM to trigger the alert, and confirmed that the alert fired. I also created an alert processing rule to suppress notifications during a planned maintenance window.

This lab showed me that monitoring is more than collecting data. A useful monitoring setup also needs clear conditions, the right people to notify, and a way to control unnecessary notifications.

## Architecture

![Lab 11 monitoring architecture](https://github.com/MicrosoftLearning/AZ-104-MicrosoftAzureAdministrator/raw/master/Instructions/media/az104-lab11-architecture.png)

The alert rule monitored activity at the subscription level. When Azure recorded a virtual machine deletion, the rule created an alert and called the action group. The action group handled the notification to the operations contact.

## Lab environment

| Resource or setting | Purpose |
| --- | --- |
| `az104-rg11` | Resource group for the lab resources |
| `az104-vm0` | Test virtual machine used to trigger monitoring events |
| `VM was deleted` | Alert rule that watched for VM deletion activity |
| `Alert the operations team` | Action group used for notifications |
| `AlertOpsTeam` | Short display name for the action group |
| `Planned Maintenance` | Alert processing rule that suppressed notifications during maintenance |

I deployed the resources in West US because region and quota availability can vary by Azure subscription.

## What I completed

### 1. Deployed and onboarded the test VM

I used an ARM template to deploy `az104-vm0` and its supporting network resources in `az104-rg11`.

I then opened Azure Monitor and enabled monitoring for the VM through VM Insights. VM Insights provides built-in views for reviewing the health and performance of virtual machines. Enabling it also prepares the VM to send guest operating-system monitoring data to Azure Monitor.

The onboarding process took a few minutes because Azure needed to install and configure the required monitoring components.

### 2. Created an alert rule for VM deletion

I created an alert rule at the subscription scope. This meant the rule could detect the deletion of any virtual machine in the subscription, rather than watching only one VM.

For the condition, I selected the activity-log signal **Delete Virtual Machine (Virtual Machines)**. I left the event level and status filters set to include all values.

![Configuring the Delete Virtual Machine signal](../images/lab-11/vm-deletion-alert-condition.png)

This is an activity-log alert because it watches for a management operation performed on an Azure resource. It is different from a metric alert, which would monitor a measured value such as CPU usage or available memory.

### 3. Configured the operations action group

An alert rule detects the event, but it still needs an **action group** to decide what happens next.

I created an action group named `Alert the operations team` with the display name `AlertOpsTeam`.

![Creating the operations action group](../images/lab-11/operations-action-group.png)

I added an email notification named `VM was deleted`. Azure sent a confirmation that the email address had been added to the action group.

Action groups are reusable. The same operations team could receive notifications from several alert rules without having to recreate the notification settings each time. Action groups can also run automated actions such as webhooks, Azure Functions, Logic Apps, or automation runbooks.

### 4. Triggered and verified the alert

To test the rule, I deleted `az104-vm0`. This created administrative events in the Azure activity log.

Azure Monitor detected the matching events and fired the `VM was deleted` alerts. The Alerts page showed three verbose alerts connected to the deleted VM.

![The fired VM deletion alerts in Azure Monitor](../images/lab-11/triggered-vm-deletion-alerts.png)

I also received the expected email notification from Azure Monitor. This confirmed that the complete path worked:

1. Azure recorded the VM deletion.
2. The alert rule matched the event.
3. Azure Monitor created the alert.
4. The action group sent the notification.

Testing the alert was important. A rule can look correct in the portal while still having the wrong scope, condition, permissions, or notification address.

### 5. Suppressed notifications during planned maintenance

Maintenance work can create expected alerts. Sending every one of those notifications to the operations team would add noise and could hide a real problem.

I created an alert processing rule named `Planned Maintenance`. The rule applied at the subscription scope and suppressed notifications from 10:00 PM until 7:00 AM Pacific time.

![The completed planned-maintenance alert processing rule](../images/lab-11/planned-maintenance-rule.png)

The alert processing rule does not stop Azure Monitor from creating the alert. The fired alert remains available for investigation, but its action groups are not called during the suppression window. This keeps the history while avoiding expected notifications.

## How the alert components work together

| Component | Job in this lab |
| --- | --- |
| Alert rule | Watched the subscription for a VM deletion event |
| Alert | The record Azure Monitor created when the condition was met |
| Action group | Sent the email notification to the operations contact |
| Alert processing rule | Suppressed notifications during planned maintenance |

The easiest way for me to remember the flow is:

> **The rule detects it, the alert records it, and the action group responds to it.**

## What I learned

- Azure Monitor brings together metrics, logs, alerts, and VM monitoring tools.
- VM Insights provides built-in health and performance views for Azure virtual machines.
- Alert scope decides which resources can trigger the rule.
- Activity-log alerts monitor management operations such as creating, changing, or deleting resources.
- Metric alerts monitor numeric measurements such as CPU percentage.
- Action groups decide who is notified or what automation runs after an alert fires.
- One action group can be reused by multiple alert rules.
- Alert processing rules can reduce noise during maintenance without deleting the alert history.
- Alerts should be tested before an organization depends on them.

## Real-world administrator perspective

An experienced Azure administrator would avoid creating alerts for everything. Too many low-value notifications lead to **alert fatigue**, where the operations team starts ignoring them.

For a production environment, I would:

- Alert on events that require a person or an automated process to take action.
- Set the narrowest useful scope and filters.
- Give alert rules names and descriptions that clearly explain the problem.
- Use severity levels so urgent alerts are easy to identify.
- Send notifications to a team mailbox or on-call system instead of one person's address.
- Use automation for safe and repeatable responses.
- Schedule notification suppression for approved maintenance windows.
- Review fired-alert history and remove rules that create noise without helping.
- Test the entire path from the signal to the final notification.

For a VM-deletion alert, I would also investigate **who** deleted the VM, **when** it happened, and whether the action was authorized. The Azure activity log provides the administrative event details needed to begin that investigation.

## Cleanup

After completing the lab, I deleted the resource group to avoid unnecessary charges:

```bash
az group delete --name az104-rg11
```

The VM had already been deleted while testing the alert, but the resource group could still contain its network resources, monitoring components, action group, and alert rules.

## Resources

- [Official AZ-104 Lab 11: Implement Monitoring](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_11-Implement_Monitoring.html)
- [Azure Monitor overview](https://learn.microsoft.com/azure/azure-monitor/fundamentals/overview)
- [Monitor virtual machines with Azure Monitor](https://learn.microsoft.com/azure/azure-monitor/vm/monitor-virtual-machine)
- [Create and manage Azure Monitor action groups](https://learn.microsoft.com/azure/azure-monitor/alerts/action-groups)
- [Azure Monitor alert processing rules](https://learn.microsoft.com/azure/azure-monitor/alerts/alerts-processing-rules)
