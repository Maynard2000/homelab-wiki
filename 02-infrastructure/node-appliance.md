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
| Dev & Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members receive `NOPASSWD: ALL` sudo access.
- `requiretty` is disabled for `maynard` to allow non-interactive automation.

All sudoers changes are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will converge the node to the defined state without duplication.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new services. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-facing tasks are ideal here).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).
4. **Enable and start** via `rc-service` or the Ansible `service` module.

### Port & Service Registration

No services are currently registered in the node's profile (`services.defined: []`). When new services are added, they should be registered in the node YAML under `services.defined` with name, port, unit, and state fields—consistent with how other nodes like `agx-orin` and `maynard-Z170N-Gaming-5` track their services.

### Drift Monitoring

The node's status is tracked across three dimensions: `defined` (operator intent), `detected` (machine-observed reality), and `future` (planned work). Currently all three report `active` with `drift: none`, meaning the node is fully converged with its declared configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on target nodes. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `homelab.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use where a full BIND or ISC DHCP setup would be overkill. |
| **Drift** | The difference between the operator's declared intent (`defined`) and what the machine is actually running (`detected`). Zero drift means perfect convergence. |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files (like Ansible playbooks) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used for firewalling, NAT, and port forwarding. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. Used here to enable automated Ansible tasks. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure. A documented, step-by-step process for performing routine operations consistently. |
| **SSH / SSHD** | Secure Shell (protocol) / Secure Shell Daemon (server). Provides encrypted remote terminal access to the node. |
| **Syslog** | The system logging facility on Unix-like systems. `syslog` (or `syslog-ng`, `rsyslog`) collects and stores log messages from the OS and applications. |
| **Visudo** | A tool that validates and edits the `/etc/sudoers` file. The `-cf` flag checks syntax without applying changes, preventing lockouts from bad rules. |
| **Wheel Group** | A traditional Unix group (`wheel`) whose members are granted administrative/sudo privileges. Used here alongside the `maynard` user for root access. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:47 AM EST.*
