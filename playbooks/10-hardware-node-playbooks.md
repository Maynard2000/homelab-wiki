# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of five ARM64 nodes—three Raspberry Pi 4s and two NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

---

## Node Inventory

| Node (`hostname` / `IP`) | Hardware | CPU | Cores |
|---|---|---|---|
| `pihole` (`192.168.1.2`) | Pi 4 Model B Rev 1.1 | Cortex-A72 @ 1500 MHz | 4 |
| `sandbox` (`192.168.1.99`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1800 MHz | 4 |
| `appliance` (`192.168.1.167`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1500 MHz | 4 |
| `orin-nano` (`192.168.1.116`) | Jetson Orin NX Dev Kit | Cortex-A78AE @ 1984 MHz | 8 |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin Dev Kit | Cortex-A78AE @ 2201 MHz | 12 |

All nodes are `aarch64`. Each has a corresponding hardware inventory file under `homelab-iac/hardware/` (e.g., `agx-orin.yaml`, `orin-nano.yaml`, `sandbox.yaml`, `pihole.yaml`, `appliance.yaml`). These files serve as the **sole source of truth** for live hardware specs—capturing system vendor, board model, BIOS version, CPU topology, GPU info, block devices, and NIC details. They are auto-probed (timestamps like `probed_utc: '2026-12-06T08:51:43Z'` confirm this) and feed into Ansible's inventory system.

---

## What Each Node Does

### Raspberry Pi 4 Nodes

- **pihole** (`192.168.1.2`) — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **sandbox** (`192.168.1.99`) — General-purpose experiment node. Same Pi 4 form factor but clocked slightly higher at 1800 MHz, with a 7.4 GB mmcblk0 card and 2 GB zram swap.
- **appliance** (`192.168.1.167`) — Lightweight Alpine Linux appliance node. Runs OpenRC (not systemd) and hosts `dnsmasq` for DNS/DHCP duties.

### NVIDIA Jetson Nodes

- **orin-nano** (`192.168.1.116`) — Compact Jetson Orin NX with 8× Cortex-A78AE cores. Used for GPU-accelerated inference workloads.
- **agx-orin** (`192.168.1.128`) — High-performance Jetson AGX Orin with 12× Cortex-A78AE cores. The most powerful node in the fleet, configured for maximum sustained performance.

---

## Provisioning Playbooks

### `setup-agx-orin.yml`

This playbook configures the AGX Orin for peak GPU compute. It performs three key tasks:

1. **CUDA environment setup** — Writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda/bin` and `/usr/local/cuda/lib64`.
2. **Power mode lock** — Runs `nvpmodel -m 0` to set the Jetson to MAXN (mode 0), ensuring all 12 cores and the GPU run at maximum clock.
3. **Clock-lock systemd service** — Creates `/etc/systemd/system/jetson-clocks.service`, a oneshot unit that executes `/usr/bin/jetson_clocks` at boot (`After=multi-user.target`). A handler enables and starts it with `daemon_reload: true`.
4. **Docker** — Ensures the Docker service is started and enabled.

**Data flow:** Ansible SSH → node → writes profile script, runs `nvpmodel`, copies systemd unit, triggers handler to `systemctl enable --now jetson-clocks`.

### `appliance.yml`

This playbook provisions the Alpine-based appliance node:

1. **Package install** — Uses `community.general.apk` to install baseline packages: `bash`, `curl`, `dnsmasq`, `git`, `iptables`, `openssh`, `openssl`, `python3`, `py3-pip`, `sudo`, and others.
2. **Sudoers config** — Ensures `/etc/sudoers` includes `#includedir /etc/sudoers.d`, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group.
3. **OpenRC services** — Enables and starts `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

**Key difference from other nodes:** The appliance uses **OpenRC** as its init system, not systemd. Service management goes through `ansible.builtin.service` which auto-detects the init system.

---

## Hardware Inventory Files

Each `*.yaml` file under `homelab-iac/hardware/` captures:

- **system** — Device tree model (e.g., `Raspberry Pi 4 Model B Rev 1.5`)
- **cpu_lines** — Architecture, core count, max/cur MHz, NUMA topology
- **block_devices** — MMC cards with size and serial
- **nic_lines** — Interface state, speed, MAC, driver (e.g., `bcmgenet` for Pi Ethernet, `brcmfmac` for WiFi)
- **gpu_lines** — GPU info (empty for Pi nodes; populated on Jetsons)
- **probed_utc** — Timestamp of last hardware probe

These files are consumed by the `read_inventory` tool and feed `inventory.json` / `inventory.md` for cluster-wide awareness.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:17 AM EST.*
