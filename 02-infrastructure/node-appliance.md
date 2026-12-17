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
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive.
2. Creates `/etc/sudoers.d/wheel` granting passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set for non-interactive automation.

### OpenRC Services

The following services are enabled and started via the `ansible.builtin.service` module (OpenRC-compatible):

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure privilege escalation rules.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select node based on service requirements.
2. Prepare directory (e.g., `/opt/<service>`).
3. Deploy service files and configure init.

Because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard `deploy_mapper.yml` pattern (which writes systemd units) does not apply here.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` will bind to standard DNS ports (53/UDP, 53/TCP) when activated, and `iptables` operates at the kernel netfilter layer without requiring a dedicated port.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute worker.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. |
| **Drift** | Divergence between defined (intended) state and detected (actual) state on a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services. |
| **Netfilter** | Linux kernel framework for packet filtering, NAT, and port forwarding. |
| **OpenRC** | Dependency-based init system used by Alpine Linux and others; an alternative to systemd. |
| **SOP** | Standard Operating Procedure — documented step-by-step instructions for routine operations. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files with horizontal scaling. |
| **Sudoers** | Configuration file(s) controlling which users may run commands as superuser. |
| **Syslog** | System logging protocol and service for collecting log messages from software. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:01 PM EST.*
