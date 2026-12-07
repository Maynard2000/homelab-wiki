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
- **Gigabit Ethernet confirmed.** The `bcmgenet` driver reports a 1000 Mb/s link, meaning the node is connected via wired Ethernet (not Wi-Fi). This is essential for PXE/TFTP netboot and high-throughput workloads.

---

## How It Is Deployed: Diskless Netboot Pipeline

`pi4-worker-01` has no local OS. It is provisioned entirely over the network using a **PXE/TFTP + HTTP overlay** boot flow orchestrated by the lab's infrastructure tooling. The deployment pipeline is managed by `lab-runner/tools/stage_netboot.py`, which prepares a per-node netboot profile.

### Boot Sequence (Step by Step)

| Step | Mechanism | Detail |
|---|---|---|
| **1. Network Boot** | Pi 4 ROM bootloader → TFTP | On power-on, the Pi 4's built-in Ethernet bootloader requests a boot file via TFTP from the lab's PXE host. |
| **2. TFTP Config** | `/opt/infra/pxe/config.txt` & `cmdline.txt` | The PXE host serves the Pi-specific `config.txt` (device tree, GPU/firmware settings) and `cmdline.txt` (kernel arguments pointing to the Alpine netboot image and init parameters). |
| **3. Kernel + Initramfs** | TFTP/HTTP | Alpine Linux 3.24.4 arm64 kernel and initramfs are loaded into RAM. The root filesystem is mounted as a RAM disk — no SD card or USB storage is involved. |
| **4. HTTP Overlay** | `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz` | After the base Alpine system boots, an **apkovl overlay archive** is fetched over HTTP. This is Alpine's native mechanism for applying per-node configuration: package lists, users, SSH keys, services, and network config are all baked into this `.tar.gz` and extracted at boot time. |
| **5. SSH Access** | Key-based, passwordless sudo | The overlay injects a public SSH key (referenced as `pub_path` in the staging script). The provisioned user gets passwordless sudo, enabling remote management without interactive passwords. |
| **6. Discovery** | Post-boot probe | After ~60 seconds of boot and package installation, the lab's discovery tooling probes the node and populates `pi4-worker-01.yaml` with hardware telemetry. |

### Key Infrastructure Components

| Component | Role |
|---|---|
| **PXE Host** | Serves TFTP boot files (`config.txt`, `cmdline.txt`) and hosts the HTTP overlay server. Referenced as `PXE_HOST` in `stage_netboot.py`. |
| **HTTP Overlay Server** | Runs on `PXE_HTTP_PORT`, serves per-node `.apkovl.tar.gz` archives under `/autoinstall/<hostname>/`. |
| **`stage_netboot.py`** | Automation script that generates the netboot profile for a given hostname — configures TFTP files, prepares the overlay archive, and injects SSH keys. |
| **`pi4-worker-01.yaml`** | The hardware inventory file in `homelab-iac/hardware/`, populated by post-boot discovery. |

### Data Flow Diagram

```
Pi 4 Power-On
  │
  ├─ TFTP ──► PXE_HOST: config.txt, cmdline.txt, kernel, initramfs
  │
  ├─ RAM Boot ──► Alpine Linux 3.24.4 (arm64) root filesystem in RAM
  │
  ├─ HTTP ──► PXE_HOST:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
  │              └─ Extracts: packages, SSH keys, services, network config
  │
  ├─ eth0 (192.168.1.196) ──► SSH accessible (key auth, passwordless sudo)
  │
  └─ Discovery Probe ──► homelab-iac/hardware/pi4-worker-01.yaml
```

---

## How It Wires Into the Cluster

### Topology Visualization

The `lab-runner/topology.py` script reads node data (hostname, IP, OS, hardware, RAM, GPU, init system) and renders node cards in the lab's topology view. It also pulls in **health telemetry**, **temperature readings**, and **uptime** from the telemetry pipeline. `pi4-worker-01` appears as a node card alongside other cluster members.

### Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM only) | mmcblk0 (29.7 GB) + zram0 | mmcblk0 (7.4 GB) + zram0 |
| **Boot Mode** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |

The diskless approach means `pi4-worker-01` is **stateless** — any changes made at runtime are lost on reboot. All persistent configuration lives in the `.apkovl.tar.gz` overlay on the PXE host. This makes the node ideal for ephemeral workloads, testing, or burst compute that doesn't require local state.

---

## Summary

`pi4-worker-01` is a fully network-provisioned, stateless Raspberry Pi 4 worker. It boots Alpine Linux 3.24.4 from RAM via TFTP, pulls its per-node configuration from an HTTP-hosted apkovl overlay, and becomes SSH-accessible within about a minute of power-on. All provisioning is automated through `stage_netboot.py`, and its hardware profile is captured in `homelab-iac/hardware/pi4-worker-01.yaml` for topology and telemetry integration. No local storage is used — the node is entirely transient, making it a clean-slate compute resource in the homelab cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:35 AM EST.*
