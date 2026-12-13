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
| Shell & tools | `bash`, `curl`, `git` |
| Networking | `dnsmasq`, `iptables` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `openssh`, `openssh-client` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Privileges | `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group:

```
Defaults:maynard !requiretty
maynard ALL=(ALL:ALL) NOPASSWD: ALL
%wheel ALL=(ALL:ALL) NOPASSWD: ALL
```

This allows automated Ansible runs and interactive admin access without password prompts.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is configured by `appliance.yml`, which targets `hosts: appliance` with `become: true` (root escalation). The playbook runs three task groups:

1. **Package installation** — uses `community.general.apk` module to install all packages with cache update.
2. **Sudoers hardening** — ensures sudoers.d inclusion and writes the wheel/maynard passwordless rule.
3. **Service enablement** — loops over `sshd`, `acpid`, `syslog` to enable and start each.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection for new services. The standard procedure is:

1. Select `appliance` based on service requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as this is Alpine).

### Ports & Endpoints

The node's endpoint details (IP, SSH port, FQDN) are resolved from `inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). No service ports are currently registered or detected.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all `active` with no discrepancies. No models are loaded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management events (sleep, power button, etc.) |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf` |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses; `dnsmasq` provides lightweight DNS/DHCP |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `appliance.homelab.local`) |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute, used for AI inference |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled files |
| **IP** | Internet Protocol — the addressing system for network communication |
| **OpenRC** | Dependency-based init system used by Alpine Linux and others; replaces systemd on lightweight distros |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Sudo** | "Superuser Do" — allows permitted users to run commands as root/admin |
| **Syslog** | System logging standard and daemon — collects and stores system/service log messages |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large AI models |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:59 AM EST.*
