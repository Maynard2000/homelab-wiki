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

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three categories of work:

**1. Package Installation**

A curated list of 15 packages is installed via the `community.general.apk` module:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl` | HTTP client for scripts/APIs |
| `dnsmasq` | Lightweight DNS forwarder / DHCP |
| `dosfstools`, `e2fsprogs` | Filesystem utilities for SD card / disk management |
| `git` | Version control |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client`, `openssl` | Remote access and TLS |
| `py3-pip`, `py3-virtualenv`, `python3` | Python runtime for Ansible and scripting |
| `sudo` | Privilege escalation |

**2. Sudo Configuration**

The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. It uses `visudo -cf` validation to prevent syntax errors.

**3. OpenRC Services**

Three essential services are enabled and started via the `ansible.builtin.service` module (which maps to OpenRC on Alpine):

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event handler
- `syslog` — System logging

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook targets the `agx-orin` node and handles two key services:

**1. Custom Clock Management (`jetson-clocks.service`)**

A systemd unit is installed (with `[Install] WantedBy=multi-user.target`) and managed via a handler that performs `daemon_reload`, enables the service, and starts it. This service manages CPU/GPU clock frequencies on the Jetson AGX Orin, ensuring consistent performance for compute workloads.

**2. Docker**

The Docker service is explicitly started and enabled via `ansible.builtin.systemd`, ensuring containerized workloads can run on this node.

### `fix_jetson_units.yml` — TTS Training Fix for orin-nano

This is a targeted remediation playbook for the `orin-nano` node. It fixes the nightly TTS (text-to-speech) training service by:

1. **Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`
2. **Writing a compatibility override** (`torch-compat.conf`) that sets the environment variable `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` — this forces GPT-SoVITS checkpoint loading to work correctly with the PyTorch version on the Jetson
3. **Reloading systemd and resetting** the service state (stop + daemon_reload) so the new environment takes effect on the next scheduled run

---

## Hardware Inventory Design Principles

Per the project's `SKILLS.md`, hardware inventory files and the `discover_nodes` mechanism are the **sole source of truth** for live hardware specs. Playbooks are written to be **hardware-agnostic**, using:

- **Ansible facts** (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded paths
- **Filesystem UUIDs/labels** (`UUID=...`) instead of device names like `/dev/mmcblk0p2`
- **Capability checks** (`command -v nvidia-smi`) to detect GPU availability at runtime

This design ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

---

## Data Flow Summary

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
                                                        ↓
                                              systemd units, packages,
                                              Docker, clock configs
```

The provisioning pipeline flows from auto-probed hardware YAML files through Ansible's inventory system into targeted playbooks. Each playbook uses `hosts:` to select its target node, `become: true` for root access, and idempotent modules (`apk`, `copy`, `lineinfile`, `systemd`, `service`) to converge the node to its desired state. Handlers (as seen in `setup-agx-orin.yml`) ensure services are only restarted when their configuration actually changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 19:14 UTC.*
