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

### Privilege & Sudo Configuration

The playbook enforces two sudo-related tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` to support non-interactive automation.

### OpenRC Services

The playbook enables and starts three essential OpenRC services on boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is managed by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without drift.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The `ansible.builtin.service` module handles both init systems transparently, so the playbook's `enabled: true` / `state: started` pattern works identically.

### Ports & Network

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| Dimension | State |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No configuration drift is present. The node is in a clean, converged state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services. |
| **NOPASSWD** | A sudoers option allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |
| **Sudoers** | The configuration file(s) that control which users may run which commands as superuser. |
| **Syslog** | The system logging facility that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, IaC). |
| **VRAM** | Video RAM — memory dedicated to a GPU, relevant when selecting nodes for AI/ML workloads. |
| **Wheel** | A traditional Unix group name for administrative users; on Alpine, membership grants sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:18 PM EST.*
