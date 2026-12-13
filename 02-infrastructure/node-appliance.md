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

### Sudoers Configuration

The playbook enforces two critical sudo settings:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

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

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true`. The playbook performs three tasks in sequence:

1. **Package installation** — uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers hardening** — ensures `#includedir` is active and writes the `wheel` sudoers drop-in.
3. **Service enablement** — loops over `sshd`, `acpid`, `syslog` to enable and start each via `ansible.builtin.service`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as this node uses OpenRC).

### Ports & Endpoints

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory via `${INVENTORY.appliance.*}` variables. No service ports are currently registered — the `services.defined` and `services.detected` arrays are both empty.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all `active`. No models are loaded (`loaded_models: []`), consistent with its utility-only role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Common in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **apk** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `yum`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. `dnsmasq` provides lightweight DNS/DHCP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. Alpine uses **OpenRC**; most other nodes in this cluster use **systemd**. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other non-systemd distributions. Manages services via `/etc/init.d/` scripts. |
| **SeaweedFS** | An open-source distributed storage system designed for large amounts of small files. Planned as a future role for this node. |
| **Sudoers** | The configuration file(s) that control which users can run commands as superuser (root). Managed via `visudo`. |
| **SSHD** | OpenSSH Daemon — the server process that accepts incoming SSH connections for remote terminal access. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores system messages. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally granted administrative/sudo privileges. Membership allows passwordless root access in this configuration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:33 AM EST.*
