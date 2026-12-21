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
| Core utilities | `bash`, `curl`, `git`, `openssl` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Privilege | `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which abstracts the init system. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes four tasks in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure the package index is fresh before installing all baseline packages.
2. **Sudoers include** — Adds `#includedir /etc/sudoers.d` to `/etc/sudoers` with validation via `visudo -cf`.
3. **Sudoers drop-in** — Deploys `/etc/sudoers.d/wheel` with mode `0440`, owned by `root:root`, granting passwordless sudo.
4. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory under `/opt/<service>`, and deploy. However, because the node runs OpenRC, any new service unit must be authored as an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The `ansible.builtin.service` module handles both init systems transparently, but the unit file format differs.

### Future Role: SeaweedFS Volume

The node's `future` role designation as `seaweedfs-volume` indicates a planned expansion into distributed object storage. When activated, this will require additional packages (SeaweedFS binaries), OpenRC service scripts, and likely new firewall rules for volume server ports. No services are currently defined or detected for this role.

### Drift Status

The node reports zero drift across all status dimensions (`defined`, `detected`, `future` all show `active`). No models are loaded. The node is in a clean, stable state with no configuration discrepancies between intent and reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks. |
| **drift** | A discrepancy between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the system matches its declared intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **init** | The first process started at boot that manages all other processes. Linux systems use either `systemd` or `OpenRC` (among others). |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Planned as a future role for this node. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **syslog** | The system logging facility. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **visudo** | A safe editor for the sudoers file that validates syntax before saving, preventing lockouts from malformed rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:56 PM EST.*
