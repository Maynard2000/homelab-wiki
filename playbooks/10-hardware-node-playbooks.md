# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of five ARM64 nodes—three Raspberry Pi 4s and two NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

---

## Node Inventory

| Hostname | IP | Hardware | CPU | Cores | Arch |
|---|---|---|---|---|---|
| `pihole` | 192.168.1.2 | Raspberry Pi 4 Model B Rev 1.1 | Cortex-A72 @ 1500 MHz | 4 | aarch64 |
| `sandbox` | 192.168.1.99 | Raspberry Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1800 MHz | 4 | aarch64 |
| `appliance` | 192.168.1.167 | Raspberry Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1500 MHz | 4 | aarch64 |
| `orin-nano` | 192.168.1.116 | NVIDIA Jetson Orin NX Dev Kit | Cortex-A78AE @ 1984 MHz | 8 | aarch64 |
| `agx-orin` | 192.168.1.128 | NVIDIA Jetson AGX Orin Dev Kit | Cortex-A78AE @ 2201 MHz | 12 | aarch64 |

Each node has a corresponding hardware inventory file under `homelab-iac/hardware/` (e.g., `agx-orin.yaml`, `orin-nano.yaml`, `sandbox.yaml`, `pihole.yaml`, `appliance.yaml`). These files serve as the **sole source of truth** for live hardware specs—capturing system vendor, board model, BIOS version, CPU topology, GPU info, block devices, and NIC details. They are auto-probed (timestamps like `probed_utc: '2026-12-06T08:51:43Z'` confirm this) and feed into Ansible's inventory system.

---

## What Each Node Does

### Raspberry Pi 4 Nodes

- **pihole** — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **sandbox** — General-purpose experiment node. Same Pi 4 form factor but clocked slightly higher at 1800 MHz, with a smaller 7.4 GB card. Used for testing playbooks and workloads before promoting them elsewhere.
- **appliance** — Lightweight Alpine Linux appliance. Runs a minimal package set (see below) and provides focused utility services including DNS via `dnsmasq`.

### NVIDIA Jetson Nodes

- **orin-nano** — Edge AI / inference node. 8× Cortex-A78AE cores at 1984 MHz with an integrated Orin GPU. Hosts the nightly TTS training service (`raphael-tts-nightly-train.service`).
- **agx-orin** — Heavier edge compute node. 12× Cortex-A78AE cores at 2201 MHz, also with Orin GPU. Runs Docker and custom clock management.

---

## Provisioning Playbooks

### `appliance.yml` — Alpine Appliance Setup

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three key tasks:

**1. Package Installation**

Uses `community.general.apk` to install a curated baseline of packages:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl`, `git`, `openssh`, `openssh-client` | Networking & remote access |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `iptables` | Firewall rules |
| `openssl` | TLS utilities |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for Ansible itself |
| `dosfstools`, `e2fsprogs` | Filesystem tools |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. The `!requiretty` default allows sudo from non-interactive sessions (e.g., Ansible SSH).

**3. OpenRC Service Management**

Enables and starts three essential services via Alpine's OpenRC init system:

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event handler (power button, lid events)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Compute Node Setup

This playbook provisions the `agx-orin` node with GPU-aware services:

**Docker** — Ensures the Docker service is started and enabled via systemd, providing containerized workload support on the 12-core AGX Orin.

**`jetson-clocks.service`** — A custom systemd unit installed by the playbook that manages CPU/GPU clock frequencies. It's configured with `[Install] WantedBy=multi-user.target` so it starts at boot. The playbook uses a handler pattern: if the unit file changes, the handler triggers `daemon_reload`, enables, and starts the service. This ensures clock management policies persist across reboots.

---

### `fix_jetson_units.yml` — TTS Training Environment Fix

A targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by:

1. **Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`
2. **Writing a compatibility override** (`torch-compat.conf`) that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` — a PyTorch environment variable needed for GPT-SoVITS checkpoint loading
3. **Reloading systemd and resetting** the service's failed state

This is a classic systemd drop-in pattern: the base unit file remains untouched, and environment overrides live in `.d/` fragments that systemd merges at daemon-reload time.

---

## How Provisioning Is Wired Together

### Data Flow

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
```

1. **Probing**: A discovery process (referenced as `discover_nodes` in project skills) captures live hardware facts and writes them to YAML files under `homelab-iac/hardware/`.
2. **Inventory**: These YAML files feed Ansible's inventory system, mapping hostnames to IPs and providing hardware metadata.
3. **Playbooks**: Targeted playbooks (`appliance.yml`, `setup-agx-orin.yml`, `fix_jetson_units.yml`) run against specific hosts, using `become: true` for root access over SSH.

### Design Principles

Per the project's `SKILLS.md`, playbooks are written to be **hardware-agnostic** wherever possible:

- Use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`) rather than hardcoded values
- Reference filesystems by UUID/label (`UUID=...`) not device paths
- Use capability checks (`command -v nvidia-smi`) to detect GPU presence

This ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### Init Systems

| Nodes | Init System | Service Management |
|---|---|---|
| Raspberry Pi 4s | systemd (Raspberry Pi OS) | `ansible.builtin.systemd` |
| Jetson nodes | systemd (Ubuntu/JetPack) | `ansible.builtin.systemd` |
| Appliance | OpenRC (Alpine Linux) | `ansible.builtin.service` |

The appliance is the only Alpine node; the rest run systemd-based distributions, so the playbooks use the appropriate module for each.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 08:25 PM EST.*
