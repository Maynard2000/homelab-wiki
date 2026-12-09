# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of ARM64 nodes—three Raspberry Pi 4s and two NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

---

## Node Inventory

| Node (`hostname` / `IP`) | Hardware | CPU | Cores |
|---|---|---|---|
| `pihole` (`192.168.1.2`) | Pi 4 Model B Rev 1.1 | Cortex-A72 @ 1500 MHz | 4 |
| `sandbox` (`192.168.1.99`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1800 MHz | 4 |
| `appliance` (`192.168.1.167`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1500 MHz | 4 |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX Dev Kit | Cortex-A78AE @ 1984 MHz | 8 |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin Dev Kit | Cortex-A78AE @ 2201 MHz | 12 |

All nodes are `aarch64`. Each has a corresponding hardware inventory file under `homelab-iac/hardware/` (e.g., `agx-orin.yaml`, `orin-nano.yaml`, `sandbox.yaml`, `pihole.yaml`, `appliance.yaml`). These files serve as the **sole source of truth** for live hardware specs—capturing system vendor, board model, BIOS version, CPU topology, GPU info, block devices, and NIC details. They are auto-probed (timestamps like `probed_utc: '2026-12-06T08:51:43Z'` confirm this) and feed into Ansible's inventory system.

---

## What Each Node Does

### Raspberry Pi 4 Nodes

- **pihole** (`192.168.1.2`) — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **sandbox** (`192.168.1.99`) — General-purpose experiment node. Same Pi 4 form factor but clocked slightly higher at 1800 MHz, with a 7.4 GB mmcblk0 card and 2 GB zram swap.
- **appliance** (`192.168.1.167`) — Lightweight Alpine Linux appliance node. Runs `dnsmasq`, `iptables`, and a minimal package set. Uses OpenRC (not systemd) for service management.

### NVIDIA Jetson Nodes

- **orin-nano** (`192.168.1.116`) — Jetson Orin NX Dev Kit with 8× Cortex-A78AE cores.
- **agx-orin** (`192.168.1.128`) — Jetson AGX Orin Dev Kit with 12× Cortex-A78AE cores, 32 GB memory, NVMe storage, and the AGX Orin GPU accelerator. Runs Ubuntu 26.04.1 LTS. Hosts two LLM inference services:
  - `qwen2.5-32b.service` on port **8080** (enabled)
  - `qwen2.5-vl-7b.service` on port **8082** (enabled)

---

## Hardware Inventory Files

Each node's YAML under `homelab-iac/hardware/` captures:

- **System model** (`dt_model` field)
- **CPU topology** — architecture, core count, clock speeds, NUMA layout
- **Block devices** — storage size and type (mmc, NVMe)
- **NIC details** — interface state, link speed, MAC address, kernel driver
- **Probe timestamp** — confirms auto-discovery ran

These files are consumed by Ansible's inventory system to drive playbook targeting and variable resolution.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node runs **Alpine Linux** and is provisioned via a dedicated Ansible playbook. Key details:

**Packages installed:**
- `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv`
- `dnsmasq`, `iptables` (networking)
- `openssh`, `openssh-client`, `openssl` (remote access)
- `dosfstools`, `e2fsprogs` (filesystem tools)
- `sudo`

**Configuration tasks:**
- Passwordless sudo for user `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`
- OpenRC services enabled and started: `sshd`, `acpid`, `syslog`

The playbook uses `community.general.apk` (Alpine's package manager) and targets `hosts: appliance` with `become: true` for root privileges.

### Network Interfaces

All three Pi 4 nodes share a common NIC pattern:

| Node | Primary NIC | Driver | Speed |
|---|---|---|---|
| `pihole` (`192.168.1.2`) | `eth0` | `bcmgenet` | 1000 Mb/s |
| `sandbox` (`192.168.1.99`) | `eth0` | `bcmgenet` | 1000 Mb/s |
| `appliance` (`192.168.1.167`) | `eth0` | `bcmgenet` | 1000 Mb/s |

Each node also has a `wlan0` interface (driver `brcmfmac`) currently in `down` state. The `appliance` node additionally exposes a `usb0` gadget interface (`configfs-gadget.pi4_appliance`), also down.

---

## How It All Wires Together

1. **Hardware probing** runs on each node, writing specs into `homelab-iac/hardware/<hostname>.yaml`.
2. **Ansible inventory** reads these YAML files, making node metadata available as variables.
3. **Playbooks** target nodes by hostname and apply role-specific configuration (packages, services, users).
4. **Service management** varies by OS: the Pi appliance uses **OpenRC** (`service` module), while the Jetson nodes use **systemd** (`.service` units for LLM inference).
5. **Data flow**: The `agx-orin` node at `192.168.1.128` serves as the primary inference endpoint, exposing model APIs on ports 8080 and 8082 for downstream consumers in the homelab.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:29 AM EST.*
