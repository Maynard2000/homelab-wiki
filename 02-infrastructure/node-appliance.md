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

### Privilege & Access Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in sudoers fragments are honored. The sudoers file is validated with `visudo -cf` on every write to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The following core services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes three logical phases:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache refresh.
2. **Sudo configuration** — writes and validates the sudoers drop-in for `maynard` and `wheel`.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because the node uses OpenRC, any new service unit must be written as an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The `ansible.builtin.service` module handles both init systems transparently, but the unit file format differs.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and available for DNS (port 53) and DHCP (port 67/68) use, but no port bindings are declared in the profile or playbook at this time.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all consistent. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events like sleep and shutdown buttons. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving the same role as `systemd` on most other Linux distros. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for securely accessing and managing remote machines over a network. |
| **Sudoers** | The configuration file (or drop-in directory) that defines which users are allowed to run commands as root or other users. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:53 AM EST.*
