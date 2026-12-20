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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Core Utilities | `bash`, `curl`, `git`, `sudo` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Remote Access | `openssh-client` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks over SSH without a TTY).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running `community.general.apk` with `state: present` and `update_cache: true` ensures packages are installed without duplication, and `lineinfile`/`copy` tasks with validation (`visudo -cf %s`) prevent sudoers corruption.

### Service Management: OpenRC vs. systemd

This is a critical operational distinction. On other cluster nodes, services are managed via `systemd` unit files deployed to `/etc/systemd/system/` and controlled with `systemctl`. On `appliance`, the equivalent workflow uses OpenRC:

- **Enable a service at boot:** `rc-update add <service> default`
- **Start a service:** `rc-service <service> start`
- **Check status:** `rc-service <service> status`

The Ansible `service` module abstracts this difference, but manual intervention requires OpenRC syntax.

### Ports & Network Services

No services are currently registered in the node's profile (`services.defined: []`). However, the installed packages enable the following capabilities when configured:

| Service | Default Port | Protocol |
|---|---|---|
| `dnsmasq` | 53 | DNS (UDP/TCP) |
| `dnsmasq` | 67 | DHCP (UDP) |
| `iptables` | N/A | Packet filtering |
| `sshd` | 22 | SSH (TCP) |

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying SeaweedFS volume server software to provide distributed object storage across the cluster. No services, ports, or packages for this role are currently defined.

### Drift Status

The node reports `drift: none`—its detected state matches its defined state exactly. Both the defined and detected roles are `diskless-alpine-node`, and both defined and detected service lists are empty. The node is in a clean, stable state with no configuration divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | In this homelab context, the difference between a node's defined (intended) state and its detected (actual) state. "No drift" means they match. |
| **IaC** | Infrastructure as Code. Managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol. The networking standard governing address assignment and routing. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to `systemd`. |
| **SeaweedFS** | An open-source distributed storage system designed for large clusters with many small files. |
| **SSH** | Secure Shell. A cryptographic protocol for secure remote terminal access to a machine. |
| **SSHD** | The SSH daemon—the server-side process that accepts incoming SSH connections. |
| **Syslog** | The system logging facility. Collects and stores log messages from the OS and applications. |
| **TTY** | Teletypewriter. In modern contexts, a text terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **YAML** | Yet Another Markup Language. A human-readable data serialization format used extensively in Ansible playbooks and configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:04 PM EST.*
