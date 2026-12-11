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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1800 MHz, a small 7.4 GB mmcblk0 card, and no zram configured. Used for testing playbooks, services, and configurations before promoting them to production nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance. Runs `dnsmasq`, `iptables`, and a minimal package set. Designed as a network utility node (DNS/DHCP/firewall). Uses `bcmgenet` on `eth0` at 1000 Mb/s. Also has a USB gadget interface (`usb0`) driven by `configfs-gadget.pi4_appliance` and a `wlan0` radio (`brcmfmac`), both currently down.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. The Jetson AGX Orin Developer Kit packs 12× Cortex-A78AE cores at 2201 MHz and an integrated Orin GPU (nvgpu driver, version 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware, probed at boot or on-demand:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, type |
| `nic_lines` | Network interfaces, MAC, speed, driver |
| `probed_utc` | Timestamp of last hardware probe |

These files feed into `profile_infra.yaml`, which maps each node to its **roles** (e.g., `control-plane`, `ansible-orchestrator`), **services** (e.g., `raphael-web` on port `8090`), and **status** (active/drift detection). The profile system compares defined vs. detected state to surface configuration drift.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node is provisioned via an Ansible playbook targeting Alpine Linux. Key steps:

1. **Baseline packages** — Installs `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `sudo`, and related tooling via `community.general.apk`.
2. **Sudoers configuration** — Ensures `/etc/sudoers.d` is included and grants passwordless sudo to user `maynard` and the `wheel` group.
3. **OpenRC services** — Enables and starts `sshd`, `acpid`, and `syslog` as the baseline service set.

The playbook uses `become: true` (privilege escalation) and targets the `appliance` host group.

### Profile-Driven Orchestration

The `profile_infra.yaml` file defines each node's expected state:

- **Roles**: `control-plane` and `ansible-orchestrator` are assigned to the orchestrator node.
- **Services**: `raphael-web` is defined on port `8090` with a systemd unit (`raphael-web.service`), expected to be `enabled` and `running`.
- **Drift detection**: The profile compares `defined` vs. `detected` state. Current drift is reported as `none` across all tracked nodes.

---

## How It All Wires Together

1. **Hardware probing** populates YAML files in `homelab-iac/hardware/`.
2. **`profile_infra.yaml`** references these files via `${INVENTORY.<node>.<field>` variables, mapping hardware to roles and services.
3. **Ansible playbooks** (like `appliance.yml`) target specific host groups and enforce desired state.
4. **Drift detection** in the profile layer flags any divergence between defined and detected configurations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's `nic_lines` capture NIC details (MAC, speed, driver) for inventory tracking. |
| **YAML** | Yet Another Markup Language | All hardware inventories and Ansible configs use YAML as the data format. |
| **BIOS** | Basic Input/Output System | Firmware version tracked in `agx-orin.yaml` (`bios_version: 36.4.7`). |
| **NUMA** | Non-Uniform Memory Access | CPU topology detail in `cpu_lines`; relevant for performance tuning on multi-core nodes. |
| **MAC** | Media Access Control | Hardware address listed per NIC; used for DHCP reservations and network identification. |
| **DHCP** | Dynamic Host Configuration Protocol | `dnsmasq` on `appliance` can serve DHCP alongside DNS. |
| **DNS** | Domain Name System | Core function of

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:02 AM EST.*
