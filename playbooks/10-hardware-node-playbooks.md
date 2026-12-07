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

This playbook targets the `appliance` host and provisions a minimal Alpine Linux node from scratch. It runs with `become: true` (root privileges) and performs three key operations:

**1. Baseline Package Installation**

Uses the `community.general.apk` module to install a curated package list:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl`, `git`, `openssh`, `openssh-client` | Networking & version control |
| `dnsmasq` | Lightweight DNS/DHCP forwarder |
| `dosfstools`, `e2fsprogs` | Filesystem utilities |
| `iptables` | Firewall rules |
| `openssl` | TLS/crypto operations |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for Ansible & tooling |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then drops a file at `/etc/sudoers.d/wheel` granting passwordless sudo to the `maynard` user and the `wheel` group. The `!requiretty` default disables TTY requirement for non-interactive Ansible runs.

**3. OpenRC Service Management**

Enables and starts three essential services via Alpine's OpenRC init system:

- `sshd` — Remote access
- `acpid` — ACPI event handling (power button, etc.)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Node Setup

This playbook configures the `agx-orin` node with two critical services:

**1. Docker Engine**

Ensures the Docker service is started and enabled at boot via systemd:

```yaml
- name: Ensure Docker service is started and enabled
  ansible.builtin.systemd:
    name: docker
    state: started
    enabled: true
```

**2. Custom Clock Management (`jetson-clocks.service`)**

Installs a custom systemd unit that manages CPU/GPU clock frequencies on the Jetson AGX Orin. The unit is configured with:

```ini
[Install]
WantedBy=multi-user.target
```

A handler (`Enable and start jetson-clocks`) ensures the service is daemon-reloaded, enabled, and started whenever the unit file changes. This gives the node deterministic performance characteristics for reproducible workloads.

---

### `fix_jetson_units.yml` — TTS Training Fix on Orin Nano

This targeted playbook addresses a PyTorch compatibility issue on the `orin-nano` node's nightly TTS training service. It performs three steps:

**1. Create Systemd Drop-in Directory**

Ensures `/etc/systemd/system/raphael-tts-nightly-train.service.d/` exists with mode `0755`.

**2. Deploy Environment Override**

Writes a drop-in config file `torch-compat.conf` that sets:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces GPT-SoVITS checkpoint loading to bypass a PyTorch weights-only restriction, allowing the training pipeline to load full model checkpoints correctly.

**3. Reset Failed State**

Reloads systemd and stops the service (with `failed_when: false` to tolerate already-stopped states), clearing any previous failure flags before the next scheduled run.

---

## Hardware Inventory Design Principles

Per the project's `SKILLS.md`, hardware inventory files and the `discover_nodes` mechanism are the **sole source of truth** for live hardware specs. Playbooks are written to be **hardware-agnostic**, relying on:

- **Ansible facts** — `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`
- **Filesystem UUIDs/labels** — `UUID=...` references instead of device paths
- **Capability checks** — `command -v nvidia-smi` to detect GPU availability

This design ensures playbooks survive hardware upgrades, drive swaps, and node migrations without edits. The auto-probed YAML files (with `probed_utc` timestamps) capture the current state of each node's CPU topology, block devices, NIC drivers, and GPU info, feeding directly into Ansible's inventory system for dynamic host targeting.

---

## Data Flow Summary

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbook Execution
                                                        ↓
                                              systemd / OpenRC services
                                                        ↓
                                              Running workloads (DNS, Docker, TTS)
```

Each node's hardware YAML is probed periodically, loaded by Ansible as inventory variables, and consumed by targeted playbooks that configure services, packages, and system settings. The result is a fully declarative, reproducible homelab fleet.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:31 PM EST.*
