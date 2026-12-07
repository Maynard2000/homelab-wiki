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
- **Gigabit Ethernet is active.** The `bcmgenet` driver is loaded and `eth0` is up at full 1000 Mb/s, which is critical for a diskless node that must pull its entire OS over the network.

---

## How It Is Deployed: Diskless Netboot Pipeline

`pi4-worker-01` has no local OS. It is provisioned through a **PXE/TFTP + HTTP netboot pipeline** orchestrated by the lab's infrastructure tooling. The staging script `lab-runner/tools/stage_netboot.py` automates the entire setup. Here is how the pieces wire together:

### Boot Sequence

| Step | Mechanism | Detail |
|---|---|---|
| **1. Network Boot** | Pi 4 ROM bootloader → TFTP | The Pi's built-in Ethernet bootloader requests a boot file via TFTP from the PXE host. |
| **2. Kernel + Initramfs** | TFTP | The Pi receives its Alpine Linux kernel and initial RAM disk. The TFTP root config lives at `/opt/infra/pxe/config.txt` and `cmdline.txt` on the PXE host. |
| **3. RAM Root FS** | Alpine 3.24.4 arm64 | The initramfs loads a minimal Alpine Linux root filesystem entirely into RAM. No disk is mounted or required. |
| **4. Overlay Fetch** | HTTP | After boot, the node pulls a host-specific overlay archive from `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz`. This overlay contains any additional packages, configuration files, and customizations for this specific node. |
| **5. SSH Access** | Key-based | SSH access is configured as `{SSH_USER}@pi4-worker-01` with a public key injected from the staging process. Passwordless sudo is enabled. |
| **6. Discovery** | Post-boot probe | After boot (~60 seconds), the node is discovered and its hardware profile is recorded into `homelab-iac/hardware/pi4-worker-01.yaml`. |

### Key Infrastructure Components

| Component | Role |
|---|---|
| **PXE Host** | Serves TFTP boot files (`config.txt`, `cmdline.txt`) and hosts the HTTP overlay server. |
| **TFTP** | Delivers the initial boot kernel and initramfs to the Pi over the network. |
| **HTTP Overlay Server** | Serves the `apkovl.tar.gz` overlay archive — Alpine's mechanism for applying post-install configuration and extra packages on a diskless system. |
| **`stage_netboot.py`** | Automation script that generates the per-host netboot profile, stages the overlay, injects SSH keys, and configures TFTP/HTTP paths. |
| **Discovery Pipeline** | Post-boot hardware probe that populates the YAML inventory file and feeds data into `topology.py` for visualization. |

### Data Flow Summary

```
Pi 4 Power-On
  → TFTP boot (kernel + initramfs from PXE_HOST)
    → Alpine 3.24.4 loads into RAM
      → HTTP overlay fetch (apkovl.tar.gz with packages/config)
        → SSH key auth enabled
          → Discovery probe runs → YAML inventory updated
            → topology.py renders node card with health/temps/uptime
```

---

## Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM-only) | mmcblk0 29.7 GB + zram0 | mmcblk0 7.4 GB + zram0 |
| **Boot Mode** | Diskless netboot | Persistent (SD card) | Persistent (SD card) |

The key differentiator: `pi4-worker-01` is the only node in this comparison that runs **entirely from RAM with no persistent storage**. This makes it ideal for ephemeral workloads, testing, or burst compute — but it means all state is lost on reboot unless explicitly persisted elsewhere.

---

## Operational Notes

- **Ephemeral by design.** Every reboot re-fetches the kernel, initramfs, and overlay from the network. If the PXE host or HTTP server is down, the node cannot boot.
- **Overlay-driven configuration.** All node-specific customization lives in the `apkovl.tar.gz` overlay, not on local disk. To change what packages or configs `pi4-worker-01` runs, you modify the overlay and reboot.
- **Topology integration.** The `topology.py` script reads the hardware YAML and telemetry data (health, temps, uptime) to render a visual node card in the lab dashboard. `pi4-worker-01`'s card will show its hostname, IP, hardware model, and live telemetry once the probe pipeline is running.
- **No systemd units or services are documented** in the available inventory beyond the base Alpine netboot environment. Any workloads running on this node would be defined in the overlay archive or applied post-boot.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:13 PM EST.*
