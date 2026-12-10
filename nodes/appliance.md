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

---

## What Each Component Does

| Component | Purpose |
|---|---|
| `dnsmasq` | Lightweight DNS forwarder / DHCP server (installed, not enabled by playbook) |
| `iptables` | Firewall rules for network filtering |
| `openssh` / `openssh-client` | SSH server and client for remote administration |
| `dosfstools` / `e2fsprogs` | Utilities for FAT and ext filesystem management |
| `python3` + pip/virtualenv | Python runtime for scripting and tooling |
| `openssl` | TLS/crypto operations |

---

## How It Is Deployed & Wired Together

### Deployment Path

The node is provisioned via the Ansible playbook `appliance.yml` in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/appliance.yml
```

**Playbook flow:**

1. **Package install** — Uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers patch** — Ensures `/etc/sudoers` includes the drop-in directory, then writes `/etc/sudoers.d/wheel` with passwordless rules for `maynard` and the `wheel` group. Both tasks validate with `visudo -cf`.
3. **Service enable** — Loops over `sshd`, `acpid`, `syslog` and sets each to `enabled: true` and `state: started` via the `ansible.builtin.service` module (OpenRC on Alpine).

### Node Registration

In `profile_infra.yaml`, the node is registered with:

- **Role (defined & detected):** `diskless-alpine-node`
- **Role (future):** `seaweedfs-volume`
- **Services defined:** `[]` (none)
- **Services detected:** `[]` (none)
- **Status:** `active`, **drift:** `none`

### Network & Access

- **IP:** `192.168.1.167`
- **SSH:** Standard port 22 via `sshd`
- **No application ports** are currently open beyond SSH

### Data Flow

With no active services, the node currently has no inbound data flows beyond SSH management traffic. When the future `seaweedfs-volume` role is activated, it will serve as a distributed storage volume node, likely exposing SeaweedFS data ports (typically 8080 for volume server, 9333 for master).

---

## Current State Summary

The `appliance` node is a **clean slate** — fully provisioned with baseline tooling and remote access, but intentionally idle. It is ready to accept a future service deployment following the standard bringup SOP (select node → prepare directory → deploy via Ansible → start service → verify).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:48 PM EST.*
