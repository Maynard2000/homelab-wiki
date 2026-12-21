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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Dev & Scripting | `bash`, `git`, `curl`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |

### Sudo & Access Control

The playbook enforces two sudo-related configurations:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Grants the `maynard` user and the `wheel` group full `NOPASSWD: ALL` sudo access via a dedicated file at `/etc/sudoers.d/wheel` (mode `0440`). The `!requiretty` default is set for `maynard` to allow non-interactive sudo usage.

### OpenRC Services

Unlike the `systemd`-based nodes in the cluster, `appliance` manages services through **OpenRC**. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start them.

### Service Bringup

Per the cluster's **Service Bringup SOP**, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

> **Important:** Because `appliance` uses OpenRC, service unit files must be written as OpenRC init scripts placed in `/etc/init.d/` and enabled with `rc-update add <service> default`—not as `systemd` unit files in `/etc/systemd/system/`.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The installed `dnsmasq` package will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when activated. The `iptables` package provides packet filtering capability for firewall rules.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which will add distributed object storage capability to the cluster. This role is tracked in the profile's `future` roles list and is excluded from drift calculations until activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for resource-constrained or diskless setups. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage systems. The homelab uses Ansible for all node provisioning. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A state-management concept: the difference between what is *defined* (intended configuration) and what is *detected* (actual running state). `appliance` currently has no drift. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. `appliance` uses OpenRC; most other cluster nodes use `systemd`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for `maynard` and the `wheel` group. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Manages services via scripts in `/etc/init.d/` and the `rc-service` / `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a SeaweedFS volume server. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Best practice is to use drop-in files in `/etc/sudoers.d/`. |
| **Syslog** | The system logging facility. The `syslog` service on Alpine collects and stores log messages from the operating system and applications. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **TLS** | Transport Layer Security — the protocol that encrypts network traffic. `openssl` provides the cryptographic library and CLI tools for TLS certificate management. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:32 AM EST.*
