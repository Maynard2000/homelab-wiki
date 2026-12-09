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

- **sshd** — Remote SSH access (port 22)
- **acpid** — ACPI event daemon (power-button handling, lid events)
- **syslog** — System logging daemon

---

## What Each Component Does (Plain English)

| Component | Purpose |
|---|---|
| `dnsmasq` | Lightweight DNS forwarder / DHCP server (installed but not enabled as a service) |
| `iptables` | Firewall rules engine for network traffic filtering |
| `dosfstools` / `e2fsprogs` | Utilities for creating and checking FAT and ext filesystems on SD cards or USB media |
| `python3` + pip/virtualenv | Runtime for Python-based tooling and Ansible self-provisioning |
| `openssl` | TLS/crypto library for secure communications |

---

## How It Is Deployed & Wired Together

### Deployment Method

The node is provisioned via the Ansible playbook **`appliance.yml`** in the `homelab-iac` repository. The playbook targets `hosts: appliance` with `become: true` (root escalation) and performs:

1. **Package install** — Uses `community.general.apk` to install all baseline packages via Alpine's `apk` package manager.
2. **Sudo hardening** — Writes `/etc/sudoers.d/wheel` with validated syntax (`visudo -cf`).
3. **Service enablement** — Loops over `sshd`, `acpid`, `syslog` and sets each to `enabled: true, state: started` via the `ansible.builtin.service` module (OpenRC backend).

### Network & Access

- **SSH:** The node is reachable at `192.168.1.167` on the default SSH port. The `openssh` package provides the server; `openssh-client` allows outbound connections.
- **No application ports** are currently open beyond SSH (22). The `services` array in the node YAML is empty (`defined: []`, `detected: []`).

### Role & Future Plans

| Field | Value |
|---|---|
| Defined role | `diskless-alpine-node` |
| Detected role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| Drift | None |

The node is registered and active with no drift between defined and detected state. Its future role as a **SeaweedFS volume** node would add distributed object storage capacity to the cluster, but no such service is currently deployed.

### Data Flow

Currently, `appliance` has **no inbound data flows** beyond SSH management traffic. It does not run any application services, expose any ports, or participate in cluster data paths. It is a clean-slate edge node ready for future workload assignment.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 01:37 AM EST.*
