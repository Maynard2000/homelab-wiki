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

- **sshd** — SSH daemon for remote access
- **acpid** — ACPI event daemon (power button handling)
- **syslog** — System logging

No application-level services are defined or detected on this node. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| Defined role | `diskless-alpine-node` |
| Detected role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| Drift | None |

The node's current role matches its defined intent — no drift. The **future role** of `seaweedfs-volume` indicates this node is earmarked to host a SeaweedFS distributed storage volume, which would give the homelab a lightweight, S3-compatible object store across the cluster.

---

## How It Is Deployed & Wired Together

### Ansible Playbook: `appliance.yml`

The playbook targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** — Uses `community.general.apk` (Alpine's package manager) to install the full package list with `update_cache: true`.
2. **Patch sudoers** — Ensures `/etc/sudoers` includes the `#includedir` directive, validated with `visudo -cf`.
3. **Deploy sudoers drop-in** — Copies the passwordless-sudo config to `/etc/sudoers.d/wheel` with mode `0440`.
4. **Enable OpenRC services** — Loops over `sshd`, `acpid`, `syslog` and sets each to `enabled: true, state: started`.

### Network Wiring

The node connects via **eth0** at `192.168.1.167` on the homelab LAN. SSH access uses the standard port (defined in inventory as `${INVENTORY.appliance.ssh_port}`). The node is reachable from the Ansible control node and can be targeted by the service bringup SOP for future deployments.

### Data Flow

Currently, `appliance` has **no inbound or outbound service traffic** — it is a quiet node. When the SeaweedFS volume role is activated, it will likely expose a S3-compatible API port and participate in cluster replication traffic with other storage nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **S3** | Simple Storage Service (AWS API spec) | The future SeaweedFS role will expose an S3-compatible API for object storage |
| **ACPI** | Advanced Configuration and Power Interface | `acpid` handles power events (shutdown button) on the Pi |
| **NIC** | Network Interface Controller | The physical network adapter (eth0) connecting the node to the LAN |
| **PCI** | Peripheral Component Interconnect | No PCI devices detected — confirms this is a Pi, not an expansion-card system |
| **SOP** | Standard Operating Procedure | The service bringup SOP governs how new services are deployed to this node |
| **IaC** | Infrastructure as Code | The `appliance.yml` playbook is the IaC definition for this node's configuration |
| **SSH** | Secure Shell | The only active service — provides remote terminal access for management |
| **MAC** | Media Access Control | Hardware-level network address unique to each NIC on the board |
| **ACID** | Atomicity, Consistency, Isolation, Durability | Database property; relevant when SeaweedFS volume stores data reliably |
| **DNS** | Domain Name System | `dnsmasq` is installed for lightweight DNS/DHCP if needed |
| **FS** | File System | `dosfstools` and `e2fsprogs` provide FAT and ext filesystem utilities |
| **YAML** | Yet Another Markup Language | The config format used for node profiles and Ansible playbooks |
| **API** | Application Programming Interface | SeaweedFS will expose an API for object storage operations |
| **VM** | Virtual Machine | Not used here, but `py3-virtualenv` enables Python virtual environments for scripting |
| **Gb/s** | Gigabits per second | eth0 link speed — 1 Gb/s full duplex on the Pi 4's Ethernet port |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:35 PM EST.*
