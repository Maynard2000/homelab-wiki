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

The playbook configures the `maynard` user with passwordless sudo access via `/etc/sudoers.d/wheel`. The sudoers drop-in grants full NOPASSWD sudo to both the `maynard` user and the `wheel` group, with `!requiretty` to allow non-interactive automation. The main `/etc/sudoers` file is patched to include the `/etc/sudoers.d` drop-in directory.

### OpenRC Services

The following core OpenRC services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs three primary tasks:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure all baseline packages are present.
2. **Sudoers configuration** — Ensures `/etc/sudoers` includes the drop-in directory and writes the `wheel` sudoers file with validation via `visudo -cf`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via `ansible.builtin.service`.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure startup.

**Important:** Because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `ansible.builtin.systemd` module used on other nodes will not work here—use `ansible.builtin.service` or `community.general.openrc` instead.

### Port & Service Status

No services are currently registered in the node's profile (`services.defined: []`). The installed `dnsmasq` and `iptables` packages are available but not formally declared as managed services in the inventory. If these are activated, they should be registered in the profile to maintain drift detection accuracy.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned (`defined: active`, `detected: active`, `drift: none`). The detected role matches the defined role (`diskless-alpine-node`), confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks and homelabs. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions. Uses unit files for service definitions. |
| **TLP** | *(not applicable here, but common in homelabs)* — not used on this node. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:11 AM EST.*
