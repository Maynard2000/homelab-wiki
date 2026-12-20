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
| Dev & Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows OpenRC conventions. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will not duplicate packages or sudoers entries.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure services.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place configuration and unit files.
4. **Enable and start** — Use OpenRC (`rc-service`, `rc-update`) rather than `systemd` commands.

### Port & Service Registry

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated for DNS/DHCP, the following default ports are expected:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |

These are not yet formally declared in the profile and should be added once the services are brought online.

### Drift & Status

The node reports `drift: none`, meaning its detected state matches its defined intent exactly. No loaded models are present (`loaded_models: []`), consistent with its role as a lightweight infrastructure node rather than a compute or inference node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that handles these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote access. `sshd` is the server daemon that accepts SSH connections. |
| **Syslog** | The system logging facility on Unix/Linux systems. Records messages from the kernel and other programs. |
| **Wheel Group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:18 PM EST.*
