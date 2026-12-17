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
| Security | `openssl`, `sudo` |
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Dev & Tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### Sudoers Configuration

The playbook enforces two critical access-control tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` to support non-interactive Ansible sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures the include directive exists, then writes the wheel sudoers drop-in.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Inventory & Profile Registration

The node is registered in the cluster inventory (`inventory.json`) and declared in `profile_infra.yaml`. Its endpoint details (IP, SSH port, FQDN) are resolved via `${INVENTORY.appliance.*}` variable references. The profile confirms:

- **Defined roles:** `diskless-alpine-node`
- **Detected roles:** `diskless-alpine-node` (matches defined — no drift)
- **Future roles:** `seaweedfs-volume`
- **Drift status:** `none`

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, since `appliance` runs OpenRC, any new service unit must be authored as an OpenRC init script rather than a `systemd` unit file. This is a critical operational distinction — the `deploy_mapper.yml` pattern (which writes `/etc/systemd/system/` unit files) does **not** apply to this node.

### Ports

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` will use standard ports (53 for DNS, 67/68 for DHCP) when activated, and `sshd` listens on the configured SSH port from inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain (e.g., `appliance.homelab.local`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages system services and runlevels, serving the same role as `systemd` but with a different syntax and tooling. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **systemd** | The dominant init system and service manager on most modern Linux distributions. Manages unit files for services, mounts, timers, and more. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:41 PM EST.*
