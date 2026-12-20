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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is set so that automated Ansible tasks can execute sudo commands without a controlling terminal.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three categories of work:

1. **Package installation** — Uses `community.general.apk` (Alpine's package manager) with `update_cache: true` to ensure the package index is fresh before installing.
2. **Sudoers hardening** — Uses `ansible.builtin.lineinfile` and `ansible.builtin.copy` with `visudo -cf` validation to safely configure privilege escalation.
3. **Service enablement** — Loops over the three OpenRC services to ensure they are both `enabled: true` and `state: started`.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory via variable interpolation (`${INVENTORY.appliance.ip}`, etc.). The node is marked `registered: true`, meaning it is actively tracked in the homelab inventory and reachable via SSH.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for deploying new services. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` runs OpenRC rather than `systemd`, any service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical operational distinction—standard `systemd` playbooks from other nodes will not work here without adaptation.

### Drift Status

The node's status shows `defined: active`, `detected: active`, and `drift: none`, meaning the live machine state matches the declared intent in the profile. No configuration drift has been detected.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events (sleep, shutdown on power button). |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `pihole.local`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the core protocol for addressing and routing packets across networks. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with different syntax and management commands. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **SSHd** | SSH Daemon — the background service that listens for and handles incoming SSH connections. |
| **Syslog** | The system logging facility on Linux; collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:46 PM EST.*
