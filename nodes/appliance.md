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
- **acpid** — ACPI event handler (power button, etc.)
- **syslog** — System logging

No application-level services are defined or detected. The `services` array in the node YAML is empty (`defined: []`, `detected: []`), confirming this is a bare utility node.

---

## Roles & Future Plans

| Status | Role |
|---|---|
| **Defined / Detected** | `diskless-alpine-node` |
| **Future** | `seaweedfs-volume` |

The node is currently assigned the role **diskless-alpine-node** — both in defined intent and detected reality. A future role of **seaweedfs-volume** is planned but not yet provisioned. No services, models, or ports are associated with this node today.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `~/homelab-iac/playbooks/appliance.yml`:

- **Host target:** `appliance` (from `inventory.json`)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` (Alpine's `apk`)
- **Tasks:** Install packages → patch sudoers → enable OpenRC services

### Network & Access

- **IP:** `192.168.1.167`
- **SSH:** Standard port 22 via `sshd`
- **No application ports** are open or configured

### Data Flow

There is no active data flow. The node is a passive utility — reachable over SSH, capable of running scripts or network tasks, but not serving any workloads. When the future SeaweedFS role is activated, it will require a service directory (e.g., `/opt/seaweedfs`), an OpenRC unit, and disk provisioning (currently absent — no block devices detected).

---

## Drift Status

| Defined | Detected | Drift |
|---|---|---|
| active | active | **none** |

The node's defined and detected states are in sync. No configuration drift has been recorded.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:02 PM EST.*
