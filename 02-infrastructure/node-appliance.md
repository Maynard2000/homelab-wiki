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
| Dev tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

The filesystem tools (`dosfstools`, `e2fsprogs`) support the diskless boot workflow, enabling FAT and ext filesystem operations on boot media. The Python toolchain (`python3`, `py3-pip`, `py3-virtualenv`) provides the runtime needed for Ansible itself and any future Python-based services.

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Unlike the systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook runs three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure passwordless sudo.
3. **Service enablement** — `ansible.builtin.service` loop enables `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, which are used on other nodes).

### Ports & Endpoints

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory via `${INVENTORY.appliance.*}` variables. No service ports are currently defined in the profile—`services.defined` and `services.detected` are both empty. When `dnsmasq` is activated, expect standard ports **53** (DNS) and **67/68** (DHCP).

### Future Expansion

The `seaweedfs-volume` future role indicates planned use as a distributed storage node. This would require deploying SeaweedFS volume server binaries and configuring an OpenRC service unit for the volume daemon.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep and shutdown buttons. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain (e.g., `appliance.homelab.local`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. Services are managed via `/etc/init.d/` scripts. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages boot process and service lifecycle. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:18 PM EST.*
