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

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo (with `!requiretty` for non-interactive sessions)
- The `wheel` group full NOPASSWD sudo

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are managed via `ansible.builtin.service` with `enabled: true` and `state: started`, which maps to OpenRC's `rc-service` and `rc-update` under the hood.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent — safe to re-run at any time.

**Key tasks in order:**

1. **Package install** — `community.general.apk` module installs all baseline packages with cache refresh.
2. **Sudoers directory** — `lineinfile` ensures `#includedir /etc/sudoers.d` exists in `/etc/sudoers`.
3. **Sudoers drop-in** — `copy` writes `/etc/sudoers.d/wheel` with passwordless rules, validated via `visudo`.
4. **Service enablement** — `service` module loops over `sshd`, `acpid`, `syslog` to enable and start each.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units — this is the critical difference from other nodes).

### Ports & Network

No services are currently registered or bound to ports on this node. The `services.defined` and `services.detected` arrays are both empty. When a future service is deployed (e.g., `dnsmasq` on port 53, or SeaweedFS on its default ports), port availability should be verified per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all `active` and consistent. No loaded models are present, which is expected for a non-GPU utility node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal installs. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `yum`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means they match. |
| **Init system** | The first process started at boot that manages all other services. Alpine uses OpenRC; most other homelab nodes use systemd. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros, as an alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser. |
| **VRAM** | Video RAM — memory on a GPU, relevant for AI/ML workloads but not applicable to this node. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:53 AM EST.*
