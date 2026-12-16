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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & Dev | `openssl`, `git`, `curl` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` set.

### OpenRC Services

The following services are enabled and started via `ansible.builtin.service` (OpenRC-compatible):

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook runs three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all packages with `update_cache: true`.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure passwordless sudo.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, as on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services with registered ports. When services are brought online, port assignments should be documented in the node's `services.defined` list in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align as `active`. The `diskless-alpine-node` role is both defined and detected, confirming configuration integrity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This node uses **OpenRC**; most other cluster nodes use **systemd**. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Manages services via `rc-service` and `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab maintains a Service Bringup SOP for deploying new services. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores system messages. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:52 AM EST.*
