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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user for passwordless sudo access, which is essential for remote automation. It ensures two things:

1. `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive (validated with `visudo -cf`).
2. A drop-in file at `/etc/sudoers.d/wheel` grants `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo privileges, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module (which abstracts the init system). The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for Ansible and admin |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the `sudoers.d` include directory exists and writes the `wheel` drop-in file with strict permissions (`0440`).
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, which are used on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready to bind standard DNS (port 53) and DHCP (port 67/UDP) when configured. Similarly, `iptables` operates at the kernel level and does not require a dedicated port.

### Drift & Status

The node's status is fully aligned: `defined: active`, `detected: active`, `drift: none`. No loaded models or running service units are reported. The node is stable and ready for future role expansion as a `seaweedfs-volume` node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep, and hardware events. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage remote machines over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It is an alternative to `systemd` for managing system services and boot processes. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote login and command execution over an unsecured network. |
| **Sudo** | Superuser DO — allows permitted users to run commands with elevated (root) privileges. `NOPASSWD` skips the password prompt. |
| **Syslog** | The system logging facility on Unix-like systems. It collects and stores log messages from the OS and applications. |
| **TTLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., DNS, DHCP, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:23 AM EST.*
