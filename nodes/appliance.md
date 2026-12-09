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
- **syslog** — System logging daemon

No application-level services are defined or detected. The `services` array in the node YAML is empty (`defined: []`, `detected: []`).

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined role** | `diskless-alpine-node` |
| **Detected role** | `diskless-alpine-node` |
| **Future role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently aligned with its defined role. No drift exists between intent and reality. The planned future role as a **SeaweedFS volume** node has not been provisioned yet.

---

## How It Is Deployed & Wired Together

### Provisioning Flow

1. **Ansible Playbook:** `~/homelab-iac/playbooks/appliance.yml` targets `hosts: appliance` with `become: true`.
2. **Package Install:** Uses `community.general.apk` to install all baseline packages with `update_cache: true`.
3. **Sudo Hardening:** Two tasks ensure `/etc/sudoers` includes the drop-in directory and writes the `wheel` sudoers file with `mode: "0440"` and `visudo` validation.
4. **Service Enable:** A loop task enables and starts `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (OpenRC backend on Alpine).

### Network Topology

The node sits on the `192.168.1.0/24` LAN at `192.168.1.167`. It is reachable via SSH on the standard port. With no application services bound to ports, the attack surface is limited to `sshd` only.

### Service Bringup Path

Per the **Service Bringup SOP**, when `appliance` is selected for a future service (e.g., SeaweedFS), the operator would:

1. Select `appliance` from the inventory.
2. Create the service directory at `/opt/<service>`.
3. Deploy via an Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and enable the service using OpenRC.
5. Verify health, review logs, and commit changes to `homelab-iac`.

### Data Flow

Currently, no data flows through this node beyond SSH management traffic and syslog output. Once the SeaweedFS volume role is activated, it will serve as a distributed storage target, accepting replication traffic from other cluster nodes.

---

## Summary

The `appliance` node is intentionally minimal—a diskless Raspberry Pi 4 running Alpine Linux with only essential tooling and three OpenRC daemons. It is fully provisioned via Ansible, has no drift, and is staged for a future SeaweedFS storage role. Its small footprint and lack of active services make it ideal as a lightweight edge utility in the homelab cluster.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 10:55 AM EST.*
