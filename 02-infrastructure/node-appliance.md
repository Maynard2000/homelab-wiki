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

| Function | Packages |
|---|---|
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Shell & scripting | `bash`, `curl`, `git`, `python3` |
| Python tooling | `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Privilege & access | `sudo` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote automation and interactive use are frictionless:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present so drop-in files are honored.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive (Ansible) sessions.

Both files are validated with `visudo -cf` before being committed, preventing syntax errors from locking out access.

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

The node is managed via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs four sequential tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references the drop-in directory.
3. **Wheel sudoers** — deploys the passwordless sudo configuration.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Port & Network Notes

No services are currently registered in the node profile with defined ports. The `dnsmasq` service is installed but not yet enabled or configured in the playbook—when activated, it will bind standard DNS (53/UDP+TCP) and optionally DHCP (67/UDP) ports.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all consistent. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. The `acpid` daemon listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what is actually running). Zero drift means perfect alignment. |
| **IPTSLES** | IP Tables — a user-space utility for configuring the Linux kernel's packet filtering rules (firewall, NAT, etc.). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands with `sudo` without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for handling small files at scale. The `appliance` node has a future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that define which users can run which commands as which other users via `sudo`. |
| **Syslog** | The system logging facility on Unix-like systems. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **Wheel** | A traditional Unix group name for administrative users. Membership in `wheel` typically grants sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:36 AM EST.*
