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

Three baseline services are enabled and started:

- **sshd** — Remote SSH access for Ansible and operator sessions
- **acpid** — ACPI event daemon (power button, lid events)
- **syslog** — System logging daemon

No application-level services are defined or detected. The `services` array in the node YAML is empty (`defined: []`, `detected: []`).

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **Node Selection:** `appliance` appears in the homelab inventory (`homelab-iac/inventory.json`) and is targeted by the `appliance.yml` Ansible playbook.
2. **Playbook Execution:** Running `ansible-playbook playbooks/appliance.yml` connects over SSH (port from inventory) as `maynard` with `become: true` (root escalation).
3. **Package Install:** The playbook uses `community.general.apk` to install all baseline packages via Alpine's `apk` package manager.
4. **Sudo Hardening:** Two tasks ensure `/etc/sudoers` includes the drop-in directory and that `/etc/sudoers.d/wheel` grants passwordless sudo to `maynard` and the `wheel` group.
5. **Service Enablement:** A loop enables and starts `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Network & Data Flow

- The node is reachable at **192.168.1.167** on the local LAN via `eth0`.
- SSH is the primary access path; no other ports are exposed.
- `dnsmasq` is installed but not enabled as a service in the current playbook — it is available for future DNS/DHCP roles.
- `iptables` is installed for potential firewall rule management but no rules are configured by the playbook.

### Role & Future Plans

| Field | Value |
|---|---|
| Defined Role | `diskless-alpine-node` |
| Detected Role | `diskless-alpine-node` |
| Future Role | `seaweedfs-volume` |
| Drift | None |

The node is currently **drift-free** — its detected state matches its defined state. When the `seaweedfs-volume` role is activated, a new playbook will need to be authored, the service directory created at `/opt/seaweedfs`, and the corresponding OpenRC service enabled per the standard Service Bringup SOP.

### Key Paths

- **Playbook:** `~/homelab-iac/playbooks/appliance.yml`
- **Node YAML:** `appliance.yaml` (discovery snapshot)
- **Infra Profile:** `profile_infra.yaml` → `nodes.appliance`
- **Sudo Drop-in:** `/etc/sudoers.d/wheel`

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:49 AM EST.*
