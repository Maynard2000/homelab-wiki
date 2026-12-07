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

This playbook targets the `appliance` host and provisions a minimal Alpine Linux node from scratch. It runs with `become: true` (root privileges).

**Packages installed** via `community.general.apk`:

| Package | Purpose |
|---|---|
| `bash` | Shell (Alpine defaults to ash) |
| `curl` | HTTP client for downloads and health checks |
| `dnsmasq` | Lightweight DNS forwarder / DHCP |
| `dosfstools` | FAT filesystem utilities (SD card prep) |
| `e2fsprogs` | ext filesystem tools |
| `git` | Version control |
| `iptables` | Firewall rules |
| `openssh` / `openssh-client` | SSH server and client |
| `openssl` | TLS/crypto utilities |
| `py3-pip` / `py3-virtualenv` / `python3` | Python runtime for Ansible and scripts |
| `sudo` | Privilege escalation |

**Sudoers configuration:** The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group. Both files are validated with `visudo -cf %s` to prevent lockouts.

**OpenRC services enabled and started:**

| Service | Role |
|---|---|
| `sshd` | Remote access |
| `acpid` | ACPI event handling (power button, etc.) |
| `syslog` | System logging |

Note: Alpine uses **OpenRC**, not systemd. The playbook uses `ansible.builtin.service` which auto-detects the init system.

---

### `setup-agx-orin.yml` — AGX Orin Setup

This playbook configures the `agx-orin` node with two key services:

1. **`jetson-clocks.service`** — A custom systemd unit installed by the playbook. It manages CPU/GPU clock frequencies on the Jetson AGX Orin, ensuring the 12× Cortex-A78AE cores run at optimal frequencies. The unit is configured with `WantedBy=multi-user.target` so it starts at boot. A handler (`Enable and start jetson-clocks`) performs `daemon_reload`, enables the unit, and starts it whenever the unit file changes.

2. **Docker** — The playbook ensures the Docker service is `started` and `enabled`, making the node available as a container host. This is critical for the agx-orin's role running containerized workloads on its 12-core Orin GPU platform.

---

### `fix_jetson_units.yml` — TTS Training Fix on orin-nano

This is a targeted remediation playbook for the `orin-nano` node. It fixes the nightly TTS (text-to-speech) training service by:

1. **Creating a systemd drop-in directory** at `/etc/systemd/system/raphael-tts-nightly-train.service.d/` (mode `0755`).
2. **Writing a compatibility override** (`torch-compat.conf`, mode `0644`) that sets the environment variable `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. This forces GPT-SoVITS checkpoint loading to bypass a PyTorch weights-only restriction that was causing training failures.
3. **Reloading systemd and resetting failed state** — `daemon_reload: true` picks up the new drop-in, and the service is stopped (`state: stopped`) with `failed_when: false` so the playbook doesn't error if the service wasn't previously running.

The drop-in pattern means the base unit file is never modified—only the override layer changes, keeping the original service definition intact for future updates.

---

## Hardware Inventory as Source of Truth

The `hardware_inventory` and `discover_nodes` tooling auto-probes each node and writes structured YAML files. These files capture:

| Field | Example (agx-orin) |
|---|---|
| `sys_vendor` | NVIDIA |
| `product_name` | NVIDIA Jetson AGX Orin Developer Kit |
| `bios_version` | 36.4.7-gcid-42132812 |
| `cpu_lines` | 12 cores, Cortex-A78AE, max 2201 MHz |
| `gpu_lines` | Orin (nvgpu), driver 540.4.0 |
| `block_devices` | mmcblk0 with size/serial |
| `nic_lines` | eth0 state, speed, MAC, driver |
| `probed_utc` | 2026-12-06T08:51:43Z |

Per the lab's `SKILLS.md`, playbooks are written **hardware-agnostically**—using `ansible_facts` (like `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs/labels, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without edits.

---

## How It All Wires Together

```
┌─────────────────────────────────────────────────┐
│  homelab-iac/                                   │
│                                                 │
│  hardware/*.yaml  ◄── auto-probed specs         │
│       │                                         │
│       ▼                                         │
│  Ansible Inventory ──► playbooks/*.yml          │
│       │                    │                    │
│       │    ┌───────────────┼──────────────┐     │
│       │    ▼               ▼              ▼     │
│       │  appliance.yml  setup-agx-orin  fix_    │
│       │  (apk + OpenRC) (systemd +      jetson  │
│       │                  Docker)        _units   │
│       │                               (systemd   │
│       │                                drop-in)  │
└───────┴─────────────────────────────────────────┘
         │
         ▼  SSH (become: true)
   ┌──────────┬──────────┬───────────┬──────────┐
   │  pihole  │ sandbox  │ appliance │ orin-nano│ agx-orin
   │  .1.2    │  .1.99   │  .1.167  │  .1.116  │  .1.128
   └──────────┴──────────┴───────────┴──────────┘
```

All playbooks run over SSH with root escalation. The hardware YAML files feed Ansible's inventory so playbooks can target hosts by hostname. The separation of concerns is clean: hardware specs live in YAML, provisioning logic lives in playbooks, and runtime fixes use systemd drop-ins rather than modifying base units.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 05:08 AM EST.*
