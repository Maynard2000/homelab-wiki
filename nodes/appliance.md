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
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node's defined and detected roles match perfectly — no configuration drift. Its future role as a **SeaweedFS volume** node suggests it may eventually serve as a distributed storage target, leveraging its network connectivity and low power draw.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via `appliance.yml` in the `homelab-iac` repository. The playbook targets `hosts: appliance` with `become: true` (root escalation). It performs three categories of tasks:

1. **Package installation** — Uses `community.general.apk` (Alpine's package manager) to install the full package list with `update_cache: true`.
2. **Sudo hardening** — Ensures `/etc/sudoers` includes the `#includedir` directive, then writes a drop-in file at `/etc/sudoers.d/wheel` with mode `0440`. Both tasks validate with `visudo -cf %s` to prevent syntax errors.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Inventory & Registration

The node is registered in `profile_infra.yaml` with:

- **Endpoint:** Address resolved from `${INVENTORY.appliance.ip}` (192.168.1.167)
- **Status:** `active` across defined, detected, and future states
- **No loaded models** — consistent with its role as a utility node, not an inference node

### Data Flow

Currently, the `appliance` node does not participate in any active data flows. It is reachable via SSH on the homelab LAN at `192.168.1.167`. When the SeaweedFS volume role is activated, it will likely:

- Accept block/file storage requests from other cluster nodes
- Communicate over eth0 at 1 Gb/s
- Require a dedicated port for SeaweedFS volume server traffic (TBD)

### Service Bringup Path

Per the homelab's **Service Bringup SOP**, when a new service is deployed to `appliance`:

1. Select `appliance` as the target node from inventory
2. Create the service directory (e.g., `/opt/<service>`)
3. Deploy via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`)
4. Start and enable using OpenRC
5. Verify health, review logs, commit to `homelab-iac`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **NIC** | Network Interface Card | The physical network hardware; `appliance` uses eth0 at 1 Gb/s for all LAN traffic |
| **ACPI** | Advanced Configuration and Power Interface | `acpid` handles power button and lid events; relevant on Pi for clean shutdowns |
| **SSH** | Secure Shell | The only remote access method to this node; `sshd` is the sole enabled service |
| **IaC** | Infrastructure as Code | The entire node config is declarative in `appliance.yml` — no manual setup |
| **SOP** | Standard Operating Procedure | The documented bringup process ensures consistent service deployment across all nodes |
| **Drift** | Configuration Drift | When detected state diverges from defined intent; `appliance` has zero drift |
| **MAC** | Media Access Control | Hardware-level network address; used for DHCP reservations and network identification |
| **PCI** | Peripheral Component Interconnect | Bus standard for expansion cards; none present, confirming minimal hardware |
| **FS** | File System | `e2fsprogs` and `dosfstools` provide tools for managing ext and FAT filesystems |
| **ACID** | Atomicity, Consistency, Isolation, Durability | Database transaction properties; relevant when SeaweedFS is eventually deployed |
| **YAML** | YAML Ain't Markup Language | The config format used for `profile_infra.yaml`, `appliance.yaml`, and all inventory files |
| **Gb/s** | Gigabits per second | Network throughput unit; eth0 operates at 1000 Mb/s (1 Gb/s) |

**Key Concept — Diskless Boot:** The `appliance` node boots without local block devices. This means the OS likely loads into RAM (common with Alpine's "diskless" profile), making it fast to boot but requiring network availability for any persistent state. This is why it's currently idle — it has no local storage to serve until SeaweedFS provides

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:04 AM EST.*
