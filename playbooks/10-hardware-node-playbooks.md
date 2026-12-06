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

This playbook targets the `appliance` host and provisions a minimal Alpine Linux node. It runs with `become: true` (root privileges) and performs three key tasks:

**1. Baseline package installation.** Uses `community.general.apk` to install a curated package list:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl`, `git`, `openssh`, `openssh-client` | Networking & remote access |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `iptables` | Firewall rules |
| `openssl` | TLS utilities |
| `e2fsprogs`, `dosfstools` | Filesystem tools |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for scripting |
| `sudo` | Privilege delegation |

**2. Sudoers configuration.** Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then drops a file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both the main file and the drop-in are validated with `visudo -cf %s` to prevent lockouts from syntax errors.

**3. OpenRC service enablement.** Enables and starts three essential services via a loop:

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event handler (power button, etc.)
- `syslog` — System logging

The playbook uses `ansible.builtin.service` (which maps to OpenRC on Alpine, not systemd).

---

### `setup-agx-orin.yml` — AGX Orin Compute Node Setup

This playbook targets `agx-orin` and configures two critical services:

**1. `jetson-clocks.service`** — A custom systemd unit installed as a file with an `[Install]` section (`WantedBy=multi-user.target`). A `notify` handler triggers `daemon_reload`, enables the service, and starts it. This service manages CPU/GPU clock frequencies on the Jetson, ensuring consistent performance for compute workloads.

**2. Docker** — Ensures the Docker service is started and enabled via `ansible.builtin.systemd`. This allows containerized workloads to run on the node.

The handler pattern means `jetson-clocks` is only reloaded/started when the unit file actually changes—avoiding unnecessary restarts on idempotent re-runs.

---

### `fix_jetson_units.yml` — TTS Training Service Fix

This is a targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by:

**1. Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/` (mode `0755`).

**2. Writing a compatibility override** (`torch-compat.conf`, mode `0644`) that sets:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces PyTorch to use a weights-only loading path for GPT-SoVITS checkpoints, bypassing a compatibility issue with the full model loading routine.

**3. Reloading systemd and resetting failed state.** Runs `daemon_reload: true` and stops the service (`state: stopped`) with `failed_when: false` so the playbook doesn't error if the service was already stopped or never started. The service will pick up the new environment on its next scheduled start.

---

## How It All Wires Together

### Data Flow

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
```

1. **Probing:** Each node's hardware is auto-probed (likely via a discovery script or `discover_nodes` skill), writing structured YAML to `homelab-iac/hardware/`.
2. **Inventory:** Ansible reads these YAML files as inventory source, mapping hostnames to IPs and making hardware facts available.
3. **Playbooks:** Targeted playbooks (`appliance.yml`, `setup-agx-orin.yml`, `fix_jetson_units.yml`) run against specific hosts, using `become: true` for root access over SSH.
4. **Idempotency:** All playbooks use declarative modules (`file`, `copy`, `lineinfile`, `service`, `systemd`) ensuring repeated runs converge to desired state without side effects.

### Design Principles

Per the project's `SKILLS.md`, playbooks are written **hardware-agnostically**—using `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits. The hardware inventory YAML files are the **sole source of truth** for live specs, and the `discover_nodes` skill keeps them current.

### Service Management Summary

| Node | Init System | Key Services |
|---|---|---|
| `appliance` | OpenRC | `sshd`, `acpid`, `syslog`, `dnsmasq` |
| `agx-orin` | systemd | `docker`, `jetson-clocks.service` |
| `orin-nano` | systemd | `raphael-tts-nightly-train.service` |

The Pi nodes (`pihole`, `sandbox`) are provisioned through other playbooks not detailed here, but follow the same inventory-driven, idempotent Ansible pattern.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:23 UTC.*
