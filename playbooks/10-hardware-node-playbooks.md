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

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux node. It runs with `become: true` (root privileges) and performs three key operations:

**1. Package Installation**

A curated list of baseline packages is installed via `community.general.apk`:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl` | HTTP client for scripts/downloads |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `dosfstools`, `e2fsprogs` | Filesystem utilities (FAT, ext) |
| `git` | Version control |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client` | SSH server and client |
| `openssl` | TLS/crypto toolkit |
| `py3-pip`, `py3-virtualenv`, `python3` | Python runtime for tooling |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. This enables remote Ansible runs without interactive password prompts.

**3. OpenRC Service Management**

Three essential services are enabled and started via Alpine's OpenRC init system:

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event daemon (power button handling)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Node Setup

This playbook targets `agx-orin` and handles two critical services:

**1. Custom Clock Management (`jetson-clocks.service`)**

A systemd unit is deployed to manage CPU/GPU clock frequencies on the Jetson AGX Orin. The playbook uses a `notify` handler pattern—when the unit file changes, the handler triggers `daemon_reload`, enables the service, and starts it. This ensures the node runs at consistent, tuned frequencies rather than defaulting to power-saving governors.

**2. Docker Engine**

The playbook ensures Docker is both `started` and `enabled` via `ansible.builtin.systemd`. This makes the AGX Orin available as a container host for workloads that need the 12-core Cortex-A78AE compute capacity.

---

### `fix_jetson_units.yml` — TTS Training Fix on Orin Nano

This is a targeted remediation playbook for `orin-nano`. It addresses a compatibility issue with GPT-SoVITS checkpoint loading in the nightly TTS training pipeline:

**1. Systemd Drop-in Directory**

Ensures `/etc/systemd/system/raphael-tts-nightly-train.service.d/` exists with mode `0755`.

**2. Environment Override**

Writes a drop-in config file `torch-compat.conf` that sets:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces PyTorch to bypass a weights-only loading path that was causing failures during GPT-SoVITS model checkpoint restoration.

**3. Service Reset**

Reloads the systemd daemon and stops the service (`state: stopped`, `failed_when: false`) to clear any failed state before the next scheduled run picks up the corrected configuration.

---

## How Provisioning Is Wired Together

### Hardware Inventory as Source of Truth

The `discover_nodes` skill and `hardware_inventory` files work together. Each YAML file under `homelab-iac/hardware/` is auto-probed and captures:

- **System metadata** — vendor, product name, BIOS version/date, device tree model
- **CPU topology** — architecture, core count, max MHz, NUMA layout
- **GPU info** — driver version (e.g., `540.4.0` on AGX Orin)
- **Block devices** — storage size, type (mmc, zram)
- **NIC details** — interface state, speed, MAC, driver

These files feed Ansible's inventory, allowing playbooks to target hosts by hostname and adapt to hardware facts at runtime.

### Hardware-Agnostic Playbook Design

Per the `lab-runner/SKILLS.md` conventions, playbooks use:

- `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`)
- Filesystem UUIDs/labels (`UUID=...`) instead of device paths
- Capability checks (`command -v nvidia-smi`) to detect GPU presence

This ensures playbooks survive hardware upgrades, drive swaps, and node migrations without manual edits.

### Data Flow Summary

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbook Targeting
                                                        ↓
                                              ┌─────────────────────────┐
                                              │  appliance.yml          │
                                              │  setup-agx-orin.yml     │
                                              │  fix_jetson_units.yml   │
                                              └─────────────────────────┘
                                                        ↓
                                              systemd / OpenRC services
                                              Docker / dnsmasq / sshd
```

Each playbook is idempotent—running it multiple times produces the same end state. The hardware YAML files are regenerated on probe, keeping the inventory current without manual intervention.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:41 AM EST.*
