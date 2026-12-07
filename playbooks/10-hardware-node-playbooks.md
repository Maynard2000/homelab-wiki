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

1. **Package installation** — Uses `community.general.apk` to install a curated baseline: `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`, and more. The package list is defined in the `appliance_packages` variable for easy maintenance.

2. **Sudo configuration** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. The file is validated with `visudo -cf %s` to prevent syntax errors.

3. **OpenRC service enablement** — Enables and starts three essential services: `sshd` (remote access), `acpid` (power button handling), and `syslog` (system logging). Because Alpine uses OpenRC rather than systemd, the playbook uses `ansible.builtin.service` which auto-detects the init system.

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook configures the `agx-orin` node with two critical services:

- **`jetson-clocks.service`** — A custom systemd unit (installed via the playbook) that manages CPU/GPU clock frequencies on the Jetson AGX Orin. It's configured with `[Install] WantedBy=multi-user.target` so it starts on boot. The playbook uses a handler pattern: if the unit file changes, the handler triggers `daemon_reload`, enables the service, and starts it.

- **Docker** — Ensures the Docker engine is started and enabled via `ansible.builtin.systemd`. This allows containerized workloads on the node.

### `fix_jetson_units.yml` — TTS Training Fix

A targeted remediation playbook for `orin-nano`. It creates a systemd drop-in directory at `/etc/systemd/system/raphael-tts-nightly-train.service.d/` and writes a `torch-compat.conf` file that sets the environment variable `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This fixes GPT-SoVITS checkpoint loading by forcing PyTorch to skip weights-only loading. After writing the drop-in, the playbook reloads systemd, stops the service (with `failed_when: false` to tolerate already-stopped states), and resets any failed state.

---

## Hardware Inventory Design Principles

Per the project's `SKILLS.md`, hardware inventory files and the `discover_nodes` mechanism are the **sole source of truth** for live hardware specs. Playbooks are written to be **hardware-agnostic**, relying on:

| Technique | Purpose |
|---|---|
| `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) | Dynamic hardware detection at runtime |
| Filesystem UUIDs/labels (`UUID=...`) | Survive drive swaps without fstab edits |
| Capability checks (`command -v nvidia-smi`) | Conditional GPU tasks that skip gracefully on non-GPU nodes |

This design ensures playbooks survive hardware upgrades, drive swaps, and node migrations without manual edits.

---

## Data Flow Summary

```
Hardware Probe (auto) ──► hardware/*.yaml ──► Ansible Inventory
                                                    │
                                                    ▼
                                          Playbooks (appliance.yml,
                                          setup-agx-orin.yml,
                                          fix_jetson_units.yml)
                                                    │
                                                    ▼
                                          Target Nodes (SSH)
                                          • apk/systemd/apk packages
                                          • Service enablement
                                          • Sudoers & drop-ins
```

Each playbook targets a specific host by name, connects over SSH, and applies idempotent configuration. The hardware YAML files inform which nodes exist and what capabilities they have, but the playbooks themselves use runtime facts to remain portable.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:16 AM EST.*
