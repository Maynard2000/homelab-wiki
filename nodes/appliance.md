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

No application-level services are defined or detected. The `services` array in the node YAML is empty across all states (`defined: []`, `detected: []`, `future: []`).

---

## Role & Future Plans

| State | Role |
|---|---|
| **Defined** | `diskless-alpine-node` |
| **Detected** | `diskless-alpine-node` |
| **Future** | `seaweedfs-volume` |

The node's defined and detected roles are in sync (no drift). The future role of `seaweedfs-volume` indicates a planned expansion to serve as a distributed storage volume node, but no SeaweedFS packages, services, or ports are currently configured.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `~/homelab-iac/playbooks/appliance.yml`:

- **Target host:** `appliance`
- **Privilege escalation:** `become: true` (root)
- **Package manager:** `community.general.apk` (Alpine's `apk`)
- **Tasks:** Install packages → patch sudoers → enable OpenRC services

### Service Bringup SOP

Per the homelab's standard operating procedure, any future service deployment on `appliance` would follow:

1. Select node based on resource requirements
2. Create service directory (e.g., `/opt/<service>`)
3. Deploy via Ansible playbook
4. Start and enable using OpenRC
5. Verify health, review logs, rollback if needed

### Network & Access

- **SSH:** Standard port 22 via `sshd`
- **IP:** `192.168.1.167` on the `192.168.1.0/24` LAN
- **No additional ports** are open or configured

### Drift Status

The node reports **no drift** — defined state matches detected state. It is registered, reachable, and operating as expected for its current minimal role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:08 PM EST.*
