# Node Deep-Dive: `appliance`

## Overview

The `appliance` node is a lightweight, diskless Alpine Linux edge device in the homelab. It runs on a **Raspberry Pi 4 Model B Rev 1.5** and serves as a minimal-footprint utility node. Currently it carries no active services beyond baseline system daemons, but it is registered for a future role as a **SeaweedFS volume** node.

---

## Hardware Profile

| Node (`IP`) | Hardware | CPU | NIC |
|---|---|---|---|
| `appliance` (`192.168.1.167`) | Raspberry Pi 4 Model B Rev 1.5 | 4 cores @ 1.5 GHz | eth0 (1 Gb/s) |

**Network Interfaces:**

- **eth0** — Up, 1000 Mb/s, MAC `d8:3a:dd:6e:b7:a7`, driver `bcmgenet`
- **usb0** — Down, driver `configfs-gadget.pi4_appliance` (USB gadget mode, unused)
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

Three baseline services are enabled and started:

- **sshd** — Remote SSH access for Ansible and admin sessions
- **acpid** — ACPI event daemon (power button handling)
- **syslog** — System logging

---

## Roles & Service State

| Aspect | Status |
|---|---|
| Defined role | `diskless-alpine-node` |
| Detected role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| Active services | None (baseline only) |
| Drift | **None** |

The node currently has **zero defined or detected application services**. It is a clean slate—no LLM servers, no containers, no reverse proxies. Its `loaded_models` list is empty.

---

## Deployment & Wiring

### How It's Provisioned

1. **Playbook:** `~/homelab-iac/playbooks/appliance.yml` targets `hosts: appliance` with `become: true`.
2. **Package Manager:** Uses `community.general.apk` (Alpine's `apk` module) with `update_cache: true` to install all baseline packages.
3. **Sudoers:** Deployed via `ansible.builtin.copy` with `visudo -cf` validation to prevent lockouts.
4. **Services:** Enabled/started via `ansible.builtin.service` loop over `sshd`, `acpid`, `syslog`.

### Inventory Integration

The node is registered in `profile_infra.yaml` with its endpoint resolved from `inventory.json`:

- **Address:** `192.168.1.167`
- **SSH Port:** From inventory
- **FQDN:** From inventory
- **Init:** OpenRC (not systemd)
- **Docker:** Not present

### Data Flow

Since no application services are running, the node's network footprint is limited to:

- **Port 22 (SSH)** — Ansible management and admin access
- **DHCP/DNS** — `dnsmasq` is installed but not explicitly configured in the current playbook (available for future network services)

---

## Future Plans

The `future` role of **`seaweedfs-volume`** indicates this node is earmarked to become a distributed storage volume server using SeaweedFS. When activated, expect:

- A new systemd/OpenRC unit for the SeaweedFS volume server
- Additional block device detection (SD card or USB storage)
- Network port exposure for SeaweedFS data traffic

Until then, `appliance` remains a minimal, stable edge node with no drift between defined intent and detected reality.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:06 AM EST.*
