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
- **Gigabit Ethernet confirmed.** The `bcmgenet` driver reports a 1000 Mb/s link, meaning the node is connected via wired Ethernet (not Wi-Fi), which is essential for the PXE/TFTP netboot workflow.

---

## How It Is Deployed: Diskless Netboot Pipeline

`pi4-worker-01` does not boot from an SD card or USB drive. Instead, it uses a **hands-free Alpine Linux diskless RAM netboot** profile staged by the lab's automation tooling. Here is the full deployment chain:

### 1. Netboot Profile Staging

The script `lab-runner/tools/stage_netboot.py` prepares the node for boot. When invoked for `pi4-worker-01`, it produces a staged profile with these components:

| Component | Path / URL | Purpose |
|---|---|---|
| **TFTP Root Config** | `/opt/infra/pxe/config.txt` & `cmdline.txt` on the PXE host | Kernel and boot parameters delivered via TFTP when the Pi requests network boot |
| **HTTP Overlay** | `http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz` | Alpine package overlay — a tarball of APK packages and configuration applied during boot |
| **SSH Access** | Key-injected, passwordless sudo | SSH public key is injected into the overlay; the node accepts key-based login with passwordless sudo from the moment it boots |

### 2. Boot Sequence

1. **Power on** the Raspberry Pi 4 with network boot enabled (EEPROM setting).
2. The Pi's bootloader broadcasts a **PXE/DHCP request** on the network.
3. The PXE host responds with a **TFTP** address pointing to `config.txt` and `cmdline.txt`, which tell the Pi which kernel and initramfs to load.
4. Alpine Linux 3.24.4 (arm64) loads into **RAM** — no disk is written to.
5. During boot, the node fetches its **`apkovl` overlay** over HTTP from the PXE host. This overlay contains the specific APK packages, user configuration, and SSH keys for `pi4-worker-01`.
6. After approximately **60 seconds**, the node is fully booted and reachable via SSH.

### 3. Post-Boot Discovery

Once the node is up, the lab's discovery tooling probes it and populates the hardware YAML file (`homelab-iac/hardware/pi4-worker-01.yaml`). This data feeds into:

- **Topology visualization** (`lab-runner/topology.py`): The `node_card()` function reads hostname, IP, OS, hardware model, RAM, GPU, and init system from the node dict, then renders a card in the topology diagram. It also pulls in live telemetry — health status, temperature, and uptime — from the telemetry pipeline.
- **Hardware inventory**: The YAML file serves as the canonical hardware declaration for the node, used by IaC tooling and monitoring.

---

## Data Flow Summary

```
[PXE Host]
  ├── TFTP: config.txt, cmdline.txt ──► Pi 4 bootloader
  ├── HTTP: pi4-worker-01.apkovl.tar.gz ──► Alpine RAM boot + overlay
  └── SSH key injection ──► passwordless access

[pi4-worker-01]
  ├── Boots Alpine 3.24.4 into RAM (no disk)
  ├── eth0 @ 192.168.1.196 (1000 Mb/s)
  └── Probed by discovery tooling ──► homelab-iac/hardware/pi4-worker-01.yaml
                                          │
                                          ▼
                                   topology.py (node card + telemetry)
```

---

## Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **Boot Mode** | Diskless RAM netboot | Persistent (SD card) | Persistent (SD card) |
| **Block Devices** | None | `mmcblk0` (29.7 GB), `zram0` | `mmcblk0` (7.4 GB), `zram0` |
| **CPU Clock** | 1100 MHz (throttled) | 1500 MHz (full) | 1800 MHz (full) |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |

The key differentiator is that `pi4-worker-01` is the only node in this comparison that runs **diskless**. Both `pihole` and `sandbox` boot from `mmcblk0` SD cards and have persistent storage. The worker node's ephemeral nature means any state is lost on reboot — all configuration must be baked into the `apkovl` overlay and re-staged via `stage_netboot.py` before each boot cycle.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:18 PM EST.*
