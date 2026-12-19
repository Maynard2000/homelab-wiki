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

The playbook enforces two sudo-related configurations:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Grants the `maynard` user and the `wheel` group full passwordless sudo via `/etc/sudoers.d/wheel`, with `!requiretty` set for non-interactive automation.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook runs three task groups in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure the package index is fresh before installing.
2. **Sudo configuration** — Applies `lineinfile` and `copy` modules with `visudo` validation to prevent syntax errors from locking out access.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` using `ansible.builtin.service` (which maps to OpenRC on Alpine).

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, which are used on other nodes).

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). If `dnsmasq` or `iptables` rules are to be formalized as managed services, they should be added to the node YAML under `services.defined` with appropriate port and unit entries.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align as `active`. The `diskless-alpine-node` role is both defined and detected, confirming the node matches its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A state where a node's actual configuration diverges from its defined/intended configuration. Zero drift means the node matches its declared state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Init System** | The first process (PID 1) that starts on boot and manages other services. Alpine uses OpenRC; most other homelab nodes use systemd. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Manages services via `/etc/init.d/` scripts. |
| **Sudoers** | The configuration file(s) that define which users can run commands as other users (typically root). Managed via `visudo`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts incoming SSH connections. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:01 AM EST.*
