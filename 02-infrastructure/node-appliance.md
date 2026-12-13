# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine serving as a minimal-utility box in the homelab cluster. Its defined role is **diskless-alpine-node**, meaning it runs a stripped-down operating system with a small footprint, relying on network access and remote management rather than local storage or heavy workloads.

This node is architecturally distinct from the cluster's AI/ML workers (`agx-orin`, `maynard-Z170N-Gaming-5`) and general-purpose hosts. It carries no GPU, runs no inference models, and hosts no registered services at present. Instead, it functions as a lean, always-available utility box — suitable for lightweight tasks like DNS/DHCP (via `dnsmasq`), firewall rules (via `iptables`), or future distributed storage roles.

A **future role** of `seaweedfs-volume` is planned, which would repurpose the node as a distributed storage volume server using SeaweedFS. This has not yet been deployed.

The node uses **OpenRC** as its init system (consistent with Alpine Linux), not systemd. This is a key architectural difference from most other nodes in the cluster and affects how services are managed.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Role (defined) | diskless-alpine-node |
| Role (future) | seaweedfs-volume |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook installs the following baseline packages via `apk`:

| Category | Packages |
|---|---|
| Shell & tools | `bash`, `curl`, `git`, `sudo` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & FS | `dosfstools`, `e2fsprogs`, `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. File permissions are `0440`, owned by `root:root`.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent — safe to re-run on schedule or after drift detection.

**Key tasks in order:**

1. Install baseline packages via `community.general.apk` with cache update.
2. Ensure `/etc/sudoers` includes the `sudoers.d` drop-in directory.
3. Deploy `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. Enable and start `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (OpenRC-compatible).

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service here, note:

- **No systemd** — use OpenRC init scripts or `rc-service` / `rc-update` commands instead of `systemctl`.
- **No Docker** — the node's Docker capability is not confirmed in inventory; verify before containerized deployments.
- **Directory convention** — create service directories under `/opt/<service>`.
- **Port availability** — verify required ports are free before binding; no services currently occupy ports on this node.

### Drift & Status

The node reports **zero drift** — defined state matches detected state. No models are loaded. The node is registered and reachable via SSH on its configured port.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Drift** | Divergence between defined (intended) state and detected (actual) state on a node |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.home.lan`) |
| **GPU** | Graphics Processing Unit — specialized processor for parallel workloads like AI inference |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files |
| **Init** | Initialization system — the first process started at boot that manages other services |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to systemd) |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Syslog** | System logging protocol/daemon — collects and stores system and application log messages |
| **TLA** | Three-Letter Acronym — abbreviation formed from the initial letters of each word |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large AI models |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:12 AM EST.*
