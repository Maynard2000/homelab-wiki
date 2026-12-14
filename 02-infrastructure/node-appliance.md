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
| Networking & firewall | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & crypto | `openssl`, `sudo` |
| Shell & utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **Includes directory:** Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d` so that drop-in files are honored.
2. **Passwordless sudo:** Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` to allow non-interactive sessions.

Both rules are validated with `visudo -cf` before applying to prevent syntax errors from locking out access.

### OpenRC Services

The playbook enables and starts three core OpenRC services on boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is managed by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook runs three task groups in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure the package index is fresh before installing.
2. **Sudoers hardening** — Applies `lineinfile` and `copy` modules with validation.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` using `ansible.builtin.service` with `enabled: true` and `state: started`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Key Differences from Other Nodes

Because `appliance` uses OpenRC instead of `systemd`, service unit files follow a different format. Where other cluster nodes use `[Unit]`/`[Service]`/`[Install]` systemd stanzas, `appliance` requires OpenRC init scripts placed in `/etc/init.d/` and managed via `rc-service` and `rc-update`. Any Ansible playbooks targeting this node must use `ansible.builtin.service` (which abstracts the init system) rather than `ansible.builtin.systemd`.

### Drift Status

The node's profile shows `drift: none`—the defined state matches the detected state exactly. Both `defined` and `detected` roles are `diskless-alpine-node`, and no services are registered in either view. The `seaweedfs-volume` role remains in `future` status and is excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, similar in role to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks and homelabs. |
| **Drift** | The difference between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **Iptables** | A user-space program for configuring Linux kernel firewall rules—controlling which network traffic is allowed in, out, or forwarded. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to systemd. Services are managed via `/etc/init.d/` scripts. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage in homelab clusters. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:37 AM EST.*
