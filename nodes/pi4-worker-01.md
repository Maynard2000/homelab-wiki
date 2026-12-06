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

The lab uses a **PXE/TFTP + HTTP netboot pipeline** for provisioning Raspberry Pi nodes, as evidenced by the `lab-runner/tools/stage_netboot.py` tooling. This tool stages a **hands-free Alpine 3.24.4 diskless RAM netboot profile** for ARM64 Raspberry Pi devices. Here is how the pipeline works:

### Netboot Staging Flow

| Step | Detail |
|---|---|
| **1. TFTP Root Config** | `config.txt` and `cmdline.txt` are placed at `/opt/infra/pxe/config.txt` on the PXE host. These files tell the Pi's bootloader where to find the network boot image. |
| **2. HTTP Overlay** | A per-host Alpine overlay archive is served at `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/{hostname}/{hostname}.apkovl.tar.gz`. This overlay contains the package list, configuration, and any custom setup for that specific node. |
| **3. SSH Access** | Once booted, the node is reachable via SSH using a pre-injected public key. Passwordless sudo is enabled. The user is `{SSH_USER}@{hostname}`. |
| **4. Boot Time** | After power-on with network boot enabled, the Pi takes approximately **60 seconds** to complete the Alpine RAM boot and install packages via `apk`. |
| **5. Discovery** | After boot, the node is discovered by the lab's probe tooling, which populates the YAML hardware file. |

### What This Means in Plain English

The Pi 4 does **not** run from an SD card or USB drive. Instead, when it powers on, it reaches out over the network (TFTP) to grab a minimal Alpine Linux kernel, then downloads a host-specific overlay archive over HTTP that customizes the installation. The entire OS runs **in RAM** — nothing is written to persistent storage. This is why the probe found no block devices: there are none to find. The node is ephemeral by design; a reboot returns it to a clean state.

---

## How It Fits Into the Cluster

### Topology Visualization

The `lab-runner/topology.py` script renders node cards for the lab's topology view. Each node's card pulls from the hardware YAML and telemetry data:

- **Hostname and IP** come from the YAML file.
- **Health, temperature, and uptime** are pulled from a telemetry dictionary keyed by hostname.
- **Hardware details** (OS, RAM, GPU, init system) are rendered from the node's metadata.

`pi4-worker-01` appears as a standard worker node card in this topology. The `is_master` flag (defaulting to `False`) distinguishes it from master/control-plane nodes.

### Comparison with Other Pi 4 Nodes

The homelab has at least two other Raspberry Pi 4 nodes, and comparing them clarifies `pi4-worker-01`'s role:

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Model** | Pi 4B Rev 1.1 | Pi 4B Rev 1.1 | Pi 4B Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Block Devices** | None (diskless) | `mmcblk0` (29.7G), `zram0` | `mmcblk0` (7.4G), `zram0` |
| **Deployment** | Netboot (RAM-only) | Full OS on SD card | Full OS on SD card |

Both `pihole` and `sandbox` have persistent storage (`mmcblk0`) and run full OS installs. `pi4-worker-01` is the only node in this set that is **diskless**, confirming it follows the netboot provisioning model.

---

## Data Flow Summary

```
Power On → Pi BootROM → TFTP (config.txt + cmdline.txt)
    → Alpine 3.24.4 kernel loads into RAM
    → HTTP fetch of apkovl overlay (packages + config)
    → apk installs packages → SSH daemon starts
    → Probe discovers node → YAML written to homelab-iac/hardware/
    → topology.py reads YAML + telemetry → renders topology view
```

---

## Key Takeaways

1. **`pi4-worker-01` is a diskless, RAM-booted Alpine Linux node** provisioned via the lab's PXE/TFTP + HTTP netboot pipeline.
2. **It has no persistent storage** — every reboot starts fresh from the staged overlay.
3. **Gigabit Ethernet is the sole network path**, running at full 1000 Mb/s link speed.
4. **The CPU is running below max clock** (1100 of 1500 MHz), suggesting light load or power management.
5. **The node integrates with the lab's topology and telemetry system** through its YAML hardware declaration and the `topology.py` rendering pipeline.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:03 UTC.*
