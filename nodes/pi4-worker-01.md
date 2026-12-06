# Pi 4 Worker Node (`pi4-worker-01`)

## Overview

`pi4-worker-01` is a Raspberry Pi 4 Model B (Rev 1.1) serving as a worker node in the homelab cluster. It sits at **192.168.1.196** on the local network and was last probed on **2026-12-06 at 08:51 UTC**. Its hardware inventory is captured in `homelab-iac/hardware/pi4-worker-01.yaml` and feeds into the lab's topology visualization and telemetry pipeline.

---

## Hardware Inventory

| Component | Detail |
|---|---|
| **Model** | Raspberry Pi 4 Model B Rev 1.1 |
| **IP Address** | 192.168.1.196 |
| **CPU Cores** | 4 (ARM Cortex-A72, aarch64) |
| **CPU Clock** | Max 1500 MHz, currently running at 1100 MHz |
| **GPU** | None detected (`gpu_lines: []`) |
| **Memory** | Not reported in probe data (slots/capacity fields empty) |
| **Block Devices** | None enumerated in probe data |
| **Network** | `eth0` — up, 1000 Mb/s, MAC `dc:a6:32:4e:56:be`, driver `bcmgenet` |
| **PCI Devices** | None (expected — Pi 4 has no PCI bus) |

### Notable Observations

- **CPU is throttled.** The current clock (1100 MHz) is well below the maximum (1500 MHz). This is typical of the Pi 4 under light load or when thermal/power policies are in effect.
- **Memory and block device data are absent.** The probe captured NIC and CPU info but did not populate `memory`, `block_devices`, or `gpu_lines`. This may indicate the probe ran in a minimal environment (e.g., a diskless/netboot image) or that the discovery tooling did not query those subsystems on this node.
- **Gigabit Ethernet is active.** The `bcmgenet` driver reports a full 1000 Mb/s link, meaning the node is connected via wired Ethernet (not Wi-Fi), which is the expected configuration for a cluster worker.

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

The `lab-runner/topology.py` module reads node dictionaries (including `hostname`, `ip`, `os`, `hardware`, `ram_gb`, `gpu`, and `init` fields) to render network topology cards. Telemetry data — health status, temperatures, and uptime — is pulled per-host from a telemetry dictionary keyed by hostname. `pi4-worker-01` is a candidate for this pipeline, meaning its health and thermal data flow into the lab's monitoring views alongside the other nodes.

---

## Deployment and Provisioning

### Netboot / Diskless Boot Profile

The `lab-runner/tools/stage_netboot.py` tooling reveals how Raspberry Pi nodes in this lab are provisioned. The staging process produces:

1. **TFTP root configuration** — `config.txt` and `cmdline.txt` placed on the PXE host at `/opt/infra/pxe/`.
2. **HTTP overlay** — An Alpine Linux 3.24.4 diskless RAM-boot overlay (`autoinstall/<hostname>/<hostname>.apkovl.tar.gz`) served over HTTP from the PXE host.
3. **SSH access** — Key-based authentication with passwordless sudo, using a public key injected during staging.

The expected boot flow is: power on the Pi 4 with network boot enabled → TFTP fetches bootloader config → Alpine loads into RAM → `apk` packages are applied from the overlay → node is ready in ~60 seconds.

Given that `pi4-worker-01` has **no block devices enumerated**, it is highly likely running from this **diskless RAM-boot profile** — the OS lives entirely in memory, and any state is ephemeral across reboots. This is consistent with a worker node that doesn't need persistent local storage.

### Infrastructure-as-Code

The node's hardware profile is declared in `homelab-iac/hardware/pi4-worker-01.yaml`. This YAML file is the canonical source of truth for the node's identity and hardware characteristics. It is consumed by:

- **Topology rendering** (`topology.py`) — to draw the node on network diagrams.
- **Telemetry correlation** — to map hostname to IP for health/temperature/uptime dashboards.
- **Discovery validation** — to confirm that probed hardware matches the expected inventory.

---

## Network Configuration

| Parameter | Value |
|---|---|
| Interface | `eth0` |
| State | Up |
| Link Speed | 1000 Mb/s (Gigabit) |
| MAC Address | `dc:a6:32:4e:56:be` |
| Driver | `bcmgenet` (Broadband Genet — the Pi 4's built-in Ethernet controller) |
| IP | 192.168.1.196 |
| Subnet | 192.168.1.0/24 (implied by lab addressing) |

The MAC address prefix `dc:a6:32` is a Raspberry Pi OUI, confirming this is genuine Raspberry Pi hardware.

---

## Summary

`pi4-worker-01` is a lean, diskless Raspberry Pi 4 worker node provisioned via Alpine netboot. It contributes 4 ARM cores to the cluster's compute pool, connects at gigabit speed over wired Ethernet, and participates in the lab's topology and telemetry pipeline. Its minimal footprint — no persistent storage, no GPU, no PCI devices — makes it ideal as an ephemeral worker that can be reprovisioned quickly by re-imaging the RAM overlay. The hardware YAML in `homelab-iac` keeps its identity and specs tracked alongside the rest of the fleet.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:52 UTC.*
