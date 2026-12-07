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

This playbook targets the `appliance` host and provisions a minimal Alpine Linux node from scratch. It runs with `become: true` (root privileges) and performs three categories of work:

**1. Package Installation**

Uses `community.general.apk` (Alpine's package manager) to install a curated baseline:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl`, `git`, `openssh`, `openssh-client` | Networking & remote access |
| `dnsmasq` | Lightweight DNS/DHCP |
| `dosfstools`, `e2fsprogs` | Filesystem utilities |
| `iptables` | Firewall rules |
| `openssl` | TLS/crypto |
| `python3`, `py3-pip`, `py3-virtualenv` | Python runtime for Ansible bootstrapping |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` to prevent lockouts from syntax errors.

**3. OpenRC Service Management**

Enables and starts three essential services via Alpine's OpenRC init system:

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event handler (power button, lid events)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Compute Node Setup

This playbook targets `agx-orin` and configures the heavier Jetson node for containerized workloads and GPU clock management. Key tasks:

- **`jetson-clocks.service`** — A custom systemd unit installed to manage CPU/GPU clock frequencies on the AGX Orin. The playbook writes the unit file with `[Install] WantedBy=multi-user.target`, then uses a handler (`Enable and start jetson-clocks`) to `daemon_reload`, enable, and start it. This ensures the board runs at optimal frequencies for sustained compute workloads.
- **Docker** — Ensures the Docker service is `started` and `enabled` so containers survive reboots. This makes `agx-orin` available as a container host for inference or other workloads.

---

### `fix_jetson_units.yml` — TTS Training Fix for Orin Nano

A targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by:

1. **Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/` (mode `0755`).
2. **Writing a compatibility override** (`torch-compat.conf`) that sets the environment variable `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This forces GPT-SoVITS checkpoint loading to bypass a PyTorch weights-only restriction that was causing failures.
3. **Reloading systemd and resetting the failed state** — `daemon_reload: true` picks up the new drop-in, and the service is stopped (`state: stopped`, `failed_when: false` to avoid breaking the playbook if the service wasn't running).

---

## Hardware-Agnostic Design Principles

Per the project's `SKILLS.md`, playbooks are written to survive hardware upgrades and node migrations without edits. The strategy uses:

| Technique | Example |
|---|---|
| **Ansible facts** | `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices` |
| **Filesystem UUIDs/labels** | `UUID=...` in fstab entries instead of device paths |
| **Capability checks** | `command -v nvidia-smi` to detect GPU presence at runtime |

This means the same playbook can run on a Pi 4 or a Jetson without modification—the node's actual capabilities are discovered at execution time rather than hardcoded.

---

## Data Flow Summary

```
Hardware Probe (auto)
  └─► homelab-iac/hardware/*.yaml  (source of truth)
        └─► Ansible Inventory
              └─► Playbooks (appliance.yml, setup-agx-orin.yml, fix_jetson_units.yml)
                    └─► systemd units / OpenRC services / Docker
                          └─► Running workloads (Pi-hole, dnsmasq, TTS training, containers)
```

The hardware YAML files are probed and updated independently. Playbooks consume them via Ansible's inventory system, apply configuration idempotently, and leave each node in a known-good state. The `fix_jetson_units.yml` playbook demonstrates the pattern for surgical fixes: drop-in overrides rather than full unit rewrites, keeping the base unit portable while allowing node-specific tweaks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:01 AM EST.*
