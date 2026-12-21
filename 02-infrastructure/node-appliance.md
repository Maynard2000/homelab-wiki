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

### Sudoers Configuration

The playbook enforces two sudo-related tasks to ensure remote management is seamless:

1. **`/etc/sudoers` inclusion directive** — Ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf %s`.
2. **`/etc/sudoers.d/wheel` drop-in** — Grants passwordless sudo to user `maynard` and the `wheel` group. The file is set to mode `0440` (read-only, root-owned) and includes `Defaults:maynard !requiretty` to allow non-interactive sudo over SSH.

### OpenRC Services

Unlike the `systemd`-based nodes in the cluster, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned exclusively through `appliance.yml`, which targets `hosts: appliance` with `become: true` for root escalation. The playbook runs three task groups in sequence:

1. **Package installation** — Uses `community.general.apk` (Alpine's package manager) with `update_cache: true` to ensure the package index is fresh before installing.
2. **Sudoers hardening** — Applies the `#includedir` directive and the `wheel` drop-in file, both validated with `visudo`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each OpenRC service.

### Service Bringup

Per the homelab's Service Bringup SOP, `appliance` is a valid node selection when deploying new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Deploy service files and configure accordingly.

Because `appliance` uses OpenRC rather than `systemd`, service unit files must follow OpenRC conventions (`/etc/init.d/` scripts or OpenRC-compatible configurations) rather than the `systemd` unit files used on other cluster nodes.

### Future Plans

The node YAML declares a future role of `seaweedfs-volume`, indicating a planned expansion into distributed object storage. No services are currently defined, detected, or planned in the services block—the node operates as a bare infrastructure provider until that role is activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. `acpid` is the daemon that listens for ACPI events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on target nodes. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | In this homelab's context, the difference between the *defined* (intended) state and the *detected* (actual) state of a node. `none` means no discrepancy exists. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **iptables** | A user-space program to configure the Linux kernel firewall (netfilter). Controls incoming, outgoing, and forwarded network packets. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. An alternative to `systemd`, lighter weight and script-driven. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage with S3-compatible APIs. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which other users. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Syslog** | The system logging facility on Unix/Linux. The `syslog` daemon collects log messages from the kernel and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **VRAM** | Video RAM — memory on a GPU, relevant when selecting nodes for AI/ML workloads per the Service Bringup SOP. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 12:26 AM EST.*
