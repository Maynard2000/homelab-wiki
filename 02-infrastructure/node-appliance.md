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
| Runtime & Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Security | `openssl`, `sudo` |
| Shell & Utils | `bash`, `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user for passwordless sudo access, which is essential for automated Ansible operations and remote administration. It ensures two things:

1. **`/etc/sudoers` includes `/etc/sudoers.d`** — the `#includedir` directive is enforced via `lineinfile` with `visudo` validation.
2. **`/etc/sudoers.d/wheel`** is created with `0440` permissions, granting both `maynard` and the `wheel` group full `NOPASSWD` sudo access, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. Three core services are enabled and started:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or declarative file content, making it safe to re-run without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure workloads.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — for OpenRC, this means placing init scripts in `/etc/init.d/` and enabling via `rc-update add <service> default`.
4. **Verify port availability** — confirm no conflicts before binding.

> **Note:** The `deploy_mapper.yml` playbook in the repo uses `systemd` unit files and `ansible.builtin.systemd` module. This pattern does **not** apply to `appliance`—OpenRC equivalents must be authored manually or via a dedicated Alpine-compatible playbook.

### Inventory & Drift

The node's inventory entry confirms:

- **Registered:** `true`
- **Drift:** `none` — defined state matches detected state
- **Loaded models:** none (expected for an infrastructure node)

The endpoint address, SSH port, and FQDN are resolved from the central `inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for managing power events (sleep, shutdown buttons) at the OS level. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server, ideal for small networks and homelabs. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Syslog** | The system logging facility on Linux; collects and stores log messages from services and the kernel. |
| **Visudo** | A tool that validates `/etc/sudoers` syntax before applying changes, preventing lockouts from bad rules. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:12 AM EST.*
