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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. **Select node** — `appliance` is chosen based on service requirements.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place binaries, configs, and service definitions.
4. **Enable and start** — Use OpenRC service management (not `systemd` units).

> **Important:** The `deploy_mapper.yml` playbook in the repo uses `ansible.builtin.systemd` for service unit management. This pattern does **not** apply to `appliance`. On this node, OpenRC init scripts or `rc-service` commands must be used instead.

### Ports

No services are currently registered with specific ports in the node profile. The `services.defined` array is empty. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before any new service deployment per the SOP.

### Drift Status

The node reports **no drift**—defined, detected, and future states are all aligned. The `drift: none` status confirms the node matches its declared intent in `profile_infra.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep, and hardware events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server, ideal for small networks. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step process for performing routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote access; `sshd` is the server daemon. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Fedora, etc.). |
| **TLD** | Top-Level Domain — the last segment of a domain name (e.g., `.com`, `.local`). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 12:30 AM EST.*
