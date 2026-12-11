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

No application-level services are defined or detected. The `services` list in the node YAML is empty (`defined: []`, `detected: []`).

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently aligned with its defined role—no drift between intent and reality. Its future role as a **SeaweedFS volume** node suggests it will eventually serve as a distributed storage target, leveraging its network connectivity and lightweight footprint.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **Inventory Registration:** The node is registered in `~/homelab-iac/inventory.json` with hostname `appliance` and IP `192.168.1.167`.
2. **Ansible Playbook:** The file `appliance.yml` in `~/homelab-iac/playbooks/` targets `hosts: appliance` with `become: true` (root escalation).
3. **Package Install:** Uses `community.general.apk` module to install packages via Alpine's `apk` package manager.
4. **Sudo Hardening:** Drops a sudoers fragment into `/etc/sudoers.d/wheel` with `visudo -cf` validation.
5. **Service Enable:** Loops over `sshd`, `acpid`, `syslog` to enable and start each via OpenRC.

### Network Wiring

- The node is reachable at **192.168.1.167** on the default SSH port (defined in inventory).
- It uses **eth0** as its sole active network interface at 1 Gb/s.
- No firewall rules beyond baseline `iptables` are configured by the playbook.

### Data Flow

Currently, `appliance` has **no inbound or outbound data flows** to other homelab services. It is an isolated utility node. When the future SeaweedFS role is activated, it will likely communicate with other cluster nodes for replication and volume serving.

### Service Bringup SOP

Per the homelab's standard operating procedure, any future service deployment on `appliance` would follow:

1. Select node based on resource requirements
2. Create service directory at `/opt/<service>`
3. Deploy via Ansible playbook
4. Start and enable using OpenRC
5. Verify health, review logs, commit to `homelab-iac`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | The physical/virtual network adapter; `appliance` uses eth0 at 1 Gb/s |
| **ACPI** | Advanced Configuration and Power Interface | Power management protocol; `acpid` handles events like power button |
| **APK** | Alpine Package Keeper | Alpine Linux's package manager, used by the Ansible playbook |
| **IaC** | Infrastructure as Code | The entire homelab is provisioned via Ansible playbooks in `homelab-iac` |
| **SOP** | Standard Operating Procedure | Documented process for safely bringing up new services |
| **SSH** | Secure Shell | Encrypted remote access protocol; `sshd` is the only network service running |
| **MAC** | Media Access Control | Hardware-level network address unique to each NIC |
| **PCI** | Peripheral Component Interconnect | Bus standard for expansion cards; none detected (diskless Pi) |
| **Gb/s** | Gigabits per second | Network throughput unit; eth0 operates at 1 Gb/s |
| **Drift** | Configuration Drift | Divergence between defined intent and detected reality; `appliance` has none |
| **SeaweedFS** | Seaweed File System | Distributed storage system planned as the node's future role |
| **OpenRC** | Open Run Control | Alpine's init system (alternative to systemd); manages service lifecycle |
| **YAML** | Yet Another Markup Language | Config format used for inventory, profiles, and playbooks |
| **Sudo** | Superuser Do | Privilege escalation tool; configured for passwordless use by `maynard` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:02 AM EST.*
