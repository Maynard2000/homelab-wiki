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
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is set so that automated Ansible tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module (which abstracts the underlying init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health. No additional services (such as `dnsmasq` or `iptables`) are enabled by default in the current playbook—they are installed and available but not yet activated.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent: package installs use `state: present`, sudoers rules use `copy` with validation, and services use `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Since this node runs OpenRC, service units are managed as OpenRC init scripts (typically placed in `/etc/init.d/` and enabled via `rc-update add`), not as `systemd` unit files. The `deploy_mapper.yml` playbook pattern (which writes `systemd` units) does **not** apply to this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service per the SOP pre-flight checklist.

### Drift Status

The node reports **no drift**—defined state matches detected state. Both `defined` and `detected` roles are `diskless-alpine-node`, and status is `active` across all dimensions. The `seaweedfs-volume` future role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management (sleep, shutdown on button press). |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux (analogous to `apt` on Debian). |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates human-readable domain names (e.g., `pi.hole`) into IP addresses. |
| **Drift** | Divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. |
| **OpenRC** | A dependency-based init system used by Alpine Linux; lighter than `systemd`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **TTY** | Teletypewriter—a text-based terminal session; `!requiretty` allows sudo without one. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:39 PM EST.*
