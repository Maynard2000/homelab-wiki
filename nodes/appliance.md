# Node Deep-Dive: `appliance`

## Overview

The `appliance` node is a lightweight, diskless Alpine Linux edge device in the homelab. It runs on a **Raspberry Pi 4 Model B Rev 1.5** and serves as a minimal-footprint utility node. Currently it carries **no active services** beyond baseline system daemons, but it is registered for a future role as a **SeaweedFS volume** node.

---

## Hardware Profile

| Node (`IP`) | Hardware | CPU | NIC |
|---|---|---|---|
| `appliance` (`192.168.1.167`) | Raspberry Pi 4 Model B Rev 1.5 | 4 cores @ 1.5 GHz | eth0 (1 Gb/s) |

**Network Interfaces:**

- **eth0** — Up, 1000 Mb/s, MAC `d8:3a:dd:6e:b7:a7`, driver `bcmgenet`
- **usb0** — Down, MAC `c6:85:f2:17:b6:df`, driver `configfs-gadget.pi4_appliance` (USB gadget mode, unused)
- **wlan0** — Down, MAC `d8:3a:dd:6e:b7:a8`, driver `brcmfmac` (Wi-Fi, unused)

No PCI devices or block devices were detected at probe time (`2026-12-06T08:51:43Z`), consistent with a diskless boot configuration.

---

## What Is Installed & Configured

The node runs **Alpine Linux** with **OpenRC** as its init system. The Ansible playbook `appliance.yml` provisions the following:

### Installed Packages

- **Shell & Tools:** `bash`, `curl`, `git`, `sudo`
- **Networking:** `dnsmasq`, `iptables`, `openssh`, `openssh-client`
- **Disk & FS:** `dosfstools`, `e2fsprogs`
- **Python:** `python3`, `py3-pip`, `py3-virtualenv`
- **Security:** `openssl`

### Sudo Configuration

The user `maynard` is granted **passwordless sudo** via `/etc/sudoers.d/wheel`:

```
Defaults:maynard !requiretty
maynard ALL=(ALL:ALL) NOPASSWD: ALL
%wheel ALL=(ALL:ALL) NOPASSWD: ALL
```

The `/etc/sudoers` file is patched to include `#includedir /etc/sudoers.d` so drop-in files are honored.

### OpenRC Services

Three baseline services are enabled and started by the playbook:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently in a **standby state** — provisioned and reachable, but not yet serving any workload. Its planned future role as a **SeaweedFS volume** node would make it a distributed storage target within the homelab's object-storage layer.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The playbook `appliance.yml` (in `~/homelab-iac/playbooks/`) targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** via `community.general.apk` (Alpine's package manager) with cache update.
2. **Patch `/etc/sudoers`** to include the `sudoers.d` drop-in directory, validated with `visudo -cf`.
3. **Write `/etc/sudoers.d/wheel`** granting passwordless sudo to `maynard` and the `wheel` group, mode `0440`.
4. **Enable and start** `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Network Wiring

The node is reachable at **192.168.1.167** over its `eth0` interface. SSH is the primary access method. No additional ports are opened — `dnsmasq` and `iptables` are installed but not configured with active rules or enabled as services, suggesting they are staged for future network-policy work.

### Inventory & Profile Integration

The node appears in `profile_infra.yaml` with `registered: true` and `status: active`. Its endpoint details (IP, SSH port, FQDN) are resolved from `inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). The hardware profile (`appliance.yaml`) is auto-generated from a discovery probe and captures NIC state, CPU topology, and the absence of block devices.

### Service Bringup Path

Per the **Service Bringup SOP**, when `appliance` eventually receives a service (e.g., SeaweedFS), the workflow is:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/seaweedfs`).
3. Deploy via a dedicated Ansible playbook.
4. Start and enable the service using OpenRC.
5. Verify health and commit to `homelab-iac`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | The physical/virtual network adapter; `appliance` uses `eth0` as its sole active connection. |
| **ACPI** | Advanced Configuration and Power Interface | `acpid` listens for power-button and lid events; enabled here for graceful shutdown handling on the Pi. |
| **SSH** | Secure Shell | Encrypted remote-login protocol; the primary way operators reach `appliance`. |
| **IaC** | Infrastructure as Code | The entire node is defined declaratively in Ansible playbooks and YAML profiles — no manual config. |
| **FQDN** | Fully Qualified Domain Name | The node's complete DNS name (e.g., `appliance.homelab.local`), resolved from inventory. |
| **SOP** | Standard Operating Procedure | The documented runbook for safely bringing up new services on any node, including `appliance`. |
| **MAC** | Media Access Control (address) | Unique hardware identifier for each NIC; used for DHCP reservations and network filtering. |
| **PCI** | Peripheral Component Interconnect | Bus standard for expansion cards; `appliance` has none, confirming its minimal/embedded nature. |
| **ACPID** | ACPI Daemon | The userspace process that reacts to ACPI events (power, sleep) — critical for unattended Pi nodes. |
| **OpenRC** | Open Runtime Community | Alpine's init system (alternative to systemd); manages service startup/shutdown on this node. |
| **APK** | Alpine Package Keeper | Alpine Linux's package manager, analogous to `apt` or `dnf`; used by the Ansible playbook. |
| **KV** | Key-Value | A data model where items are stored as key→value pairs; relevant to future SeaweedFS storage role. |
| **DNS** | Domain Name System | `dnsmasq` (installed but not yet enabled) can provide lightweight DNS/DHCP for the local network. |
| **VM** | Virtual Machine | Not used on this node, but `py3-virtualenv` is installed for Python environment isolation if needed. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:49 AM EST.*
