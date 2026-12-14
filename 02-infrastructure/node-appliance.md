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
| Shell & Tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is also set to allow sudo from non-interactive sessions (e.g., Ansible tasks).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

No additional services (such as `dnsmasq` or `iptables`) are currently enabled in the playbook. They are installed but require manual or future playbook updates to activate.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses `state: present` or `state: started` semantics, making it safe to re-run without side effects.

### Service Bringup

Per the cluster's **Service Bringup SOP**, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a critical distinction—playbooks targeting other nodes that deploy `systemd` unit files to `/etc/systemd/system/` will not work on this node.

### Ports & Network

No ports are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated, it will bind to the standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service, per the SOP's pre-flight checklist.

### Drift & Status

The node reports **zero drift**: its defined, detected, and future states are all `active`. No models are loaded (`loaded_models: []`), consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on power button press, etc.). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell (protocol) / SSH Daemon (server software). Provides encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Uses unit files (`.service`) for service definitions. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. On this node, all `wheel` members have passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 10:07 AM EST.*
