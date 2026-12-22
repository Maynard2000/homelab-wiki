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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` are granted `NOPASSWD: ALL`
- `requiretty` is disabled for `maynard` to allow non-interactive Ansible runs

All sudoers changes are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

No additional services are registered in the node profile. `dnsmasq` and `iptables` are installed but not yet enabled as managed services—they are available for on-demand configuration.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installs use `state: present`, sudoers rules use `copy` with validation, and services use `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused tasks are a good fit here).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** using OpenRC conventions (not `systemd` unit files).
4. **Verify port availability** before binding any new listeners.

### Port Considerations

No ports are currently registered in the node's profile. When deploying `dnsmasq`, the standard ports are:

| Service | Port | Protocol |
|---|---|---|
| DNS | 53 | UDP/TCP |
| DHCP | 67 | UDP |

These must be verified as available before enabling `dnsmasq` as a managed OpenRC service.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node for distributed storage. This is tracked in the profile under `roles.future` but is not yet implemented. When activated, it will require additional packages, volume mount configuration, and a SeaweedFS volume server service definition.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `homelab.local`) to IP addresses. |
| **Drift** | A mismatch between defined (intended) configuration and detected (actual) state on a node. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host, including the domain suffix. |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system—the first process started at boot that manages all other services. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for performing a task consistently. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **Syslog** | The system logging facility that collects and stores log messages from services and the kernel. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:00 AM EST.*
