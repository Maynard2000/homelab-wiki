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

A curated list of packages is installed via `community.general.apk`:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl` | HTTP client for scripts and health checks |
| `dnsmasq` | Lightweight DNS forwarder / DHCP |
| `dosfstools`, `e2fsprogs` | Filesystem utilities for SD card and partition management |
| `git` | Version control for config pulls |
| `iptables` | Firewall rules |
| `openssh`, `openssh-client` | SSH server and client |
| `openssl` | TLS utilities |
| `py3-pip`, `py3-virtualenv`, `python3` | Python runtime for Ansible bootstrapping and scripting |
| `sudo` | Privilege escalation |

**2. Sudo Configuration**

The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. It also sets `Defaults:maynard !requiretty` so Ansible tasks can run without a TTY.

**3. OpenRC Service Management**

Three essential services are enabled and started via Alpine's OpenRC init system:

| Service | Role |
|---|---|
| `sshd` | Remote access |
| `acpid` | ACPI event daemon (power button handling) |
| `syslog` | System logging |

---

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook provisions the `agx-orin` node with two key services:

**1. `jetson-clocks.service`**

A custom systemd unit installed on the AGX Orin to manage CPU/GPU clock frequencies. The playbook writes the unit file (with `[Install] WantedBy=multi-user.target`) and uses a handler (`Enable and start jetson-clocks`) to reload systemd, enable the service at boot, and start it immediately. This ensures the Jetson's 12 Cortex-A78AE cores run at their intended frequencies (up to 2201 MHz) rather than defaulting to conservative power-saving governors.

**2. Docker**

The playbook ensures Docker is started and enabled via `ansible.builtin.systemd`, making it available for containerized workloads on the node.

The handler pattern is notable: the `jetson-clocks` unit file task uses `notify:` to trigger the handler only when the file actually changes, avoiding unnecessary service restarts on idempotent re-runs.

---

### `fix_jetson_units.yml` — TTS Training Fix on Orin Nano

This is a targeted remediation playbook for the `orin-nano` node. It fixes an environment variable issue with the nightly GPT-SoVITS TTS training service:

**1. Systemd Drop-In Directory**

Ensures `/etc/systemd/system/raphael-tts-nightly-train.service.d/` exists with mode `0755`.

**2. Torch Compatibility Override**

Writes a drop-in config file `torch-compat.conf` that sets:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces PyTorch to bypass the `weights_only` loading restriction, which is necessary for GPT-SoVITS checkpoint files that use custom serialization.

**3. Service Reset**

Reloads the systemd daemon and stops the service (`state: stopped`) with `failed_when: false` to clear any failed state, allowing the next scheduled nightly run to pick up the new environment cleanly.

---

## Hardware-Agnostic Design Principles

Per the project's `SKILLS.md`, playbooks are written to survive hardware upgrades, drive swaps, and node migrations without edits. Key techniques:

| Technique | Example |
|---|---|
| **Ansible facts** | `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` |
| **Filesystem UUIDs/labels** | `UUID=...` in fstab entries instead of device paths |
| **Capability checks** | `command -v nvidia-smi` to detect GPU presence before GPU-specific tasks |

This means a playbook targeting `agx-orin` will still work if the node is replaced with a different Jetson model, as long as the inventory hostname is updated.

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
              Alpine apk +     systemd units +    systemd drop-in
              OpenRC services  Docker             + service reset
```

The hardware YAML files are probed and written automatically. Ansible reads them as inventory, then playbooks apply configuration idempotently. Each playbook targets a single host by name, uses `become: true` for root access, and relies on systemd (or OpenRC on Alpine) for service lifecycle management.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:21 UTC.*
