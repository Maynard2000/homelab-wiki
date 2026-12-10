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

No application-level services are currently defined or detected on this node.

---

## Roles & Future Plans

| State | Role |
|---|---|
| **Defined** | `diskless-alpine-node` |
| **Detected** | `diskless-alpine-node` |
| **Future** | `seaweedfs-volume` |

The node's defined and detected roles are in sync — **no drift**. The future role `seaweedfs-volume` indicates a planned expansion to serve as a distributed storage volume node using SeaweedFS, but no services, ports, or units are configured for this yet.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via the playbook `~/homelab-iac/playbooks/appliance.yml`, targeting the `appliance` host group with `become: true` (root escalation). The playbook:

1. Installs all baseline packages via `community.general.apk`
2. Patches `/etc/sudoers` to include the drop-in directory
3. Writes the passwordless-sudo drop-in file
4. Enables and starts the three OpenRC services

### Inventory & Registration

The node is registered in the homelab inventory (`appliance.yaml`) with:

- **Hostname:** `appliance`
- **IP:** `192.168.1.167`
- **SSH:** Standard port (defined in inventory variables)

It appears in the `profile_infra.yaml` node registry with `status: active` and `drift: none`, meaning the operator-defined intent matches the machine-observed reality.

### Service Bringup Path

Per the homelab's **Service Bringup SOP**, when a new service is eventually deployed to this node (e.g., SeaweedFS), the workflow is:

1. Select `appliance` as the target node
2. Create the service directory (e.g., `/opt/<service>`)
3. Deploy via a new Ansible playbook (e.g., `playbooks/seaweedfs.yml`)
4. Start and enable the service using OpenRC
5. Verify health, review logs, and commit to `homelab-iac`

### Data Flow

Currently, the node has **no inbound or outbound service traffic**. It is reachable only via SSH on the management network (`192.168.1.167`). It does not participate in any inter-node data flows, load balancing, or service mesh.

---

## Summary

The `appliance` node is a deliberately minimal Raspberry Pi 4 running Alpine Linux in diskless mode. It exists as a provisioned, registered edge device with baseline tooling installed but no active workloads. Its future role as a SeaweedFS volume node is planned but not yet implemented. The node is healthy, drift-free, and ready for service deployment when needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:48 AM EST.*
