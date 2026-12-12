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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores clocked up to 1800 MHz (currently scaling at 56%, running at 1000 MHz). Has a small 7.4 GB mmcblk0 card and no active zram. Used for testing playbooks, services, and configurations before promoting them to other nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Runs a minimal package set managed via `apk` (Alpine's package manager). Equipped with `dnsmasq`, `iptables`, `openssh`, `openssl`, Python 3 tooling, and git. Has three NICs: `eth0` (up, 1000 Mb/s), `usb0` (down, configfs gadget), and `wlan0` (down).

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. NVIDIA Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores at 2201 MHz and an integrated Orin GPU (nvgpu driver 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, interfaces |
| `nic_lines` | Network interfaces, MAC, speed, driver |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by Ansible's dynamic inventory and by `profile_infra.yaml`, which maps each node to its roles, services, and expected state. The profile system tracks **defined vs. detected** state and flags **drift** when reality diverges from intent.

---

## The Appliance Provisioning Playbook

The `appliance.yml` playbook is the canonical example of how nodes are provisioned. It targets the `appliance` host with `become: true` (root escalation) and performs these steps:

1. **Install baseline packages** via `community.general.apk` — includes `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `py3-pip`, `py3-virtualenv`, and more.
2. **Configure sudoers** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then drops a file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group.
3. **Enable and start OpenRC services** — `sshd`, `acpid`, and `syslog` are set to `enabled: true` and `state: started`.

This playbook demonstrates the homelab's philosophy: minimal, declarative, and reproducible. The `appliance` node runs Alpine Linux with OpenRC (not systemd), so service management uses the `ansible.builtin.service` module which auto-detects the init system.

---

## Profile Infrastructure & Drift Detection

The `profile_infra.yaml` file maps each registered node to:

- **Roles** — what the node is *defined* to do vs. what it's *detected* doing (e.g., `control-plane`, `ansible-orchestrator`).
- **Services** — expected systemd units, ports, and state (e.g., `raphael-web.service` on port `8090`).
- **Status & Drift** — a three-way comparison of `defined`, `detected`, and `future` states. When drift is `none`, the node matches its profile exactly.

The `ai-master` profile (the orchestration node) runs `raphael-web.service` on port 8090 and carries the roles of `control-plane` and `ansible-orchestrator`. This is the node that drives all other provisioning.

---

## How It All Wires Together

1. **Hardware probe** scripts run on each node, writing structured YAML to `homelab-iac/hardware/<hostname>.yaml`.
2. **Ansible inventory** reads these files to know what nodes exist, their IPs, and their capabilities.
3. **`profile_infra.yaml`** declares the desired state (roles, services, ports) for each node.
4. **Playbooks** (like `appliance.yml`) are executed from the orchestrator node to converge reality toward declared state.
5. **Drift detection** compares defined vs. detected state and surfaces discrepancies.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | Each node

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:10 PM EST.*
