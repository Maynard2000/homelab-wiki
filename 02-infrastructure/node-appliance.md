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
| Shell & Tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without drift.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, [RAM](/glossary#ram), port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

**Important:** Because `appliance` runs OpenRC, service unit files must use OpenRC init scripts (`/etc/init.d/<service>`) rather than `systemd` unit files (`/etc/systemd/system/<service>.service`). The `deploy_mapper.yml` playbook pattern—which writes `systemd` units and uses `ansible.builtin.systemd`—does **not** apply to this node. Use `ansible.builtin.service` with OpenRC-compatible scripts instead.

### Port & Service Status

No services are currently registered in the node's profile (`services.defined: []`). The installed `dnsmasq` and `iptables` packages are available for on-demand configuration. When services are brought online, they should be registered in the node YAML under `services.defined` with their port, unit name, and state to maintain inventory accuracy and drift detection.

### Drift Monitoring

The node's status is tracked across three dimensions—`defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). Currently all three report `active` with `drift: none`, meaning the node's running state matches the declared configuration exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and event handling (sleep, power button, etc.). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **drift** | A mismatch between the declared (defined) configuration and the actual (detected) state of a system. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a specific host (e.g., `appliance.homelab.local`). |
| **init** | The first process started at boot; responsible for managing all other services. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering, NAT, and firewall rules. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions; an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task consistently. |
| **systemd** | The dominant init system and service manager on most modern Linux distributions; uses unit files for service definitions. |
| **wheel** | A traditional Unix group name for users granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:08 PM EST.*
