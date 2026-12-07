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
- **Gigabit Ethernet confirmed.** The `bcmgenet` driver reports a 1000 Mb/s link, meaning the node is connected via wired Ethernet (not Wi-Fi), which is essential for reliable PXE/TFTP netboot.

---

## How It Is Deployed: Diskless Netboot Pipeline

`pi4-worker-01` is provisioned through the lab's **PXE/HTTP netboot infrastructure**, managed by the `stage_netboot.py` tool in `lab-runner/tools/`. The deployment flow works as follows:

### Boot Sequence

1. **Power-on & TFTP.** When the Pi 4 is powered on with network boot enabled, it broadcasts for a DHCP lease and then contacts the PXE host (`PXE_HOST`) via TFTP. It retrieves the Alpine 3.24.4 boot configuration from `/opt/infra/pxe/config.txt` and `cmdline.txt` on that host.
2. **Kernel & Initramfs Download.** The Pi's bootloader loads the Alpine arm64 kernel and initramfs over the network. The kernel boots into a minimal RAM-based environment.
3. **HTTP Overlay Fetch.** During boot, the node pulls a host-specific overlay archive from the PXE HTTP server at:
   ```
   http://<PXE_HOST>:<PXE_HTTP_PORT>/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz
   ```
   This `.apkovl.tar.gz` overlay contains the Alpine package configuration, any custom packages, and post-install scripts tailored to this node's role.
4. **RAM Boot Complete.** After approximately **60 seconds**, the node finishes booting entirely into RAM. No data is written to local storage. The node is now a transient, ephemeral compute resource.

### Access & Authentication

- **SSH access** is configured as `<SSH_USER>@pi4-worker-01` with a public key injected from the staging process. Passwordless sudo is enabled for this user.
- There is **no password-based login** — all access is key-based, injected during the netboot staging phase.

### Post-Boot Discovery

After the node boots, the lab's discovery tooling probes it and populates the hardware YAML file (`homelab-iac/hardware/pi4-worker-01.yaml`). This file is then consumed by the topology visualization system (`lab-runner/topology.py`), which renders node cards with hostname, IP, OS, hardware model, RAM, GPU, and init system details, alongside health, temperature, and uptime telemetry.

---

## How It Fits Into the Cluster

| Aspect | Detail |
|---|---|
| **Role** | Diskless worker — transient compute, no persistent state |
| **Provisioning** | PXE/TFTP boot + HTTP overlay from central infra host |
| **Config Management** | Host-specific `.apkovl.tar.gz` overlay staged via `stage_netboot.py` |
| **Hardware Declaration** | `homelab-iac/hardware/pi4-worker-01.yaml` |
| **Topology Integration** | Rendered by `topology.py` with live telemetry (health, temps, uptime) |
| **Network** | Wired Gigabit Ethernet (`eth0`, 1000 Mb/s) |
| **Persistence** | None — all state is lost on reboot; re-provisioned from network each boot |

### Comparison with Sibling Nodes

| Node | Model | Storage | CPU Clock | Role |
|---|---|---|---|---|
| **pi4-worker-01** | Pi 4 Rev 1.1 | None (RAM only) | 1100 MHz (throttled) | Diskless worker |
| **pihole** | Pi 4 Rev 1.1 | `mmcblk0` 29.7 GB + `zram0` | 1500 MHz (full) | DNS/ad-blocking |
| **sandbox** | Pi 4 Rev 1.5 | `mmcblk0` 7.4 GB + `zram0` | 1800 MHz (full) | Sandbox/testing |

The key differentiator is that `pi4-worker-01` is the only node with **zero block devices**, confirming its diskless design. The other two nodes boot from microSD cards and run persistent workloads.

---

## Summary

`pi4-worker-01` is a stateless, network-booted Raspberry Pi 4 that serves as an ephemeral compute resource. It has no local storage, no persistent OS, and is fully re-provisioned on every boot via the lab's PXE/TFTP + HTTP overlay pipeline. Its hardware profile is tracked in IaC, its topology position is visualized by the lab-runner system, and its access is secured via injected SSH keys with passwordless sudo. The node currently runs at a reduced CPU clock (1100 MHz vs. 1500 MHz max), consistent with an idle or lightly loaded state in its RAM-only environment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:55 AM EST.*
