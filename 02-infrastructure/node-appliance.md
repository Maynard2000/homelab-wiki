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
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl` |

### Sudo & User Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Unlike other cluster nodes that use `systemd`, the `appliance` node manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers setup** — Ensures the include directive exists and deploys the `wheel` sudoers drop-in.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via `ansible.builtin.service`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for manual service deployment. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `deploy_mapper.yml` pattern—which writes `/etc/systemd/system/` units—does **not** apply to this node.

### Ports & Network

No services are currently registered in the node profile with defined ports. The installed `dnsmasq` package, when activated, would bind standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). The `iptables` package provides kernel-level packet filtering. These services are installed but not yet enabled or configured in the current playbook.

### Drift Status

The node shows **zero drift**: defined, detected, and future states all align as `active`. No models are loaded. The node is stable and ready for service expansion, particularly its planned `seaweedfs-volume` role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. |
| **Drift** | The difference between a node's *defined* state (what you intend) and its *detected* state (what's actually running). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via scripts in `/etc/init.d/`, unlike `systemd` which uses unit files. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudoers** | The configuration file (or drop-in directory) that defines which users can run which commands as superuser. |
| **Wheel group** | A traditional Unix group name for administrative users. Membership typically grants elevated privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 02:43 AM EST.*
