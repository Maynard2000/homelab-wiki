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
| Shell & tools | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |

The inclusion of `python3`, `py3-pip`, and `py3-virtualenv` indicates the node is prepared to run Python-based tooling or Ansible tasks that require a local runtime, even though no such services are currently registered.

### Sudoers Configuration

The playbook enforces two critical sudoers settings:

1. **`/etc/sudoers`** is patched to include the line `#includedir /etc/sudoers.d`, ensuring drop-in sudoers fragments are respected.
2. **`/etc/sudoers.d/wheel`** is created with the following rules:
   - User `maynard` is granted passwordless sudo (`NOPASSWD: ALL`).
   - The `wheel` group is also granted passwordless sudo.
   - `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

Both files are validated with `visudo -cf` before being committed, preventing syntax errors from locking out access.

---

## Deployment & Wiring

### OpenRC Services

Because the `appliance` node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC-compatible service names. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These services are set to `enabled: true` (start on boot) and `state: started` (running immediately).

### Ports

The following ports are relevant to the node's operation:

| Port | Service | Notes |
|---|---|---|
| 22 | `sshd` | Remote management |
| 53 | `dnsmasq` | DNS/DHCP (when active) |

Note that `iptables` does not listen on a port; it operates at the kernel netfilter level to filter traffic. Port 22 rules within iptables govern SSH access but are not a "service port" in the traditional sense.

### Ansible Playbook

The deployment is driven by `appliance.yml`, which targets the `appliance` host with `become: true` (root privileges). The playbook executes in sequence:

1. Install baseline packages via `apk`.
2. Patch `/etc/sudoers` to include the drop-in directory.
3. Deploy the `wheel` sudoers fragment for `maynard`.
4. Enable and start OpenRC services (`sshd`, `acpid`, `syslog`).

The playbook is idempotent—re-running it will not duplicate packages or overwrite existing configurations, thanks to the `state: present` and `lineinfile`/`copy` module semantics.

### Service Bringup Context

Per the homelab's Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. When bringing up a new service on this node, the operator should verify port availability, prepare a service directory (e.g., `/opt/<service>`), and account for the OpenRC init system rather than assuming `systemd` unit files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on power button press). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A lightweight, security-oriented Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Often used in small networks or homelabs. |
| **Drift** | A state-management concept: the difference between the *defined* (intended) configuration and the *detected* (actual) state of a node. "No drift" means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Iptables** | A user-space program to configure the Linux kernel's packet filtering rules (netfilter). Used for firewalls, NAT, and port forwarding. |
| **Netfilter** | The kernel-level framework for packet filtering, NAT, and other packet processing in Linux. `iptables` is the user-space tool that configures it. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, it manages system services and boot processes. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. Planned as a future role for this node. |
| **Sudoers** | The configuration file (or directory of files) that defines which users can run which commands as superuser. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, bringing up a new service. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. Not used on this node. |
| **Visudo** | A tool for validating sudoers

---
*Curated by Raphael from Git + RAG on 2026-12-13 10:58 PM EST.*
