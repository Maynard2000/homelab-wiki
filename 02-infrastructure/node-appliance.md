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
| System | `bash`, `sudo`, `acpid`, `syslog` |
| Disk/FS tools | `dosfstools`, `e2fsprogs` |
| Dev & scripting | `git`, `curl`, `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without an interactive terminal.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module (which maps to OpenRC on Alpine). The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, power management, and observability.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without drift.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure init.

Because this node runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The `ansible.builtin.service` module handles both `enabled: true` and `state: started` for OpenRC services, so the same Ansible pattern works—just with different underlying mechanics.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The installed `dnsmasq` package would typically bind to port **53** (DNS) and optionally **67/68** (DHCP), while `iptables` operates at the kernel netfilter level. These are available for activation but not yet declared in the service registry.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all aligned at `active`. No loaded models or running services are detected, consistent with its role as a bare infrastructure node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management (sleep, shutdown on button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates human-readable domain names (e.g., `pihole.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **IaC** | Infrastructure as Code—the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel firewall rules (packet filtering, NAT, port forwarding). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving as an alternative to systemd. |
| **SeaweedFS** | A distributed storage system designed for handling large amounts of small files, planned as a future role for this node. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell—a cryptographic protocol for secure remote terminal access to a machine. |
| **Syslog** | The system logging facility that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of each word in a term. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:14 AM EST.*
