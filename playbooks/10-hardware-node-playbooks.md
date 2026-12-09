# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of nodes—three Raspberry Pi 4s and two NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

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
- **appliance** (`192.168.1.167`) — Lightweight Alpine-based utility node. Runs `dnsmasq`, `iptables`, and baseline tooling. Uses `bcmgenet` on `eth0` at 1000 Mb/s.

### NVIDIA Jetson Nodes

- **orin-nano** (`192.168.1.116`) — Jetson Orin NX Dev Kit. 8× Cortex-A78AE cores. Used for GPU-accelerated inference workloads.
- **agx-orin** (`192.168.1.128`) — Jetson AGX Orin Dev Kit. 12× Cortex-A78AE cores, 32 GB memory, NVMe storage, running Ubuntu 26.04.1 LTS. Primary LLM inference node.

---

## Services on `agx-orin` (`192.168.1.128`)

| Service | Port | Systemd Unit | State |
|---|---|---|---|
| qwen2.5-32b | 8080 | `qwen2.5-32b.service` | enabled |
| qwen2.5-vl-7b | 8082 | `qwen2.5-vl-7b.service` | enabled |

- **qwen2.5-32b** — Large language model serving endpoint on port 8080.
- **qwen2.5-vl-7b** — Vision-language model on port 8082 for multimodal inference.

---

## Hardware Inventory Files

Each node's YAML under `homelab-iac/hardware/` captures:

- **system** — Device tree model (e.g., `Raspberry Pi 4 Model B Rev 1.5`)
- **cpu_lines** — Architecture, core count, clock speeds, NUMA topology
- **block_devices** — Storage devices with size and type (mmc, zram)
- **nic_lines** — Network interfaces with MAC, driver, speed, and state
- **probed_utc** — Timestamp of last hardware probe

These files are auto-generated and feed Ansible's inventory, ensuring playbooks always target accurate hardware specs.

---

## Provisioning Playbook: `appliance.yml`

The `appliance` node is provisioned via an Ansible playbook that:

1. **Installs baseline packages** via `community.general.apk` (Alpine package manager): `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `python3`, `sudo`, and others.
2. **Configures sudoers** — Ensures `/etc/sudoers.d` is included and grants passwordless sudo to user `maynard` and the `wheel` group.
3. **Enables OpenRC services** — `sshd`, `acpid`, and `syslog` are enabled and started.

The playbook targets `hosts: appliance` with `become: true` for root privileges.

---

## How It All Wires Together

1. **Hardware probing** generates YAML files with live specs (CPU, NICs, storage).
2. **Ansible inventory** reads these YAMLs to determine node capabilities and roles.
3. **Playbooks** (like `appliance.yml`) apply role-specific configuration—packages, services, users.
4. **Systemd/OpenRC units** manage long-running services (LLM inference on Jetsons, DNS on Pi-hole).
5. **Network topology** — All nodes communicate over `eth0` at gigabit speeds on the `192.168.1.0/24` subnet.

The system is fully declarative: hardware state is probed, inventory is generated, and playbooks enforce desired configuration. Drift detection compares defined vs. detected service states to flag discrepancies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:35 AM EST.*
