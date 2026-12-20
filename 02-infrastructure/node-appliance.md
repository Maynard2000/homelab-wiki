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
| Security | `openssl` |
| Utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated sudoers file at `/etc/sudoers.d/wheel` granting full NOPASSWD sudo to both the `maynard` user and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure the package index is fresh before installing the full package list.
2. **Sudoers configuration** — Uses `lineinfile` and `copy` with `visudo` validation to safely configure privilege escalation.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each service.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a new service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy service files, and configure the appropriate init system. On `appliance`, this means using **OpenRC** service scripts rather than `systemd` unit files.

### Ports & Network

No service ports are currently registered in the node profile. The installed `dnsmasq` package will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when activated. The `iptables` package provides kernel-level packet filtering and does not bind to a port.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, and the future `seaweedfs-volume` role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Syslog** | The system logging facility that collects and stores log messages from the OS and applications. |
| **`visudo`** | A safe editor for the sudoers file that validates syntax before saving, preventing lockouts. |
| **Wheel group** | A Unix group traditionally granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:16 PM EST.*
