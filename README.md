<p align="center"><img src="assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | Hyper-V VM CPU Aggregation

> **Smarter monitoring. Less noise. More control.**

Independent community management pack for System Center Operations Manager (SCOM).

**Status:** pre-release development · **Source version:** 2.1.0.2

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

The [administration guide](docs/Administration-Guide.md) has the full list of dependencies, workflows, defaults, overrides, tasks and views, along with the finer technical details.

## Source and releases

- [Management pack XML](src/HyperV.VMCPU.Aggregation.xml) — development source, not a sealed release.
- [Release checklist](docs/RELEASE-CHECKLIST.md) — validation requirements.
- [Releases](https://github.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/releases) — no published sealed release yet.

The plan is to distribute sealed management packs, with your own settings kept in separate unsealed override MPs. For now, this is development source: compatibility and upgrade checks are still outstanding, and there is no supported production release.

## Limitations

Not every counter is available on every Hyper-V host. The supplied thresholds are a starting point, not a one-size-fits-all capacity recommendation. Check counter availability, discovery and performance continuity during live migration before relying on them. Keep the native Hyper-V monitoring you still need.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

## Support MicroMagic

If you've found any of the MicroMagic management packs useful and would like to support their continued development, you're more than welcome to [buy me a coffee (or a beer)](https://buymeacoffee.com/micromagic).

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The [MIT licence](LICENSE) is selected for MicroMagic-authored software and accompanying documentation. Public distribution remains subject to confirmation of the rights to distribute all included material. Microsoft management packs, tools and other third-party material remain subject to their respective licence terms and are not relicensed by MicroMagic.

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.

<!-- micromagic-illustrated-guide -->
## Illustrated administration guide

- [PDF guide](docs/MicroMagic_HyperV_VM_CPU_2.1.0.2.pdf)
- [Editable Word guide](docs/MicroMagic_HyperV_VM_CPU_2.1.0.2.docx)
