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

`pi4-worker-01` has no local OS. It is provisioned through a **PXE/TFTP + HTTP netboot pipeline** managed by the homelab's infrastructure tooling. The staging script `lab-runner/tools/stage_netboot.py` automates the entire setup. Here is how the pieces fit together:

### Boot Sequence

| Step | Mechanism | Detail |
|---|---|---|
| **1. Network Boot** | Pi 4 EEPROM with network boot enabled | The Pi's bootloader initiates a PXE/DHCP request on `eth0` |
| **2. TFTP Config Pull** | TFTP server at `PXE_HOST` | The node fetches `config.txt` and `cmdline.txt` from `/opt/infra/pxe/config.txt` on the PXE host. These files tell the Pi kernel where to find the Alpine netboot image and kernel parameters |
| **3. Kernel + Initramfs Load** | TFTP | Alpine Linux 3.24.4 arm64 kernel and initramfs are loaded into RAM |
| **4. HTTP Overlay** | HTTP at `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/pi4-worker-01/pi4-worker-01.apkovl.tar.gz` | The node downloads an **apkovl overlay** — a tarball containing Alpine's `setup-alpine` answers, package lists, and configuration. This is Alpine's native autoinstall mechanism |
| **5. RAM Root** | Alpine `modloop` + overlay | The root filesystem lives entirely in RAM. No writes persist to disk. On reboot, the node re-fetches everything from scratch |
| **6. SSH Access** | `SSH_USER@pi4-worker-01` | SSH keys are injected via the apkovl overlay. Passwordless sudo is enabled for automation |

### Key Infrastructure Components

| Component | Role |
|---|---|
| **`stage_netboot.py`** | Python script in `lab-runner/tools/` that generates the TFTP config files and apkovl overlay for a given hostname. It produces a hands-free Alpine 3.24.4 diskless RAM netboot profile |
| **PXE Host** | The server (referenced as `PXE_HOST` in the staging script) that runs TFTP and HTTP services to serve boot files and overlays |
| **`config.txt` / `cmdline.txt`** | Raspberry Pi boot configuration files served via TFTP. `config.txt` controls hardware/firmware settings; `cmdline.txt` passes kernel boot parameters |
| **`.apkovl.tar.gz`** | Alpine's autoinstall overlay archive, served over HTTP. Contains package selections, user configuration, SSH keys, and any custom setup scripts |

### Data Flow Summary

```
Pi 4 Power-On
  → DHCP/PXE request on eth0
  → TFTP: fetch config.txt, cmdline.txt from PXE_HOST
  → TFTP: fetch Alpine 3.24.4 arm64 kernel + initramfs
  → HTTP: fetch pi4-worker-01.apkovl.tar.gz overlay
  → Root filesystem mounts in RAM
  → SSH daemon starts, key auth enabled
  → Node is ready for workloads
```

---

## How It Fits Into the Cluster

### Topology and Telemetry

The node's hardware YAML (`pi4-worker-01.yaml`) is consumed by `lab-runner/topology.py`, which renders node cards in the lab's topology visualization. The topology script reads fields like `hostname`, `ip`, `os`, `hardware`, `ram_gb`, `gpu`, and `init` from each node's data, then overlays health, temperature, and uptime telemetry from the `telem` dictionary.

### Comparison with Sibling Nodes

| Attribute | `pi4-worker-01` | `pihole` | `sandbox` |
|---|---|---|---|
| **Pi Model** | Rev 1.1 | Rev 1.1 | Rev 1.5 |
| **IP** | 192.168.1.196 | 192.168.1.2 | 192.168.1.99 |
| **CPU Max** | 1500 MHz | 1500 MHz | 1800 MHz |
| **CPU Current** | 1100 MHz | 1500 MHz | 1800 MHz |
| **Storage** | None (RAM only) | mmcblk0 (29.7 GB) + zram0 | mmcblk0 (7.4 GB) + zram0 |
| **Boot Mode** | Diskless netboot | Persistent | Persistent |
| **Role** | Transient worker | DNS / Pi-hole | Sandbox |

The diskless design makes `pi4-worker-01` a **stateless, reproducible compute resource**. Any workload it runs is ephemeral — if the node reboots, it comes back clean with whatever the apkovl overlay specifies. This is ideal for CI runners, burst workloads, or testing environments where reproducibility matters more than persistence.

---

## Operational Notes

- **Boot time:** Approximately **60 seconds** from power-on to SSH-ready, per the staging script's guidance.
- **Re-provisioning:** To change what the node runs, regenerate the apkovl overlay via `stage_netboot.py` and reboot the Pi. No manual intervention on the node itself is needed.
- **Discovery:** After boot, the node is discovered by the lab's probing pipeline, which populates the hardware YAML and feeds telemetry into the topology dashboard.
- **No persistent state:** All data is lost on reboot. Any workload requiring persistence must write to an external store (network mount, remote database, etc.).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:48 AM EST.*
