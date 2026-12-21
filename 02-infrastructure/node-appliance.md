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

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated sudoers file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, hardware event awareness, and log collection. No application-level services (like `dnsmasq` or `iptables`) are enabled by default in the playbook—they are installed but must be explicitly configured and started when needed.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installation uses `state: present`, sudoers configuration uses `lineinfile` and `copy` with validation, and service management uses `enabled: true` / `state: started`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** at `/opt/<service>`.
3. **Deploy service files** and configure.

However, because `appliance` runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. The standard `deploy_mapper.yml` pattern—which writes a `.service` unit to `/etc/systemd/system/` and uses `ansible.builtin.systemd`—does **not** apply to this node. Service deployment on `appliance` requires OpenRC-compatible automation.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` are activated, they should be registered in the profile YAML with their port, unit name, and state to maintain inventory accuracy and drift detection.

### Drift Status

The node reports `drift: none`—its detected state matches its defined state exactly. Both `defined` and `detected` roles show `diskless-alpine-node`, confirming the node is operating as intended with no configuration divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event notification. |
| **APK** | Alpine Package Keeper—Alpine Linux's package manager, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names to IP addresses; `dnsmasq` provides lightweight DNS/DHCP. |
| **Drift** | Divergence between a node's defined (intended) configuration and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system—the first process started at boot that manages other services. |
| **NOPASSWD** | Sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | Dependency-based init system used by Alpine Linux; alternative to `systemd`. |
| **SOP** | Standard Operating Procedure—documented step-by-step process for routine operations. |
| **SeaweedFS** | Distributed file system designed for large-scale storage with S3 compatibility; planned future role for this node. |
| **Sudoers** | Configuration file defining which users can run commands as superuser. |
| **Systemd** | Init system and service manager used by most modern Linux distributions; standard on other homelab nodes. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:23 PM EST.*
