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
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory, then writes a dedicated drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is also set to allow sudo from non-interactive sessions (e.g., Ansible or scripted SSH).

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

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** at `/opt/<service>`.
3. **Deploy service files** and configure startup.

However, because `appliance` runs OpenRC rather than `systemd`, any new service deployed here will require an OpenRC init script (placed in `/etc/init.d/`) and must be enabled with `rc-update add <service> default` rather than a `systemctl enable` call. The standard `deploy_mapper.yml` playbook pattern (which writes `systemd` unit files) does **not** apply to this node.

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, once activated, would typically bind to **port 53** (DNS) and **port 67/68** (DHCP). The `iptables` rules operate at the kernel level and do not require dedicated ports. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Drift | none |

No configuration drift has been detected. The node is in a clean, converged state matching its defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **IPTABLES** | A user-space utility for configuring Linux kernel packet filtering rules (firewall, NAT, etc.). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for performing a task. |
| **SSH / SSHD** | Secure Shell / SSH Daemon. The protocol and server software for encrypted remote terminal access. |
| **Systemd** | The default init system and service manager on most modern Linux distributions (Debian, Fedora, Ubuntu). |
| **TLA** | Three-Letter Acronym. A shorthand abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:36 PM EST.*
