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
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `git`, `bash`, `curl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Unlike the systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure safe re-runs without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on resource requirements.
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service** artifacts and configure startup.

Because `appliance` uses OpenRC rather than `systemd`, service units must be written as OpenRC init scripts (placed in `/etc/init.d/`) and enabled with `rc-update add <service> default` rather than systemd unit files. The `ansible.builtin.service` module abstracts this difference, but any manual service creation must account for the OpenRC syntax.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and optionally **67/68** (DHCP). The `iptables` package provides packet filtering rules but does not bind a port itself. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift & Status

The node reports `drift: none`—its detected state matches its defined state exactly. Both `defined` and `detected` roles are `diskless-alpine-node`, confirming the node is operating as intended with no configuration divergence.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like sleep buttons and thermal alerts. |
| **APK** | Alpine Package Keeper. The package manager used by Alpine Linux, similar to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (like `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelabs. |
| **IPTABLES** | A user-space utility for configuring Linux kernel packet filtering rules (firewall, NAT, etc.). |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd` for managing services at boot. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task consistently. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage. |
| **SSH** | Secure Shell. A protocol for encrypted remote terminal access to a machine. |
| **Syslog** | The system logging facility on Linux. Collects log messages from the kernel and applications. |
| **TLA** | Three-Letter Acronym. An abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:46 PM EST.*
