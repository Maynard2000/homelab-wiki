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

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` to allow sudo from non-interactive sessions (e.g., Ansible, scripts)

All sudoers files are validated with `visudo -cf` before being committed, preventing syntax errors from locking out access.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook performs three core tasks:

1. **Package installation** — Uses `community.general.apk` to install all baseline packages with cache refresh.
2. **Sudoers configuration** — Ensures the include directive exists and writes the passwordless-sudo drop-in file.
3. **OpenRC service enablement** — Enables and starts essential services via the `ansible.builtin.service` module.

### OpenRC Services

Unlike systemd-based nodes in the cluster, `appliance` manages services through OpenRC. The following services are enabled and started by the playbook:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

No additional services are registered. The node's service list (`defined`, `detected`, `future`) is currently empty in the inventory, confirming it runs only baseline infrastructure.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for lightweight services. When deploying a new service here, the standard procedure applies: select the node, prepare a directory (e.g., `/opt/<service>`), deploy the service, and configure its init mechanism. On this node, that means creating an **OpenRC init script** rather than a systemd unit file — a critical distinction from other cluster nodes.

### Ports

No service ports are currently registered or detected on this node. Any future deployment (e.g., `dnsmasq` on port 53, or SeaweedFS volume server) would need to verify port availability per the SOP's pre-flight checklist.

### Drift Status

The node reports **zero drift** — its defined state, detected state, and future state all align as `active`. No loaded models are present, consistent with its non-AI role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for managing power events (sleep, shutdown buttons, thermal alerts). The `acpid` daemon listens for these events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. `dnsmasq` can act as a lightweight DNS forwarder. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what's actually running). Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Essential for automated management via Ansible. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros. It manages services via scripts in `/etc/init.d/`, unlike systemd's unit files. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The planned `seaweedfs-volume` role would turn this node into a storage server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The cluster's Service Bringup SOP defines how to deploy new services consistently. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that controls which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` modularize this. |
| **Syslog** | The system logging facility. On Alpine with OpenRC, the `syslog` service collects and stores system messages for troubleshooting. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **VRAM** | Video RAM — memory on a GPU. Not applicable to this node, which has no GPU. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:59 PM EST.*
