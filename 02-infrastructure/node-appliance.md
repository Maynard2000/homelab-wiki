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
| Networking & firewall | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Filesystem & disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & crypto | `openssl` |
| Shell & utilities | `bash`, `curl`, `git`, `sudo` |

### Privilege & Sudo Configuration

The playbook enforces two sudo-related tasks to ensure remote management is frictionless:

1. **`/etc/sudoers` inclusion** — Ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **Passwordless sudo for `maynard` and `wheel`** — Writes `/etc/sudoers.d/wheel` (mode `0440`) granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum viable services for a headless, always-on appliance. No application-level services (e.g., `dnsmasq`) are enabled by default in the playbook—they are installed but require manual or future playbook activation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installs use `state: present`, sudoers files use `copy` with validation, and services use `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. **Select node** — `appliance` is listed in the inventory for services needing minimal footprint.
2. **Prepare directory** — Create `/opt/<service>` on the node.
3. **Deploy service files** — For OpenRC, place init scripts in `/etc/init.d/` and enable with `rc-update add <service> default`.

> **Note:** The `deploy_mapper.yml` playbook in the IaC repo uses `systemd` unit files and is **not applicable** to `appliance`. OpenRC-based nodes require separate service unit conventions.

### Ports & Network

No service ports are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service per the SOP pre-flight checklist.

### Drift & State

The node's status is tracked across three dimensions in the profile:

| Dimension | Status |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

No configuration drift exists—the detected state matches the defined intent. The `loaded_models` list is empty, consistent with the node's non-AI role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `busybox`. Common in containerized and minimal-footprint deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and resource-constrained machines. |
| **Drift** | In infrastructure management, the difference between the *defined* (intended) state and the *detected* (actual) state of a system. Zero drift means the system matches its configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init System** | The first process started at boot that manages all other processes. Common examples: `systemd` (most Linux distros), `OpenRC` (Alpine, Gentoo). |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. Manages services via `/etc/init.d/` scripts and `rc-update`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The planned `seaweedfs-volume` role would make `appliance` a storage node. |
| **SOP** | Standard Operating Procedure — a documented, step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **Visudo** | A tool for validating and editing the sudoers file safely. `visudo -cf` checks syntax without applying changes. |
| **Wheel Group** | A Unix group traditionally granted administrative (

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:19 PM EST.*
