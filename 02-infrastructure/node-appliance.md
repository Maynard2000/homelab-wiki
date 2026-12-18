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
| System / Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language / Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a dedicated sudoers drop-in file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and the `wheel` group receive `NOPASSWD: ALL` sudo privileges.
- `requiretty` is disabled for `maynard` to allow non-interactive automation.

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — Ensures all baseline packages are present via `apk`.
2. **Sudoers configuration** — Validates and deploys privilege rules.
3. **Service enablement** — Starts and enables core OpenRC services.

### Inventory & Profile Registration

The node is registered in the homelab inventory (`inventory.json`) and referenced in `profile_infra.yaml`. Its endpoint details (IP address, SSH port, FQDN) are resolved from inventory variables. The node's status is tracked across three dimensions:

| Dimension | State |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure involves selecting the node, preparing a service directory (e.g., `/opt/<service>`), and deploying the service. However, since the node uses OpenRC, any new service units must be authored as OpenRC init scripts rather than `systemd` unit files—a critical distinction from the rest of the cluster.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which would add distributed object storage capability. This role is tracked in the profile but is not yet implemented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **drift** | A discrepancy between the defined (intended) configuration and the detected (actual) state of a node. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:44 PM EST.*
