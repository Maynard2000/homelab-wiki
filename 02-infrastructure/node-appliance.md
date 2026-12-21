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
| Core utilities | `bash`, `curl`, `git`, `sudo` |
| Network & security | `dnsmasq`, `iptables`, `openssl` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Remote access | `openssh`, `openssh-client` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory, then writes a dedicated sudoers drop-in file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and the `wheel` group are granted `NOPASSWD: ALL` sudo privileges.
- `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible over SSH).

All sudoers files are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses state-checking modules (`apk` with `state: present`, `lineinfile`, `copy` with `validate`) to ensure safe re-runs without drift.

### Service Bringup

Per the homelab's **Service Bringup SOP**, the `appliance` node is listed as a valid target for new service deployments. When adding a service to this node, the standard procedure applies:

1. **Select node** — confirm `appliance` meets resource requirements.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — note that OpenRC init scripts replace `systemd` unit files. Use `/etc/init.d/<service>` scripts or OpenRC-compatible service definitions instead of `/etc/systemd/system/` units.
4. **Enable and start** — use `rc-service <name> start` and `rc-update add <name> default` rather than `systemctl enable/start`.

### Port & Network Considerations

No services are currently registered in the node profile with defined ports. When deploying new services, verify port availability per the SOP's pre-flight checklist. The node's `dnsmasq` installation suggests it may serve DNS (port 53) or DHCP (ports 67/68) when activated, but these are not currently enabled in the OpenRC service loop.

### Future Role: SeaweedFS Volume

The node has a `future` role designation as a `seaweedfs-volume` node. When this role is activated, it will participate in distributed object storage. This will require additional package installations, OpenRC service configuration, and network port registration in the node profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A state where a node's actual configuration diverges from its defined intent in the profile. `none` means the node matches its declared state. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (like Ansible playbooks) rather than manual configuration. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services differently from `systemd`, using `/etc/init.d/` scripts and `rc-service`/`rc-update` commands. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of data with efficient small-file handling. A "volume" node stores data chunks. |
| **Sudoers** | The configuration file(s) that define which users can run commands as other users (typically root) and under what conditions. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` daemon collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 08:31 PM EST.*
