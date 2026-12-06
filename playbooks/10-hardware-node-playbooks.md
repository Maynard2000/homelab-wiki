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

This playbook targets the `appliance` host and provisions it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three key operations:

**1. Package Installation**

Uses `community.general.apk` to install a curated baseline package set:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl`, `git` | Tooling for fetch/clone operations |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `dosfstools`, `e2fsprogs` | Filesystem utilities |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client` | Remote access |
| `openssl` | TLS/crypto operations |
| `py3-pip`, `py3-virtualenv`, `python3` | Python runtime for Ansible itself |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` before commit.

**3. OpenRC Service Enablement**

Enables and starts three essential services via Alpine's OpenRC init system:

- `sshd` — SSH daemon for remote management
- `acpid` — ACPI event handler (power button, lid events)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Base Setup

Targets `agx-orin` and provisions Docker plus a custom clock management service:

- **Docker** — Ensures the Docker daemon is started and enabled at boot via `ansible.builtin.systemd`.
- **jetson-clocks.service** — A custom systemd unit installed via a template (with `[Install] WantedBy=multi-user.target`). A handler named "Enable and start jetson-clocks" performs `daemon_reload`, enables the unit, and starts it. This service manages CPU/GPU clock governors on the Jetson platform.

---

### `fix_jetson_units.yml` — TTS Training Fix for orin-nano

A targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by:

1. Ensuring the systemd drop-in directory exists at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`
2. Writing a `torch-compat.conf` drop-in that sets `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`—a compatibility flag for GPT-SoVITS checkpoint loading in PyTorch
3. Reloading systemd and stopping the service (with `failed_when: false` to tolerate already-stopped states)

---

## How It All Wires Together

```
┌─────────────────────────────────────────────────────────┐
│  homelab-iac/hardware/*.yaml                            │
│  (auto-probed specs → Ansible inventory source of truth)│
└────────────────────────┬────────────────────────────────┘
                         │ feeds inventory
                         ▼
┌─────────────────────────────────────────────────────────┐
│  homelab-iac/playbooks/                                 │
│  ├── appliance.yml        → appliance node              │
│  ├── setup-agx-orin.yml   → agx-orin node              │
│  └── fix_jetson_units.yml → orin-nano node             │
└─────────────────────────────────────────────────────────┘
```

**Design principles** (from `lab-runner/SKILLS.md`):

- Hardware inventory files and `discover_nodes` are the **sole source of truth** for live hardware specs.
- Playbooks are written **hardware-agnostically**: they use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

---

## Data Flow Summary

| Layer | Mechanism | Details |
|---|---|---|
| Hardware discovery | Auto-probe scripts | Writes YAML files with `probed_utc` timestamps |
| Inventory | `homelab-iac/hardware/*.yaml` | Hostname, IP, CPU, NIC, block devices |
| Provisioning | Ansible playbooks | Targeted per-node, `become: true` |
| Init systems | OpenRC (Alpine) / systemd (Debian/Jetson) | Services enabled per-platform |
| GPU/CPU tuning | `jetson-clocks.service` | Custom unit on AGX Orin |
| ML workloads | `raphael-tts-nightly-train.service` | Nightly TTS training on orin-nano with PyTorch compat drop-in |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 15:10 UTC.*
