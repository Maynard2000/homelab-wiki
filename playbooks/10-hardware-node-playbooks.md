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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores clocked up to 1800 MHz. Currently running at 56% CPU scaling (1000 MHz). Has a small 7.4 GB mmcblk0 card and no active zram. Used for testing playbooks, services, and configurations before promoting them to other nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Runs a minimal package set (see below) and provides focused utility services.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. NVIDIA Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (nvgpu driver 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, type |
| `nic_lines` | Network interfaces, MAC, driver, speed |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by Ansible's dynamic inventory and by the `profile_infra.yaml` file, which maps each node to its roles, services, and expected state.

---

## The Appliance Provisioning Playbook

The `appliance.yml` playbook is the canonical provisioning script for the `appliance` node. It runs as root (`become: true`) and performs these steps:

1. **Install baseline packages** via `community.general.apk` (Alpine's package manager):
   - `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv`
   - `dnsmasq` (lightweight DNS/DHCP)
   - `iptables` (firewall rules)
   - `openssh`, `openssh-client`, `openssl`
   - `dosfstools`, `e2fsprogs` (filesystem utilities)
   - `sudo`

2. **Configure sudo access** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file granting passwordless sudo to user `maynard` and the `wheel` group.

3. **Enable and start OpenRC services** — `sshd`, `acpid`, and `syslog` are enabled at boot and started immediately.

> **Key detail:** The appliance runs **Alpine Linux** with **OpenRC** (not systemd), making it distinct from the other nodes. The playbook uses `community.general.apk` instead of `apt` or `dnf`.

---

## Profile Infrastructure Mapping

The `profile_infra.yaml` file ties hardware to roles and services. For example, the `ai-master` profile (which maps to `agx-orin`) defines:

- **Roles:** `control-plane`, `ansible-orchestrator`
- **Service:** `raphael-web` on port `8090` via `raphael-web.service` (systemd unit, enabled and running)
- **Status:** Active with no drift between defined and detected state

Each node's endpoint is resolved through inventory variables (`${INVENTORY.<node>.ip}`, `${INVENTORY.<node>.ssh_port}`, `${INVENTORY.<node>.fqdn}`), keeping the profile file DRY and portable.

---

## How Provisioning Is Wired Together

1. **Hardware probe** → Writes structured YAML to `homelab-iac/hardware/<node>.yaml`
2. **Ansible inventory** → Reads hardware YAMLs + `profile_infra.yaml` to build the host list with variables
3. **Playbooks** (e.g., `appliance.yml`) → Target specific hosts, install packages, configure services
4. **Drift detection** → `profile_infra.yaml` compares `defined` vs `detected` state; any mismatch is flagged as drift

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node's `nic_lines` entry documents its NIC driver, MAC, and link speed—critical for network troubleshooting |
| **YAML** | YAML Ain't Markup Language | The format for all hardware inventory files and Ansible variables |
| **YAML** | — | Human-readable data serialization used for hardware specs and profiles |
| **DRY** | Don't Repeat Yourself | `profile_infra.yaml` uses `${INVENTORY.*}` variables to avoid duplicating IPs/ports |
| **MAC** | Media Access Control | Hardware address listed in

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:34 AM EST.*
