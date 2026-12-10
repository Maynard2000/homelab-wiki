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
| `sshd` | Remote SSH access for Ansible and operator sessions |
| `acpid` | ACPI event daemon (power-button handling) |
| `syslog` | System logging (Alpine's built-in syslogd) |

---

## What Each Component Does (Plain English)

- **`dnsmasq`** — Installed but not explicitly enabled by the playbook. Available for lightweight DNS/DHCP if needed in future roles.
- **`iptables`** — Packet-filtering rules; provides a baseline firewall capability.
- **`dosfstools` / `e2fsprogs`** — Filesystem utilities for creating/checking FAT and ext filesystems on removable media or future block devices.
- **`python3` + pip/virtualenv** — Enables Python-based tooling and automation on the node.
- **`openssl`** — TLS/crypto utilities for certificate operations.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via `~/homelab-iac/playbooks/appliance.yml`, targeting the `appliance` host group with `become: true` (root escalation). The playbook:

1. Installs all packages via `community.general.apk`
2. Patches `/etc/sudoers` to include the drop-in directory
3. Writes `/etc/sudoers.d/wheel` with passwordless sudo rules
4. Enables and starts `sshd`, `acpid`, and `syslog` via OpenRC

### Inventory & Registration

The node is registered in `homelab-iac/inventory` with:

- **Hostname:** `appliance`
- **IP:** `192.168.1.167`
- **Role (defined & detected):** `diskless-alpine-node`
- **Role (future):** `seaweedfs-volume`

### Service State

Per `profile_infra.yaml`, the node has **zero defined or detected services** currently running beyond the baseline OpenRC daemons. No ports are exposed. The node status is `active` with **no drift** between defined and detected state.

### Data Flow

As a diskless node with no active services, `appliance` currently functions as a **standby utility node** — reachable over SSH on the default port 22, ready to accept service deployments via the standard bringup SOP (create `/opt/<service>`, deploy via Ansible playbook, enable with OpenRC, verify).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 02:08 AM EST.*
