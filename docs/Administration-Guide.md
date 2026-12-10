# Hyper-V VM CPU Aggregation — administration guide

**MicroMagic | Source version 2.1.0.2 | Community preview**

## Why this management pack exists

Ever tried to work out how busy a Hyper-V VM really is from a chart full of individual vCPU counters? It gets messy surprisingly quickly, especially when a VM moves between hosts.

The idea behind this pack is simple: give each VM a useful set of CPU metrics, without losing sight of what is happening on the host. A persistent VM identity based on its GUID is designed to keep that history together across live migrations.

## Design and features

- **See the bigger picture.** Collect average guest, hypervisor and total CPU run time, the busiest vCPU and the summed total, alongside scheduling and host metrics.
- **Keep discovery moving.** If `Get-VM` fails during bulk enumeration, the pack falls back to Hyper-V WMI and individual GUID lookups so one problematic VM need not hold up the rest.
- **Understand the numbers.** PowerShell combines native Hyper-V counters into meaningful VM-level and host-level measurements. A summed CPU reading can exceed 100% on a multi-vCPU VM. Dispatch-weighted values and the running vCPU-to-logical-processor ratio tell different stories; the ratio is not CPU utilisation.

Some counters depend on the host OS. If a counter is unavailable, you may see no samples rather than a zero.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 13 | 10 |
| Unit monitors | 13 | 0 |
| Discoveries | 1 | 1 |


## Getting started

Start by importing the required Hyper-V Library and Discovery MPs, then check that SCOM has discovered the Hyper-V role. The agent needs access to Hyper-V PowerShell, WMI and the local performance counters.

Once discovery and collection have had a chance to run, take a look at the classic performance views. You should be able to explore both VM and host metrics.

**Get to know your workload before switching on alerts.** All 13 threshold monitors are disabled by default on purpose. Enable the ones that make sense for you, and adjust their thresholds and consecutive sample counts. Wake time, scheduler queue and vCPU ratio collection rules are also opt-in.

## Dependencies

Versions referenced in the source manifest; not a tested compatibility matrix.

| Alias | Management pack ID | Referenced version |
| --- | --- | --- |
| System | `System.Library` | 7.5.8501.0 |
| SC | `Microsoft.SystemCenter.Library` | 7.0.8427.0 |
| DW | `Microsoft.SystemCenter.DataWarehouse.Library` | 7.0.8427.0 |
| Perf | `System.Performance.Library` | 7.0.8427.0 |
| Windows | `Microsoft.Windows.Library` | 7.5.8501.0 |
| HVLib | `Microsoft.Windows.HyperV.Library` | 11.0.1.0 |
| HVDiscovery | `Microsoft.Windows.HyperV.Discovery` | 11.0.1.0 |
| Health | `System.Health.Library` | 7.0.8427.0 |

## Workflow inventory

IDs below omit common prefix `HyperV.MPE.VMCPU.Aggregation.`. Enabled values reflect workflow definitions, not effective configuration after overrides.

### Rules (13)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| Collect VM CPU - Average % Guest Run Time | `AverageGuest.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Average % Hypervisor Run Time | `AverageHypervisor.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Average % Total Run Time | `AverageTotal.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Maximum vCPU % Total Run Time | `MaximumTotal.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Summed % Total Run Time | `SummedTotal.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Average CPU Wait Time Per Dispatch | `VM.AverageWait.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Maximum vCPU Wait Time Per Dispatch | `VM.MaximumWait.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Logical Processor Dispatches/sec (VM Total) | `VM.DispatchRate.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Average CPU Contention Time Per Dispatch | `VM.Contention.Rule` | `PersistentVirtualMachine` | Yes | IntervalSeconds=300 |
| Collect VM CPU - Average CPU Wake Up Time Per Dispatch | `VM.Wake.Rule` | `PersistentVirtualMachine` | No | IntervalSeconds=300 |
| Collect Host CPU - Host Logical Processor % Total Run Time (Average) | `Host.AverageRunTime.Rule` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | Yes | IntervalSeconds=300 |
| Collect Host CPU - Scheduler Local Run List Size (Max LP) | `Host.SchedulerQueue.Rule` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | No | IntervalSeconds=300 |
| Collect Host CPU - Running vCPU-to-Logical-Processor Ratio | `Host.vCPURatio.Rule` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | No | IntervalSeconds=300 |

### Unit monitors (13)

