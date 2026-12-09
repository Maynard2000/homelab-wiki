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

- **sshd** — Remote SSH access for Ansible and operator sessions
- **acpid** — ACPI event daemon (handles power-button and thermal events on the Pi)
- **syslog** — System logging daemon (Alpine's built-in syslog)

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Attribute | Value |
|---|---|
| **Defined Role** | `diskless-alpine-node` |
| **Detected Role** | `diskless-alpine-node` |
| **Future Role** | `seaweedfs-volume` |
| **Drift** | None |

The node's defined and detected roles are in sync. Its planned future role as a **SeaweedFS volume** node would add distributed object storage capacity to the cluster, but no SeaweedFS packages, ports, or systemd/OpenRC units are provisioned yet.

---

## Deployment & Wiring

### Provisioning Flow

1. **Inventory registration** — `appliance` is listed in `~/homelab-iac/inventory.json` with IP `192.168.1.167` and SSH access.
2. **Ansible playbook** — `appliance.yml` targets `hosts: appliance` with `become: true`. It installs packages via `community.general.apk`, patches sudoers, and enables the three OpenRC services.
3. **Discovery snapshot** — The node YAML (`appliance.yaml`) is auto-generated from hardware probes. It records the Pi 4's device tree model, CPU topology, NIC state, and confirms zero block devices (diskless boot).

### Data Flow

Because no application services run on this node, there are no inbound or outbound data flows beyond:

- **SSH (port 22)** — Ansible control and operator access
- **ICMP** — Reachability monitoring

### Service Bringup Path

Per the homelab's **Service Bringup SOP**, when `appliance` is promoted to a SeaweedFS volume node, the steps will be:

1. Select `appliance` from the inventory
2. Create `/opt/seaweedfs` (or similar) on the node
3. Deploy via a new Ansible playbook (e.g., `playbooks/seaweedfs-volume.yml`)
4. Enable the service via OpenRC
5. Verify health and commit to `homelab-iac`

---

## Summary

`appliance` is a bare-bones Raspberry Pi 4 running Alpine Linux in diskless mode. It has no workloads today—just SSH, logging, and ACPI handling. Its infrastructure profile is clean (zero drift), and it is earmarked for future SeaweedFS volume duty. Until then, it sits idle at `192.168.1.167`, ready to be provisioned when storage capacity is needed.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:43 AM EST.*
