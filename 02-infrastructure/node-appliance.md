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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Filesystem & Disk | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Core Utilities | `bash`, `curl`, `git`, `sudo` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and writes a dedicated drop-in file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of the `wheel` group inherit the same privilege.
- `requiretty` is disabled for `maynard`, allowing non-interactive sudo usage.

All sudoers changes are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for administration |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache refresh.
2. **[Sudoers](/glossary#sudoers) hardening** — ensures the include directive exists and writes the wheel/maynard drop-in.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, which are used on other nodes).

### Ports

No services are currently registered with dedicated ports in the node profile. The `dnsmasq` service, when activated, will bind to standard DNS ports (53/UDP, 53/TCP). The `sshd` service listens on the configured SSH port defined in the inventory.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which will add distributed object storage capability to the cluster. This role is tracked in the profile under `roles.future` and is excluded from current drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `pi.hole`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared configuration exactly. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It replaces `systemd` and uses `rc-service` / `rc-update` for service management. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab has a Service Bringup SOP that governs how new services are deployed across nodes. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access. `openssh` provides the server (`sshd`) and client components. |
| **Sudoers** | The configuration file(s) that define which users can run commands as other users (typically root). Drop-in files in `/etc/sudoers.d/` modularize these rules. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions. The `appliance` node is one of the few in the cluster that does *not* use it. |
| **Wheel group** | A Unix group traditionally reserved for administrative users. Membership grants elevated privileges, configured here via sudoers. |

---
*Curated by Raphael from Git + RAG on 2026-12-23 12:18 AM EST.*
