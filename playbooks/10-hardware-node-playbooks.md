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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1800 MHz, a small 7.4 GB mmcblk0 card, and no active zram. Used for testing playbooks, services, and configurations before promoting them to production nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance. Runs a minimal package set (bash, curl, dnsmasq, iptables, openssh, python3, git) managed via `community.general.apk`. Configured with passwordless sudo for the `maynard` user and `wheel` group. Essential OpenRC services (`sshd`, `acpid`, `syslog`) are enabled at boot.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (driver 540.4.0). This is the most powerful node in the fleet, designed for GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a snapshot of the node's hardware at probe time:

| Field | Purpose |
|---|---|
| `hostname` / `ip` | Node identity and network address |
| `system` | Vendor, board model, BIOS version |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices and sizes |
| `nic_lines` | Network interfaces, MACs, drivers |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by Ansible's dynamic inventory and by the `profile_infra.yaml` file, which maps each node to its defined roles, services, and status. For example, `profile_infra.yaml` references `${INVENTORY.pihole.ip}` and `${INVENTORY.ai-master.*}` variables to build a live profile of each node's expected state versus detected state, with drift tracking.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node is provisioned via a dedicated Ansible playbook targeting `hosts: appliance` with `become: true`. Key tasks:

- **Package installation:** Uses `community.general.apk` to install a curated list of Alpine packages (bash, curl, dnsmasq, iptables, openssh, python3, py3-pip, git, openssl, etc.).
- **Sudoers configuration:** Ensures `/etc/sudoers` includes `/etc/sudoers.d` and creates a drop-in file granting passwordless sudo to `maynard` and the `wheel` group.
- **Service enablement:** Enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Role & Service Mapping (`profile_infra.yaml`)

The `profile_infra.yaml` file defines each node's expected roles and services. For the `ai-master` node (which maps to `agx-orin`), it defines:

- **Roles:** `control-plane`, `ansible-orchestrator`
- **Services:** `raphael-web` on port `8090` via `raphael-web.service` (systemd unit, state: enabled)
- **Drift tracking:** Compares `defined` vs `detected` state to surface configuration drift

---

## How It All Wires Together

1. **Hardware probes** run on each node, writing YAML files to `homelab-iac/hardware/`.
2. **Ansible inventory** reads these YAML files to build the host list with variables (IP, SSH port, FQDN).
3. **`profile_infra.yaml`** maps inventory variables to role definitions, service expectations, and drift detection.
4. **Playbooks** (like `appliance.yml`) target specific hosts and apply configuration via modules (`apk`, `lineinfile`, `copy`, `service`).
5. **Drift detection** compares defined state against detected state, flagging any divergence for remediation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **YAML** | YAML Ain't Markup Language | Human-readable config format used for all hardware inventory files and Ansible variables |
| **NIC** | Network Interface Card | Each node's NIC details (MAC, driver, speed) are probed and recorded for inventory |
| **BIOS** | Basic Input/Output System | Firmware version tracked in hardware files (e.g., Jetson BIOS `36.4.7`) |
| **NUMA** | Non-Uniform Memory Access | CPU topology detail captured in `cpu_lines`; relevant for performance tuning |
| **MAC** | Media Access Control | Hardware address recorded per NIC for network identification |
| **FQDN** | Fully Qualified Domain Name | Referenced in `profile_infra.yaml` for node identity resolution |
| **SSH** | Secure Shell | Remote access protocol; `sshd` is enabled on all provisioned

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:49 AM EST.*
