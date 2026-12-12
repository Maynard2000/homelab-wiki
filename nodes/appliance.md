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
| `sshd` | Remote SSH access for Ansible and admin sessions |
| `acpid` | ACPI event daemon (power-button handling) |
| `syslog` | System logging (Alpine's built-in syslogd) |

No application-level services are defined or detected. The `services.defined` and `services.detected` arrays in the node YAML are both empty.

---

## Role & Future Plans

| Field | Value |
|---|---|
| **Defined role** | `diskless-alpine-node` |
| **Detected role** | `diskless-alpine-node` |
| **Future role** | `seaweedfs-volume` |
| **Drift** | None |

The node is currently aligned with its defined role. The future role `seaweedfs-volume` indicates a planned expansion where this Pi will host a **SeaweedFS** volume server — a distributed, S3-compatible object store. This would require adding a block device (currently none are detected) and deploying a SeaweedFS volume service unit.

---

## How It Is Deployed & Wired Together

### Ansible Playbook

The node is provisioned via the playbook `appliance.yml` in the `homelab-iac` repository. Key details:

- **Target host:** `appliance` (resolved from `inventory.json`)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` (Alpine's `apk` module)
- **Idempotency:** All tasks use `state: present` / `state: started` with validation (`visudo -cf %s`) to ensure safe re-runs

### Deployment Flow

1. **Node selection** — `appliance` is listed in the homelab inventory alongside other nodes (`pihole`, `ai-master`, `agx-orin`, `worker-01`, etc.).
2. **Directory prep** — For future services, a directory under `/opt/<service>` would be created per the Service Bringup SOP.
3. **Playbook run** — `ansible-playbook appliance.yml` installs packages, configures sudo, and enables OpenRC services.
4. **Verification** — Post-deploy, SSH connectivity and service status are confirmed.
5. **Git commit** — Any playbook or inventory changes are committed to `homelab-iac`.

### Network Wiring

The node is reachable at `192.168.1.167` on the local LAN via `eth0`. SSH is the primary access method. No application ports are open since no services are running. The `dnsmasq` and `iptables` packages are installed but not configured as active services — they are available for future network utility roles.

### Data Flow

Currently, `appliance` has **no inbound or outbound data flows** to other homelab services. It is an isolated utility node. When the future `seaweedfs-volume` role is activated, it will participate in distributed storage traffic with other cluster nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **SOP** | Standard Operating Procedure | The homelab follows a documented SOP for bringing up new services on any node, including `appliance`. |
| **ACPI** | Advanced Configuration and Power Interface | `acpid` handles power events (e.g., shutdown button) on the Pi. |
| **NIC** | Network Interface Card | The Pi has three NICs (eth0, usb0, wlan0); only eth0 is active. |
| **S3** | Simple Storage Service (AWS) | SeaweedFS provides an S3-compatible API; the future role would expose object storage. |
| **SSH** | Secure Shell | The primary remote-access protocol; `sshd` is the only enabled network service. |
| **IaC** | Infrastructure as Code | The entire node config lives in `appliance.yml` — no manual setup. |
| **Drift** | Configuration Drift | The node YAML tracks whether defined intent matches detected reality; `appliance` has zero drift. |
| **OpenRC** | Open Run Command | Alpine's init system (lighter than systemd); manages service startup/shutdown. |
| **APK** | Alpine Package Keeper | Alpine's package manager, analogous to `apt` or `dnf`. |
| **MAC** | Media Access Control | Unique hardware address for each network interface. |
| **Gb/s** | Gigabits per second | eth0 operates at 1 Gb/s link speed. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:34 AM EST.*
