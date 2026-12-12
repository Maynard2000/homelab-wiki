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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores (max 1800 MHz, currently scaling at 56% / 1000 MHz). Has a small 7.4 GB mmcblk0 card and no active zram. Used for testing new services, playbooks, and configurations before promoting them to production nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores at 1500 MHz. Runs a minimal package set and provides focused utility services.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference and orchestration node. The Jetson AGX Orin Developer Kit packs 12× Cortex-A78AE cores at 2201 MHz and an integrated Orin GPU (nvgpu driver 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, interfaces |
| `nic_lines` | Network interfaces, MAC, driver, speed |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by Ansible's dynamic inventory and by the `profile_infra.yaml` file, which maps each node to its defined roles, services, and status. For example, `profile_infra.yaml` records that `pihole` is registered with an SSH endpoint and hardware specs pulled from its inventory file.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node is provisioned via an Ansible playbook that configures it as a lightweight Alpine Linux system. Key details:

- **User:** `maynard` is created with passwordless sudo access (via `/etc/sudoers.d/wheel`).
- **Packages installed:** `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `py3-pip`, `py3-virtualenv`, `sudo`, and other essentials.
- **Services enabled:** `sshd`, `acpid`, and `syslog` are started and set to enabled via OpenRC.
- **Sudoers validation:** All sudoers changes are validated with `visudo -cf` to prevent lockouts.

The playbook uses `community.general.apk` (Alpine's package manager) and standard `ansible.builtin` modules. It runs with `become: true` (root escalation).

### Other Nodes

The `pihole`, `sandbox`, and `agx-orin` nodes are provisioned through their respective Ansible playbooks (not shown in the current canonical files). Their hardware inventory YAMLs confirm they are actively probed and registered in the infrastructure profile.

---

## How It All Wires Together

1. **Hardware probing** populates the YAML files under `homelab-iac/hardware/` with live specs (CPU, memory, NICs, block devices).
2. **`profile_infra.yaml`** references these inventory files via variable interpolation (e.g., `${INVENTORY.pihole.ip}`) and defines each node's roles, services, and expected state.
3. **Ansible playbooks** target nodes by hostname from the inventory, applying configuration declaratively.
4. **Drift detection** is built into the profile: each node has `defined` vs. `detected` state for services and roles, enabling comparison to catch configuration drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's NICs (eth0, wlan0, usb0) are tracked in hardware YAMLs for network provisioning. |
| **YAML** | YAML Ain't Markup Language | The format for all hardware inventory files and Ansible variables. |
| **BIOS** | Basic Input/Output System | Firmware version tracked on the Jetson (`36.4.7-gcid-42132812`). |
| **NUMA** | Non-Uniform Memory Access | CPU/memory topology detail captured in CPU lines; relevant for performance tuning. |
| **MAC** | Media Access Control | Hardware address of each NIC, used for DHCP reservations and network identity. |
| **SSHD** | Secure Shell Daemon | Enabled on all nodes for remote access and Ansible communication. |
| **IaC** | Infrastructure as Code | The entire `homelab-iac/` repo—playbooks + inventory YAMLs—is the homelab's IaC. |
| **DNS** | Domain Name System | The `pihole` node's core function; `dnsm

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:59 PM EST.*
