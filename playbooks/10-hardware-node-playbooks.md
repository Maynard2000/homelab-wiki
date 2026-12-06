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

This playbook targets the `appliance` host and configures it as a minimal Alpine Linux utility node. It runs with `become: true` (root privileges) and performs three key operations:

1. **Package installation** — Uses `community.general.apk` to install a curated list of packages: `bash`, `curl`, `dnsmasq`, `dosfstools`, `e2fsprogs`, `git`, `iptables`, `openssh`, `openssl`, `py3-pip`, `py3-virtualenv`, `python3`, `sudo`, and others. The `update_cache: true` flag ensures the apk index is fresh before installing.

2. **Sudoers configuration** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. The file is validated with `visudo -cf %s` to prevent syntax errors from locking out access.

3. **OpenRC service enablement** — Enables and starts three essential services via the `ansible.builtin.service` module: `sshd` (remote access), `acpid` (power button handling), and `syslog` (system logging).

The appliance node's hardware inventory (`appliance.yaml`) shows three NICs: `eth0` (up, 1000 Mb/s, `bcmgenet` driver), `usb0` (down, `configfs-gadget.pi4_appliance` driver), and `wlan0` (down, `brcmfmac` driver). The USB gadget interface suggests the node can also present itself over USB networking—a common pattern for headless Pi provisioning.

---

### `setup-agx-orin.yml` — AGX Orin Base Configuration

This playbook provisions the `agx-orin` node with two critical services:

1. **`jetson-clocks.service`** — A custom systemd unit installed via the playbook. It manages CPU/GPU clock frequencies on the Jetson AGX Orin, ensuring the 12× Cortex-A78AE cores run at their optimal 2201 MHz. The unit is configured with `[Install] WantedBy=multi-user.target` so it starts at boot. A handler (`Enable and start jetson-clocks`) triggers a `daemon_reload` and starts the service whenever the unit file changes.

2. **Docker** — The playbook ensures the Docker service is `started` and `enabled`, making the AGX Orin available as a container host. This is essential for running containerized workloads on the node's 12-core ARM64 platform.

The hardware inventory (`agx-orin.yaml`) confirms the node runs BIOS version `36.4.7-gcid-42132812` (dated 09/18/2025), has an Orin GPU (`nvgpu` driver, version 540.4.0), and 12 online CPUs (0–11) in a single NUMA node.

---

### `fix_jetson_units.yml` — TTS Training Service Fix

This targeted playbook addresses a specific issue on `orin-nano`: the nightly TTS (text-to-speech) training service `raphael-tts-nightly-train.service` needs a PyTorch compatibility environment variable. The playbook:

1. **Creates a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/` (mode `0755`).

2. **Writes a drop-in override** (`torch-compat.conf`, mode `0644`) that sets `Environment="TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1"` under `[Service]`. This forces GPT-SoVITS checkpoint loading to bypass a weights-only restriction in PyTorch.

3. **Reloads systemd and stops the service** with `daemon_reload: true` and `state: stopped` (using `failed_when: false` to tolerate the service not being in a failed state). This ensures the next scheduled run picks up the new environment variable.

---

## How Provisioning Is Wired Together

### Data Flow

```
Hardware Probe → hardware/*.yaml → Ansible Inventory → Playbooks → Nodes
```

1. **Auto-probing** — A discovery process (referenced as `discover_nodes` in `lab-runner/SKILLS.md`) probes each node's hardware and writes structured YAML files under `homelab-iac/hardware/`. These files capture `sys_vendor`, `dt_model`, CPU topology, block devices, NIC details, and GPU info with UTC timestamps.

2. **Inventory integration** — The YAML files feed into Ansible's inventory system, making each node addressable by hostname (`pihole`, `sandbox`, `appliance`, `orin-nano`, `agx-orin`).

3. **Hardware-agnostic playbooks** — Per the `lab-runner/SKILLS.md` guidelines, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`, `ansible_devices`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

### Playbook Organization

| Playbook | Target Host | Purpose |
|---|---|---|
| `appliance.yml` | `appliance` | Alpine package install, sudoers, OpenRC services |
| `setup-agx-orin.yml` | `agx-orin` | Docker + jetson-clocks systemd unit |
| `fix_jetson_units.yml` | `orin-nano` | TTS training service env fix |

All playbooks live under `homelab-iac/playbooks/` and use `become: true` for root-level operations. The separation of concerns is clean: hardware inventory is read-only truth, playbooks are idempotent configuration, and systemd units are the runtime artifacts that keep services alive across reboots.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 23:08 UTC.*
