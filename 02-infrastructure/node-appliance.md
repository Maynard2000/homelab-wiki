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

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo (with `!requiretty` for non-interactive sessions)
- The `wheel` group full NOPASSWD sudo

All sudoers files are validated with `visudo -cf` before applying.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook performs three tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update
2. **Sudoers configuration** — ensures drop-in directory exists, writes passwordless sudo rules
3. **Service enablement** — starts and enables `sshd`, `acpid`, `syslog` via `ansible.builtin.service`

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements
2. Create the service directory (e.g., `/opt/<service>`)
3. Deploy service files and configure OpenRC init scripts (not systemd units)

### Ports & Endpoints

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory at `${INVENTORY.appliance.*}`. No service ports are currently registered or detected.

### Drift Status

The node reports **no drift** — defined, detected, and future states are all aligned at `active`. No models are loaded. The empty `services.defined` and `services.detected` arrays confirm this is a clean utility node with no running workloads beyond baseline system services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **FQDN** | Fully Qualified Domain Name — complete domain name including hostname and domain suffix |
| **GPU** | Graphics Processing Unit — specialized processor for parallel computation and graphics |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files |
| **IP** | Internet Protocol — addressing system for devices on a network |
| **NOPASSWD** | Sudoers directive allowing password-free privilege escalation |
| **OpenRC** | Dependency-based init system used by Alpine Linux and other lightweight distros (alternative to systemd) |
| **SeaweedFS** | Open-source distributed storage system designed for large amounts of small files |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Syslog** | System logging standard and daemon for collecting and storing log messages |
| **TLA** | Three-Letter Acronym — abbreviation formed from initial letters of each word |
| **VRAM** | Video RAM — memory dedicated to a GPU |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:56 AM EST.*
