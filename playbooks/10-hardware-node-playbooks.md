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

A curated set of packages is installed via `community.general.apk`:

| Package | Purpose |
|---|---|
| `bash` | Shell (replaces default `ash`) |
| `curl` | HTTP client for downloads and health checks |
| `dnsmasq` | Lightweight DNS forwarder / DHCP server |
| `dosfstools` | FAT filesystem utilities (SD card management) |
| `e2fsprogs` | ext filesystem tools |
| `git` | Version control |
| `iptables` | Firewall rules |
| `openssh` / `openssh-client` | SSH server and client |
| `openssl` | TLS/crypto utilities |
| `py3-pip` / `py3-virtualenv` / `python3` | Python runtime for Ansible and scripting |
| `sudo` | Privilege escalation |

**2. Sudoers Configuration**

The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. The `!requiretty` default allows sudo from non-interactive contexts (e.g., Ansible SSH without a TTY).

**3. OpenRC Services**

Three essential services are enabled and started via the `ansible.builtin.service` module (which maps to OpenRC on Alpine):

- `sshd` — SSH daemon for remote access
- `acpid` — ACPI event daemon (power button handling)
- `syslog` — System logging

---

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook configures the `agx-orin` node with two critical services:

**1. `jetson-clocks.service`**

A custom systemd unit installed on the AGX Orin to manage CPU/GPU clock frequencies. The playbook writes the unit file with `[Install] WantedBy=multi-user.target`, ensuring it starts on boot. A handler (`Enable and start jetson-clocks`) performs `daemon_reload`, enables the service, and starts it—triggered only when the unit file changes (via `notify`).

**2. Docker**

The standard Docker engine is ensured running and enabled via `ansible.builtin.systemd`. This gives the AGX Orin container orchestration capability for workloads that benefit from its 12 cores and Orin GPU.

---

### `fix_jetson_units.yml` — TTS Training Fix for Orin Nano

This is a targeted remediation playbook for `orin-nano`. It fixes the nightly TTS (text-to-speech) training service by addressing a PyTorch checkpoint-loading compatibility issue:

**1. Drop-in Directory**

Ensures `/etc/systemd/system/raphael-tts-nightly-train.service.d/` exists with mode `0755`.

**2. Environment Variable**

Writes a drop-in override file `torch-compat.conf` containing:

```ini
[Service]
Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"
```

This environment variable forces GPT-SoVITS checkpoint loading to work correctly with the installed PyTorch version on the Jetson's ARM64 platform.

**3. Service Reset**

Reloads the systemd daemon, stops the service (with `failed_when: false` to tolerate already-stopped state), clearing any failed state so the next scheduled run starts cleanly.

---

## How It All Wires Together

### Data Flow

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
```

1. **Probing**: A discovery process (referenced as `discover_nodes` in the skills documentation) runs on each node, collecting hardware facts and writing them to YAML files under `homelab-iac/hardware/`.
2. **Inventory**: These YAML files feed Ansible's inventory system, providing hostnames, IPs, and hardware metadata.
3. **Playbooks**: Targeted playbooks in `homelab-iac/playbooks/` apply configuration to specific hosts or groups.

### Design Principles

Per the lab's `SKILLS.md`, playbooks are written to be **hardware-agnostic**:

- Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`) rather than hardcoded values.
- Reference filesystems by UUID/label (`UUID=...`) not device paths.
- Use capability checks (`command -v nvidia-smi`) to detect GPU presence rather than assuming node identity.

This means playbooks survive hardware upgrades, drive swaps, and node migrations without edits.

### systemd vs. OpenRC

| Node Type | Init System | Service Module |
|---|---|---|
| Raspberry Pi (Debian-based) | systemd | `ansible.builtin.systemd` |
| Appliance (Alpine) | OpenRC | `ansible.builtin.service` |
| Jetson (Ubuntu-based) | systemd | `ansible.builtin.systemd` |

The playbook author selects the appropriate module per node's OS family. Alpine uses OpenRC's `rc-service` under the hood; Debian/Ubuntu nodes use `systemctl`.

### Network Topology

All five nodes connect via gigabit Ethernet (`1000Mb/s`) on their respective `eth0` interfaces, driven by the `bcmgenet` kernel module on the Pi 4s. The Jetson nodes use their own onboard Ethernet controllers. Wireless interfaces (`wlan0`) are present but down on all Pi nodes. The `appliance` node additionally has a `usb0` gadget interface (`configfs-gadget.pi4_appliance` driver) for USB networking, also currently down.

---

## Summary Table

| Playbook | Target | Key Actions |
|---|---|---|
| `appliance.yml` | `appliance` | Install packages, configure sudo, enable OpenRC services |
| `setup-agx-orin.yml` | `agx-orin` | Install `jetson-clocks.service`, enable Docker |
| `fix_jetson_units.yml` | `orin-nano` | Add PyTorch env var drop-in, reset TTS training service |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:34 AM EST.*
