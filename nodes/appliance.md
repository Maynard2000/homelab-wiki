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

No application-level services are defined or detected. The `services` list in the node YAML is empty (`defined: []`, `detected: []`).

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined role** | `diskless-alpine-node` |
| **Detected role** | `diskless-alpine-node` |
| **Future role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently in a **standby state**—provisioned and reachable, but not yet carrying workloads. Its future role as a SeaweedFS volume node would add distributed object storage capacity to the homelab.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via `~/homelab-iac/playbooks/appliance.yml`:

1. **Package install** — Uses `community.general.apk` to install the full package list with cache refresh.
2. **Sudo hardening** — Ensures `/etc/sudoers` includes the `sudoers.d` drop-in directory, then writes the `wheel` drop-in file with `0440` permissions.
3. **Service enablement** — Loops over `sshd`, `acpid`, `syslog` and sets each to `enabled: true, state: started` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Inventory & Identity

- **Hostname:** `appliance`
- **IP:** `192.168.1.167`
- **Inventory source:** `~/homelab-iac/inventory.json`
- **Profile reference:** `profile_infra.yaml` (registered, status active, no drift)

### Service Bringup Path

Per the homelab SOP, any future service deployment to this node would follow:

1. Select `appliance` as the target node.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy via an Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and enable the service using OpenRC.
5. Verify health, review logs, and commit changes to `homelab-iac`.

### Data Flow

Currently, no application data flows through this node. It is reachable over SSH on the `192.168.1.0/24` LAN segment and can be managed remotely. Once the SeaweedFS volume role is activated, it would join the distributed storage mesh, accepting replication traffic from other nodes on the cluster.

---

## Summary

The `appliance` node is a **provisioned but idle** Raspberry Pi 4 running Alpine Linux. It has baseline tooling installed (Python, git, networking utilities) and three core OpenRC daemons, but carries no workloads today. It is tracked in `profile_infra.yaml` with zero drift and is earmarked for a future SeaweedFS volume role.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:53 PM EST.*
