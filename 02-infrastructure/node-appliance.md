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
| System | `bash`, `curl`, `git`, `openssl`, `sudo` |
| Disk/FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

The `dnsmasq` package provides combined DNS forwarding and DHCP serving. The `iptables` package supplies the kernel-level packet filtering framework. Disk utilities (`dosfstools`, `e2fsprogs`) are included to support the diskless boot workflow and filesystem management. Python tooling is provisioned for potential scripting and future service deployment.

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access via `/etc/sudoers.d/wheel`. The `wheel` group is also granted full NOPASSWD sudo. The `!requiretty` default ensures sudo works over non-interactive SSH sessions—critical for Ansible automation.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook performs three categories of work:

1. **Package installation** — Uses `community.general.apk` (Alpine's package manager) with cache update enabled.
2. **Sudoers configuration** — Ensures `/etc/sudoers` includes the `includedir` directive and deploys a drop-in file granting passwordless sudo to `maynard` and `wheel`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via the `ansible.builtin.service` module (which delegates to OpenRC on Alpine).

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployment. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. However, since `appliance` uses OpenRC rather than systemd, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units.

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. When `dnsmasq` is activated, it will bind to standard ports:

| Service | Port | Protocol |
|---|---|---|
| DNS | 53 | UDP/TCP |
| DHCP | 67 | UDP |

### Drift Status

The node reports zero drift—defined state matches detected state. Both `defined` and `detected` roles confirm `diskless-alpine-node`. The future role `seaweedfs-volume` is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **DNSMASQ** | A lightweight tool that provides DNS forwarding, DHCP, and TFTP in a single daemon |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `appliance.homelab.local`) |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering, NAT, and other network operations |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, an alternative to systemd |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access |
| **Systemd** | The default init system and service manager on most modern Linux distributions |
| **TLP** | (Not applicable here — included for contrast with systemd-based nodes) |
| **Wheel** | A traditional Unix group name for system administrators with elevated privileges |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:30 AM EST.*
