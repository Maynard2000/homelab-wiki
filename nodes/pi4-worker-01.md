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

- **CPU is throttled.** The current clock (1100 MHz) is well below the maximum (1500 MHz). This is typical under light load or when thermal/power policies are active.
- **Memory and block device data are absent.** The probe did not populate `memory`, `block_devices`, or `gpu_lines`. This is consistent with a minimal netboot environment where the discovery tooling does not query those subsystems, or the node runs from a minimal initramfs.
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports a full 1000 Mb/s link, confirming wired Ethernet — the expected configuration for a cluster worker.

---

## Deployment Model: Diskless Netboot via PXE/TFTP + HTTP

The node is provisioned through a **hands-free Alpine Linux netboot pipeline** managed by the lab's infrastructure tooling. The key script is `lab-runner/tools/stage_netboot.py`, which prepares the node for boot without any manual intervention.

### Boot Sequence

1. **Power-on & Network Boot.** The Raspberry Pi 4 is powered on with network boot enabled in its EEPROM. The Pi's firmware broadcasts a PXE/DHCP request on the local network.
2. **TFTP Stage.** A PXE server (referenced as `PXE_HOST` in the tooling) responds with a TFTP root configuration. The Pi fetches `config.txt` and `cmdline.txt` from `/opt/infra/pxe/config.txt` on the PXE host. These files tell the Pi's bootloader where to find the kernel and what boot parameters to use.
3. **HTTP Overlay Stage.** The Pi downloads an Alpine Linux 3.24.4 arm64 netboot image and then pulls a **host-specific overlay archive** from:
   ```
   http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
   ```
   This `.apkovl.tar.gz` overlay is Alpine's mechanism for applying per-node configuration — packages to install, users to create, SSH keys to inject, and services to enable — all baked into a single archive.
4. **RAM Boot & Package Install.** Alpine loads its root filesystem entirely into RAM. The overlay is unpacked, and `apk` installs any additional packages specified. The node is fully operational in approximately **60 seconds**.
5. **SSH Access.** Once booted, the node is reachable via SSH as `<SSH_USER>@pi4-worker-01` (192.168.1.196). The SSH public key is injected from the staging tooling, and **passwordless sudo** is enabled for automation.

### Data Flow Diagram

```
[PXE Host]
  ├── TFTP: /opt/infra/pxe/config.txt, cmdline.txt
  ├── HTTP: /autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
  └── Alpine 3.24.4 arm64 netboot image
        │
        ▼
[pi4-worker-01 @ 192.168.1.196]
  ├── eth0 (bcmgenet, 1000 Mb/s)
  ├── RAM filesystem (no persistent storage)
  └── SSH (key-based, passwordless sudo)
```

---

## Role in the Cluster Topology

The `pi4-worker-01` hardware profile is consumed by `lab-runner/topology.py`, which renders node cards in the lab's topology visualization. The topology renderer reads each node's `hostname`, `ip`, `os`, `hardware`, `ram_gb`, `gpu`, and `init` fields, then overlays live telemetry — **health status**, **temperature readings**, and **uptime** — pulled from the telemetry pipeline.

This means `pi4-worker-01`'s YAML declaration in `homelab-iac/hardware/` is the single source of truth for its identity in the cluster map, while runtime telemetry is layered on top dynamically.

---

## Comparison with Peer Nodes

The homelab contains other Raspberry Pi 4 nodes with different configurations, which highlights what makes `pi4-worker-01` distinct:

| Node | IP | Model | Storage | CPU Clock | Role |
|---|---|---|---|---|---|
| **pi4-worker-01** | 192.168.1.196 | Pi 4B Rev 1.1 | **None (diskless/RAM)** | 1100 MHz (throttled) | Worker |
| **pihole** | 192.168.1.2 | Pi 4B Rev 1.1 | 29.7G mmcblk0 + zram0 | 1500 MHz (full) | DNS/ad-blocking |
| **sandbox** | 192.168.1.99 | Pi 4B Rev 1.5 | 7.4G mmcblk0 + zram0 | 1800 MHz (full) | Sandbox/testing |

Key differences: `pi4-worker-01` is the only node with **no local storage**, relying entirely on network boot. The `pihole` and `sandbox` nodes both have persistent microSD storage and run at full CPU clock. The `sandbox` node uses a newer Rev 1.5 board with a higher 1800 MHz max clock.

---

## Summary

`pi4-worker-01` is a lean, ephemeral compute node. It has no persistent state — everything it needs is delivered over the network at boot time via TFTP and HTTP, configured through Alpine's `.apkovl` overlay system, and accessed via key-based SSH. Its hardware profile is declared in IaC, visualized in the topology dashboard, and monitored through the telemetry pipeline. The diskless model means the node can be wiped and reprovisioned simply by regenerating its overlay archive and power-cycling — a clean, immutable infrastructure pattern adapted for a Raspberry Pi homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:08 UTC.*
