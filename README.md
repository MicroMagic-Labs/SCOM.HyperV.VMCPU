<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Hyper-V VM CPU Aggregation

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 2.1.0.2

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

Read the [administration guide](docs/Administration-Guide.md) for dependencies, individual workflow IDs, defaults, override parameters, tasks, views and limitations.

## Source and releases

- [Management pack XML](src/HyperV.MPE.VMCPU.Aggregation.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/releases) — no published sealed release yet.

The intended distribution model is a sealed MP with separate unsealed override MPs. Compatibility and upgrade validation are pending. Do not interpret this source version as a supported production release.

## Limitations

Counter availability depends on host OS and configuration. Thresholds are starting values, not universal sizing recommendations. Validate migration continuity, object discovery and counter support in your own environment; this pack does not replace all native Hyper-V monitoring.

## Feedback

When reporting an issue, include the MP version, SCOM version/update rollup, target OS, effective workflow configuration, expected behaviour and actual behaviour. Remove identifying information and secrets from diagnostics before sharing.

## Licence

Distribution and licensing pending review.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
