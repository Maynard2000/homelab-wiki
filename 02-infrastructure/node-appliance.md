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
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. This file is owned by `root:root` with mode `0440`.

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

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in three phases:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure privilege escalation rules.
3. **Service activation** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, follow the standard procedure: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. Note that on `appliance`, service units must be written as **OpenRC init scripts** (placed in `/etc/init.d/`), not `systemd` unit files. The standard `deploy_mapper.yml` pattern that writes `/etc/systemd/system/` unit files does **not** apply here.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service (DNS/DHCP) would typically bind to port `53` (UDP/TCP) and `iptables` operates at the kernel netfilter level. These are installed but not yet formally registered in the profile's `services.defined` list.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all `active`. The detected role matches the defined role (`diskless-alpine-node`), confirming the node is in its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server |
| **IPTABLES** | A user-space utility for configuring Linux kernel firewall rules (netfilter) |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to systemd |
| **SOP** | Standard Operating Procedure — a documented step-by-step process |
| **SSH / SSHD** | Secure Shell / SSH Daemon — encrypted remote login protocol and its server process |
| **Systemd** | The default init system and service manager on most modern Linux distributions |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters (e.g., DNS, DHCP) |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:40 PM EST.*
