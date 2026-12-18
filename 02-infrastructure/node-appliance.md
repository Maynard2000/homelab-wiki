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
| Networking & Security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Filesystem & Disk | `dosfstools`, `e2fsprogs` |
| System Utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a `/etc/sudoers.d/wheel` file granting both `maynard` and the `wheel` group full NOPASSWD sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because `appliance` runs OpenRC rather than `systemd`, service management uses the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote management, power management, and log visibility on a headless appliance.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—package installation uses `state: present`, and sudoers configuration uses `lineinfile` and `copy` with validation via `visudo -cf`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service** artifacts and configure startup.

Since `appliance` uses OpenRC, any new service must be registered as an OpenRC init script in `/etc/init.d/` and enabled with `rc-update add <service> default` rather than a `systemd` unit file. This is a critical distinction from other cluster nodes where `systemd` unit files are deployed to `/etc/systemd/system/`.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services in the profile. When activated, `dnsmasq` would typically bind to port 53 (DNS) and optionally port 67/68 (DHCP).

### Drift & Status

The node reports **zero drift**—defined state matches detected state. Both `defined` and `detected` roles show `diskless-alpine-node`, and status is `active` across all dimensions. The `future` role of `seaweedfs-volume` is excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `example.com`) to IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks and homelabs. |
| **Drift** | The difference between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init System** | The first process started at boot that manages all other processes. `systemd` is common on most Linux distros; `OpenRC` is used by Alpine. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of data with many small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure. A documented set of step-by-step instructions for routine operations. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:23 PM EST.*
