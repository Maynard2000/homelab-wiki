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

The node is provisioned through a **hands-free Alpine Linux netboot pipeline** managed by the lab's infrastructure tooling. The key script is `lab-runner/tools/stage_netboot.py`, which prepares the node for first boot. Here is how the pieces wire together:

### Boot Sequence

1. **Power-on & Network Boot.** The Raspberry Pi 4 is powered on with network boot enabled in its EEPROM. The Pi's firmware broadcasts a PXE/DHCP request on `eth0`.
2. **TFTP — Boot Config Delivery.** A PXE server (referenced as `PXE_HOST` in the tooling) responds with boot configuration files stored at `/opt/infra/pxe/config.txt` and `cmdline.txt`. These tell the Pi where to find the Alpine kernel and initramfs for `aarch64`.
3. **HTTP — Overlay & Package Delivery.** After the kernel loads, Alpine fetches its root filesystem and package overlay via HTTP from:
   ```
   http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
   ```
   This `.apkovl.tar.gz` overlay is the **hands-free profile** — it contains the package list, configuration, and any customizations staged for this specific node.
4. **RAM Boot Complete.** The node finishes booting into RAM in approximately **60 seconds**. No data is written to local storage.

### SSH Access

After boot, the node is accessible via SSH:

| Parameter | Value |
|---|---|
| **User** | `SSH_USER` (configured in staging tooling) |
| **Auth** | Public key injected from a staged `pub_path` file |
| **Sudo** | Passwordless sudo enabled |

This allows the lab's automation (Ansible playbooks, discovery scripts) to connect and manage the node without interactive credentials.

---

## How It Fits Into the Lab Topology

The `pi4-worker-01` hardware YAML feeds into the lab's **topology visualization** rendered by `lab-runner/topology.py`. The topology script reads each node's hardware data and renders a card showing:

- **Hostname and IP** — from the YAML `hostname` and `ip` fields
- **OS, hardware model, RAM, GPU, init system** — from node metadata
- **Health, temperature, and uptime telemetry** — pulled from a telemetry dictionary keyed by hostname

This means `pi4-worker-01` appears as a card in the lab's visual topology map alongside other nodes like `pihole` (192.168.1.2) and `sandbox` (192.168.1.99), giving the homelab owner a unified view of all cluster members.

### Comparison with Other Pi 4 Nodes

| Node | IP | Storage | CPU Clock | Role |
|---|---|---|---|---|
| **pi4-worker-01** | 192.168.1.196 | None (RAM only) | 1100 MHz (throttled) | Diskless worker |
| **pihole** | 192.168.1.2 | 29.7G mmcblk0 + zram0 | 1500 MHz (full) | DNS / Pi-hole |
| **sandbox** | 192.168.1.99 | 7.4G mmcblk0 + zram0 | 1800 MHz (full) | Sandbox / testing |

The worker node is unique in the fleet: it has **no persistent storage**, runs at a **reduced clock speed**, and is provisioned entirely through the netboot pipeline rather than a locally installed OS.

---

## Data Flow Summary

```
[PXE Host] ──TFTP──▶ config.txt + cmdline.txt ──▶ Pi 4 firmware
     │
     └──HTTP──▶ pi4-worker-01.apkovl.tar.gz ──▶ Alpine RAM rootfs
                                                       │
                                                       ▼
                                              SSH (key-based)
                                                       │
                                                       ▼
                                              Lab automation /
                                              topology telemetry
```

The node is stateless by design. Every reboot returns it to the exact same staged profile, making it a reliable, reproducible compute resource for the homelab cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:04 UTC.*
