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

## Role in the Homelab

### Cluster Worker

The hostname `pi4-worker-01` and its YAML entry in `homelab-iac/hardware/` identify it as a **worker node** — a compute resource that the cluster orchestrator assigns workloads to. It is distinct from the other Pi 4 nodes in the lab:

| Node | IP | Role |
|---|---|---|
| `pihole` | 192.168.1.2 | DNS / ad-blocking (Pi-hole) |
| `sandbox` | 192.168.1.99 | Experimentation / testing (Rev 1.5, 1800 MHz max) |
| **`pi4-worker-01`** | **192.168.1.196** | **Cluster worker** |

The worker node shares the same SoC family (Cortex-A72, 4 cores, 1500 MHz max) as the Pi-hole node but runs at a lower current clock, suggesting it is either idle or under light load at probe time.

### Topology and Telemetry Integration

The `lab-runner/topology.py` script consumes node data to render the lab's topology visualization. For each node, it pulls:

- **Hostname and IP** from the hardware YAML
- **Health, temperature, and uptime** from a telemetry dictionary keyed by hostname
- **OS, hardware model, RAM, GPU, and init system** metadata

This means `pi4-worker-01`'s YAML file is the canonical source of truth for its identity in the topology graph. Any changes to the hardware YAML will propagate into the visualization on the next run.

---

## How It Is Deployed and Wired Together

### Netboot Provisioning Path

The lab uses a **PXE/TFTP + HTTP netboot pipeline** managed by `lab-runner/tools/stage_netboot.py`. This tool stages a hands-free Alpine 3.24.4 diskless RAM netboot profile for Raspberry Pi 4/5 boards (arm64). The provisioning flow works as follows:

| Step | Mechanism | Detail |
|---|---|---|
| **1. TFTP Boot** | PXE config files | `config.txt` and `cmdline.txt` are placed at `/opt/infra/pxe/config.txt` on the PXE host |
| **2. HTTP Overlay** | APK overlay archive | The node fetches its overlay from `http://{PXE_HOST}:{PXE_HTTP_PORT}/autoinstall/{hostname}/{hostname}.apkovl.tar.gz` |
| **3. SSH Access** | Key injection | SSH access is configured as `{SSH_USER}@{hostname}` with a public key injected from a local key file, with passwordless sudo enabled |
| **4. Boot & Discover** | Power-on sequence | The Pi 4/5 is powered on with network boot enabled; it takes ~60 seconds for Alpine RAM boot and `apk` package installation, after which the node is ready for discovery |

This means `pi4-worker-01` likely boots into a **RAM-resident Alpine Linux** environment, with its configuration delivered as an `.apkovl.tar.gz` overlay archive. The absence of block devices in the probe data strongly supports this — the node has no persistent storage mounted or detected.

### Data Flow Summary

```
┌─────────────────┐     TFTP      ┌──────────────────┐
│  PXE Host       │──────────────▶│  pi4-worker-01   │
│  (config.txt,   │               │  (Alpine RAM     │
│   cmdline.txt)  │               │   netboot)       │
└─────────────────┘               └────────┬─────────┘
        │                                 │
        │  HTTP overlay                   │ Probe results
        │  (.apkovl.tar.gz)               │ (CPU, NIC, etc.)
        ▼                                 ▼
┌─────────────────┐               ┌──────────────────┐
│  HTTP Server    │               │  homelab-iac/    │
│  (autoinstall/) │               │  hardware/       │
└─────────────────┘               │  pi4-worker-01   │
                                  │  .yaml           │
                                  └────────┬─────────┘
                                           │
                                           ▼
                                  ┌──────────────────┐
                                  │  lab-runner/     │
                                  │  topology.py     │
                                  │  (visualization) │
                                  └──────────────────┘
```

### Network Configuration

The node communicates over **gigabit Ethernet** (`eth0`, `bcmgenet` driver) at 1000 Mb/s. Its MAC address `dc:a6:32:4e:56:be` can be used for DHCP reservations or static IP assignment in the PXE configuration. The IP **192.168.1.196** places it on the same subnet as the other lab nodes (`pihole` at .2, `sandbox` at .99), meaning all nodes share a flat local network with no VLAN segmentation evident from the data.

---

## Summary

`pi4-worker-01` is a lean, diskless Raspberry Pi 4 worker node provisioned via the lab's Alpine netboot pipeline. It boots from RAM using TFTP and HTTP overlays staged by `stage_netboot.py`, reports its hardware profile into `homelab-iac/hardware/pi4-worker-01.yaml`, and feeds into the topology visualization via `lab-runner/topology.py`. Its current throttled CPU state (1100 MHz vs. 1500 MHz max) and lack of persistent storage suggest it is either idle or running a minimal workload at probe time.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:07 UTC.*
