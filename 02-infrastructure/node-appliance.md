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

| Function | Packages |
|---|---|
| Networking & firewall | `dnsmasq`, `iptables` |
| Shell & utilities | `bash`, `curl`, `git`, `sudo` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Security & crypto | `openssl`, `openssh`, `openssh-client` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of the `wheel` group inherit the same privilege.
- `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible over SSH).

All sudoers changes are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` and runs with `become: true` (root escalation). The playbook is idempotent—every task uses `state: present` or `state: started`—so it is safe to re-run against the node at any time without causing disruption.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because `appliance` runs OpenRC, any new service deployed here will require an OpenRC init script placed in `/etc/init.d/` and registered with `rc-update add <service> default`, rather than a `systemd` unit file. This is a critical distinction from the other cluster nodes.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are activated as persistent services, they should be registered in the node YAML under `services.defined` with their port, unit name, and state to maintain accurate drift detection.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

- **Defined**: Operator-authored intent (active).
- **Detected**: Machine-observed reality (active).
- **Future**: Planned state (active).

Drift is reported as `none`, meaning the node's actual state matches its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on `musl libc` and `BusyBox`. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on the target node. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use where a full BIND or ISC DHCP setup would be overkill. |
| **Drift** | A mismatch between the operator's defined intent and the actual observed state of a node. Zero drift means the node matches its declared configuration. |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files (like Ansible playbooks) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). Controls incoming, outgoing, and forwarded network traffic. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without being prompted for a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions. An alternative to `systemd`, managed via `rc-service` and `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure. A documented, step-by-step process for performing a routine operation consistently. |
| **SSH** | Secure Shell. A cryptographic protocol for secure remote terminal access to a machine. |
| **Syslog** | The system logging facility on Unix/Linux. Provides a standard for message logging that daemons and the kernel write to. |
| **Visudo** | A tool that validates `/etc/sudoers` syntax before committing changes, preventing misconfigurations that could lock out administrative access. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:56 PM EST.*
