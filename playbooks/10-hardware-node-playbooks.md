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

This playbook targets the `appliance` host and provisions it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three categories of work:

**1. Package Installation**

Uses `community.general.apk` (Alpine's package manager) to install a curated baseline:

| Package | Purpose |
|---|---|
| `bash`, `curl`, `git` | Shell and tooling basics |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `dosfstools`, `e2fsprogs` | Filesystem utilities |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client`, `openssl` | Remote access and TLS |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for Ansible itself |
| `sudo` | Privilege management |

**2. Sudo Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` to prevent lockouts.

**3. OpenRC Service Management**

Enables and starts three essential services via Alpine's OpenRC init system:

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event daemon (power button handling)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Node Setup

This playbook targets `agx-orin` and provisions the heavier Jetson node with:

- **`jetson-clocks.service`** — A custom systemd unit (installed via the playbook) that manages CPU/GPU clock frequencies. It's configured with `[Install] WantedBy=multi-user.target` so it starts on boot. The playbook uses a `notify` handler to enable and start the service after installation.
- **Docker** — Ensures the Docker service is started and enabled via `ansible.builtin.systemd`.

The handler pattern means `jetson-clocks` is only restarted when the unit file actually changes, avoiding unnecessary service interruptions on re-runs.

---

### `fix_jetson_units.yml` — TTS Training Fix for Orin Nano

A targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by:

1. **Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`
2. **Writing a compatibility override** (`torch-compat.conf`) that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` — this environment variable forces GPT-SoVITS checkpoint loading to bypass a PyTorch weights-only restriction
3. **Reloading systemd and resetting** the failed service state (with `failed_when: false` to tolerate the service not existing yet)

This is a classic systemd drop-in pattern: the base unit file stays untouched, and environment overrides live in `.d/` fragments that systemd merges at boot.

---

## How It All Wires Together

### Data Flow

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
```

1. **Probing**: A discovery process (referenced as `discover_nodes` in the skills docs) runs on each node, collecting hardware facts and writing them to `homelab-iac/hardware/<hostname>.yaml`.
2. **Inventory**: These YAML files feed Ansible's inventory system, making each node addressable by hostname.
3. **Playbooks**: Targeted playbooks (`appliance.yml`, `setup-agx-orin.yml`, `fix_jetson_units.yml`) run against specific hosts, applying configuration idempotently.

### Design Principles

Per the project's `SKILLS.md`, playbooks are written to be **hardware-agnostic**:

- Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded paths
- Reference filesystems by UUID/label (`UUID=...`) not device names
- Use capability checks (`command -v nvidia-smi`) to detect GPU presence

This means playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### Package Manager Differences

| Node Type | OS | Package Manager | Init System |
|---|---|---|---|
| Raspberry Pi (appliance) | Alpine Linux | `apk` | OpenRC |
| Raspberry Pi (pihole, sandbox) | Debian-based | `apt` | systemd |
| Jetson (orin-nano, agx-orin) | Ubuntu/JetPack | `apt` | systemd |

The `appliance.yml` playbook uses `community.general.apk` and `ansible.builtin.service` (which auto-detects OpenRC), while Jetson playbooks use `ansible.builtin.systemd` directly for unit file management and daemon reloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:20 PM EST.*
