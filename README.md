# Azure VM Backup and Recovery Readiness

## Overview

Larkspur Parcel Services is a fictional regional carrier whose dispatchers use a Windows application to build route sheets and track delivery exceptions. In the scenario, a failed update makes the VM unbootable before the morning shift. The IT team can rebuild the server from infrastructure code, but dispatchers have to reconstruct route assignments and exception notes by hand.

This Azure lab models a one-VM Azure Backup pilot for Larkspur. The proposed targets are to recover data no more than **24 hours old** and return the dispatch application to service within **4 hours** of declaring an incident. A restore drill would measure both targets.

The workload was deployed in Central US using Azure Resource Manager (ARM). A Recovery Services vault was created separately through the Azure portal. The vault uses geo-redundant storage (GRS), shows a 14-day soft-delete window, and has Cross Region Restore disabled. The backup setup screen shows a Standard policy scheduled daily at **12:30 p.m. UTC**, with **2 days** of Instant Restore snapshots and **30 days** of daily vault recovery-point retention.

The evidence confirms the VM infrastructure and vault deployments and shows the selected policy before backup activation. **VM enrollment, a successful backup, and a restore test are still unverified.** Recovery time and actual data loss must be measured during a drill.

| Document | What it covers |
| --- | --- |
| [Business case](docs/business-case.md) | Business need, options, cost drivers, and criteria for accepting the pilot |
| [Azure architecture](docs/architecture.md) | Deployed topology, template-defined associations, and intended backup flow |
| [Implementation evidence](screenshots.md) | Portal evidence and what each step establishes |
| [ARM template](template.json) and [parameters](parameters.json) | Reconstructed compute and networking deployment files |

## Implementation

1. Deploy the workload to a resource group with an ARM template. The published files reconstruct the lab configuration. Supply the administrator password securely at deployment time and review the reconstructed template's public IP and unrestricted inbound RDP rule before reuse.
2. Create a Recovery Services vault in the same region. Review storage redundancy and soft-delete settings before enrolling the VM.
3. In the vault, select Azure Virtual Machine backup and review the Standard policy schedule, snapshot retention, and daily recovery-point retention.
4. To finish validation, enroll the VM, run the initial backup, confirm the first scheduled run and its recovery point, and restore to an isolated test environment. Record recovery timing and application checks using the [pilot acceptance criteria](docs/business-case.md#pilot-acceptance-criteria).

## Author

Lex
