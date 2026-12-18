# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| System & Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language & Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `bash`, `curl`, `git` |
| Privilege | `sudo` |

### User & Privilege Configuration

The playbook configures a dedicated user account and grants passwordless sudo access:

- **User:** `maynard` is the primary operator account on the node.
- **Sudoers drop-in:** A file at `/etc/sudoers.d/wheel` grants `maynard` and the `wheel` group full passwordless sudo (`NOPASSWD: ALL`). The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH without TTY).
- **Validation:** All sudoers changes are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `rc-service` / `rc-update` paradigm. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging (Alpine's built-in syslogd) |

These are managed via `ansible.builtin.service`, which abstracts the init system and maps correctly to OpenRC on Alpine.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook in the `homelab-iac` repository. Key characteristics:

- **Target host:** `appliance` (resolved from the cluster inventory)
- **Privilege escalation:** `become: true` (runs as root)
- **Package manager:** `community.general.apk` with `update_cache: true` to ensure fresh package indexes

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units).

### Port & Service Registration

Currently, no services are formally registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are activated as persistent services, they should be registered in the node YAML with their port, unit name, and state to maintain drift detection accuracy.

### Drift Status

The node reports **no drift**—its detected state matches its defined state exactly. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling |
| **APK** | Alpine Package Keeper—Alpine Linux's lightweight package manager |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System—translates domain names to IP addresses |
| **Drift** | Discrepancy between a node's defined (intended) configuration and its detected (actual) state |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host (e.g., `appliance.homelab.local`) |
| **Init** | Initialization system—the first process that starts on boot and manages other services |
| **NOPASSWD** | Sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | Dependency-based init system used by Alpine Linux; an alternative to systemd |
| **SOP** | Standard Operating Procedure—documented repeatable process for a task |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access |
| **Sudoers** | Configuration file defining which users may run commands as superuser |
| **TTY** | Teletypewriter—a text terminal session; `!requiretty` allows sudo without an interactive terminal |
| **Wheel** | Traditional Unix group name for administrative users with elevated privileges |

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:08 PM EST.*
