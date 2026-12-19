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
| System utilities | `bash`, `curl`, `git`, `openssl`, `sudo` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo privileges. The `!requiretty` default is also set, allowing sudo from non-interactive sessions such as Ansible tasks.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level operations. The playbook runs with the variable `appliance_user: "maynard"` and executes tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers configuration** — ensures the include directive exists in `/etc/sudoers` and writes the wheel drop-in file, both validated with `visudo -cf`.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` uses OpenRC, any new service unit must be written as an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The standard `deploy_mapper.yml` pattern—which writes a `.service` file to `/etc/systemd/system/`—does **not** apply to this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package provides packet filtering but does not bind a port itself. Port availability should be verified before enabling any of these services, per the SOP pre-flight checklist.

### Drift & Status

The node's status is clean: defined, detected, and future states all read `active` with **no drift**. No models are loaded. The node is fully in sync with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states and respond to hardware events like button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **IPTABLES** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. Services are managed via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Syslog** | The system logging facility on Linux; collects and stores log messages from the kernel and applications. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:17 PM EST.*
