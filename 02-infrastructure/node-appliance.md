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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It ensures two critical sudoers settings:

1. **`/etc/sudoers`** includes the line `#includedir /etc/sudoers.d` so that drop-in sudoers fragments are honored.
2. **`/etc/sudoers.d/wheel`** grants `maynard` and the `wheel` group `NOPASSWD: ALL` sudo privileges, with `!requiretty` to allow non-interactive (e.g., Ansible) sessions.

Both files are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, the playbook uses `ansible.builtin.service` (which auto-detects the init system) to enable and start three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are enabled at boot and started immediately. No additional application-level services (e.g., `dnsmasq`) are enabled by default—they are installed and available but require manual or future playbook activation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent: package installs use `state: present`, sudoers rules use `copy` with fixed content, and services use `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` uses OpenRC, any new service must provide an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a key operational difference from the `systemd`-based nodes like `maynard-Z170N-Gaming-5` or `agx-orin`.

### Ports & Network

No ports are currently registered in the node's service profile. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package provides packet filtering but does not bind ports itself.

### Drift Status

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No loaded models or running services are detected beyond the baseline OpenRC services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes. `appliance` uses OpenRC; most other nodes use `systemd`. |
| **IP** | Internet Protocol—the addressing system (e.g., `192.168.1.x`) that identifies devices on a network. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files; planned future role for this node. |
| **SOP** | Standard Operating Procedure—a documented step-by-step process for routine operations. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **sudoers** | The configuration file(s) that define which users can run which commands as superuser. |
| **systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Fedora, etc.). |
| **TLD** | Top-Level Domain—the last segment of a domain name (e.g., `.com`, `.local`). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:02 PM EST.*
