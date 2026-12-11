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

| Aspect | Detail |
|---|---|
| **Defined role** | `diskless-alpine-node` |
| **Detected role** | `diskless-alpine-node` |
| **Future role** | `seaweedfs-volume` |
| **Drift** | None — defined matches detected |

The node is intentionally kept minimal. Its registered future role as a **SeaweedFS volume** node suggests it may eventually serve as a distributed storage target, but no SeaweedFS packages, ports, or units are currently configured.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via the playbook `appliance.yml` in the `homelab-iac` repository:

```
~/homelab-iac/playbooks/appliance.yml
```

The playbook targets `hosts: appliance` with `become: true` (root escalation). It performs four tasks in sequence:

1. **Install packages** — Uses `community.general.apk` (Alpine's package manager) to install the full package list with `update_cache: true`.
2. **Patch sudoers** — Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
3. **Deploy sudo drop-in** — Copies the passwordless sudo rules to `/etc/sudoers.d/wheel` with mode `0440`.
4. **Enable OpenRC services** — Loops over `sshd`, `acpid`, `syslog`, setting each to `enabled: true` and `state: started`.

### Network Wiring

The node connects via **eth0** at `192.168.1.167` on the homelab LAN. SSH is the primary access method (port 22, standard `sshd`). No application ports are open beyond what `sshd` provides.

### Data Flow

Currently, `appliance` has **no inbound or outbound data flows** to other homelab services. It is not listed in `profile_infra.yaml` with any service endpoints. It sits idle, reachable only via SSH for maintenance.

### Service Bringup Path

Per the **Service Bringup SOP**, if a service is ever deployed to `appliance`, the process would be:

1. Select `appliance` as the target node from the inventory.
2. Create a service directory (e.g., `/opt/<service>`).
3. Write and run an Ansible playbook (e.g., `~/homelab-iac/playbooks/<service>.yml`).
4. Start and enable the service via OpenRC.
5. Verify health, review logs, and commit to `homelab-iac`.

---

## Summary

The `appliance` node is a deliberately bare Raspberry Pi 4 running Alpine Linux with OpenRC. It exists as a registered, provisioned, but idle node — ready for future workloads (SeaweedFS volume) but currently running only `sshd`, `acpid`, and `syslog`. Its diskless configuration and minimal package set keep the footprint as small as possible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **ACPI** | Advanced Configuration and Power Interface | The `acpid` daemon handles power-button and lid events; relevant on Pi for clean shutdowns. |
| **IaC** | Infrastructure as Code | The entire node is defined declaratively in `appliance.yml` and `profile_infra.yaml` — no manual config. |
| **NIC** | Network Interface Card | `appliance` has three NICs (eth0, usb0, wlan0); only eth0 is active. |
| **OpenRC** | Open Run-Control | Alpine's init system (unlike systemd on other nodes); controls service enable/start. |
| **SOP** | Standard Operating Procedure | The homelab has a documented bringup SOP that `appliance` would follow for any new service. |
| **SSH** | Secure Shell | The only active service on `appliance`; primary remote-access method. |
| **SeaweedFS** | SeaweedFS (distributed object store) | The planned future role for this node — a lightweight, S3-compatible distributed storage system. |
| **Drift** | Configuration Drift | When `defined` (intent) diverges from `detected` (reality); `appliance` currently has zero drift. |
| **APK** | Alpine Package Keeper | Alpine's package manager, used by the Ansible playbook via `community.general.apk`. |
| **Sudoers** | Superuser DOers | Configuration file controlling who can run commands as root; `appliance` grants passwordless sudo to `maynard`. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:32 AM EST.*
