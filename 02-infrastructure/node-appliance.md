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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power buttons, etc.) |
| `syslog` | System logging |

These are the foundational services required for remote management and basic system operation. No application-level services (such as `dnsmasq` or `iptables` rules) are currently enabled via the playbook—they are installed and available but not yet configured to start at boot.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installation uses `state: present`, sudoers configuration uses `lineinfile` and `copy` with validation via `visudo -cf`, and service management uses `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on resource requirements (suitable for lightweight, always-on services).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure startup.

Because the node runs OpenRC, any new service must be registered as an OpenRC init script in `/etc/init.d/` and enabled with `rc-update add <service> default`. The `ansible.builtin.service` module handles this transparently, but the unit file format differs from `systemd`—no `[Unit]`, `[Service]`, or `[Install]` stanzas apply.

### Ports & Network

No service ports are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated, it will bind to port **53** (DNS) and potentially **67/68** (DHCP). These should be verified as available before enabling the service, per the SOP's pre-flight checklist.

### Drift Status

The node reports `drift: none`—its detected state matches its defined state exactly. Both `defined` and `detected` roles are `diskless-alpine-node`, and no unexpected services or configuration changes have been observed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **Ansible** | An automation tool that configures and manages systems using YAML-based playbooks over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between a node's defined (intended) configuration and its detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name of a host, including its domain suffix. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing a task. |
| **sudoers** | The configuration file(s) that define which users may run commands as other users (typically root). |
| **systemd** | The dominant init system on most modern Linux distributions; uses unit files for service management. |
| **TTL** | Time To Live. In DNS, the duration a cached record remains valid before re-querying. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:58 PM EST.*
