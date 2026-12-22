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
| Networking & Security | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & Tooling | `bash`, `curl`, `git`, `sudo` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| Python Runtime | `python3`, `py3-pip`, `py3-virtualenv` |

The Python toolchain (`python3`, `py3-pip`, `py3-virtualenv`) is present to support Ansible's own bootstrapping requirements on the target node, as well as any future Python-based services that may be deployed here.

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with full passwordless sudo access. This is enforced through two mechanisms:

1. **Sudoers include directive**: Ensures `/etc/sudoers.d` is included in the main `/etc/sudoers` file, validated with `visudo -cf`.
2. **Wheel group policy**: A dedicated file at `/etc/sudoers.d/wheel` grants both the `maynard` user and the `wheel` group unrestricted `NOPASSWD: ALL` sudo privileges, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability and basic system health monitoring.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

**Important distinction**: Because `appliance` runs OpenRC, any new service deployed here will require an OpenRC init script (placed in `/etc/init.d/` and managed via `rc-service` / `rc-update`) rather than a `systemd` unit file. The standard `deploy_mapper.yml` playbook pattern—which writes a `.service` unit to `/etc/systemd/system/`—does **not** apply to this node. Service authors must adapt their deployment templates accordingly.

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. The `dnsmasq` service, while installed, is not yet enabled or configured in the playbook. When brought online, it will typically bind to:

- **Port 53** (UDP/TCP) for [DNS](/glossary#dns) resolution
- **Port 67/68** (UDP) for [DHCP](/glossary#dhcp)

These should be verified as available before enabling, per the [SOP](/glossary#sop)'s port availability check.

### Drift Monitoring

The node's status is tracked in the profile with `defined`, `detected`, and `future` states all set to `active`, with `drift: none`. This confirms the node's actual state matches its declared intent. Any future service additions should be registered in the `services.defined` section of the node YAML to maintain drift detection coverage.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server, ideal for small networks and homelabs. |
| **Drift** | A state where a node's actual configuration diverges from its declared intent in the profile. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote terminal access; `sshd` is the server daemon. |
| **Systemd** | The default init system and service manager on most modern Linux distributions (used by other homelab nodes). |
| **Sudoers** | The configuration file(s) that define which users may run commands as superuser (root). |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:13 PM EST.*
