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

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three key operations:

1. **Package installation** — Uses `community.general.apk` to install a curated baseline: `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssh-client`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, and `sudo`. The package list is defined in the `appliance_packages` variable, making it easy to extend.

2. **Sudo configuration** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. The file is validated with `visudo -cf %s` before being committed, preventing lockouts from syntax errors.

3. **OpenRC service enablement** — Starts and enables three essential services: `sshd` (remote access), `acpid` (power-button handling), and `syslog` (system logging). Because Alpine uses OpenRC rather than systemd, the playbook uses `ansible.builtin.service` which auto-detects the init system.

### `setup-agx-orin.yml` — AGX Orin Compute Setup

This playbook provisions the `agx-orin` node with two critical services:

- **`jetson-clocks.service`** — A custom systemd unit installed via a template (with an `[Install]` section targeting `WantedBy=multi-user.target`). A handler named "Enable and start jetson-clocks" performs `daemon_reload`, enables the unit at boot, and starts it immediately. This service manages CPU/GPU clock frequencies on the Jetson's Orin SoC.
- **Docker** — The standard Docker engine is ensured to be `started` and `enabled`, giving the node container orchestration capability for workloads that benefit from the AGX Orin's 12 cores and GPU.

### `fix_jetson_units.yml` — TTS Training Environment Fix

A targeted remediation playbook for `orin-nano`. It addresses a compatibility issue with GPT-SoVITS checkpoint loading by:

1. Creating a systemd drop-in directory at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`.
2. Writing a `torch-compat.conf` file that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` as an environment variable for the service.
3. Reloading the systemd daemon and stopping the service (with `failed_when: false` to tolerate already-stopped states).

This is a classic example of **configuration drift correction**—the playbook patches a running service without requiring a full node rebuild.

---

## How Provisioning Is Wired Together

### Hardware Inventory as Source of Truth

The `hardware_inventory` and `discover_nodes` mechanisms treat the YAML files under `homelab-iac/hardware/` as the canonical record of what each node physically is. Each file captures:

| Field | Example (agx-orin) |
|---|---|
| `sys_vendor` | NVIDIA |
| `product_name` | NVIDIA Jetson AGX Orin Developer Kit |
| `bios_version` | 36.4.7-gcid-42132812 |
| `cpu_lines` | 12× Cortex-A78AE, max 2201 MHz |
| `gpu_lines` | Orin (nvgpu), driver 540.4.0 |
| `block_devices` | mmcblk0 (size listed) |
| `nic_lines` | eth0, up, 1000 Mb/s |
| `probed_utc` | 2026-12-06T08:51:43Z |

These files are auto-probed—meaning a discovery process runs `lscpu`, `lsblk`, `ip`/`ethtool`, and similar commands on each node, then writes the structured YAML. Ansible consumes these as inventory variables, enabling conditional logic in playbooks.

### Hardware-Agnostic Playbook Design

Per the lab's `SKILLS.md` conventions, playbooks are written to survive hardware upgrades and node migrations without edits. Key techniques:

- **Ansible facts** — Playbooks reference `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, and `ansible_devices` rather than hardcoding interface names or disk sizes.
- **Filesystem UUIDs/labels** — Mount points use `UUID=...` references instead of device paths like `/dev/mmcblk0p1`, so drive swaps don't break fstab.
- **Capability checks** — Runtime detection via `command -v nvidia-smi` lets the same playbook skip GPU-specific tasks on Pi nodes and execute them on Jetsons.

### Data Flow Summary

```
Hardware Probe (lscpu, lsblk, ethtool…)
        │
        ▼
homelab-iac/hardware/*.yaml  ◄── sole source of truth
        │
        ▼
Ansible Inventory (hosts + vars)
        │
        ▼
Playbooks (appliance.yml, setup-agx-orin.yml, fix_jetson_units.yml)
        │
        ▼
Nodes (packages, systemd units, sudoers, Docker, clock mgmt)
```

Each playbook targets a specific host by name, uses `become: true` for root access, and leverages Ansible's idempotent modules (`apk`, `lineinfile`, `copy`, `service`, `systemd`) to converge the node to its desired state. Handlers ensure dependent services restart only when their configuration actually changes. The result is a fully declarative, reproducible fleet where every node's hardware identity and software configuration are version-controlled in Git.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 21:11 UTC.*
