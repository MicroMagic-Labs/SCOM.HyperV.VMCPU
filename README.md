<p align="center"><img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/micromagic-logo.webp" width="192" alt="MicroMagic logo"></p>

# MicroMagic | SCOM Hyper-V VM CPU Monitoring Management Pack

> **Smarter monitoring. Less noise. More control.**

Free Hyper-V CPU performance monitoring for Microsoft System Center Operations Manager (SCOM). Collect aggregated virtual machine CPU utilisation and host scheduling metrics, with persistent VM identities designed to retain performance history across live migration and opt-in threshold monitors.

**[⬇ Download the sealed management pack and PDF guide (ZIP)](https://github.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/releases/download/v2.1.0.2/HyperV.VMCPU.Aggregation-2.1.0.2.zip)**

[Download the sealed management pack only (.mp)](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/main/HyperV.VMCPU.Aggregation.mp)

**Release version:** 2.1.0.2

## Why this management pack exists

Ever tried to work out how busy a Hyper-V VM really is from a chart full of individual vCPU counters? It gets messy surprisingly quickly, especially when a VM moves between hosts.

The idea behind this pack is simple: give each VM a useful set of CPU metrics, without losing sight of what is happening on the host. A persistent VM identity based on its GUID is designed to keep that history together across live migrations.

## Design and features

- **See the bigger picture.** Collect average guest, hypervisor and total CPU run time, the busiest vCPU and the summed total, alongside scheduling and host metrics.
- **Keep discovery moving.** If `Get-VM` fails during bulk enumeration, the pack falls back to Hyper-V WMI and individual GUID lookups so one problematic VM need not hold up the rest.
- **Understand the numbers.** PowerShell combines native Hyper-V counters into meaningful VM-level and host-level measurements. A summed CPU reading can exceed 100% on a multi-vCPU VM. Dispatch-weighted values and the running vCPU-to-logical-processor ratio tell different stories; the ratio is not CPU utilisation.

Some counters depend on the host OS. If a counter is unavailable, you may see no samples rather than a zero.

## Screenshots and monitoring examples

### Finding the CPU views

In **Monitoring**, expand **Hyper-V VM CPU (Aggregated)** to find the VM CPU dashboard and performance views. Expand **Hyper-V Host CPU** to check host utilisation and scheduler load.

<img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/cpu-monitoring-views.png" width="322" alt="SCOM Monitoring tree showing aggregated VM CPU views, the dashboard and host CPU counters">

Open **VM CPU Scheduling & Contention** to compare wait time, contention, wake-up time and dispatch rates.

<img src="https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/scheduling-and-contention.png" width="332" alt="SCOM scheduling views for per-dispatch timings, dispatches per second and maximum vCPU wait time">

### Host CPU utilisation

Each line shows the average total run time across one host's logical processors. The green line peaks above 80% around 16:45, then drops below 40% by 16:50.

![Average logical processor total run time for four Hyper-V hosts](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/host-processor-run-time.png)

### Guest and hypervisor run time

Compare the same VM across the two charts. At 17:00, the red line reaches about 45% guest run time and 10% hypervisor run time. The charts use different vertical scales.

![Average guest run time for three VMs, with a brief peak at 17:00](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/guest-run-time.png)

![Average hypervisor run time for the same VMs over the same interval](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/hypervisor-run-time.png)

### SquaredUp dashboard example

This [SquaredUp](https://ds.squaredup.com/) dashboard shows one day of Hyper-V CPU performance data collected by the management pack. Compare guest and hypervisor run time with the busiest vCPU, then check whether peaks in summed CPU usage coincide with longer waits for dispatch.

![SquaredUp dashboard comparing guest, hypervisor, average, maximum and summed CPU run time with maximum vCPU wait time per dispatch](https://raw.githubusercontent.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/acca8c6ed7d99e98123a22c5d020b3351e0dfb72/assets/screenshots/squaredup-hyperv-cpu.png)

## Changelog

| Version | Date | Change type | What changed |
| --- | --- | --- | --- |
| 2.1.0.2 | 10 Dec 2026 | Sealed release | Standardised the pack identity as `HyperV.VMCPU.Aggregation`. Existing workflow IDs and the 13 metric families were retained. |
| 2.1.0.1 | — | Earlier design | Documented 13 CPU metric families and optional threshold monitors. Administrators could collect performance data before enabling alerts. |

## Default monitoring configuration

| Workflow type | Total | Enabled by default |
| --- | --- | --- |
| Rules | 13 | 10 |
| Unit monitors | 13 | 0 |
| Discoveries | 1 | 1 |


## Getting started

Start by importing the required Hyper-V Library and Discovery MPs, then check that SCOM has discovered the Hyper-V role. The agent needs access to Hyper-V PowerShell, WMI and the local performance counters.

Once discovery and collection have had a chance to run, take a look at the classic performance views. You should be able to explore both VM and host metrics.

**Get to know your workload before switching on alerts.** All 13 threshold monitors are disabled by default on purpose. Enable the ones that make sense for you, and adjust their thresholds and consecutive sample counts. Wake time, scheduler queue and vCPU ratio collection rules are also opt-in.

See the [administration guide (PDF)](MicroMagic_HyperV_VM_CPU_2.1.0.2.pdf) for setup instructions and monitoring details.

## Downloads and releases

- [Releases](https://github.com/MicroMagic-Labs/SCOM.HyperV.VMCPU/releases) — sealed management packs and SHA-256 checksums.

Obtain the prerequisites listed in the administration guide from their original publishers. The release ZIP contains the sealed MicroMagic pack, its guide, release notes, MIT licence and checksums. Test the pack in a development management group before rolling it out.

## Limitations

Not every counter is available on every Hyper-V host. The supplied thresholds are a starting point, not a one-size-fits-all capacity recommendation. Check counter availability, discovery and performance continuity during live migration before relying on them. Keep the native Hyper-V monitoring you still need.

## Feedback

Found a bug, spotted something that could be better, or have an idea for a useful addition? We'd love to hear from you. Open a GitHub issue with the MP version, SCOM version and update rollup, target OS, effective workflow configuration, and what you expected versus what actually happened. Please sanitise diagnostics before sharing them and leave out identifying information and secrets.

☕ If these free management packs have helped you, you can [buy me a coffee](https://buymeacoffee.com/micromagic) to support continued development.

## Disclaimer

**No warranties.** This software and accompanying documentation are provided "as is" and "as available", without warranty, representation or condition of any kind, whether express, implied or statutory. To the fullest extent permitted by applicable law, all implied warranties and conditions, including merchantability, satisfactory quality, fitness for a particular purpose, non-infringement and accuracy, are excluded.

**Test before production.** Thoroughly test the software in a controlled lab, sandbox or staging environment before using it on live systems, real data or production workloads. Review the monitoring configuration, maintain appropriate backups and validate compatibility with your environment.

**Use at your own risk.** You assume responsibility for installing, running and relying on this software. To the fullest extent permitted by applicable law, the authors and contributors are not liable for loss, damage, downtime, data loss or corruption, security incidents, or indirect, incidental, special or consequential losses arising from its use or inability to use it.

**Statutory rights.** Nothing in this disclaimer excludes or limits any liability, warranty, remedy or right that cannot lawfully be excluded or limited under applicable law, including liability for death or personal injury caused by negligence, fraud or fraudulent misrepresentation, and mandatory consumer rights where applicable. Rights and remedies may vary by jurisdiction.

**Independent community software.** MicroMagic is independently developed community software, not an official Microsoft product or endorsed or supported by Microsoft. Community support is best-effort; there is no guaranteed response time or commitment to continued maintenance.

## Licence

The MIT licence covers MicroMagic-authored software and accompanying documentation. Obtain Microsoft management packs and other prerequisites separately under the terms of their original publishers.

<details>
<summary>MIT licence terms</summary>

MIT License

Copyright (c) 2026 MicroMagic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

</details>

---

**MicroMagic** · Independently developed community software; not an official Microsoft product.
