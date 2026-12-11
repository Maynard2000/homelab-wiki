# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of four nodes—three Raspberry Pi 4s and one NVIDIA Jetson AGX Orin—managed entirely through Ansible playbooks and hardware inventory YAML files under `homelab-iac/hardware/`. This page documents what each node is, what's installed on it, and how provisioning is wired together.

> **Note:** `orin-nano` (`192.168.1.116`) has been removed from the live inventory and is no longer provisioned. Its hardware file (`orin-nano.yaml`) still exists in the repo for reference but is not targeted by any active playbook.

---

## Node Inventory

| Node (`hostname` / `IP`) | Hardware | CPU | Cores |
|---|---|---|---|
| `pihole` (`192.168.1.2`) | Pi 4 Model B Rev 1.1 | Cortex-A72 @ 1500 MHz | 4 |
| `sandbox` (`192.168.1.99`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1800 MHz | 4 |
| `appliance` (`192.168.1.167`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1500 MHz | 4 |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin Dev Kit | Cortex-A78AE @ 2201 MHz | 12 |

All nodes are `aarch64`. Each has a corresponding hardware inventory file under `homelab-iac/hardware/` (e.g., `agx-orin.yaml`, `sandbox.yaml`, `pihole.yaml`, `appliance.yaml`). These files serve as the **sole source of truth** for live hardware specs—capturing system vendor, board model, CPU topology, GPU info, block devices, and NIC details. They are auto-probed (timestamps like `probed_utc: '2026-12-06T08:51:43Z'` confirm this) and feed into Ansible's inventory system.

---

## What Each Node Does

### Raspberry Pi 4 Nodes

- **`pihole` (`192.168.1.2`)** — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores clocked up to 1800 MHz. Currently running at 56% CPU scaling (1000 MHz). Has a small 7.4 GB mmcblk0 card with zram0 allocated at 0 B (swap disabled or unused).
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Equipped with `dnsmasq`, `iptables`, and a USB gadget interface (`usb0` via `configfs-gadget.pi4_appliance`) for appliance-style network bridging.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference and orchestration node. Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (driver `nvgpu`, version 540.4.0). Runs the `raphael-web` service on port **8090** as a systemd unit (`raphael-web.service`), fulfilling roles of **control-plane** and **ansible-orchestrator**.

---

## Provisioning Architecture

### Hardware Inventory Files

Each node's hardware YAML (e.g., `pihole.yaml`, `sandbox.yaml`, `appliance.yaml`, `agx-orin.yaml`) is auto-probed and stores:

- **System info** — vendor, board model, BIOS version/date
- **CPU topology** — architecture, core count, clock speeds, NUMA layout
- **GPU lines** — GPU model and driver info (only `agx-orin` has a GPU)
- **Block devices** — storage devices, sizes, and rotation type
- **NIC lines** — interface state, speed, MAC address, and kernel driver
- **Probe timestamp** — `probed_utc` for freshness tracking

These files feed into `profile_infra.yaml`, which uses variable interpolation (e.g., `${INVENTORY.pihole.ip}`) to build a unified infrastructure profile consumed by Ansible.

### Ansible Playbooks

The `appliance.yml` playbook demonstrates the provisioning pattern:

- **Package management** — Uses `community.general.apk` to install baseline packages (bash, curl, dnsmasq, git, iptables, openssh, python3, etc.)
- **User & sudo configuration** — Creates user `maynard` with passwordless sudo via `/etc/sudoers.d/wheel`
- **Service management** — Enables and starts OpenRC services (`sshd`, `acpid`, `syslog`)

The `agx-orin` node runs `raphael-web.service` on port 8090 and is registered in `profile_infra.yaml` with defined roles (`control-plane`, `ansible-orchestrator`) and zero drift between defined and detected state.

### Data Flow

1. Hardware probe scripts populate `homelab-iac/hardware/*.yaml`
2. `profile_infra.yaml` interpolates inventory variables into a unified profile
3. Ansible playbooks target nodes by hostname, applying packages, services, and configuration
4. systemd units (e.g., `raphael-web.service`) run persistent services on provisioned nodes

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's NIC details (driver, speed, MAC) are probed and stored for network troubleshooting |
| **NUMA** | Non-Uniform Memory Access | CPU topology detail; all homelab nodes are single-NUMA, simplifying scheduling |
| **YAML** | YAML Ain't Markup Language | Hardware inventory and Ansible configs use YAML for human-readable structure |
| **ZRAM** | Compressed RAM Block Device | `pihole` uses 2 GB zram swap to extend limited physical RAM |
| **MAC** | Media Access Control | Unique hardware address per NIC, captured during probing for inventory tracking |
| **BIOS** | Basic Input/Output System | Firmware version tracked on `agx-orin` (36.4.7) for compatibility auditing |
| **GPU** | Graphics Processing Unit | `agx-orin` has an Orin GPU for AI inference workloads |
| **SSH** | Secure Shell | Remote access protocol; `sshd` is enabled on all provisioned nodes |
| **DNS** | Domain Name System | `pihole` acts as a DNS sinkhole; `appliance` runs `dnsmasq` for local DNS |
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo treats hardware specs and playbooks as version-controlled code |
| **ML** | Machine Learning | `agx-orin` serves as the AI/ML inference node with GPU acceleration |
| **PID** | Process IDentifier | systemd units like `raphael-web.service` manage process lifecycle |
| **RAM** | Random Access Memory | Core hardware spec tracked in every inventory file |
| **CPU** | Central Processing Unit | Core count and clock speed define

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:20 PM EST.*
