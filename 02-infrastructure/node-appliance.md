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
| Runtime & Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Security | `openssl`, `sudo` |
| Shell & Utils | `bash`, `curl` |

### Sudo & User Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a drop-in file at `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so drop-in files are honored. Both operations are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, because this node uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `ansible.builtin.systemd` module used on other nodes will not work here—use `ansible.builtin.service` instead.

### Ports

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package will use port **53** (DNS) and potentially **67/68** (DHCP) when activated. `iptables` operates at the kernel level and does not bind a user-space port.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned. The detected role matches the defined role (`diskless-alpine-node`), and no unexpected services or configuration changes have been observed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared configuration exactly. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It replaces `systemd` and manages services via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab has a Service Bringup SOP for deploying new services consistently. |
| **Sudoers** | The configuration file (and `/etc/sudoers.d/` drop-ins) that controls which users can run commands as root or other users. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` node. |
| **Diskless** | A node that boots and runs without a local persistent disk, typically booting from network or minimal media. Reduces hardware complexity and failure points. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:32 AM EST.*
