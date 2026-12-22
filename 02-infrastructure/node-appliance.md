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

### User & Privilege Setup

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` — NOPASSWD sudo, no TTY requirement
- `%wheel` group — NOPASSWD sudo

All sudoers changes are validated with `visudo -cf` to prevent lockouts.

### OpenRC Services

Because `appliance` uses OpenRC rather than `systemd`, service management follows a different pattern. The playbook enables and starts three essential services via the `ansible.builtin.service` module:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — Ensures the include directive exists, then writes the wheel/maynard privilege file.
3. **Service enablement** — Starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory at `${INVENTORY.appliance.*}`. The inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, note that service units must use **OpenRC init scripts** rather than `systemd` unit files. The standard systemd-based deployment pattern (e.g., `deploy_mapper.yml` writing to `/etc/systemd/system/`) does **not** apply here.

### Ports

No service ports are currently defined or registered in the node profile. The `dnsmasq` service (when activated) would typically bind to port `53` (DNS) and optionally `67` (DHCP). The `iptables` rules operate at the kernel netfilter level and do not require a dedicated port.

### Drift Status

The node reports zero drift: defined, detected, and future states are all `active`. No loaded models are present, consistent with its infrastructure-only role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Known for its small footprint (~5 MB base), making it ideal for containers and minimal appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a host's exact location (e.g., `appliance.homelab.local`). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages system services and boot processes as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Syslog** | The system logging facility on Unix-like systems. `syslog` (or `syslog-ng`) collects and stores log messages from services and the kernel. |
| **TTY** | Teletypewriter — in modern contexts, a text-based terminal session. `!requiretty` in sudoers allows sudo without an interactive terminal. |
| **Wheel group** | A Unix group (traditionally `wheel`) whose members are granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:31 PM EST.*
