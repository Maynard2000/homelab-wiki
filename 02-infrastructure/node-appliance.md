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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo rights. The `!requiretty` default is set so that automated scripts and Ansible tasks can execute sudo commands without a controlling terminal.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

No additional services are currently registered or running. The node's service list (`defined`, `detected`, and `future`) is empty in the inventory, confirming it operates as a bare utility box with no active workloads.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three categories of tasks:

1. **Package installation** — Uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudo configuration** — Ensures the sudoers drop-in directory exists and writes the `wheel` sudoers file with validation via `visudo -cf`.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via the `ansible.builtin.service` module (which maps to OpenRC on Alpine).

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the inventory at `${INVENTORY.appliance.*}`. The node is marked `registered: true` and is selectable as a target in the **Service Bringup SOP** for deploying new services when resource requirements are minimal.

### Drift Status

The node reports **no drift** — its defined, detected, and future states all show `active`. There are no loaded models or running services, consistent with its role as a minimal utility node.

### Future Deployment Path

When the `seaweedfs-volume` role is activated, the node will require:
- SeaweedFS binary installation
- An OpenRC service unit for the volume server
- Port configuration for SeaweedFS data/serving ports
- Local or network-attached storage provisioning

This has not been implemented. Until then, the node remains a clean, minimal base ready for lightweight network tasks or as a staging target for small services per the bringup SOP.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names to IP addresses; `dnsmasq` provides lightweight DNS/DHCP. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `appliance.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation, often used for AI/ML workloads. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros, as an alternative to systemd. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for performing routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The dominant init system and service manager on most modern Linux distributions; not used on Alpine. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large AI models. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:34 AM EST.*
