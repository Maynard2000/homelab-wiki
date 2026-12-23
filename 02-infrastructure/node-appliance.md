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
| Shell & Tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

The `appliance_user` is set to `maynard`, consistent with the homelab-wide operator account. The playbook configures passwordless sudo for both `maynard` and the `wheel` group via `/etc/sudoers.d/wheel`, and ensures `/etc/sudoers` includes the `sudoers.d` drop-in directory.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are the foundational services required for remote management and basic system operation. No application-level services (such as `dnsmasq` or `iptables` rules) are currently enabled via the playbook—they are installed and available but not yet configured as running services.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three tasks in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure all baseline packages are present.
2. **Sudoers configuration** — Ensures the `#includedir /etc/sudoers.d` directive exists and deploys the `wheel` sudoers file with `NOPASSWD: ALL` for `maynard` and `%wheel`.
3. **OpenRC service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each service.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, unlike other cluster nodes).

### Ports & Network

No ports are currently registered in the node's profile. The `dnsmasq` service, once enabled, would typically bind to port `53` (DNS) and optionally `67` (DHCP). The `iptables` package provides packet filtering but does not bind ports itself. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift & State

The node's status is `active` across defined, detected, and future states with **zero drift**. No models are loaded. The node is clean and ready for service expansion or its planned `seaweedfs-volume` role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A state where the detected (actual) configuration of a node differs from its defined (intended) configuration. Zero drift means the node matches its declared state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions. Not used on `appliance`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:34 PM EST.*
