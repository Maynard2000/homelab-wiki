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

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in files are honored. Both operations are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo** — deploys `/etc/sudoers.d/wheel` with NOPASSWD rules for `maynard` and `%wheel`.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory under `/opt/<service>`, and deploy. However, because `appliance` runs OpenRC, any new service unit must be written as an OpenRC init script (placed in `/etc/init.d/` and registered with `rc-update add`) rather than a `systemd` unit file. This is a critical difference from the other cluster nodes, where `systemd` unit files are deployed to `/etc/systemd/system/`.

### Ports & Network

No services are currently registered in the node profile with defined ports. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package provides packet filtering at the kernel level and does not bind a user-space port. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift & State

The node's status is `active` across all three state dimensions (defined, detected, future) with **zero drift**. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute-heavy workload host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the top-level domain. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with a different syntax and workflow. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files; the `appliance` node has a future role as a `seaweedfs-volume` server. |
| **Drift** | The difference between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration exactly. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:51 AM EST.*
