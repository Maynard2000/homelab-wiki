# Pi 4 Worker Node (`pi4-worker-01`) — Deep Dive

## Overview

`pi4-worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **diskless worker node** in the homelab cluster. It is identified by hostname `pi4-worker-01`, reachable at **192.168.1.196**, and was last probed on **2026-12-06 at 08:51 UTC**. Its hardware profile is declared in `homelab-iac/hardware/pi4-worker-01.yaml` and feeds into the lab's topology visualization and telemetry pipeline.

---

## What Is Installed / Configured

`pi4-worker-01` runs a **diskless Alpine Linux 3.24.4 RAM netboot** environment. There is no persistent OS on local storage. The node boots entirely from the network, loads its root filesystem into RAM, and operates as a transient compute resource.

| Layer | Status |
|---|---|
| **Hardware** | Raspberry Pi 4 Model B Rev 1.1, 4× ARM Cortex-A72 cores |
| **Network** | `eth0` up at 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet` |
| **Storage** | No block devices enumerated — running from RAM |
| **GPU** | None detected |
| **Memory** | Not reported (slots and capacity fields empty) |
| **PCI Devices** | None (expected — Pi 4 has no PCI bus) |
| **OS** | Alpine Linux 3.24.4 (arm64), diskless RAM boot |

---

## Hardware Inventory

| Component | Detail |
|---|---|
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **IP Address** | 192.168.1.196 |
| **CPU Cores** | 4 (ARM Cortex-A72, aarch64) |
| **CPU Clock** | Max 1500 MHz, currently running at **1100 MHz** |
| **GPU** | None detected (`gpu_lines: []`) |
| **Memory** | Not reported in probe data |
| **Block Devices** | None enumerated |
| **Network** | `eth0` — up, 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet` |
| **PCI Devices** | None |

### Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the maximum (1500 MHz). This is typical under light load or when thermal/power policies are active. By contrast, the sibling Pi 4 node `pihole` (also Rev 1.1) reports `cur_khz=1500000` at full clock, suggesting `pi4-worker-01` is either idle or subject to a different power/thermal governor.
- **Memory and block device data are absent.** The probe did not populate `memory`, `block_devices`, or `gpu_lines`. This is consistent with a minimal netboot environment where the discovery tooling does not query those subsystems, or the node runs from a minimal initramfs. Compare with `pihole`, which does report `mmcblk0` (29.7 GB) and `zram0` — those nodes have persistent storage.
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports a full 1000 Mb/s link, confirming wired Ethernet — the expected configuration for a cluster worker.

---

## Deployment Model: Diskless Netboot via PXE/TFTP + HTTP

The node is provisioned through a **hands-free Alpine Linux netboot pipeline** managed by the lab's infrastructure tooling. The key script is `lab-runner/tools/stage_netboot.py`, which prepares a per-node netboot profile. Here is how it works end-to-end:

### Boot Sequence

| Step | Mechanism | Detail |
|---|---|---|
| **1. Network Boot** | PXE / TFTP | The Pi 4's EEPROM is configured for network boot. On power-on, it broadcasts for a DHCP lease and TFTP boot files. |
| **2. TFTP Config** | `/opt/infra/pxe/config.txt` & `cmdline.txt` | The PXE host serves the Raspberry Pi firmware config (`config.txt`) and kernel command line (`cmdline.txt`) via TFTP. These tell the Pi which kernel and initramfs to load. |
| **3. HTTP Overlay** | Alpine autoinstall | After the kernel boots, Alpine fetches a **per-node APK overlay** from `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz`. This overlay contains the node-specific package list, configuration, and SSH keys. |
| **4. RAM Root** | Diskless operation | The root filesystem lives entirely in RAM. No block device is written to — confirmed by the empty `block_devices: []` in the hardware YAML. |
| **5. SSH Access** | Key-based, passwordless sudo | SSH access is configured as `{SSH_USER}@pi4-worker-01` with a public key injected from the staging tool. Passwordless sudo is enabled for automation. |

### What Each Component Does in Plain English

- **TFTP + `config.txt` / `cmdline.txt`**: These are the Pi's "ignition keys." `config.txt` is the Pi firmware's hardware configuration (overlays, UART, etc.), and `cmdline.txt` passes kernel parameters (root type, console, networking). Together they tell the Pi *how* to boot before any OS exists.
- **HTTP Overlay (`apkovl.tar.gz`)**: This is Alpine's hands-free mechanism. Instead of interactively installing packages, the node downloads a pre-built overlay archive that contains the exact package set, user accounts, SSH keys, and service configurations for `pi4-worker-01`. The node is fully reproducible — delete the RAM, power-cycle, and it comes back identical.
- **Diskless RAM boot**: The entire OS runs in memory. This means zero wear on SD cards or USB drives, instant rollback (just reboot), and a clean-slate guarantee. The trade-off is that all state is lost on power-off.

### How It Wires Into the Lab

The hardware YAML (`pi4-worker-01.yaml`) is consumed by `lab-runner/topology.py`, which renders node cards in the lab's topology visualization. The topology script reads `hostname`, `ip`, `os`, `hardware`, `ram_gb`, `gpu`, and `init` fields, then overlays telemetry data (health, temperatures, uptime) keyed by hostname. This means `pi4-worker-01` appears in the cluster dashboard alongside `pihole` (192.168.1.2) and `sandbox` (192.168.1.99), giving a unified view of all Pi nodes.

---

## Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM only) | mmcblk0 29.7 GB + zram0 | mmcblk0 7.4 GB + zram0 |
| **Boot Mode** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |

The worker node is the only diskless member of the cluster. The other two Pis run persistent OSes on microSD with zram swap. This makes `pi4-worker-01` ideal for ephemeral workloads — CI jobs, batch processing, or experimental tasks where reproducibility and zero state matter more than persistence.

---

## Summary

`pi4-worker-01` is a lean, reproducible, diskless compute node. It boots via PXE/TFTP, pulls its configuration from an HTTP-hosted Alpine overlay, runs entirely from RAM, and is accessible over SSH with key-based auth. Its hardware profile is tracked in IaC, its telemetry feeds the topology dashboard, and its entire lifecycle — from staging to boot to discovery — is automated through `stage_netboot.py` and the lab's PXE infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:01 UTC.*
