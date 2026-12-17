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
| Networking & Security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Filesystem & Disk | `dosfstools`, `e2fsprogs` |
| System & Admin | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. It also grants the `wheel` group the same privilege level. The sudoers drop-in is written to `/etc/sudoers.d/wheel` with mode `0440` and validated via `visudo -cf`. The main `/etc/sudoers` file is ensured to include the `#includedir /etc/sudoers.d` directive so that drop-in files are honored.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure workloads.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — Place binaries, configs, and unit files.
4. **Enable and start** — Use OpenRC commands (`rc-update add`, `rc-service start`) rather than `systemctl`.

> **Important:** Because this node runs OpenRC, do **not** use `systemd` unit files or `systemctl` commands. Service units must be written as OpenRC init scripts and placed in `/etc/init.d/`.

### Drift & Status

The node's status is tracked in `profile_infra.yaml`. Currently:

- **Defined state:** active
- **Detected state:** active
- **Drift:** none

This means the node's observed reality matches the operator-authored intent exactly. No configuration drift has been detected.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which would add distributed object storage capability to the cluster. This role is tracked in the `future` section of the node's role definitions and is excluded from drift calculations until activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint and minimal attack surface. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks and homelabs. |
| **Drift** | A mismatch between the operator-defined desired state and the machine's detected actual state. "No drift" means the node matches its intended configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step process for performing routine operations consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users can run commands as root or other users, and under what conditions. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions. Uses unit files (`.service`) to manage services. |
| **Wheel group** | A Unix group traditionally reserved for administrative users. On this node, it is granted passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:05 PM EST.*
