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
| System / Shell | `bash`, `sudo`, `curl`, `git` |
| Disk / FS tools | `dosfstools`, `e2fsprogs` |
| Crypto / TLS | `openssl` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of the `wheel` group inherit the same privilege.
- `requiretty` is disabled for `maynard`, allowing non-interactive sudo usage (e.g., from Ansible or scripts).

All sudoers files are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the only services currently enabled. `dnsmasq` and `iptables` are installed but not yet configured as managed services in the playbook.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent—every task uses `state: present` or `state: started`, making it safe to re-run without side effects.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure startup.

Because the node uses OpenRC, service units must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction—playbooks that deploy `systemd` units (like `deploy_mapper.yml`) will not work on this node without adaptation.

### Ports & Network

No service ports are currently registered in the node's profile. When `dnsmasq` is activated, it will typically bind to:

- **Port 53/TCP+UDP** — DNS resolution
- **Port 67/UDP** — DHCP server

These should be verified as available before enabling the service, per the SOP's port availability check.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| Dimension | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No configuration drift is present, meaning the node's observed state matches the operator-authored intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states, sleep, and hardware events like button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System — translates human-readable domain names (like `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **IPTSABLES** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall, NAT, etc.). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access; `sshd` is the server daemon that accepts connections. |
| **SUDOERS** | The configuration file (or directory of files) that defines which users can run which commands as which other users. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; uses unit files instead of init scripts. |
| **Wheel group** | A traditional Unix group whose members are granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:25 PM EST.*
