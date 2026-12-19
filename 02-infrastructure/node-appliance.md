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
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and writes a dedicated drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `rc-service` / `rc-update` paradigm. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, which maps to OpenRC's native service control on Alpine.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the `#includedir` directive exists in `/etc/sudoers`, then writes the `wheel` drop-in file. Both steps use `visudo -cf` validation to prevent syntax errors.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other nodes).

### Ports & Network Role

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package will bind to standard DNS ports (53/UDP, 53/TCP) and DHCP port (67/UDP) when activated. The `iptables` package provides kernel-level packet filtering without requiring a persistent daemon.

### Drift Status

The node reports zero drift: its defined state, detected state, and future state are all aligned at `active`. No loaded models are present, consistent with its infrastructure-only role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve as a lightweight DHCP server. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. `dnsmasq` provides this as a combined forwarder and resolver. |
| **DNSMASQ** | A lightweight, combined DNS forwarder, DHCP server, and PXE boot server designed for small networks. |
| **IPTSABLES** | A user-space utility for configuring Linux kernel firewall rules (packet filtering, NAT, port forwarding). Operates at the kernel netfilter level. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`, it uses `rc-service` and `rc-update` commands. |
| **PXE** | Preboot Execution Environment — a protocol for booting a machine over the network. `dnsmasq` can serve PXE boot files. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a future planned role as a `seaweedfs-volume` server. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend this configuration modularly. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. The `appliance` node notably does *not* use systemd, relying on OpenRC instead. |
| **Visudo** | A tool for validating `/etc/sudoers` syntax before applying changes, preventing lockouts from malformed rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:47 AM EST.*