| Display name | ID suffix | Target | Enabled | Key defaults | Alert generation |
| --- | --- | --- | --- | --- | --- |
| Monitor - Average % Guest Run Time | `Monitor.AverageGuest` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=80; CriticalThreshold=95; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Average % Hypervisor Run Time | `Monitor.AverageHypervisor` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=10; CriticalThreshold=25; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Average % Total Run Time | `Monitor.AverageTotal` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=80; CriticalThreshold=95; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Maximum vCPU % Total Run Time | `Monitor.MaximumTotal` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=85; CriticalThreshold=95; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Summed % Total Run Time | `Monitor.SummedTotal` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=320; CriticalThreshold=380; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Average CPU Wait Time Per Dispatch | `Monitor.VM.AverageWait` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=100000; CriticalThreshold=500000; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Maximum vCPU Wait Time Per Dispatch | `Monitor.VM.MaximumWait` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=250000; CriticalThreshold=1000000; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Logical Processor Dispatches/sec (VM Total) | `Monitor.VM.DispatchRate` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=100000; CriticalThreshold=250000; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Average CPU Contention Time Per Dispatch | `Monitor.VM.Contention` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=100000; CriticalThreshold=500000; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Average CPU Wake Up Time Per Dispatch | `Monitor.VM.Wake` | `PersistentVirtualMachine` | No | IntervalSeconds=300; WarningThreshold=100000; CriticalThreshold=500000; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Host Logical Processor % Total Run Time (Average) | `Monitor.Host.AverageRunTime` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | No | IntervalSeconds=300; WarningThreshold=80; CriticalThreshold=95; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Scheduler Local Run List Size (Max LP) | `Monitor.Host.SchedulerQueue` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | No | IntervalSeconds=300; WarningThreshold=2; CriticalThreshold=5; ConsecutiveSamples=2 | Configured; requires enabled monitor |
| Monitor - Running vCPU-to-Logical-Processor Ratio | `Monitor.Host.vCPURatio` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | No | IntervalSeconds=300; WarningThreshold=4; CriticalThreshold=8; ConsecutiveSamples=2 | Configured; requires enabled monitor |

### Discoveries (1)

| Display name | ID suffix | Target | Enabled | Key defaults |
| --- | --- | --- | --- | --- |
| Discover persistent Hyper-V VM CPU objects and current owner | `PersistentVirtualMachine.Discovery` | `HVDiscovery!Microsoft.Windows.HyperV.Discovery.ServerRole` | Yes | IntervalSeconds=300 |

### Tasks and views

| Display name | ID suffix | Type |
| --- | --- | --- |
| Average % Guest Run Time | `AverageGuest.View` | View |
| Average % Hypervisor Run Time | `AverageHypervisor.View` | View |
| Average % Total Run Time | `AverageTotal.View` | View |
| Maximum vCPU % Total Run Time | `MaximumTotal.View` | View |
| Summed % Total Run Time | `SummedTotal.View` | View |
| VM CPU Dashboard | `Dashboard.View` | View |
| Average CPU Wait Time Per Dispatch | `VM.AverageWait.View` | View |
| Maximum vCPU Wait Time Per Dispatch | `VM.MaximumWait.View` | View |
| Logical Processor Dispatches/sec (VM Total) | `VM.DispatchRate.View` | View |
| Average CPU Contention Time Per Dispatch | `VM.Contention.View` | View |
| Average CPU Wake Up Time Per Dispatch | `VM.Wake.View` | View |
| Host Logical Processor % Total Run Time (Average) | `Host.AverageRunTime.View` | View |
| Scheduler Local Run List Size (Max LP) | `Host.SchedulerQueue.View` | View |
| Running vCPU-to-Logical-Processor Ratio | `Host.vCPURatio.View` | View |

## Overrideable parameters

Custom parameter declarations and literal workflow defaults. Target-derived values require effective configuration review. Standard Enabled and alert settings may also be available.

