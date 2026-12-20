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

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is also set, allowing sudo from non-interactive sessions (e.g., Ansible tasks).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These three services form the operational baseline. Any additional services (such as `dnsmasq` or custom firewall rules) would need to be enabled and started via OpenRC separately, either through additional Ansible tasks or manual configuration.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo for `maynard` and `wheel` group.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, any new service on this node must use **OpenRC init scripts** rather than `systemd` unit files, which is a critical difference from other cluster nodes.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, when activated, would typically bind to **port 53** (DNS) and **port 67/68** (DHCP). The `iptables` configuration operates at the kernel netfilter level and does not expose application-level ports.

### Drift & Status

The node reports **zero drift**: defined, detected, and future states all align as `active`. No models are loaded. The node is stable and ready for service expansion, particularly the planned `seaweedfs-volume` role for distributed storage workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power settings and respond to hardware events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Known for its small size and minimal attack surface. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks and homelabs. |
| **Drift** | The difference between the desired (defined) configuration and the actual (detected) state of a node. Zero drift means the system matches its intended configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel firewall rules (netfilter packet filtering). |
| **NOPASSWD** | A sudoers directive that allows a user to run sudo commands without being prompted for a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed to handle large amounts of small files, often used for object storage in homelab clusters. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as other users (typically root). |
| **TLA** | Three-Letter Acronym — a term formed from the initial letters of a phrase (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:00 PM EST.*
