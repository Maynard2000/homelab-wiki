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
- **acpid** — ACPI event daemon (power button handling)
- **syslog** — System logging

No application-level services are defined or detected. The `services` array in the node YAML is empty (`defined: []`, `detected: []`).

---

## Role & Future Plans

| Field | Value |
|---|---|
| Defined role | `diskless-alpine-node` |
| Detected role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| Drift | None |

The node is currently aligned with its defined intent — no drift between declared and observed state. Its future role as a **SeaweedFS volume** node would add distributed object storage capacity to the cluster, but no services or ports are provisioned for this yet.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The playbook `appliance.yml` (in `~/homelab-iac/playbooks/`) targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks:

1. **Install packages** via `community.general.apk` (Alpine's package manager)
2. **Patch `/etc/sudoers`** to include the `sudoers.d` drop-in directory
3. **Deploy sudoers drop-in** at `/etc/sudoers.d/wheel` (mode `0440`, root-owned)
4. **Enable & start OpenRC services** (`sshd`, `acpid`, `syslog`)

### Network Wiring

The node is reachable at `192.168.1.167` over SSH. It uses the standard homelab inventory (`~/homelab-iac/inventory.json`) for endpoint resolution. No service ports are exposed — the node is a pure infrastructure endpoint with no inbound service traffic beyond SSH.

### Data Flow

Currently, `appliance` does not participate in any data flow. It is not registered in `profile_infra.yaml` as a service host, does not run any containers, and has no block devices mounted. Its diskless nature means it boots from network (PXE or similar) and runs entirely in RAM, making it fast to provision and easy to replace.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **PXE** | Preboot Execution Environment | Protocol for diskless boot — `appliance` boots over the network with no local storage |
| **ACPI** | Advanced Configuration and Power Interface | Standard for power management; `acpid` handles events like shutdown requests |
| **NIC** | Network Interface Controller | Hardware network adapter; `appliance` uses eth0 at 1 Gb/s |
| **MAC** | Media Access Control (address) | Unique hardware identifier for network interfaces |
| **SSH** | Secure Shell | Encrypted remote access protocol; `sshd` is the only active service |
| **IaC** | Infrastructure as Code | The Ansible playbook approach — all config is declarative and version-controlled |
| **OpenRC** | Open Run Command | Alpine's init system (lightweight alternative to systemd) |
| **APK** | Alpine Package Keeper | Alpine's package manager (equivalent to apt/dnf) |
| **Drift** | Configuration Drift | Difference between declared intent and observed reality; `appliance` has zero drift |
| **SeaweedFS** | Seaweed File System | Distributed object/file store planned as a future role for this node |
| **SOP** | Standard Operating Procedure | Documented process for bringing up services on nodes like this one |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:17 AM EST.*
