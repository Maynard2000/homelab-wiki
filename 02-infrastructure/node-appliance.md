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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Filesystem & disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Core utilities | `bash`, `curl`, `git`, `sudo` |
| SSH client | `openssh-client` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—running it repeatedly will converge the node to the defined state without duplication.

### Service Bringup SOP

Per the homelab Service Bringup Standard Operating Procedure, `appliance` is a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, network role).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service artifacts** and configure the service.

Because `appliance` runs OpenRC, any new service deployed here must use an OpenRC init script rather than a `systemd` unit file. This is a critical distinction from other cluster nodes like `maynard-Z170N-Gaming-5` or `agx-orin`, where `systemd` unit files are standard.

### Drift & State Management

The node's status in the profile shows `defined: active`, `detected: active`, and `drift: none`, meaning the live machine matches the operator-authored intent exactly. The `future` state is also `active`, indicating no pending changes are planned beyond the `seaweedfs-volume` role addition.

### Ports & Network

No services are currently registered with specific ports in the node profile. The `dnsmasq` package is installed and ready to bind to standard DNS ports (53/UDP/TCP) and DHCP port (67/UDP) when configured. The `iptables` package provides packet filtering capabilities at the kernel level.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events like sleep, shutdown, and thermal alerts. The `acpid` daemon listens for these hardware events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between the operator-defined desired state and the machine's actual detected state. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions. It manages system services and boot processes, serving the same role as `systemd` on most other Linux distros. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab's Service Bringup SOP defines the steps for deploying new services across any node. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` node for cluster storage. |
| **Syslog** | The system logging facility on Linux. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **Systemd** | The dominant init system on modern Linux distributions. It manages services, mounts, timers, and more. The `appliance` node does *not* use systemd — it uses OpenRC instead. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:01 PM EST.*
