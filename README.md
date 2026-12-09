# MicroMagic | Hyper-V VM CPU Monitoring

> Smarter monitoring. Less noise. More control.

An independently developed community management pack for System Center Operations Manager (SCOM), focused on virtual machine and host CPU performance monitoring in Hyper-V environments.

## Project status

**Pre-release development.** Source review, sealing, documentation and release validation are pending. No supported release is currently available.

## Why this project exists

Per-virtual-processor performance data can be difficult to interpret at scale. This project aims to provide VM-level CPU metrics alongside host-level metrics, with persistent VM identity across live migration.

## Planned capabilities

- Aggregated guest, hypervisor and total CPU run time at VM level.
- Host-level CPU performance metrics.
- Persistent VM identity and resilient discovery.
- Independently configurable collection and monitoring workflows.
- Optional threshold-based health monitoring.

## Distribution

The intended distribution model is a sealed management pack with separate unsealed override management packs. Source XML, installation guidance, workflow defaults and compatibility information will accompany releases.

## Support and contributions

Community feedback is welcome once a test release is available. Please remove identifying information, credentials and environment-specific details from any diagnostic output before sharing it.

## Licence

Distribution and licensing are pending review.

---

Maintained by **MicroMagic**. Independent community software; not an official Microsoft product.
