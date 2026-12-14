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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Storage / FS | `dosfstools`, `e2fsprogs` |
| Dev / Python | `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `curl` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-adjacent tasks).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and enable via OpenRC.

Since the node uses OpenRC, service units are placed in `/etc/init.d/` rather than `/etc/systemd/system/`. The `ansible.builtin.service` module handles enable/start operations regardless of init system, but unit file authoring differs from the `systemd`-based nodes.

### Port & Network Notes

No services are currently registered in the node profile with defined ports. The `dnsmasq` service (DNS/DHCP) would typically bind to ports **53** (DNS) and **67/68** (DHCP) when activated. The `iptables` rules operate at the kernel level and do not require a dedicated port.

### Drift & State

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No loaded models are present, consistent with its role as a lightweight infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | In this homelab's state model, drift means the detected (actual) state of a node differs from its defined (intended) state. `drift: none` means the node matches its configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future planned role as a `seaweedfs-volume` node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for secure remote login and command execution over an encrypted channel. |
| **Syslog** | The system logging facility on Unix/Linux systems. Records messages from the kernel and other programs. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:14 AM EST.*
