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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1800 MHz (currently scaling at 1000 MHz / 56%). Has a small 7.4 GB mmcblk0 card and no active zram. Used for testing playbooks, services, and configurations before promoting them to production nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Runs a minimal package set managed via `apk` (Alpine's package manager).

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (nvgpu driver, version 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, type |
| `nic_lines` | Network interfaces, speed, MAC, driver |

These files are **auto-probed** (not hand-written) and include a `probed_utc` timestamp. They feed into `profile_infra.yaml`, which uses variable interpolation (e.g., `${INVENTORY.pihole.ip}`) to build a unified infrastructure profile consumed by Ansible and the `raphael-web` service on port `8090`.

---

## Provisioning: The Appliance Playbook

The `appliance.yml` playbook is the canonical example of how nodes are provisioned. It targets the `appliance` host with `become: true` (root escalation) and performs:

1. **Package installation** — Uses `community.general.apk` to install baseline packages: `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `sudo`, and others.
2. **Sudoers configuration** — Ensures `/etc/sudoers.d` is included and grants passwordless sudo to user `maynard` and the `wheel` group, validated with `visudo -cf`.
3. **Service enablement** — Enables and starts `sshd`, `acpid`, and `syslog` via OpenRC (Alpine's init system, not systemd).

### Key Details

- **User:** `maynard` is the operational user on the appliance node.
- **Init system:** Alpine uses **OpenRC**, not systemd. The playbook uses `ansible.builtin.service` which abstracts the init system.
- **Network:** `eth0` is the primary interface (1000 Mb/s, `bcmgenet` driver). `usb0` and `wlan0` are present but down.

---

## How It All Wires Together

1. **Probe scripts** run on each node, collecting hardware specs and writing them to `homelab-iac/hardware/<hostname>.yaml`.
2. **`profile_infra.yaml`** interpolates these hardware files into a unified infrastructure profile with roles, services, and status.
3. **Ansible playbooks** (like `appliance.yml`) target hosts by inventory group and apply configuration declaratively.
4. **`raphael-web`** (port `8090`, systemd unit `raphael-web.service`) runs on the control-plane node and serves the wiki/profile data.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's `nic_lines` capture NIC details (speed, MAC, driver) for inventory. |
| **YAML** | YAML Ain't Markup Language | The format for all hardware inventory files and Ansible playbooks. |
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo—playbooks + inventory YAMLs—is IaC: infrastructure defined in version-controlled code. |
| **MAC** | Media Access Control | Hardware address of each NIC, captured in inventory for network identification. |
| **BIOS** | Basic Input/Output System | Firmware interface; `agx-orin` reports BIOS version `36.4.7`. |
| **NUMA** | Non-Uniform Memory Access | Memory architecture detail in CPU topology; relevant for performance tuning on multi-core nodes. |
| **SSHD** | Secure Shell Daemon | Remote access service enabled on every node via provisioning playbooks. |
| **ACPI** | Advanced Configuration and Power Interface | Power management service enabled on Alpine appliance. |
| **DNS** | Domain Name System | The `pihole` node's core function—DNS sinkhole

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:19 AM EST.*
