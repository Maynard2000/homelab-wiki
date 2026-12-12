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
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 cores clocked up to 1800 MHz (currently scaling at 56%, running at 1000 MHz). Has a small 7.4 GB mmcblk0 card with no active zram. Used for testing playbooks, services, and configurations before promoting them to other nodes.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance node. Pi 4 Model B Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Runs a minimal package set provisioned via `appliance.yml` (see below). Equipped with `dnsmasq` for DNS/DHCP, `iptables` for firewalling, and a USB gadget interface (`usb0`) driven by `configfs-gadget.pi4_appliance` for headless management.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (nvgpu driver, version 540.4.0). This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a snapshot of the node's hardware as probed by a discovery script. Key fields include:

| Field | Purpose |
|---|---|
| `hostname` / `ip` | Node identity and network address |
| `system.dt_model` | Board model string |
| `cpu_lines` | Architecture, core count, clock speeds |
| `block_devices` | Storage devices and sizes |
| `nic_lines` | Network interfaces, MACs, drivers |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by Ansible's dynamic inventory and by `profile_infra.yaml`, which maps each node to its defined roles, services, and expected state. The profile system tracks **drift**—comparing defined vs. detected state—and currently reports `drift: none` for all active nodes.

---

## The Appliance Playbook (`appliance.yml`)

The `appliance` node runs Alpine Linux and is provisioned by a dedicated Ansible playbook. Here's what it does:

1. **Baseline packages** — Installs a curated set via `community.general.apk`: `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `sudo`, and supporting libraries (`py3-pip`, `py3-virtualenv`, `e2fsprogs`, `dosfstools`).
2. **Sudoers configuration** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then drops a file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group.
3. **OpenRC services** — Enables and starts three core services: `sshd` (remote access), `acpid` (power button handling), and `syslog` (system logging).

The playbook targets `hosts: appliance` with `become: true` (root escalation), keeping it simple and idempotent.

---

## Profile Infrastructure (`profile_infra.yaml`)

The `profile_infra.yaml` file acts as a **declarative state manifest** for each node. For each registered node it defines:

- **Endpoint** — IP address, SSH port, FQDN (pulled from inventory variables like `${INVENTORY.pihole.ip}`).
- **Roles** — What the node is expected to do (e.g., `control-plane`, `ansible-orchestrator`).
- **Services** — Named services with ports, systemd units, and desired state (e.g., `raphael-web` on port `8090` via `raphael-web.service`, state `enabled`).
- **Drift detection** — Compares `defined` vs. `detected` state and flags discrepancies.

This means the homelab doesn't just provision hardware—it continuously validates that running services match the declared intent.

---

## How It All Wires Together

1. **Hardware probe scripts** run on each node, writing YAML snapshots to `homelab-iac/hardware/`.
2. **Ansible inventory** reads these files to know what nodes exist and their specs.
3. **Playbooks** (like `appliance.yml`) target specific hosts and apply configuration.
4. **`profile_infra.yaml`** declares expected roles, services, and state for drift detection.
5. **Recent commits** show active development on the orchestration layer: a 4-phase state machine (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`), watchdog hardening with 2-stage stall abort, and RAG sync improvements including OtterWiki integration and Qdrant vector store synchronization on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:51 PM EST.*
