# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine serving as a minimal-utility node in the homelab cluster. Its defined role is **diskless-alpine-node**, meaning it runs a stripped-down operating system with a small footprint, relying on network access and remote management rather than local storage or heavy workloads.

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
| Shell & tools | `bash`, `curl`, `git` |
| Networking | `dnsmasq`, `iptables` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `openssh`, `openssh-client` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Privileges | `sudo` |

### User & Sudo Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` default for `maynard` (allows sudo in non-interactive sessions)

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

No additional services are currently registered or running.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook performs three tasks:

1. **Package installation** — Uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers configuration** — Ensures the include directory exists and writes the passwordless sudo drop-in file.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When deploying a service here, note that:

- **Init system is OpenRC**, not systemd. Service units must use OpenRC init scripts or runit-compatible wrappers, not `.service` unit files.
- **No GPU or accelerator** is available — services must be CPU-only.
- **Diskless architecture** means persistent state should be written to network mounts or tmpfs, not local disk.

### Ports & Network

No ports are currently registered for this node. Future services (e.g., SeaweedFS volume server) will require port allocation and availability verification per the SOP pre-flight checklist.

### Drift Status

The node reports **no drift** — its defined state matches its detected state. All roles, services, and status fields are consistent between operator intent and machine-observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **GPU** | Graphics Processing Unit — specialized processor for parallel computation and graphics |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files |
| **IP** | Internet Protocol — the networking standard governing address assignment and routing |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | The dependency-based init system used by Alpine Linux and other lightweight distros (replaces systemd) |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for routine operations |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges |
| **Syslog** | System logging facility — collects and stores system and application log messages |
| **Tmpfs** | Temporary filesystem — a RAM-backed filesystem whose contents are lost on reboot |
| **VRAM** | Video RAM — memory dedicated to a GPU's graphical and compute workloads |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:39 PM EST.*
