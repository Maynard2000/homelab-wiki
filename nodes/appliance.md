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
| `syslog` | System logging (Alpine's built-in syslogd) |

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node's current role matches its defined intent — no drift. The **future** designation of `seaweedfs-volume` indicates a planned role as a distributed storage volume node using [SeaweedFS](https://github.com/seaweedfs/seaweedfs), a fast, distributed file system. When that role is activated, the node will likely run a SeaweedFS volume server process and expose storage ports.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via the playbook `appliance.yml` in the `homelab-iac` repository. The playbook:

1. **Targets** `hosts: appliance` with `become: true` (runs as root).
2. **Installs packages** using the `community.general.apk` module (Alpine's package manager).
3. **Patches sudoers** to enable the `sudoers.d` include directory and writes a drop-in file granting passwordless sudo to `maynard` and the `wheel` group.
4. **Enables and starts** the three OpenRC services listed above.

### Service Bringup SOP

Per the homelab's **Service Bringup Standard Operating Procedure**, `appliance` is listed as a valid target node in the inventory. When a new service is deployed here, the standard flow is:

1. Select node → prepare directory (`/opt/<service>`) → deploy via Ansible playbook → start service via OpenRC → verify health and logs.
2. Commit changes to `homelab-iac` and update the wiki.

### Network Position

The node is reachable at `192.168.1.167` over SSH on the standard port. It sits on the same `192.168.1.0/24` LAN as the rest of the cluster. With no application services running, it currently exposes only SSH (port 22).

### Data Flow

Currently **no data flows** through this node. It is idle beyond heartbeat-level SSH connectivity. Once the `seaweedfs-volume` role is activated, it will participate in distributed block/file storage traffic, likely communicating with other cluster nodes over the LAN.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ACPI** | Advanced Configuration and Power Interface | The `acpid` daemon handles power events (e.g., shutdown button) on the Pi. |
| **NIC** | Network Interface Card | The Pi has three NICs (eth0, usb0, wlan0); only eth0 is active. |
| **IaC** | Infrastructure as Code | The entire node config lives in `appliance.yml` — no manual setup. |
| **SOP** | Standard Operating Procedure | The homelab's documented runbook for safely bringing up new services. |
| **SSH** | Secure Shell | The only active service port; used for Ansible provisioning and admin access. |
| **OpenRC** | Open Run Command | Alpine's init system (lighter than systemd); manages service start/enable. |
| **APK** | Alpine Package Keeper | Alpine's package manager, used by the `community.general.apk` Ansible module. |
| **Drift** | Configuration Drift | The gap between defined intent and detected reality; `appliance` has none. |
| **SeaweedFS** | (proper noun) | A distributed file system planned as the future role for this node. |
| **LAN** | Local Area Network | The `192.168.1.0/24` network all homelab nodes share. |
| **Gb/s** | Gigabits per second | eth0's link speed — adequate for storage traffic when SeaweedFS is deployed. |
| **MAC** | Media Access Control | Hardware address uniquely identifying each network interface. |
| **ACPI** | Advanced Configuration and Power Interface | Daemon enabled to handle hardware power events on the Pi. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:05 PM EST.*
