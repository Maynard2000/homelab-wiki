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
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl` |

### User & Privilege Configuration

The playbook configures a dedicated user account and grants passwordless sudo access:

- **User:** `maynard` is the primary operator account.
- **Sudoers:** Both `maynard` and the `wheel` group are granted `NOPASSWD: ALL` via `/etc/sudoers.d/wheel`. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).
- **Sudoers.d inclusion:** The playbook ensures `/etc/sudoers` contains the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `ansible.builtin.service` module with OpenRC semantics. The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — Ensures `/etc/sudoers.d` is included, then writes the `wheel` sudoers drop-in file.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, [RAM](/glossary#ram), network role).
2. **Prepare directory** — Create the service directory on the node (e.g., `/opt/<service>`).
3. **Deploy service** — Install binaries, configure, and enable.

Since the node runs OpenRC, service units must be created as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction from other cluster nodes where `systemd` units are deployed to `/etc/systemd/system/`.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The installed `dnsmasq` package, when activated, will bind standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked in the profile with three states:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No configuration drift has been detected. The defined and detected roles both match `diskless-alpine-node`, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep, and hardware events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix. |
| **Init** | Initialization system — the first process started at boot that manages all other services. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **systemd** | The dominant init system on most modern Linux distributions; manages services via unit files. |
| **Sudoers** | The configuration file(s) that define which users can run which commands as superuser. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:48 AM EST.*
