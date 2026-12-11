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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores clocked up to 1800 MHz. Currently running at 56% CPU scaling (1000 MHz). Has a small 7.4 GB mmcblk0 card with zram0 allocated at 0 B. Used for testing playbooks, services, and configurations before promoting them to other nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Runs a minimal package set managed via `apk` (Alpine's package manager). NICs: `eth0` (up, 1000 Mb/s, `bcmgenet`), `usb0` (down, `configfs-gadget.pi4_appliance`), and `wlan0` (down, `brcmfmac`).

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. NVIDIA Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (nvgpu driver, version 540.4.0). BIOS version 36.4.7. This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds, NUMA topology |
| `gpu_lines` | GPU model and driver version (if present) |
| `block_devices` | Storage devices, sizes, rotation type |
| `nic_lines` | Network interfaces, state, speed, MAC, driver |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by `profile_infra.yaml`, which maps each node to its registered endpoint (IP, SSH port, FQDN), hardware specs, defined roles, and running services. For example, `pihole` is registered with its endpoint details pulled from inventory variables (`${INVENTORY.pihole.ip}`, `${INVENTORY.pihole.ssh_port}`, `${INVENTORY.pihole.fqdn}`).

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node is provisioned via an Ansible playbook that targets `hosts: appliance` with `become: true` (root escalation). Key details:

**User & Sudo Configuration:**
- Creates/configures user `maynard` with passwordless sudo via `/etc/sudoers.d/wheel`
- The `wheel` group also gets passwordless sudo
- `Defaults:maynard !requiretty` ensures Ansible tasks run without TTY requirements
- Sudoers file is validated with `visudo -cf %s` before applying

**Packages Installed (via `community.general.apk`):**
- Core: `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv`
- Networking: `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl`
- System: `dosfstools`, `e2fsprogs`, `sudo`

**Services Enabled (via OpenRC):**
- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event daemon (power button handling)
- `syslog` — System logging

> **Important:** The appliance runs **Alpine Linux** with **OpenRC** (not systemd). This is why the playbook uses `ansible.builtin.service` with OpenRC-style service names rather than systemd units.

### Other Nodes

The `pihole`, `sandbox`, and `agx-orin` nodes are provisioned through their own playbooks (not shown in the current canonical files). The `profile_infra.yaml` confirms that `pihole` is registered and active, with its endpoint and hardware specs wired into the inventory system.

---

## How It All Wires Together

1. **Hardware probing** generates YAML files in `homelab-iac/hardware/` with live specs from each node.
2. **`profile_infra.yaml`** consumes these hardware files and maps each node to its roles, services, and status (defined vs. detected vs. drift).
3. **Ansible playbooks** (like `appliance.yml`) target nodes by hostname from the inventory, apply packages, configure users, and enable services.
4. **Drift detection** is built in: `profile_infra.yaml` tracks `defined` vs. `detected` state for services and roles, flagging any divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's `nic_lines` capture NIC state, speed, MAC, and driver—critical for network troubleshooting |
| **NUMA

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:34 PM EST.*
