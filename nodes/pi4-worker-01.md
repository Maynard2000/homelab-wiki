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
- **Gigabit Ethernet confirmed.** The NIC is linked at full 1000 Mb/s via the `bcmgenet` driver, which is the native Pi 4 Gigabit Ethernet controller. This is essential for a diskless node that must pull its entire root filesystem over the network at boot.

---

## How It Is Deployed: Diskless Netboot Pipeline

`pi4-worker-01` is provisioned through the lab's **PXE/TFTP + HTTP netboot infrastructure**, managed by the `lab-runner/tools/stage_netboot.py` script. The process works as follows:

### Boot Sequence

1. **Network boot initiated.** The Pi 4 is powered on with network boot enabled in its EEPROM/firmware. It broadcasts a DHCP/PXE request on the local network.
2. **TFTP stage.** The PXE server (referenced as `PXE_HOST` in the staging tool) serves the initial boot configuration via TFTP. This includes:
   - **`config.txt`** — Raspberry Pi firmware boot configuration (placed at `/opt/infra/pxe/config.txt`).
   - **`cmdline.txt`** — Kernel command-line parameters for Alpine Linux, instructing the kernel to load its root filesystem into RAM (diskless mode).
3. **HTTP overlay stage.** After the kernel boots, Alpine fetches its package overlay from the HTTP server:
   - **URL pattern:** `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz`
   - This `.apkovl.tar.gz` overlay contains the node-specific Alpine package selections, configuration files, and any customizations for this worker role.
4. **SSH access provisioned.** The staging tool injects a public SSH key (`pub_path.name`) for passwordless access as `SSH_USER@pi4-worker-01`, with passwordless sudo enabled. This allows remote management without interactive authentication.
5. **Ready in ~60 seconds.** After power-on, the node completes its Alpine RAM boot and `apk` package installation in approximately 60 seconds.

### Staging Tool

The `lab-runner/tools/stage_netboot.py` script automates the preparation of each diskless node. It generates the correct TFTP config paths and HTTP overlay URLs for a given hostname, targeting the **Alpine 3.24.4 arm64** profile. The script outputs a summary confirming the staged profile and next steps (power on, wait, then run discovery).

---

## How It Wires Into the Cluster

### Topology and Telemetry

The node's hardware YAML (`pi4-worker-01.yaml`) is consumed by `lab-runner/topology.py`, which renders node cards in the lab's topology visualization. The `node_card()` function pulls:

- **Hostname and IP** from the hardware YAML.
- **Health, temperature, and uptime** from the telemetry pipeline (`telem["health"]`, `telem["temps"]`, `telem["uptime"]`).
- **OS, hardware model, RAM, GPU, and init system** from node metadata.

This means `pi4-worker-01` appears in the topology dashboard alongside other nodes like `pihole` (192.168.1.2) and `sandbox` (192.168.1.99), with live health and thermal data.

### Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM-only) | mmcblk0 (29.7 GB) + zram0 | mmcblk0 (7.4 GB) + zram0 |
| **Boot Mode** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |
| **OS** | Alpine 3.24.4 (RAM) | Not specified | Not specified |

The key architectural distinction: `pi4-worker-01` is **stateless**. Every reboot returns it to a clean baseline defined by its `.apkovl.tar.gz` overlay. This makes it ideal for ephemeral workloads, testing, or burst compute — any state is lost on power cycle. The persistent nodes (`pihole`, `sandbox`) retain data on their SD cards across reboots.

---

## Summary

`pi4-worker-01` is a lean, diskless Alpine Linux worker node provisioned entirely over the network via PXE/TFTP and HTTP overlay. It has no local storage, runs from RAM, and is managed through the lab's `stage_netboot.py` tooling. Its hardware profile feeds into the topology dashboard for monitoring. The node is currently running at a reduced CPU clock (1100 MHz vs. 1500 MHz max), consistent with idle or light-load operation. All configuration is declarative — defined in `homelab-iac/hardware/pi4-worker-01.yaml` and staged through the PXE infrastructure — making it fully reproducible and easy to tear down or rebuild.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:25 PM EST.*
