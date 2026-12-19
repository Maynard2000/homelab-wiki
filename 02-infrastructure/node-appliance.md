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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git`, `sudo` |
| SSH Client | `openssh-client` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

**Key deployment steps:**

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` ensures the include directive exists; `copy` writes the wheel sudoers file with `0440` permissions and validates via `visudo -cf`.
3. **Service activation** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. When deploying additional services to this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and configure the service. However, because this node runs OpenRC, any new service units must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical distinction—playbooks targeting other nodes that deploy `systemd` units (e.g., `deploy_mapper.yml`) will **not** work on `appliance` without adaptation.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed but not yet enabled or configured via the playbook, meaning DNS/DHCP functionality is available but not actively serving. Similarly, `iptables` rules are not managed by the current playbook and would need to be configured manually or via a dedicated playbook.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all aligned. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended. No loaded models are present, consistent with its infrastructure-only role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power states, sleep, and hardware events. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | In this homelab's context, the difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its configuration. |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages services via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Systemd** | The default init system and service manager on most modern Linux distributions (Debian, Ubuntu, Fedora, etc.). Uses unit files instead of init scripts. |
| **Visudo** | A tool that validates and edits the `/etc/sudoers` file, preventing syntax errors that could lock out administrative access. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:29 AM EST.*
