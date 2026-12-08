# Azure architecture

## Deployed topology and intended backup flow

The portal inventory confirms the workload resources in `az104-rg-region1` in Central US. The NIC, subnet, NSG, public IP, and disk relationships below follow the reconstructed [ARM template](../template.json) and [parameters](../parameters.json). The vault was deployed through the Azure portal in the same resource group and region.

Solid lines show resource associations. Dashed arrows show intended backup behavior after VM enrollment and a successful job.

![Azure network and VM backup architecture](azure-network-architecture.svg)

[Download the editable diagrams.net file](azure-network-architecture.drawio) or [download the SVG](azure-network-architecture.svg). The diagrams.net file embeds the Azure assets so you can move resources, edit labels, and reroute connectors after opening it.

Icons and product mark from Microsoft. [Azure Architecture Center icon pack](https://learn.microsoft.com/en-us/azure/architecture/icons/) · [Azure product mark](https://azure.microsoft.com/en-us/blog/a-fluent-new-look-for-the-azure-icon/)

## How the components fit together

| Area | Configuration and role |
| --- | --- |
| Network | The NIC's IP configuration references `subnet0` and the public IP. The reconstructed template associates the NSG with the subnet and allows inbound TCP 3389 from any source for lab administration. |
| Compute | The Windows Server 2022 Datacenter VM is the pilot workload. The template attaches one NIC and provisions a Premium LRS managed OS disk from the image. |
| Backup policy | The portal shows Standard `DefaultPolicy` scheduled daily at 12:30 p.m. UTC, 2 days of Instant Restore snapshots, and 30 days of daily vault recovery points. |
| Recovery Services vault | Vaulted backups use GRS. The 14-day soft-delete window applies to deleted backup data and is separate from normal recovery-point retention. Cross Region Restore is disabled. |
| Snapshot tier | Azure Backup manages the operational snapshots for fast recovery. The tier is shown separately from the workload resource group and the vault. |
| Restore | After a successful backup, an operator selects a recovery point and restores a VM or disks using Azure Backup. The first drill should use an isolated test environment and record elapsed recovery time and service checks. |

The paired-region node represents Azure-managed storage replication. The documented design has a single workload VM in Central US and no secondary workload deployment. See the [implementation evidence](../screenshots.md) and [Microsoft's Azure VM restore documentation](https://learn.microsoft.com/en-us/azure/backup/about-azure-vm-restore).
