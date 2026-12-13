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

### User & Sudo Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo (with `!requiretty` for non-interactive sessions)
- The `wheel` group full NOPASSWD sudo

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` for root privileges. The playbook performs three tasks in sequence:

1. **Package installation** — uses `community.general.apk` module to install all baseline packages with cache update.
2. **Sudoers hardening** — ensures the include directive exists and writes the passwordless sudo drop-in file.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory at `${INVENTORY.appliance.*}`. It is registered in `inventory.json` and referenced in `profile_infra.yaml` under the `nodes` section.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for lightweight services. When deploying a new service here, follow the standard procedure: select the node, prepare a directory under `/opt/<service>`, and deploy. Note that on this node, service units will use **OpenRC init scripts** rather than systemd unit files — a critical distinction from other cluster nodes.

### Ports

No services are currently registered or bound to ports on this node. The defined and detected service lists are both empty. Future services (e.g., SeaweedFS volume server) will require port allocation and availability verification per the SOP.

### Drift Status

The node reports **no drift** — its defined, detected, and future states are all `active`. No models are loaded. The node is in a clean, baseline state with no configuration divergence between intent and reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (power button, lid close, etc.). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal/embedded deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent required on target nodes. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name specifying a host's exact location (e.g., `appliance.homelab.local`). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to systemd. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage with S3-compatible APIs. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine activities. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote login and command execution over an unsecured network. |
| **Syslog** | A system logging standard and daemon (`syslogd`) that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU, used for graphics and AI model inference. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:30 AM EST.*
