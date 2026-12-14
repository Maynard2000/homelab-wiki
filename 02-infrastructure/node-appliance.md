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
| System / Shell | `bash`, `sudo`, `curl`, `git` |
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Crypto / TLS | `openssl` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is set so that automated Ansible tasks can execute sudo commands without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

No additional services (e.g., `dnsmasq`, `iptables`) are enabled by default in the current playbook—they are installed but not yet activated.

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installs use `state: present`, sudoers rules use `copy` with validation via `visudo -cf`, and services use `enabled: true` / `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused tasks).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure via OpenRC (not systemd unit files).

### Key Differences from Cluster Norms

| Aspect | `appliance` | Other Nodes |
|---|---|---|
| Init system | OpenRC | systemd |
| Package manager | `apk` | `apt` / `dnf` |
| Service unit files | OpenRC scripts | `.service` units |
| Ansible service module | `ansible.builtin.service` | `ansible.builtin.systemd` |

When deploying services to `appliance`, do **not** use `ansible.builtin.systemd` or write `.service` unit files. Instead, create OpenRC init scripts in `/etc/init.d/` and enable them with `rc-update add`.

### Drift Status

The node's profile shows `drift: none`—the defined state matches the detected state. Both defined and detected roles are `diskless-alpine-node`, and no services are registered in either state. The future role of `seaweedfs-volume` is planned but excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint and minimal attack surface. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `example.com`) to IP addresses. `dnsmasq` provides lightweight DNS and DHCP. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the system matches its configuration. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init System** | The first process (PID 1) that starts on boot and manages other services. Common examples: `systemd`, OpenRC, SysVinit. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages services via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for performing routine operations. |
| **SSH** | Secure Shell—a cryptographic protocol for secure remote terminal access to a machine. |
| **TTY** | Teletypewriter—a text-based terminal session. `!requiretty` in sudoers allows sudo without an interactive terminal. |
| **Wheel Group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:39 PM EST.*
