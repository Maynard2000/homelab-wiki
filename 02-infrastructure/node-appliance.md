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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudo & Access Control

The playbook enforces two critical access-control tasks:

1. **Sudoers include directive** — ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` to support non-interactive automation.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` (which maps to OpenRC on Alpine). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in order:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true`.
2. **Sudoers configuration** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

> **Note:** Because this node uses OpenRC, any new service deployed here requires an OpenRC init script in `/etc/init.d/` and must be enabled with `rc-update add <service> default` rather than a `systemd` unit file.

### Inventory & Drift Status

The node's YAML profile confirms:

- **Registered:** `true`
- **Drift:** `none` — defined state matches detected state.
- **Roles:** `diskless-alpine-node` (defined and detected), `seaweedfs-volume` (future, not yet active).
- **Services:** No services are currently defined, detected, or planned in the profile.

### Ports

No service ports are currently registered in the node profile. `dnsmasq` (ports 53/67) and `iptables` are installed but not formally declared in the service registry.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **IaC** | Infrastructure as Code — managing systems through machine-readable configuration files rather than manual setup. |
| **IPTables** | A user-space utility for configuring Linux kernel firewall rules (packet filtering, NAT). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files with fast access. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:27 PM EST.*
