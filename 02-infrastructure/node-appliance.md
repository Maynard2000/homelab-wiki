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
| System / Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language / Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `bash`, `curl`, `git` |
| Security / Access | `openssl`, `sudo` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **Includes directory:** Ensures `/etc/sudoers` contains the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo:** Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD` sudo access, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

The following services are enabled and started via the `ansible.builtin.service` module (OpenRC-compatible):

- **`sshd`** — remote SSH access
- **`acpid`** — ACPI event handling (power button, lid events)
- **`syslog`** — system logging

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all packages with `update_cache: true`.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when activated. `iptables` operates at the kernel netfilter layer and does not bind a user-space port.

### Drift Status

The node reports `drift: none`—defined state matches detected state. The `seaweedfs-volume` future role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling (sleep, shutdown buttons). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other services (e.g., `systemd`, `OpenRC`). |
| **IP** | Internet Protocol — the addressing system for network communication. |
| **iptables** | A user-space utility for configuring Linux kernel firewall rules (netfilter). |
| **Netfilter** | The Linux kernel's packet filtering framework; `iptables` is its user-space interface. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users may run commands as superuser (root). |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access; `sshd` is the server daemon. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., DNS, DHCP). |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format used in Ansible playbooks and profiles. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:07 AM EST.*
