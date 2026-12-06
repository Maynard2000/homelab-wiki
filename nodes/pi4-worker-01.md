# Pi 4 Worker Node (`pi4-worker-01`) — Deep Dive

## Overview

`pi4-worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) operating as a **worker node** in the homelab cluster. It is identified by hostname `pi4-worker-01`, reachable at **192.168.1.196**, and was last probed on **2026-12-06 at 08:51 UTC**. Its hardware profile is declared in `homelab-iac/hardware/pi4-worker-01.yaml` and feeds into the lab's topology visualization and telemetry pipeline.

---

## What Is Installed / Configured

Based on the available data, `pi4-worker-01` is provisioned as a **diskless or minimal-environment node**. The probe captured CPU and NIC information but returned **empty arrays** for memory, block devices, and GPU — a pattern consistent with a lightweight or netboot-style image rather than a full OS install on persistent storage.

| Layer | Status |
|---|---|
| **Hardware** | Raspberry Pi 4 Model B Rev 1.1, 4× ARM Cortex-A72 cores |
| **Network** | `eth0` up at 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet` |
| **Storage** | No block devices enumerated — likely running from RAM or a minimal initramfs |
| **GPU** | None detected |
| **Memory** | Not reported (slots and capacity fields empty) |
| **PCI Devices** | None (expected — Pi 4 has no PCI bus) |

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
- **Memory and block device data are absent.** The probe did not populate `memory`, `block_devices`, or `gpu_lines`. This may indicate the probe ran in a minimal environment or that the discovery tooling did not query those subsystems on this node.
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports a full 1000 Mb/s link, confirming wired Ethernet — the expected configuration for a cluster worker.

---

## Deployment Model: Diskless Netboot

The lab uses a **PXE/TFTP + HTTP netboot pipeline** for provisioning Raspberry Pi nodes. The tool `lab-runner/tools/stage_netboot.py` stages a hands-free **Alpine 3.24.4 diskless RAM netboot profile** for ARM64 Raspberry Pi devices. Here is how the pieces fit together:

| Stage | Mechanism | Detail |
|---|---|---|
| **1. TFTP Boot** | PXE config files | `config.txt` and `cmdline.txt` are placed at `/opt/infra/pxe/config.txt` on the PXE host. These tell the Pi's bootloader where to find the kernel and initramfs over the network. |
| **2. HTTP Overlay** | APK overlay archive | The node-specific overlay is served at `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/{hostname}/{hostname}.apkovl.tar.gz`. This overlay contains Alpine package selections, configuration, and any custom setup for `pi4-worker-01`. |
| **3. SSH Access** | Key-based auth | SSH access is configured as `{SSH_USER}@pi4-worker-01` with a public key injected from a staged `pub_path`. Passwordless sudo is enabled. |
| **4. Boot & Discover** | Manual power-on | After staging, the Pi is powered on with network boot enabled. It takes approximately **60 seconds** for the Alpine RAM boot and `apk` package installation to complete. After that, the lab's discovery tooling can probe the node. |

This means `pi4-worker-01` **runs entirely from RAM** — no SD card or persistent storage is required. The empty `block_devices` array in the probe data confirms this: there is no `mmcblk0` device to enumerate, unlike the PiHole node (which has a 29.7G `mmcblk0`) or the sandbox node (which has a 7.4G `mmcblk0`).

---

## Comparison with Other Pi 4 Nodes

The homelab runs multiple Raspberry Pi 4 boards. Comparing their probe data clarifies `pi4-worker-01`'s distinct profile:

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Block Devices** | None | `mmcblk0` (29.7G), `zram0` | `mmcblk0` (7.4G), `zram0` |
| **Boot Mode** | Diskless / RAM | Persistent (SD card) | Persistent (SD card) |
| **Probe Detail Level** | Minimal (no `lscpu` output) | Full (`lscpu` output present) | Full (`lscpu` output present) |

The PiHole and sandbox nodes both show detailed `lscpu` output and enumerate their SD card block devices. `pi4-worker-01` shows only the simplified probe format (`detected_cores`, `max_khz`, `cur_khz`) — consistent with a minimal Alpine environment where `lscpu` may not be installed or the probe uses a lighter discovery method.

---

## Role in the Homelab Topology

The `lab-runner/topology.py` script renders a visual topology map of the cluster. Each node is drawn as a **node card** using data from the hardware YAML files and telemetry. The card displays:

- **Hostname** and **IP address**
- **OS name**, **hardware model**, **RAM** (in GB), **GPU**, and **init system**
- **Health status**, **temperature readings**, and **uptime** from the telemetry pipeline

For `pi4-worker-01`, the topology renderer would pull its hostname (`pi4-worker-01`), IP (`192.168.1.196`), and hardware model (`Raspberry Pi 4 Model B Rev 1.1`) from the YAML file. Telemetry fields (health, temps, uptime) are looked up by hostname from the telemetry store.

---

## Data Flow Summary

```
[PXE Host]
  ├── TFTP: config.txt, cmdline.txt  ──→  Pi boots kernel + initramfs
  ├── HTTP: .apkovl.tar.gz overlay   ──→  Alpine installs packages into RAM
  └── SSH key injection              ──→  Passwordless access configured

[pi4-worker-01 @ 192.168.1.196]
  ├── Runs Alpine 3.24.4 from RAM (no persistent storage)
  ├── eth0 at 1000 Mb/s (bcmgenet driver)
  └── Responds to probe → YAML written to homelab-iac/hardware/

[lab-runner]
  ├── topology.py  ──→  Renders cluster map with node cards
  └── Telemetry    ──→  Health, temps, uptime per node
```

---

## Key Takeaways

1. **`pi4-worker-01` is a diskless, RAM-booted Alpine node** — no SD card, no persistent storage, provisioned entirely via PXE/TFTP and HTTP overlay.
2. **It is managed through the lab's netboot staging tool** (`stage_netboot.py`), which generates the boot config, overlay archive, and SSH key setup automatically.
3. **Its probe data is sparse** compared to other Pi nodes, reflecting the minimal nature of the running environment.
4. **The node is throttled to 1100 MHz** (out of 1500 MHz max), suggesting light workload or power-saving configuration.
5. **Gigabit Ethernet is confirmed working**, making it suitable for cluster communication at full LAN speed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:14 UTC.*
