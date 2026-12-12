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

No application-level services (no web servers, databases, or inference engines) are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node's defined and detected roles match — no configuration drift. Its future role as a **SeaweedFS volume** node would add distributed object-storage capacity to the cluster, but no services, ports, or units are provisioned for that yet.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The file `appliance.yml` in `~/homelab-iac/playbooks/` targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** — Uses `community.general.apk` (Alpine's package manager) to install the full package list with `update_cache: true`.
2. **Patch sudoers** — Adds `#includedir /etc/sudoers.d` to `/etc/sudoers` via `lineinfile`, validated with `visudo -cf`.
3. **Deploy sudo drop-in** — Copies the passwordless-sudo rules to `/etc/sudoers.d/wheel` (mode `0440`, root-owned), also validated with `visudo`.
4. **Enable & start services** — Loops over `sshd`, `acpid`, `syslog` using `ansible.builtin.service` with `enabled: true` and `state: started`.

### Network Wiring

The node connects via **eth0** at `192.168.1.167` on the homelab LAN. SSH is the primary access path — Ansible reaches it over the standard SSH port (defined in `inventory.json` as `${INVENTORY.appliance.ssh_port}`). The node is listed in the homelab inventory alongside `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, and other cluster members.

### Data Flow

Because no application services run on `appliance`, there is no inbound or outbound data flow beyond:

- **SSH** (Ansible orchestration, admin access)
- **Syslog** (system messages, local only)
- **ACPI** (hardware events, local only)

The node is a passive participant in the cluster today — ready to be activated when the SeaweedFS volume role is provisioned.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ACPI** | Advanced Configuration and Power Interface | The `acpid` daemon handles power-button and hardware events on the Pi 4. |
| **DHCP** | Dynamic Host Configuration Protocol | `dnsmasq` (installed but not yet enabled as a service) can provide DHCP/DNS — relevant if the node takes on network roles. |
| **FS** | File System | `e2fsprogs` and `dosfstools` provide tools for managing ext and FAT filesystems on SD cards or USB media. |
| **IaC** | Infrastructure as Code | The entire node is provisioned declaratively via the `appliance.yml` Ansible playbook — no manual setup. |
| **NIC** | Network Interface Card | The Pi 4 has three interfaces (eth0, usb0, wlan0); only eth0 is active. |
| **OpenRC** | Open Run Command | Alpine's init system (lighter than systemd); manages service startup/shutdown on this node. |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected — confirms this is a Pi (SoC-based), not a PCIe expansion system. |
| **SOP** | Standard Operating Procedure | The homelab's service-bringup SOP governs how new services (like future SeaweedFS) are deployed to nodes like `appliance`. |
| **SSH** | Secure Shell | The only active remote-access service; Ansible uses SSH to manage the node. |
| **SoC** | System on a Chip | The Pi 4's BCM2711 is a SoC — CPU, GPU, NIC, and USB all on one chip. |
| **USB** | Universal Serial Bus | `usb0` is a USB gadget interface (Pi 4 can act as a USB device); currently unused. |
| **YAML** | YAML Ain't Markup Language | The node's profile, inventory, and playbooks are all written in YAML. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:20 PM EST.*
