# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of nodes—three Raspberry Pi 4s and one NVIDIA Jetson AGX Orin—managed entirely through Ansible playbooks and hardware inventory YAML files under `homelab-iac/hardware/`. This page documents what each node is, what's installed on it, and how provisioning is wired together.

> **Note:** `orin-nano` (`192.168.1.116`) has been removed from the live inventory and is no longer provisioned. A desktop node `maynard-Z170N-Gaming-5` (`192.168.1.103`) exists in inventory but is not managed by these Pi-oriented playbooks.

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

- **pihole** (`192.168.1.2`) — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **sandbox** (`192.168.1.99`) — General-purpose experiment node. Same Pi 4 form factor but clocked slightly higher at 1800 MHz, with a 7.4 GB mmcblk0 card. Uses an immutable overlayroot filesystem; the `reset_sandbox` tool (added in recent commits) performs a verified boot-timestamp reset via `homelab-iac` inventory, confirming the overlay reverts cleanly.
- **appliance** (`192.168.1.167`) — Lightweight Alpine Linux appliance node. Runs `dnsmasq` for DNS/DHCP, `iptables` for firewalling, and a minimal toolchain (Python 3, git, curl, OpenSSH). Managed via OpenRC init (not systemd).

### NVIDIA Jetson

- **agx-orin** (`192.168.1.128`) — Jetson AGX Orin Dev Kit running Ubuntu 22.04.5. 12× Cortex-A78AE cores with integrated Orin nvgpu. 30.0 GB RAM. Serves as the primary AI/ML compute node.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node is provisioned via a dedicated Ansible playbook that:

1. **Installs baseline Alpine packages** using `community.general.apk` — includes `bash`, `curl`, `dnsmasq`, `iptables`, `openssh`, `python3`, `git`, `openssl`, and supporting utilities.
2. **Configures passwordless sudo** for user `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`, validated with `visudo -cf`.
3. **Enables essential OpenRC services**: `sshd`, `acpid`, and `syslog`.

The playbook targets `hosts: appliance` with `become: true`, running entirely over SSH on port 22.

### Sandbox Reset Tool

Recent commits added a `reset_sandbox` tool to the mutating-tools confirmation gate. It:

- Passes the `homelab-iac` `inventory.ini` to identify the sandbox node.
- Verifies the boot timestamp changes after reset, confirming the immutable overlayroot was wiped and the node rebooted fresh.
- Is gated behind a confirmation step to prevent accidental resets.

---

## How It's Wired Together

- **Inventory source of truth:** `homelab-iac/hardware/*.yaml` files are auto-probed and feed Ansible's inventory. The live inventory is accessed via `read_inventory` (not a static `inventory.json`).
- **Network:** All nodes sit on a flat `192.168.1.0/24` network. The VLAN toggle switch must remain OFF.
- **Storage policy:** Stateful databases stay on local USB SSDs on `family-pi`. Bulk media goes to SeaweedFS S3/Filer. Worker Pis PXE-boot diskless from `pihole-pi`.
- **Recent renames:** `pi4-worker-01` was renamed to `worker-01` in telemetry metadata, triage, and inventory (commit `da25942`).
- **Watchdog:** A 180-second background hang-watchdog is wired into task heartbeats and the ticket engine (commit `5bd72a6`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:14 PM EST.*
