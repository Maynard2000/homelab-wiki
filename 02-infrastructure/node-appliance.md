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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks, SSH without a TTY).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures the sudoers drop-in directory exists, then writes the `wheel` sudoers file with validation via `visudo -cf`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. When adding a service (e.g., activating `dnsmasq` as a running DNS server), follow the standard procedure:

1. Select `appliance` as the target node based on resource suitability.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy configuration and enable the service via OpenRC (`rc-service <name> start` / `rc-update add <name> default`).

Note that unlike systemd-based nodes, there are no `.service` unit files or `systemctl` commands. OpenRC uses `/etc/init.d/` scripts and `rc-service` / `rc-update` for lifecycle management.

### Future Role: SeaweedFS Volume

The node's `future` role designation as `seaweedfs-volume` indicates a planned expansion into distributed object storage. When activated, this will require additional packages, persistent storage mounts, and a new OpenRC init script for the SeaweedFS volume server process. No ports or services are currently allocated for this role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power states and respond to hardware events (lid close, power button). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage remote systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to systemd. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files, often used as an S3-compatible object store. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **SSHD** | The SSH daemon — the server-side process that accepts incoming SSH connections. |
| **Syslog** | The system logging facility; on Alpine, typically provided by BusyBox syslogd or syslog-ng. |
| **TTY** | Teletypewriter — in modern contexts, a terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **Wheel** | A traditional Unix group name for administrative users; on Alpine, members can be granted sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:34 PM EST.*
