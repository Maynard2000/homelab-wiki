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
| Filesystem | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `sudo` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

The Python tooling stack (`python3`, `py3-pip`, `py3-virtualenv`) ensures the node can bootstrap Ansible collections or run lightweight Python-based scripts if needed, despite its minimal base.

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It also grants the `wheel` group the same privilege. The sudoers configuration is written to `/etc/sudoers.d/wheel` with mode `0440` and validated via `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

The following core OpenRC services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service`, which on Alpine maps to OpenRC's `rc-service` and `rc-update` under the hood.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook executes three logical stages:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes the `wheel` sudoers drop-in.
3. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a new service on this node, the standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, once activated, would bind to standard DNS ports (53/UDP, 53/TCP). The `iptables` rules operate at the kernel netfilter level and do not require user-space port binding.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all aligned. The detected role matches the defined role (`diskless-alpine-node`), confirming the node is operating as intended with no configuration divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages other services (OpenRC on Alpine, systemd elsewhere). |
| **Netfilter** | The kernel-level packet filtering framework in Linux that `iptables` configures. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users may run commands as superuser. |
| **TLP** | *(not used here, but common in homelab docs)* Threat Level or Technology Learning Path — context-dependent. |
| **VRAM** | Video RAM — memory on a GPU, relevant when selecting nodes for AI/ML workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:50 PM EST.*
