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

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file (`/etc/sudoers.d/wheel`) granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions such as Ansible tasks.

### OpenRC Services

Unlike systemd-based nodes, `appliance` uses OpenRC for service management. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes in three phases:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudo configuration** — `lineinfile` and `copy` modules configure sudoers with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loop enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service. However, because `appliance` runs OpenRC rather than `systemd`, service unit files must use OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard systemd-based deploy patterns used on other nodes do not apply here.

### Port & Service Registration

No services are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated for DNS/DHCP, the following ports will be relevant:

| Service | Port | Protocol |
|---|---|---|
| DNS | 53 | UDP/TCP |
| DHCP | 67 | UDP |
| SSH | 22 | TCP |

### Drift Status

The node reports zero drift: defined, detected, and future states are all aligned. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve as a lightweight DHCP server. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via scripts in `/etc/init.d/`, unlike `systemd` which uses unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The cluster's Service Bringup SOP defines how to deploy new services consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:27 AM EST.*
