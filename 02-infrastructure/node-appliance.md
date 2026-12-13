# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine serving as a minimal-utility box in the homelab cluster. Its defined role is **diskless-alpine-node**, meaning it runs a stripped-down operating system with a small footprint, relying on network access and remote management rather than local storage or heavy workloads.

This node is architecturally distinct from the cluster's AI/ML workers (`agx-orin`, `maynard-Z170N-Gaming-5`) and general-purpose hosts. It carries no GPU, runs no inference models, and hosts no registered services at present. Instead, it functions as a lean, always-available utility box — suitable for lightweight tasks like DNS/DHCP (via `dnsmasq`), firewall rules (via `iptables`), or future distributed storage roles.

A **future role** of `seaweedfs-volume` is planned, which would repurpose the node as a distributed storage volume server using SeaweedFS. This has not yet been deployed.

The node uses **OpenRC** as its init system (consistent with Alpine Linux), not systemd. This is a key architectural difference from most other nodes in the cluster and affects how services are managed.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Role (defined) | diskless-alpine-node |
| Role (future) | seaweedfs-volume |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook installs the following baseline packages via `apk`:

| Category | Packages |
|---|---|
| Shell & tools | `bash`, `curl`, `git`, `sudo` |
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Disk & FS | `dosfstools`, `e2fsprogs`, `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privileges

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` — full NOPASSWD sudo
- `%wheel` group — full NOPASSWD sudo
- `!requiretty` — allows sudo without a TTY (useful for scripted/remote operations)

### OpenRC Services

Three essential OpenRC services are enabled and started by the playbook:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook performs three categories of tasks:

1. **Package installation** — uses `community.general.apk` module with `update_cache: true` to ensure the Alpine package index is fresh before installing.
2. **Sudoers configuration** — uses `lineinfile` and `copy` modules with `visudo -cf` validation to safely modify sudo rules.
3. **Service enablement** — uses `ansible.builtin.service` module in a loop to enable and start `sshd`, `acpid`, and `syslog`.

### Init System Note

Because `appliance` runs Alpine Linux with OpenRC, service management differs from systemd-based nodes. Use `rc-service <name> start/stop` and `rc-update add <name> default` instead of `systemctl`. The Ansible `service` module abstracts this difference, but manual intervention requires OpenRC commands.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for lightweight services. When deploying a new service here, follow the standard procedure: select the node, prepare a directory (e.g., `/opt/<service>`), and deploy. Note that any systemd unit files from other playbooks (e.g., `deploy_mapper.yml`) will **not** apply to this node — OpenRC init scripts or runit services are required instead.

### Current State

The node reports **no drift** between defined and detected state. No services are currently registered in `profile_infra.yaml`, making it a clean slate for future workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH |
| **apk** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Drift** | The difference between defined (intended) state and detected (actual) state on a node |
| **GPU** | Graphics Processing Unit — specialized processor for parallel computation and graphics |
| **Init system** | The first process started at boot that manages other services (e.g., systemd, OpenRC) |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without a password |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for routine operations |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine |
| **sudo** | Superuser Do — allows permitted users to execute commands with elevated privileges |
| **TTY** | Teletypewriter — a text-based terminal interface; `!requiretty` disables the TTY requirement for sudo |
| **VRAM** | Video RAM — memory dedicated to a GPU's graphics/compute workloads |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:18 AM EST.*