| Workflow ID suffix | Custom parameters / defaults |
| --- | --- |
| `AverageGuest.Rule` | `IntervalSeconds`=`300` |
| `AverageHypervisor.Rule` | `IntervalSeconds`=`300` |
| `AverageTotal.Rule` | `IntervalSeconds`=`300` |
| `MaximumTotal.Rule` | `IntervalSeconds`=`300` |
| `SummedTotal.Rule` | `IntervalSeconds`=`300` |
| `VM.AverageWait.Rule` | `IntervalSeconds`=`300` |
| `VM.MaximumWait.Rule` | `IntervalSeconds`=`300` |
| `VM.DispatchRate.Rule` | `IntervalSeconds`=`300` |
| `VM.Contention.Rule` | `IntervalSeconds`=`300` |
| `VM.Wake.Rule` | `IntervalSeconds`=`300` |
| `Host.AverageRunTime.Rule` | `IntervalSeconds`=`300` |
| `Host.SchedulerQueue.Rule` | `IntervalSeconds`=`300` |
| `Host.vCPURatio.Rule` | `IntervalSeconds`=`300` |
| `Monitor.AverageGuest` | `IntervalSeconds`=`300`; `WarningThreshold`=`80`; `CriticalThreshold`=`95`; `ConsecutiveSamples`=`2` |
| `Monitor.AverageHypervisor` | `IntervalSeconds`=`300`; `WarningThreshold`=`10`; `CriticalThreshold`=`25`; `ConsecutiveSamples`=`2` |
| `Monitor.AverageTotal` | `IntervalSeconds`=`300`; `WarningThreshold`=`80`; `CriticalThreshold`=`95`; `ConsecutiveSamples`=`2` |
| `Monitor.MaximumTotal` | `IntervalSeconds`=`300`; `WarningThreshold`=`85`; `CriticalThreshold`=`95`; `ConsecutiveSamples`=`2` |
| `Monitor.SummedTotal` | `IntervalSeconds`=`300`; `WarningThreshold`=`320`; `CriticalThreshold`=`380`; `ConsecutiveSamples`=`2` |
| `Monitor.VM.AverageWait` | `IntervalSeconds`=`300`; `WarningThreshold`=`100000`; `CriticalThreshold`=`500000`; `ConsecutiveSamples`=`2` |
| `Monitor.VM.MaximumWait` | `IntervalSeconds`=`300`; `WarningThreshold`=`250000`; `CriticalThreshold`=`1000000`; `ConsecutiveSamples`=`2` |
| `Monitor.VM.DispatchRate` | `IntervalSeconds`=`300`; `WarningThreshold`=`100000`; `CriticalThreshold`=`250000`; `ConsecutiveSamples`=`2` |
| `Monitor.VM.Contention` | `IntervalSeconds`=`300`; `WarningThreshold`=`100000`; `CriticalThreshold`=`500000`; `ConsecutiveSamples`=`2` |
| `Monitor.VM.Wake` | `IntervalSeconds`=`300`; `WarningThreshold`=`100000`; `CriticalThreshold`=`500000`; `ConsecutiveSamples`=`2` |
| `Monitor.Host.AverageRunTime` | `IntervalSeconds`=`300`; `WarningThreshold`=`80`; `CriticalThreshold`=`95`; `ConsecutiveSamples`=`2` |
| `Monitor.Host.SchedulerQueue` | `IntervalSeconds`=`300`; `WarningThreshold`=`2`; `CriticalThreshold`=`5`; `ConsecutiveSamples`=`2` |
| `Monitor.Host.vCPURatio` | `IntervalSeconds`=`300`; `WarningThreshold`=`4`; `CriticalThreshold`=`8`; `ConsecutiveSamples`=`2` |
| `PersistentVirtualMachine.Discovery` | No custom parameters identified; standard SCOM overrides may apply. |

## PerfMon vs PowerShell

SCOM output series are not necessarily native PerfMon paths. VM means, maxima, sums, dispatch-weighted metrics, host logical-processor aggregation and vCPU ratios are calculated from underlying counters or inventory. Compare counter availability and units in local PerfMon before tuning thresholds.

## Upgrades and removal

For a compatible sealed upgrade, check dependencies and import the newer sealed MP directly over the installed version. Keep separate unsealed override MPs installed: there is no need to export or reimport them. Compatible releases preserve the MP and workflow IDs and sealing key. Verify effective overrides afterwards. Routine configuration backups are good practice, not an upgrade prerequisite. Bear in mind that removing an MP can remove discovered objects and interrupt monitoring history. If you're moving from an unsealed version to a sealed one, plan that as a separate migration rather than a routine upgrade.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.

## A few things to bear in mind

Not every counter is available on every Hyper-V host. The supplied thresholds are a starting point, not a one-size-fits-all capacity recommendation. Check counter availability, discovery and performance continuity during live migration before relying on them. Keep the native Hyper-V monitoring you still need.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.
