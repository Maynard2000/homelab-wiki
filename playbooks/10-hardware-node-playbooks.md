# Hardware & Node Provisioning Playbooks

## Overview

The homelab runs a heterogeneous fleet of four nodes—three Raspberry Pi 4s and one NVIDIA Jetson AGX Orin—managed entirely through Ansible playbooks and hardware inventory YAML files under `homelab-iac/hardware/`. This page documents what each node is, what's installed on it, and how provisioning is wired together.

> **Note:** `orin-nano` (`192.168.1.116`) has been removed from the live inventory and is no longer provisioned. Its hardware file (`orin-nano.yaml`) still exists in the repo for reference but is not targeted by any active playbook.

---

## Node Inventory

| Node (`hostname` / `IP`) | Hardware | CPU | Cores |
|---|---|---|---|
| `pihole` (`192.168.1.2`) | Pi 4 Model B Rev 1.1 | Cortex-A72 @ 1500 MHz | 4 |
| `sandbox` (`192.168.1.99`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1800 MHz | 4 |
| `appliance` (`192.168.1.167`) | Pi 4 Model B Rev 1.5 | Cortex-A72 @ 1500 MHz | 4 |
| `agx-orin` (`192.168.1.128`) | Jetson AGX Orin Dev Kit | Cortex-A78AE @ 2201 MHz | 12 |

All nodes are `aarch64`. Each has a corresponding hardware inventory file under `homelab-iac/hardware/` (e.g., `agx-orin.yaml`, `sandbox.yaml`, `pihole.yaml`, `appliance.yaml`). These files serve as the **sole source of truth** for live hardware specs—capturing system vendor, board model, CPU topology, GPU info, block devices, and NIC details. They are auto-probed (timestamps like `probed_utc: '2026-12-06T08:51:43Z'` confirm this) and feed into Ansible's inventory system.

---

## What Each Node Does

### Raspberry Pi 4 Nodes

- **`pihole` (`192.168.1.2`)** — DNS sinkhole / ad-blocker. Runs on a Pi 4 with 4× Cortex-A72 cores, a 29.7 GB mmcblk0 card, and 2 GB zram swap. Gigabit Ethernet via `bcmgenet` on `eth0`.
- **`sandbox` (`192.168.1.99`)** — General-purpose experimentation node. Pi 4 Rev 1.5 with 4× Cortex-A72 @ 1800 MHz (currently scaled to 1000 MHz), a 7.4 GB mmcblk0 card, and no active zram. Ethernet up at 1000 Mb/s.
- **`appliance` (`192.168.1.167`)** — Lightweight Alpine Linux appliance. Pi 4 Rev 1.5 with 4× Cortex-A72 @ 1500 MHz. Ethernet up at 1000 Mb/s. Also has `usb0` (down) and `wlan0` (down) interfaces.

### NVIDIA Jetson Node

- **`agx-orin` (`192.168.1.128`)** — AI/ML inference node. Jetson AGX Orin Developer Kit with 12× Cortex-A78AE cores @ 2201 MHz and an integrated Orin GPU (nvgpu driver 540.4.0). BIOS version 36.4.7. This is the most powerful node in the fleet and handles GPU-accelerated workloads.

---

## Hardware Inventory Files

Each YAML file under `homelab-iac/hardware/` captures a structured snapshot of the node's hardware:

| Field | Purpose |
|---|---|
| `system` | Vendor, board model, BIOS version/date |
| `cpu_lines` | Architecture, core count, clock speeds |
| `gpu_lines` | GPU model and driver version |
| `block_devices` | Storage devices, sizes, type |
| `nic_lines` | Network interfaces, speed, MAC, driver |
| `probed_utc` | Timestamp of last hardware probe |

These files are consumed by `profile_infra.yaml`, which maps each node to its **roles** (e.g., `control-plane`, `ansible-orchestrator`), **services** (e.g., `raphael-web` on port `8090`), and **status** (active/drift detection). The profile system compares defined state against detected state to flag configuration drift.

---

## Provisioning Playbooks

### Appliance Playbook (`appliance.yml`)

The `appliance` node runs **Alpine Linux** (not Raspberry Pi OS) and is provisioned via a dedicated Ansible playbook. Key details:

- **User:** `maynard` with passwordless sudo
- **Init system:** OpenRC (not systemd)
- **Package manager:** `apk` (Alpine Package Keeper)

**Installed packages:**

- `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv`
- `dnsmasq` (lightweight DNS/DHCP)
- `iptables` (firewall)
- `openssh`, `openssh-client`, `openssl`
- `dosfstools`, `e2fsprogs` (filesystem tools)
- `sudo`

**Services enabled at boot:**

- `sshd` — remote access
- `acpid` — ACPI event handling
- `syslog` — system logging

The playbook also configures `/etc/sudoers.d/wheel` to grant the `maynard` user and `wheel` group full passwordless sudo access, with `!requiretty` to allow non-interactive sudo (essential for Ansible automation).

### Other Nodes

The `pihole`, `sandbox`, and `agx-orin` nodes are provisioned through their own playbooks (not shown in the current file set) but follow the same pattern: hardware YAML → Ansible inventory → role-based playbook execution.

---

## How It All Wires Together

1. **Hardware probe** runs on each node, writing structured YAML to `homelab-iac/hardware/<hostname>.yaml`.
2. **`profile_infra.yaml`** reads these files and maps each node to roles, services, and expected state.
3. **Ansible playbooks** target nodes by hostname from inventory, applying configuration via SSH.
4. **Drift detection** compares `defined` vs. `detected` state in the profile—any mismatch is flagged.

The `raphael-web` service (port `8090`, unit `raphael-web.service`) runs on the control-plane node and serves the wiki/orchestration interface.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **YAML** | YAML Ain't Markup Language | Human-readable config format used for all hardware inventory files |
| **NIC** | Network Interface Card | Physical/virtual network adapter; tracked per node for connectivity |
| **ACPI** | Advanced Configuration and Power Interface | Power management protocol; `acpid` daemon runs on appliance |
| **SSH** | Secure Shell | Encrypted remote access protocol; `sshd` enabled on all nodes |
| **DNS** | Domain Name System | Resolution service; `dnsmasq` on appliance, Pi-hole on pihole node |
| **DHCP** | Dynamic Host Configuration Protocol | Auto-assigns IPs; `dnsmasq` can serve this role |
| **MAC** | Media Access Control | Unique hardware address for each network

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 01:17 AM EST.*
