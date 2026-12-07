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
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports `eth0` at full 1000 Mb/s, which is the Pi 4's native gigabit capability over its onboard NIC.

---

## How It Is Deployed: The Diskless Netboot Pipeline

`pi4-worker-01` does not boot from an SD card or USB drive. Instead, it uses a **PXE/TFTP + HTTP netboot** workflow orchestrated by the lab's infrastructure tooling. The staging script `lab-runner/tools/stage_netboot.py` automates the entire provisioning:

### Boot Sequence

1. **Power-on & TFTP.** When the Pi 4 is powered on with network boot enabled, it reaches out via TFTP to the PXE host (`PXE_HOST`). It receives its root configuration files — `config.txt` and `cmdline.txt` — staged at `/opt/infra/pxe/config.txt` on the PXE server. These files tell the Pi's bootloader how to initialize hardware and pass kernel arguments.

2. **Alpine RAM Boot.** The kernel loads a minimal Alpine Linux 3.24.4 arm64 image into RAM. Because there is no local block device, the entire root filesystem lives in memory. This is why the probe reports zero block devices.

3. **HTTP Overlay (apkovl).** After the base system boots, the node fetches a host-specific overlay archive from:

   ```
   http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
   ```

   This `.apkovl.tar.gz` overlay contains the Alpine package configuration — additional packages, service configurations, and any customizations unique to this worker node. Alpine's `setup-apkrepos` and `apk` machinery unpacks this overlay during first boot.

4. **SSH Access.** Once booted, the node is reachable via SSH as `<SSH_USER>@pi4-worker-01`. The staging script injects a public key (`pub_path.name`) and enables passwordless sudo, giving the operator full root access without interactive authentication.

5. **Discovery.** After approximately 60 seconds for the RAM boot and package installation to complete, the lab's discovery tooling probes the node and populates its hardware YAML file (`pi4-worker-01.yaml`).

### Data Flow Summary

| Stage | Protocol | Source | Destination | Purpose |
|---|---|---|---|---|
| Boot config | TFTP | PXE_HOST `/opt/infra/pxe/` | Pi 4 bootloader | `config.txt` + `cmdline.txt` |
| Kernel + initramfs | TFTP/HTTP | PXE_HOST | Pi 4 RAM | Alpine 3.24.4 arm64 base system |
| Host overlay | HTTP | PXE_HOST `/autoinstall/pi4-worker-01/` | Pi 4 RAM | `.apkovl.tar.gz` with packages & config |
| Management | SSH | Operator | Pi 4 | Key-based auth, passwordless sudo |
| Telemetry | Probe | Discovery tooling | `pi4-worker-01.yaml` | Hardware inventory capture |

---

## How It Fits Into the Cluster

The `pi4-worker-01` hardware data feeds into `lab-runner/topology.py`, which renders node cards in the lab's topology visualization. The topology renderer pulls hostname, IP, OS, hardware model, RAM, GPU, and init system from each node's data, then overlays live telemetry — health status, temperature readings, and uptime — keyed by hostname.

Compared to other Pi 4 nodes in the lab:

| Node | Model | Storage | CPU Clock | Role |
|---|---|---|---|---|
| **pi4-worker-01** | Rev 1.1 | None (RAM only) | 1100 MHz (idle) | Diskless worker |
| **pihole** | Rev 1.1 | mmcblk0 (29.7 GB) | 1500 MHz (full) | DNS / Pi-hole |
| **sandbox** | Rev 1.5 | mmcblk0 (7.4 GB) | 1800 MHz (full) | Sandbox / testing |

The diskless design means `pi4-worker-01` is **ephemeral by nature** — any state is lost on reboot. This makes it ideal for transient workloads, testing, or burst compute where persistence is unnecessary and reproducibility matters. The entire node can be re-provisioned by re-running `stage_netboot.py` and power-cycling the board.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:27 AM EST.*
