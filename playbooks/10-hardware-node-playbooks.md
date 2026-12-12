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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1800 MHz (currently scaled to 1000 MHz). Uses a small 7.4 GB mmcblk0 card with no active zram. Ethernet on `eth0` at 1000 Mb/s.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance. Pi 4 Model B Rev 1.5, 4× Cortex-A72 @ 1500 MHz. Ethernet on `eth0` at 1000 Mb/s. Also has a USB gadget interface (`usb0`) and Wi-Fi (`wlan0`), both currently down.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. NVIDIA Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores at 2201 MHz and an integrated Orin GPU (driver `nvgpu`, version 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver info |
| `block_devices` | Storage devices, sizes, interfaces |
| `nic_lines` | Network interfaces, MACs, drivers, speed |
| `probed_utc` | Timestamp of last auto-probe |

These files are consumed by Ansible's dynamic inventory and by the `profile_infra.yaml` registry, which maps each node to its roles, services, and expected state.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node runs Alpine Linux and is provisioned via a dedicated Ansible playbook. Key tasks:

- **Package installation** — Uses `community.general.apk` to install baseline packages: `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `py3-pip`, `sudo`, and others.
- **Sudoers configuration** — Ensures `/etc/sudoers.d` is included and grants passwordless sudo to user `maynard` and the `wheel` group.
- **Service management** — Enables and starts essential OpenRC services: `sshd`, `acpid`, and `syslog`.

The playbook targets `hosts: appliance` with `become: true` (root escalation).

### Profile Infrastructure Registry (`profile_infra.yaml`)

This file acts as the **service-level source of truth** for each node. It defines:

- **Roles** — What the node is responsible for (e.g., `control-plane`, `ansible-orchestrator`).
- **Services** — Named services with ports, systemd units, and expected state. For example, `ai-master` runs `raphael-web.service` on port `8090` in an `enabled`/`running` state.
- **Drift detection** — Compares `defined` state against `detected` state to flag configuration drift.

---

## How It All Wires Together

1. **Hardware probing** — Each node's hardware is auto-probed and written to its YAML file under `homelab-iac/hardware/`.
2. **Inventory consumption** — Ansible reads these YAML files to build its inventory, knowing each node's IP, capabilities, and role.
3. **Playbook targeting** — Playbooks target specific hosts (e.g., `hosts: appliance`) and apply configuration via modules like `community.general.apk`, `ansible.builtin.copy`, and `ansible.builtin.service`.
4. **Profile validation** — `profile_infra.yaml` defines expected services and roles; drift detection compares defined vs. detected state to ensure nodes match their intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's NIC details (MAC, driver, speed) are captured in hardware YAML files for inventory and troubleshooting. |
| **YAML** | YAML Ain't Markup Language | Human-readable data format used for all hardware inventory files and Ansible variables. |
| **ZRAM** | Compressed RAM Block Device | `pihole` uses 2 GB zram swap to extend limited physical RAM—critical for DNS caching workloads. |
| **BIOS** | Basic Input/Output System | Firmware version tracked in hardware files (e.g., Jetson BIOS `36.4.7`) to ensure compatibility. |
| **NUMA** | Non-Uniform Memory Access | CPU topology detail; all homelab nodes are single-NUMA, simplifying scheduling. |
| **MAC** | Media Access Control | Unique hardware address for each NIC, recorded for network inventory and DHCP reservations. |
| **IaC** | Infrastructure as Code |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:05 PM EST.*
