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

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges).

**Packages installed** via `community.general.apk`:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl` | HTTP client for downloads and health checks |
| `dnsmasq` | Lightweight DNS forwarder / DHCP |
| `dosfstools`, `e2fsprogs` | Filesystem utilities for SD card / USB management |
| `git` | Version control |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client`, `openssl` | Remote access and TLS |
| `py3-pip`, `py3-virtualenv`, `python3` | Python runtime for Ansible bootstrapping |
| `sudo` | Privilege escalation |

**Sudoers configuration:** The playbook ensures `/etc/sudoers` includes `#includedir /etc/sudoers.d`, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` before committing.

**Services enabled** via OpenRC (Alpine's init system):

| Service | Role |
|---|---|
| `sshd` | SSH daemon for remote management |
| `acpid` | ACPI event handler |
| `syslog` | System logging |

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook targets the `agx-orin` host and provisions it for containerized workloads and GPU clock control.

**Key tasks:**

1. **`jetson-clocks.service`** — A custom systemd unit installed to manage CPU/GPU clock frequencies on the Jetson AGX Orin. The playbook writes the unit file with `[Install] WantedBy=multi-user.target`, then uses a handler (`Enable and start jetson-clocks`) to `daemon_reload`, enable, and start it. This ensures the node runs at controlled frequencies rather than defaulting to maximum.

2. **Docker** — The playbook ensures the Docker service is `started` and `enabled` via `ansible.builtin.systemd`. This makes the AGX Orin capable of running containerized services.

The handler pattern means `jetson-clocks` is only reloaded/started when the unit file actually changes, avoiding unnecessary restarts on idempotent re-runs.

### `fix_jetson_units.yml` — TTS Training Fix on Orin Nano

This is a targeted remediation playbook for `orin-nano`. It fixes a PyTorch compatibility issue with the nightly TTS (text-to-speech) training service.

**Tasks:**

1. **Create systemd drop-in directory** — Ensures `/etc/systemd/system/raphael-tts-nightly-train.service.d/` exists with mode `0755`.

2. **Write environment override** — Drops a file `torch-compat.conf` into the drop-in directory containing:
   ```ini
   [Service]
   Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
   ```
   This environment variable forces GPT-SoVITS checkpoint loading to bypass a weights-only restriction in PyTorch, allowing the training job to load full model checkpoints.

3. **Reload and reset** — Runs `daemon_reload: true` on `raphael-tts-nightly-train.service` and stops it (`state: stopped`) with `failed_when: false` so the playbook doesn't fail if the service is already stopped or in a failed state. The next scheduled trigger will pick up the new environment.

---

## Hardware Inventory as Source of Truth

The `hardware_inventory` and `discover_nodes` tooling probes each node and writes structured YAML files. These files capture:

| Field | Example (agx-orin) |
|---|---|
| `sys_vendor` | NVIDIA |
| `product_name` | NVIDIA Jetson AGX Orin Developer Kit |
| `bios_version` | 36.4.7-gcid-42132812 |
| `cpu_lines` | 12 cores, Cortex-A78AE, max 2201 MHz |
| `gpu_lines` | Orin (nvgpu), driver 540.4.0 |
| `block_devices` | mmcblk0 with size/serial |
| `nic_lines` | eth0 at 1000 Mb/s, driver bcmgenet |
| `probed_utc` | 2026-12-06T08:51:43Z |

Per the lab's `SKILLS.md`, playbooks are written to be **hardware-agnostic**: they use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

---

## How It All Wires Together

```
┌─────────────────────────────────────────────────────┐
│  homelab-iac/                                       │
│                                                     │
│  hardware/*.yaml  ◄── auto-probed specs             │
│       │                                             │
│       ▼                                             │
│  Ansible Inventory ──► playbooks/*.yml              │
│       │                    │                        │
│       │    ┌───────────────┼───────────────┐        │
│       │    ▼               ▼               ▼        │
│       │  appliance.yml  setup-agx-orin  fix_jetson  │
│       │  (apk + sudo)   (docker +       (systemd    │
│       │                  clocks)         drop-in)    │
│       │                                             │
│       ▼                                             │
│  Target Nodes (SSH, become: true)                   │
│  pihole │ sandbox │ appliance │ orin-nano │ agx-orin│
└─────────────────────────────────────────────────────┘
```

1. **Probe phase:** `hardware_inventory` tooling SSHes into each node, collects `lscpu`, `lsblk`, `ip link`, `nvidia-smi` output, and writes structured YAML.
2. **Inventory phase:** Ansible reads these YAML files (plus static host definitions) to build its runtime inventory with hostnames and IPs.
3. **Provisioning phase:** Playbooks target specific hosts by name (`hosts: appliance`, `hosts: agx-orin`, `hosts: orin-nano`) and apply configuration via modules (`community.general.apk`, `ansible.builtin.systemd`, `ansible.builtin.copy`, `ansible.builtin.lineinfile`).
4. **Idempotency:** Handlers, `validate` clauses, and `failed_when: false` ensure repeated runs are safe and don't break running services.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 17:08 UTC.*
