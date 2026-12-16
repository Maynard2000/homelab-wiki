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
| Language & Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| Security & Access | `openssl`, `sudo`, `bash` |

### Privilege Escalation

The playbook configures passwordless `sudo` for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module (which abstracts over the platform's init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, targeting `hosts: appliance` with `become: true`. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo** — deploys `/etc/sudoers.d/wheel` with `maynard` and `%wheel` NOPASSWD rules.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, because `appliance` uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `systemd` copy-and-reload pattern used on other nodes does **not** apply here.

### Ports

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package operates at the kernel level and does not bind user-space ports.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks and homelabs. |
| **IPTABLES** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall, NAT, port forwarding). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with a different syntax and workflow. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files; planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task (here, bringing up new services). |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions; manages services via unit files. |
| **Wheel group** | A Unix group traditionally granted administrative privileges; membership often allows `sudo` access. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:08 AM EST.*
