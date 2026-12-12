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
| `sshd` | Remote SSH access for Ansible and admin sessions |
| `acpid` | ACPI event daemon (power-button handling) |
| `syslog` | System logging daemon |

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## What Each Component Does (Plain English)

- **`dnsmasq`** — A lightweight DNS forwarder and DHCP server. Installed but not yet enabled as a service; likely staged for future network utility work.
- **`iptables`** — Packet-filter firewall rules. Provides network-level access control.
- **`dosfstools` / `e2fsprogs`** — Utilities for creating and checking FAT32 and ext2/3/4 filesystems. Useful for SD-card or USB maintenance on the Pi.
- **`openssl`** — TLS/SSL toolkit for certificate generation and encrypted communications.
- **`python3` + `py3-pip` + `py3-virtualenv`** — Python runtime and package management, enabling Ansible module execution and future scripting.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The file `appliance.yml` in `~/homelab-iac/playbooks/` targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** via `community.general.apk` (Alpine's package manager).
2. **Patch `/etc/sudoers`** to include the `sudoers.d` drop-in directory.
3. **Write `/etc/sudoers.d/wheel`** with passwordless sudo for `maynard` and the `wheel` group.
4. **Enable and start** `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Inventory & Registration

The node is registered in `profile_infra.yaml` with:

- **Role (defined & detected):** `diskless-alpine-node`
- **Role (future):** `seaweedfs-volume`
- **Status:** `active`, **drift:** `none`
- **Loaded models:** none

The IP address `192.168.1.167` is assigned via the homelab inventory (`inventory.json`). SSH access uses the standard port configured in the inventory.

### Data Flow

Currently, `appliance` has **no inbound or outbound service traffic**. It is reachable only via SSH. When the future `seaweedfs-volume` role is activated, it will expose a SeaweedFS data-node port for distributed object storage, but no ports are open today beyond `22/tcp` (SSH).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ACPI** | Advanced Configuration and Power Interface | `acpid` handles power events (e.g., shutdown button) on the Pi |
| **DHCP** | Dynamic Host Configuration Protocol | `dnsmasq` can serve DHCP; staged for future network roles |
| **DNS** | Domain Name System | `dnsmasq` also acts as a DNS forwarder |
| **IaC** | Infrastructure as Code | The entire node is provisioned declaratively via Ansible YAML |
| **NIC** | Network Interface Card | The Pi's ethernet adapter (`eth0`) is the sole active network path |
| **OpenRC** | Open Run-C Service Controller | Alpine's init system (vs. systemd on other nodes) |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected—confirms diskless/USB-boot design |
| **SOP** | Standard Operating Procedure | The homelab's service-bringup runbook governs how new services deploy here |
| **SSH** | Secure Shell | The only active service port; used for Ansible and admin access |
| **TLS/SSL** | Transport Layer Security / Secure Sockets Layer | `openssl` provides crypto utilities for certificates |
| **VM** | Virtual Machine | N/A here, but `py3-virtualenv` creates isolated Python environments |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:23 PM EST.*
