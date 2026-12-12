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

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined role** | `diskless-alpine-node` |
| **Detected role** | `diskless-alpine-node` |
| **Future role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently aligned with its defined role. The future role `seaweedfs-volume` indicates a planned expansion where this Pi will host a **SeaweedFS** volume server — a distributed object/file store. This would require a block device (USB SSD or SD card) and a new service unit, but nothing of that sort is deployed yet.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The file `appliance.yml` in `~/homelab-iac/playbooks/` targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** via `community.general.apk` (Alpine's package manager) with `update_cache: true`.
2. **Patch `/etc/sudoers`** to include the `#includedir` directive, validated with `visudo -cf`.
3. **Write `/etc/sudoers.d/wheel`** with passwordless sudo rules, mode `0440`, owner `root`.
4. **Enable and start** `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Network Wiring

The node is reachable at `192.168.1.167` over SSH on the standard port. It sits on the same `192.168.1.0/24` LAN as the rest of the cluster. No reverse-proxy, firewall rules, or port-forwarding are configured — it is a pure internal node.

### Data Flow

Currently there is **no inbound or outbound data flow** beyond SSH management traffic. The node does not run any containers, does not serve HTTP, and does not participate in the RAG pipeline or inference workloads. It is a blank slate awaiting its SeaweedFS role.

### Service Bringup Path (Future)

Per the homelab's **Service Bringup SOP**, when the SeaweedFS volume role is activated:

1. Select `appliance` as the target node.
2. Create `/opt/seaweedfs` on the node.
3. Write a new playbook (e.g., `seaweedfs.yml`) in `~/homelab-iac/playbooks/`.
4. Deploy and enable the service via OpenRC.
5. Verify health, commit to Git, and update the wiki.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | The homelab uses documented SOPs (like Service Bringup) to ensure repeatable, safe deployments across all nodes. |
| **ACPI** | Advanced Configuration and Power Interface | `acpid` handles power events (e.g., shutdown button) on the Pi; critical for unattended headless operation. |
| **NIC** | Network Interface Card | The Pi has three NICs (eth0, usb0, wlan0); only eth0 is active, providing the 1 Gb/s wired connection. |
| **SSH** | Secure Shell | The only remote access method; `sshd` is the sole enabled service for management. |
| **IaC** | Infrastructure as Code | The entire node configuration lives in `appliance.yml` — no manual changes; everything is reproducible from Git. |
| **OpenRC** | Open Run Command | Alpine's init system (lighter than systemd); manages service start/stop/enable on this node. |
| **APK** | Alpine Package Keeper | Alpine's package manager, analogous to `apt` or `dnf`; used by the Ansible playbook to install software. |
| **SeaweedFS** | Seaweed File System | A distributed file/object store planned as the future role for this node; would add volume-serving capability to the cluster. |
| **Drift** | Configuration Drift | The difference between defined (intended) state and detected (actual) state; `appliance` has zero drift, meaning reality matches intent. |
| **MAC** | Media Access Control (address) | A unique hardware identifier for each network interface; used for DHCP reservations and network auditing. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:14 PM EST.*
