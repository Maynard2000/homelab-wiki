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
| System & Shell | `bash`, `git`, `curl`, `sudo` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in sudoers files are honored. Both operations are validated with `visudo -cf` to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for administration |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will reconcile any drift without duplicating packages or misconfiguring sudoers.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

Because this node runs OpenRC, any new service must use an OpenRC init script (placed in `/etc/init.d/` and enabled with `rc-update add`) rather than a `systemd` unit file. This is a critical distinction from other cluster nodes like `maynard-Z170N-Gaming-5` or `agx-orin`, where services are managed via `systemd` unit files deployed to `/etc/systemd/system/`.

### Ports & Network

No services are currently registered in the node's profile with defined ports. The `dnsmasq` service (when activated) would typically bind to port **53** (DNS) and optionally **67** (DHCP). The `iptables` rules operate at the kernel netfilter level and do not require a dedicated port. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

This clean state indicates the node matches its declared configuration with no divergence between operator intent and observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (similar to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (like `example.com`) into IP addresses. |
| **Drift** | A mismatch between what is *declared* (intent) and what is *actually running* on a machine. Zero drift means the system matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init System** | The first process (PID 1) that starts on boot and manages other services. This node uses OpenRC; most others use systemd. |
| **Netfilter** | The Linux kernel framework for packet filtering, NAT, and other packet-processing functions. `iptables` is the user-space tool that configures it. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that define which users can run commands as root or other users, and under what conditions. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Syslog** | The system logging service that collects and stores log messages from the OS and applications. |
| **Wheel Group** | A Unix group (named `wheel`) whose members are granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:36 AM EST.*
