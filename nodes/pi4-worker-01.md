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
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports `eth0` at full 1000 Mb/s link speed, which is critical for a diskless node that must pull its entire OS image over the network at boot time.

---

## How It Is Deployed: The Diskless Netboot Pipeline

`pi4-worker-01` has no local OS. It is provisioned through a **PXE/TFTP + HTTP netboot pipeline** managed by the homelab's infrastructure tooling. The staging script `lab-runner/tools/stage_netboot.py` automates the entire setup. Here is the boot sequence and data flow:

### Boot Sequence

```
Power On → TFTP (config.txt + cmdline.txt) → Kernel + initramfs load
         → HTTP overlay fetch (.apkovl.tar.gz) → Alpine RAM boot
         → SSH access ready (~60s)
```

| Stage | Protocol | Detail |
|---|---|---|
| **1. Network Boot** | TFTP | The Pi 4's bootloader fetches `config.txt` and `cmdline.txt` from the PXE host at `/opt/infra/pxe/config.txt`. These files tell the Pi's firmware which kernel and device tree to load. |
| **2. Kernel Load** | TFTP | The Alpine Linux 3.24.4 arm64 kernel and initramfs are served over TFTP using parameters from `cmdline.txt`. |
| **3. Overlay Fetch** | HTTP | After the initramfs starts, it pulls a host-specific overlay archive from `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz`. This `.apkovl.tar.gz` file contains the package list, configuration, and any customizations for this specific node. |
| **4. RAM Boot** | — | The root filesystem is assembled entirely in RAM. No disk is written to. The node is fully transient — a reboot returns it to a clean state. |
| **5. SSH Access** | SSH | Once booted, the node is reachable via `SSH_USER@pi4-worker-01`. The SSH public key is injected from the staging process, and **passwordless sudo** is enabled for automation. |

### Key Infrastructure Components

| Component | Role |
|---|---|
| **PXE Host** | Serves TFTP files (`config.txt`, `cmdline.txt`) and hosts the HTTP overlay server. Referenced as `PXE_HOST` in `stage_netboot.py`. |
| **`stage_netboot.py`** | The automation script that generates the per-host netboot profile. It creates the overlay archive path, injects SSH keys, and outputs the boot instructions. |
| **`pi4-worker-01.yaml`** | The hardware declaration file in `homelab-iac/hardware/`. This is the node's identity card — it records the IP, hardware model, CPU/NIC details, and probe timestamp. |
| **`topology.py`** | The topology visualization tool in `lab-runner/`. It reads node data (hostname, IP, OS, hardware, RAM, GPU, init system) and health telemetry (health lines, temps, uptime) to render the cluster map. `pi4-worker-01` appears as a node card in this visualization. |

---

## Comparison with Sibling Nodes

Understanding `pi4-worker-01` is easier when contrasted with other Pi 4 nodes in the lab:

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM only) | mmcblk0 (29.7 GB) + zram0 | mmcblk0 (7.4 GB) + zram0 |
| **Boot Mode** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |
| **OS Detail** | Alpine 3.24.4 arm64 | aarch64 (full lscpu) | aarch64 (full lscpu) |

The key differentiator: `pi4-worker-01` is the only node in this comparison that runs **diskless**. Both `pihole` and `sandbox` have SD card storage (`mmcblk0`) and use `zram0` for compressed swap. `pi4-worker-01` has neither — it lives and dies in RAM.

---

## Data Flow Summary

```
homelab-iac/hardware/pi4-worker-01.yaml   ← hardware declaration (identity)
        │
        ▼
lab-runner/topology.py                    ← reads node data + telemetry → renders topology
        │
        ▼
lab-runner/tools/stage_netboot.py         ← generates netboot profile, overlay archive, SSH keys
        │
        ▼
PXE Host (TFTP + HTTP)                    ← serves boot files to Pi at power-on
        │
        ▼
pi4-worker-01 (192.168.1.196)            ← boots Alpine into RAM, accepts SSH
```

The node's lifecycle is fully automated: `stage_netboot.py` prepares the profile, the PXE infrastructure serves it at boot, and `topology.py` visualizes it alongside the rest of the cluster. No manual OS installation is ever performed on the device itself.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:02 AM EST.*
