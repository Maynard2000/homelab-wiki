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
| Storage/FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory, then writes a dedicated drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

Note that `dnsmasq` and `iptables` are installed but not yet enabled as OpenRC services in the current playbook. Bringing them online requires adding them to the service loop or creating dedicated OpenRC init scripts.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, targeting `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—package installs use `state: present`, and sudoers configuration uses `lineinfile` and `copy` with validation via `visudo -cf`.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, deploying a new service on `appliance` follows these steps:

1. **Select node** — `appliance` is listed in the inventory as a valid target.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place binaries, configs, and init scripts.
4. **Enable and start** — Use OpenRC (`rc-service <name> start`, `rc-update add <name> default`) rather than `systemctl`.

### Key Differences from systemd Nodes

| Concern | systemd nodes | `appliance` (OpenRC) |
|---|---|---|
| Unit files | `/etc/systemd/system/` | `/etc/init.d/` scripts |
| Enable service | `systemctl enable` | `rc-update add` |
| Start service | `systemctl start` | `rc-service start` |
| Logs | `journalctl` | `/var/log/` (syslog) |

### Drift & Status

The node's status is fully aligned: defined, detected, and future states all report `active` with `drift: none`. No loaded models or registered services exist yet, making this a clean baseline for future service deployment.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files. |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering, NAT, and port forwarding rules. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Syslog** | System logging protocol and daemon that collects log messages from the OS and applications. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files with high throughput. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:16 PM EST.*
