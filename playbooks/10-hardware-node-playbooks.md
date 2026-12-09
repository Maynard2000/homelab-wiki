# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of nodes—three Raspberry Pi 4s and two NVIDIA Jetson boards—managed entirely through Ansible playbooks and hardware inventory YAML files. This page documents what each node is, what's installed on it, and how provisioning is wired together under the hood.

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
- **appliance** (`192.168.1.167`) — Lightweight Alpine Linux appliance. Runs `dnsmasq`, `iptables`, and `openssh`. Provisioned via a dedicated Ansible playbook (`appliance.yml`). Uses `bcmgenet` on `eth0` at 1000 Mb/s, plus a USB gadget interface (`usb0`) and `brcmfmac` Wi-Fi (`wlan0`), both currently down.

### NVIDIA Jetson Nodes

- **orin-nano** (`192.168.1.116`) — Jetson Orin NX Dev Kit. 8× Cortex-A78AE cores. Used for edge AI / inference workloads.
- **agx-orin** (`192.168.1.128`) — Jetson AGX Orin Dev Kit. 12× Cortex-A78AE cores, 32 GB memory, NVMe storage, running Ubuntu 26.04.1 LTS. Designated as the **deep-strategist** role. Hosts two LLM inference services:
  - `qwen2.5-32b.service` on port **8080** (enabled)
  - `qwen2.5-vl-7b.service` on port **8082** (enabled)

---

## Hardware Inventory Files

Each node's hardware YAML (e.g., `pihole.yaml`) is auto-probed and captures:

- **System model** (`dt_model`) — board revision
- **CPU topology** — architecture, core count, clock speeds, NUMA layout
- **Block devices** — storage size, type (mmc, NVMe), zram swap
- **NIC details** — interface state, link speed, MAC address, kernel driver
- **Probe timestamp** — `probed_utc` confirms freshness

These files are the canonical source consumed by Ansible's inventory system. No manual spec entry—everything is discovered and committed.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node runs Alpine Linux and is provisioned via a dedicated Ansible playbook targeting `hosts: appliance` with `become: true`.

**Installed packages:**

- `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv`
- `dnsmasq` (DNS/DHCP), `iptables` (firewall)
- `openssh`, `openssh-client`, `openssl`
- `dosfstools`, `e2fsprogs` (filesystem tools)
- `sudo`

**Configuration tasks:**

- Ensures `/etc/sudoers` includes `#includedir /etc/sudoers.d`
- Grants passwordless sudo to user `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`
- Enables and starts OpenRC services: `sshd`, `acpid`, `syslog`

### Jetson Node Services

The `agx-orin` node runs LLM inference as systemd services:

| Service | Port | Unit | State |
|---|---|---|---|
| `qwen2.5-32b` | 8080 | `qwen2.5-32b.service` | enabled |
| `qwen2.5-vl-7b` | 8082 | `qwen2.5-vl-7b.service` | enabled |

These are referenced in the orchestrator inventory via variable interpolation (e.g., `${INVENTORY.agx-orin.services.llm.port}`), keeping port and unit names DRY across playbooks and orchestration configs.

---

## How It All Wires Together

1. **Hardware probing** — Each node's specs are auto-discovered and committed as YAML under `homelab-iac/hardware/`.
2. **Ansible inventory** — Hardware YAMLs feed into Ansible's inventory, making node specs available as variables.
3. **Playbooks** — Per-node or per-role playbooks (like `appliance.yml`) apply configuration: packages, services, users, firewall rules.
4. **Service orchestration** — The orchestrator references inventory variables to wire LLM service endpoints, ensuring port/unit consistency across the stack.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:41 PM EST.*
