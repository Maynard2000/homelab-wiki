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
| **Networking & Security** | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| **Disk & Filesystem** | `dosfstools`, `e2fsprogs` |
| **Python Tooling** | `python3`, `py3-pip`, `py3-virtualenv` |
| **Utilities** | `bash`, `curl`, `git`, `sudo` |

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file at `/etc/sudoers.d/wheel` (mode `0440`). It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This grants the operator full root access without interactive password prompts—essential for automated Ansible runs and headless management.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows a different paradigm. The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

### Service Bringup

Per the homelab's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, unlike other cluster nodes).
4. **Enable and start** via OpenRC.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are formally deployed as managed services, they should be registered in the node YAML with their port, unit name, and state to maintain drift detection parity with the rest of the cluster.

### Future Role: SeaweedFS Volume

The node has a `future` role designation of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. This would require additional packages, persistent storage mounts, and an OpenRC service definition for the SeaweedFS volume server process.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services (e.g., `systemd`, `OpenRC`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions, an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users may run commands as superuser (root). |
| **Syslog** | The system logging facility that collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:12 AM EST.*
