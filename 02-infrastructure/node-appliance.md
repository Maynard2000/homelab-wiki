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
| Networking & Security | `dnsmasq`, `iptables`, `openssl` |
| Core Utilities | `bash`, `curl`, `git`, `openssh`, `openssh-client` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Privilege Management | `sudo` |

### Sudoers Configuration

The playbook enforces two critical privilege-management tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo for `maynard` and `wheel`** — Writes `/etc/sudoers.d/wheel` (mode `0440`) granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group, with `!requiretty` to allow non-interactive sudo usage.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module (which auto-detects the init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true`.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure privilege escalation.
3. **Service enablement** — `ansible.builtin.service` loop enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Key Differences from Cluster Norms

| Aspect | `appliance` | Other Nodes |
|---|---|---|
| Init system | OpenRC | systemd |
| Package manager | `apk` | varies (apt, dnf) |
| Service units | OpenRC scripts | `.service` files |
| Disk state | Diskless | Persistent |

### Future Plans

The node YAML declares a **future role** as `seaweedfs-volume`, indicating planned participation in distributed object storage. No services, ports, or units are defined for this future role yet. When activated, it will likely require additional packages and an OpenRC init script for the SeaweedFS volume server process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Common in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks and homelabs. |
| **Diskless** | A system that boots and runs without a local persistent disk, typically booting over the network (PXE/NFS). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall, NAT, etc.). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to systemd. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts SSH connections. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **Visudo** | A tool that validates `/etc/sudoers` syntax before applying changes, preventing lockouts from malformed rules. |
| **Wheel group** | A traditional Unix group whose members are permitted to use `sudo` for privileged commands. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:23 AM EST.*
