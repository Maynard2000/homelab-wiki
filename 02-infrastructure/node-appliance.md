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
| Dev / Runtime | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure `/etc/sudoers` and drop in the `wheel` sudoers fragment.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, because `appliance` runs OpenRC rather than systemd, service unit files must use OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The `ansible.builtin.service` module handles this abstraction automatically, but any manual service creation must account for the OpenRC syntax.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready to bind to standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when configured. Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift & State

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No models are loaded. The future `seaweedfs-volume` role is planned but not yet active and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **Sudoers** | The configuration file(s) that define which users may run commands as root or other users via `sudo`. |
| **Syslog** | The system logging facility on Linux. `syslog` (or `syslog-ng`, `rsyslog`) collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:01 AM EST.*
