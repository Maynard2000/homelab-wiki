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
- **Gigabit Ethernet at full link speed.** The `bcmgenet` driver reports a 1000 Mb/s link, meaning the node is connected via wired Ethernet (not Wi-Fi) and the switch port is operating at gigabit.

---

## How It Is Deployed — Netboot Pipeline

`pi4-worker-01` has no local OS. It is provisioned through a **PXE/TFTP + HTTP netboot pipeline** managed by the lab's infrastructure tooling. The deployment flow, as defined in `lab-runner/tools/stage_netboot.py`, works as follows:

### Boot Sequence

1. **Power-on & TFTP.** The Pi 4's bootloader (EEPROM with network boot enabled) broadcasts a PXE request. A TFTP server responds with the initial boot files.
2. **TFTP Root Config.** The PXE host serves `config.txt` and `cmdline.txt` from `/opt/infra/pxe/config.txt`. These files tell the Pi's firmware and kernel where to find the Alpine Linux netboot image and kernel parameters.
3. **HTTP Overlay.** After the kernel loads, Alpine's `setup-alpine` or `modloop` mechanism fetches a **host-specific overlay archive** from:
   ```
   http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
   ```
   This `.apkovl.tar.gz` overlay contains the node-specific package list, configuration files, and any custom scripts needed for this worker's role.
4. **SSH Access.** Once booted, the node accepts SSH connections as `<SSH_USER>@pi4-worker-01`. The SSH public key is injected from the staging tooling (`pub_path.name`), and **passwordless sudo** is enabled for automation.
5. **Discovery.** After boot (~60 seconds for Alpine RAM boot and `apk` package installation), the node is discovered by the lab's inventory system, which populates the hardware YAML file.

### Key Infrastructure Components

| Component | Role |
|---|---|
| **PXE Host** | Serves TFTP boot files (`config.txt`, `cmdline.txt`) from `/opt/infra/pxe/` |
| **HTTP Server** | Serves the `.apkovl.tar.gz` overlay from `/autoinstall/pi4-worker-01/` on `PXE_HTTP_PORT` |
| **Staging Tool** | `lab-runner/tools/stage_netboot.py` — generates the hands-free Alpine diskless RAM netboot profile for the node |
| **Discovery Pipeline** | Probes the node post-boot, writes `homelab-iac/hardware/pi4-worker-01.yaml` |

---

## How It Is Wired Into the Cluster

### Topology Visualization

The node's data flows into `lab-runner/topology.py`, which renders a **node card** in the lab's topology view. The `node_card()` function pulls:

- `hostname`, `ip`, `os`, `hardware`, `ram_gb`, `gpu`, and `init` fields from the node dictionary
- **Health data** from `telem["health"]`
- **Temperature data** from `telem["temps"]`
- **Uptime** from `telem["uptime"]`

This means `pi4-worker-01` appears as a card in the topology dashboard with live health, thermal, and uptime telemetry — even though it has no persistent storage.

### Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM only) | mmcblk0 (29.7 GB) + zram0 | mmcblk0 (7.4 GB) + zram0 |
| **Boot Method** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |

The worker node is the only diskless member of this Pi 4 cohort. The other two nodes (`pihole` and `sandbox`) boot from SD cards with persistent root filesystems. This makes `pi4-worker-01` a **stateless, ephemeral compute resource** — ideal for batch jobs, CI tasks, or any workload where persistence is unnecessary and clean-slate execution is preferred.

---

## Summary

`pi4-worker-01` is a lean, diskless Raspberry Pi 4 worker provisioned via PXE/TFTP and HTTP overlay from the lab's infrastructure server. It runs Alpine Linux 3.24.4 entirely from RAM, has no local storage, and is managed through automated staging (`stage_netboot.py`), key-based SSH access, and post-boot discovery. Its hardware profile feeds into the topology dashboard for live monitoring. The node is currently running at reduced CPU clock (1100 MHz vs. 1500 MHz max), consistent with an idle or lightly loaded state.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:09 AM EST.*
