# Azure VM backup and recovery for Larkspur Parcel Services

Larkspur Parcel Services, its dispatch workload, and the incident below are fictional. The Azure lab models the proposed solution.

## Decision

Approve a one-VM Azure Backup pilot for Larkspur’s internal Dispatch Desk application. Give the IT team a repeatable way to recover the application and its data before extending the policy to other workloads.

## Business need

Larkspur is a regional parcel carrier. Its dispatchers use Dispatch Desk to build daily route sheets and track delivery exceptions. The application stores route assignments and exception notes on the OS disk of a single Windows Server VM in Azure.

In the scenario, a Windows update leaves the VM unable to boot before the morning dispatch shift. IT rebuilds the server and network from the ARM template. Dispatchers spend the first half of the shift reconstructing route assignments from emailed manifests and calling drivers to recover exception notes. Trucks leave late, and customer service has incomplete delivery updates until the team catches up.

The dispatch manager proposes recovering to a point **no more than 24 hours before the incident (RPO)** and returning Dispatch Desk to service **within 4 hours of declaring the incident (RTO)**. During the outage, dispatchers can use a manual register and reconcile their changes once the application returns. The pilot must measure both targets in a restore drill.

## Options considered

| Option | Trade-off |
| --- | --- |
| Rebuild from ARM and recover data manually | Uses the existing template and avoids recurring backup charges. Recovery depends on finding usable data elsewhere and reconstructing server state. |
| Azure Backup with a Recovery Services vault | Gives operators scheduled VM recovery points, short-term snapshots, a managed retention policy, and an opportunity to recover deleted backup data within the soft-delete window. Adds backup charges and ongoing operational checks. |
| Regional disaster recovery | Suitable when a regional outage must be covered by a defined recovery commitment. Requires a separate design decision, secondary-region recovery planning, and additional testing and cost. |

The pilot selects Azure Backup. The daily Standard policy is a starting point for the 24-hour data-loss target. A delayed or missed backup can leave the latest usable recovery point older than 24 hours, so IT needs to monitor job failures and recovery-point age. The vault uses geo-redundant storage (GRS) for durability. Cross Region Restore is disabled, so the pilot tests recovery in Central US. [Microsoft Learn on GRS and Cross Region Restore](https://learn.microsoft.com/en-us/azure/backup/backup-create-rs-vault)

## Cost and ownership

Budget for the protected instance, vault storage with GRS, Instant Restore snapshots, and temporary compute and disks used in a recovery exercise. Estimate the recurring cost using the VM's protected data size, daily change rate, retention, and local Azure rates. The lab provides no measured monthly spend or savings. Compare the pilot cost and time spent operating it with the downtime and manual rework a successful restore could avoid.

Larkspur’s IT team owns enrollment, backup-job monitoring, alerts, and the restore runbook. The dispatch manager owns the recovery targets and accepts the restored service after checking route sheets and delivery exception records. Evaluate the pilot cost against dispatcher rework, delayed departures, and the time IT spends rebuilding the application.

## Pilot acceptance criteria

| Check | Evidence required |
| --- | --- |
| Protection is active | The vault lists the VM as a protected item with the intended policy. |
| Recovery points are usable | Record a successful initial backup and a successful scheduled backup. Confirm the latest usable recovery point and verify policy schedule, 2-day snapshot retention, 30-day daily retention, and 14-day soft delete. |
| Recovery meets Dispatch Desk targets | Restore to an isolated test environment. Verify that the VM boots, dispatchers can open a route sheet, and delivery exception records are available. Record the age of the recovered data and the time from incident declaration to dispatch manager sign-off. Compare the results with the proposed 24-hour RPO and 4-hour RTO. |
| Operations can repeat the process | Record the restore steps, configure backup-job alert routing, and assign an owner for missed jobs and periodic restore drills. |

The repository currently documents the infrastructure and vault deployment and the policy selection screen. Expanding the pilot depends on passing these checks.
