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

### User & Privilege Setup

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo (with `!requiretty` for non-interactive sessions)
- The `wheel` group full NOPASSWD sudo

This mirrors the cluster-wide convention for operator access.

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

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true`. The playbook performs three tasks:

1. **Package installation** — uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers configuration** — ensures the include directory exists and writes the passwordless sudo drop-in file, validated with `visudo -cf`.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog`, enabling and starting each via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service here, note that:

- **Init system is OpenRC**, not systemd. Service units must use OpenRC init scripts or runit-compatible wrappers, not `.service` unit files.
- **No GPU or accelerator** is available — services must be CPU-only.
- **No registered services** currently occupy any ports, so port conflicts are unlikely.

### Ports

No services are currently defined or detected on this node. The port table is empty:

| Service | Port | Unit | State |
|---|---|---|---|
| *(none)* | — | — | — |

### Drift Status

The node reports **no drift** — defined, detected, and future states are all aligned at `active`. No loaded models are present.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `yum`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. `dnsmasq` provides lightweight DNS/DHCP. |
| **Drift** | In this homelab's state model, drift measures the difference between *defined* (intended) and *detected* (actual) state. "No drift" means the node matches its declared configuration. |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation, often used for AI/ML inference. This node has none. |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. Alpine uses OpenRC; most other cluster nodes use systemd. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process. The Service Bringup SOP governs how new services are deployed. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Syslog** | The system logging facility. The `syslog` service collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally reserved for administrative users. Membership typically grants sudo or root-level access. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:19 PM EST.*
