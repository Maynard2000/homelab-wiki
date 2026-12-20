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
| **Networking** | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| **Disk & FS** | `dosfstools`, `e2fsprogs` |
| **Language & Tooling** | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `bash` |
| **Security** | `openssl`, `sudo` |
| **Utilities** | `curl` |

### User & Privilege Configuration

The playbook configures a dedicated user account and privilege model:

- **User:** `maynard` is the primary operator account.
- **Sudoers:** The playbook ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then drops a file at `/etc/sudoers.d/wheel` granting passwordless sudo to both `maynard` and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).
- **Validation:** All sudoers changes are validated with `visudo -cf %s` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the foundational services required for remote operability. Additional services like `dnsmasq` and `iptables` are installed but not yet enabled via the playbook—they are available for on-demand configuration when the node's DNS/DHCP or firewall roles are activated.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent—every task uses `state: present` or `state: started`, making it safe to re-run without side effects.

### Service Bringup

Per the homelab's **Service Bringup SOP**, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low resource, network-focused).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure via OpenRC (not systemd).

Because this node uses OpenRC, any new service deployed here will require an OpenRC init script (placed in `/etc/init.d/`) and activation via `rc-update add <service> default` rather than a `.service` unit file. This is a critical distinction from the `systemd`-based nodes in the cluster.

### Drift & Status

The node's status in the profile is clean:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

No configuration drift has been detected, meaning the live state of the node matches the Ansible-defined intent. The `loaded_models` list is empty, consistent with the node's role as a lightweight infrastructure appliance rather than an inference or compute workload host.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which would add distributed object storage capability to the cluster. This role is tracked in the profile under `roles.future` but is not yet implemented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power, sleep states, and hardware events. `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | In this homelab's context, the difference between the *defined* (intended) state and the *detected* (actual) state of a node. "No drift" means the node matches its configuration intent. |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files (e.g., Ansible playbooks) rather than manual processes. |
| **Init System** | The first process started at boot that manages all other processes. This node uses **OpenRC**; most other cluster nodes use **systemd**. |
| **IPTables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **SOP** | Standard Operating Procedure. A documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser (root). |
| **SSH / SSHD** | Secure Shell (protocol) / Secure Shell Daemon (server). Provides encrypted remote terminal access to a machine. |
| **Syslog** | The system logging facility on Linux.

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:51 PM EST.*
