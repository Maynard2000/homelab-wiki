# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of ARM64 nodes—Raspberry Pi 4s and NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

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
- **appliance** — Lightweight Alpine Linux appliance. Runs a minimal package set (see below) and provides focused utility services.

### NVIDIA Jetson Nodes

- **orin-nano** — Edge AI / inference node. 8× Cortex-A78AE cores at 1984 MHz with an integrated Orin GPU. Hosts the nightly TTS training service (`raphael-tts-nightly-train.service`).
- **agx-orin** — Heavier edge compute node. 12× Cortex-A78AE cores at 2201 MHz, also with Orin GPU. Runs Docker and custom clock management.

---

## Provisioning Playbooks

### `appliance.yml` — Alpine Appliance Setup

This playbook targets the `appliance` host and performs full baseline provisioning:

**Packages installed** (via `community.general.apk`):

| Category | Packages |
|---|---|
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Crypto | `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Filesystem | `dosfstools`, `e2fsprogs` |

**Configuration tasks:**

1. **Sudoers setup** — Ensures `/etc/sudoers` includes `#includedir /etc/sudoers.d`, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Validated with `visudo -cf`.
2. **OpenRC services** — Enables and starts `sshd`, `acpid`, and `syslog` via Ansible's `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### `setup-agx-orin.yml` — Jetson AGX Orin Setup

Targets the `agx-orin` node and handles:

- **Docker** — Ensures the Docker service is started and enabled via systemd.
- **jetson-clocks** — A custom systemd unit (installed with `[Install] WantedBy=multi-user.target`) that manages GPU/CPU clock frequencies. A handler (`Enable and start jetson-clocks`) triggers `daemon_reload`, enables, and starts the service whenever the unit file changes.

### `fix_jetson_units.yml` — TTS Training Fix on orin-nano

A targeted remediation playbook for the `orin-nano` node:

1. Creates a systemd drop-in directory at `/etc/systemd/system/raphael-tts-nightly-train.service.d/`.
2. Writes `torch-compat.conf` setting `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1` as an environment variable—needed for GPT-SoVITS checkpoint loading compatibility.
3. Reloads systemd, stops the `raphael-tts-nightly-train.service`, and resets its failed state (`failed_when: false` to avoid breaking on already-stopped services).

---

## How It All Wires Together

```
┌─────────────────────────────────────────────────┐
│  homelab-iac/                                   │
│                                                 │
│  hardware/                                      │
│    pihole.yaml ──┐                              │
│    sandbox.yaml ─┤                              │
│    appliance.yaml┼──► Ansible Inventory         │
│    orin-nano.yaml┤    (hosts + vars)           │
│    agx-orin.yaml─┘                              │
│                                                 │
│  playbooks/                                     │
│    appliance.yml ──────► appliance node         │
│    setup-agx-orin.yml ─► agx-orin node          │
│    fix_jetson_units.yml► orin-nano node         │
└─────────────────────────────────────────────────┘
```

**Data flow:**

1. **Hardware probing** captures live specs (CPU, memory, block devices, NICs) into YAML files under `hardware/`. These are committed to Git and serve as the canonical inventory.
2. **Ansible playbooks** reference hosts by hostname (`hosts: appliance`, `hosts: orin-nano`, etc.) and use `become: true` for privilege escalation.
3. **Idempotency** is enforced through Ansible's module design—`lineinfile`, `copy`, `file`, and `service` modules only make changes when state diverges.
4. **Hardware-agnostic design** is a stated principle: playbooks use `ansible_facts` (like `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware swaps and node migrations without edits.

**Service management by platform:**

| Platform | Init System | Module Used |
|---|---|---|
| Alpine (appliance) | OpenRC | `ansible.builtin.service` |
| Ubuntu/JetPack (Jetsons) | systemd | `ansible.builtin.systemd` |

The Jetson nodes additionally use **systemd drop-in directories** for service-level environment overrides, keeping base unit files clean while allowing targeted patches like the TTS torch compatibility fix.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 11:10 UTC.*
