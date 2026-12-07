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

This playbook targets the `appliance` host and provisions a minimal Alpine Linux node. It runs with `become: true` (root privileges) and performs three categories of work:

**1. Package Installation**

Uses `community.general.apk` to install a curated baseline package list:

| Package | Purpose |
|---|---|
| `bash` | Shell (replaces default `ash`) |
| `curl`, `git`, `openssh`, `openssh-client` | Remote access & tooling |
| `dnsmasq` | Lightweight DNS/DHCP |
| `iptables` | Firewall rules |
| `openssl` | TLS utilities |
| `dosfstools`, `e2fsprogs` | Filesystem tools |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for Ansible & scripts |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` before committing.

**3. OpenRC Service Management**

Enables and starts three essential services via the `ansible.builtin.service` module (which maps to OpenRC on Alpine):

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event handler
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Jetson Setup

Targets the `agx-orin` host. This playbook installs and configures two critical systemd services:

**1. `jetson-clocks.service`**

A custom systemd unit (installed inline via the playbook) that manages CPU/GPU clock frequencies on the Jetson AGX Orin. It is configured with `[Install] WantedBy=multi-user.target` so it starts at boot. A handler (`Enable and start jetson-clocks`) performs `daemon_reload`, enables the unit, and starts it—triggered only when the unit file changes (via `notify`).

**2. Docker**

Ensures the `docker` systemd service is `started` and `enabled`, providing container runtime capability on this node.

---

### `fix_jetson_units.yml` — TTS Training Fix for Orin Nano

Targets `orin-nano` specifically. This is a targeted remediation playbook that fixes the nightly TTS (text-to-speech) training service:

**1. Systemd Drop-in Directory**

Creates `/etc/systemd/system/raphael-tts-nightly-train.service.d/` (mode `0755`) if it doesn't already exist.

**2. Torch Compatibility Environment Variable**

Writes a drop-in override file `torch-compat.conf` (mode `0644`) containing:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces GPT-SoVITS checkpoint loading to work correctly with the installed PyTorch version on the Jetson's ARM64 platform.

**3. Service Reset**

Reloads the systemd daemon, then stops `raphael-tts-nightly-train.service` (with `failed_when: false` to tolerate the service not being in a failed state). This clears any stuck state before the next scheduled run.

---

## Hardware-Agnostic Design Principles

Per the project's `SKILLS.md`, playbooks are written to survive hardware upgrades, drive swaps, and node migrations without edits. Key techniques:

- **Ansible facts** — Use `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` rather than hardcoded values.
- **Filesystem UUIDs/labels** — Reference mounts by `UUID=...` instead of device paths like `/dev/mmcblk0p1`.
- **Capability checks** — Guard GPU-dependent tasks with `command -v nvidia-smi` so the same playbook can run on nodes with or without GPUs.

---

## Data Flow Summary

```
Hardware Probe (auto) ──► homelab-iac/hardware/*.yaml
                                    │
                                    ▼
                          Ansible Inventory
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
             appliance.yml   setup-agx-orin.yml   fix_jetson_units.yml
                    │               │               │
                    ▼               ▼               ▼
            Alpine packages    jetson-clocks     systemd drop-in
            sudoers config     Docker service    torch-compat env
            OpenRC services    (multi-user)      service reset
```

All playbooks live under `homelab-iac/playbooks/`, target specific hosts by hostname from inventory, and run with `become: true` for root-level system configuration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:54 AM EST.*
