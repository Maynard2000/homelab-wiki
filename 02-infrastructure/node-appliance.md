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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Dev & Tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. The file is owned by `root:root` with mode `0440`.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in order:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — configures `/etc/sudoers` and `/etc/sudoers.d/wheel`.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` and `iptables` packages are installed but not yet registered as managed services in the inventory. When brought online, `dnsmasq` would typically bind to port `53` (DNS) and `67` (DHCP), and `iptables` operates at the kernel netfilter layer without a user-space port.

### Drift & Status

The node reports **zero drift**: defined, detected, and future states are all `active`. No models are loaded. The node is stable and ready for service expansion, including its planned `seaweedfs-volume` role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks and homelabs. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used for firewalls, NAT, and port forwarding. |
| **Netfilter** | The Linux kernel's packet filtering framework. `iptables` is the user-space tool that configures it. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step set of instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users can run commands as superuser (root) and under what conditions. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. Not used on `appliance`, which uses OpenRC instead. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. On this node, all `wheel` members have passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:35 PM EST.*
