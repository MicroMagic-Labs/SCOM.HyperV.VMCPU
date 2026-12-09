# Hyper-V VM CPU Aggregation — administration guide

**MicroMagic | Source version 2.1.0.2 | Pre-release**

## Why this management pack exists

Per-vCPU counters create multiple performance series per VM and complicate capacity analysis. This pack aggregates them at VM level and uses a persistent GUID-keyed VM class to help maintain monitoring identity across live migration.

## Design and features

Discovery uses Get-VM and falls back to Hyper-V WMI plus individual GUID lookups if bulk enumeration fails. Collection is based on native Hyper-V performance counters and PowerShell aggregation. Unsupported counters may produce no samples; missing data must not be read as zero. The summed total can exceed 100% and must be interpreted against vCPU count. Dispatch-weighted metrics and the running vCPU-to-logical-processor ratio describe different aspects of CPU scheduling; the ratio is not utilisation.

## Default monitoring configuration

| Workflow type | Total | Enabled in source |
| --- | --- | --- |
| Rules | 13 | 10 |
| Unit monitors | 13 | 0 |
| Discoveries | 1 | 1 |


## Installation and configuration

Import the prerequisite Hyper-V Library and Discovery MPs; confirm the Hyper-V role is discovered and the agent can access Hyper-V PowerShell, WMI and local counters. Allow discovery and collection to run. Open the classic performance views and verify VM and host series. All 13 threshold monitors are disabled initially: baseline the workload, then enable only selected monitors and tune thresholds and sample count. Three collection rules (wake time, scheduler queue and vCPU ratio) are opt-in.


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

Keep MP and workflow IDs and the sealing key stable across compatible releases. Back up overrides, confirm dependencies, and validate clean import and in-place upgrade. Removing the MP can remove discovered objects and interrupt monitoring history. Plan a separate migration when moving from unsealed to sealed.

See the [release checklist](RELEASE-CHECKLIST.md) for outstanding validation. No sealed binary or verified compatibility matrix has been published.
