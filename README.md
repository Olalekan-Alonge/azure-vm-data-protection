# Larkspur Parcel Services - Azure VM Data Protection

## Overview

Larkspur Parcel Services is a fictional regional carrier whose dispatchers use a Windows application to build route sheets and track delivery exceptions. In the scenario, a failed update makes the VM unbootable before the morning shift. The IT team can rebuild the server from infrastructure code, but dispatchers have to reconstruct route assignments and exception notes by hand.

This Azure lab models a one-VM Azure Backup pilot for Larkspur. The proposed targets are to recover data no more than **24 hours old** and return the dispatch application to service within **4 hours** of declaring an incident. A restore drill would measure both targets.

## Solution architecture

The lab deploys a Windows Server VM and its supporting network in Central US using Azure Resource Manager (ARM). A Recovery Services vault in the same region provides the backup configuration. The design uses a daily Standard policy, geo-redundant vault storage, and soft delete.

![Azure network and VM backup architecture](docs/azure-network-architecture.svg)

[Architecture details and backup settings](docs/architecture.md) · [Editable diagrams.net file](docs/azure-network-architecture.drawio)

## Implementation and validation

The portal evidence confirms the workload and vault deployments and shows the selected policy at the backup configuration screen. VM enrollment, a successful backup, and a restore test remain unverified.

To validate the pilot, enroll the VM, run an initial backup, and check that the next scheduled job produces a usable recovery point. Restore to an isolated environment and verify route sheets and delivery exception records. Measure the age of the recovered data and the time to service validation against the [pilot acceptance criteria](docs/business-case.md#pilot-acceptance-criteria).

The ARM files reconstruct the lab's compute and network deployment. Supply the administrator password securely at deployment time and review the template's public IP and unrestricted inbound RDP rule before reuse.

## Project documents

| Document | What it covers |
| --- | --- |
| [Business case](docs/business-case.md) | Dispatch outage scenario, options, cost drivers, ownership, and recovery targets |
| [Azure architecture](docs/architecture.md) | Resource relationships, backup schedule and retention, and diagram downloads |
| [Implementation evidence](screenshots.md) | Portal captures for workload deployment, vault setup, and policy selection |
| [ARM template](template.json) and [parameters](parameters.json) | Reconstructed compute and networking deployment files |

## Author

Lex
