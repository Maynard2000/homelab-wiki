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
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Sudoers Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group:

- Ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive.
- Drops a file at `/etc/sudoers.d/wheel` granting `NOPASSWD: ALL` to both `maynard` and `%wheel`.
- Validates the sudoers file with `visudo -cf` before applying.

### OpenRC Services

The following services are enabled and started via OpenRC (not systemd):

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs three tasks:

1. **Package installation** — uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers hardening** — ensures the include directory exists and writes the wheel sudoers drop-in.
3. **Service enablement** — loops over `sshd`, `acpid`, `syslog` and enables/starts each via `ansible.builtin.service`.

### Inventory & Endpoint

The node's endpoint details (IP, SSH port, FQDN) are resolved from `inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). The node is registered and reachable over SSH.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. When deploying a service here, note that **OpenRC** is used instead of systemd — service units must be written as OpenRC init scripts (placed in `/etc/init.d/` and enabled via `rc-update add`), not as `.service` unit files.

### Ports

No ports are currently registered or detected on this node. Any future service deployment should verify port availability per the SOP pre-flight checklist.

### Drift Status

The node reports **no drift** — defined, detected, and future states are all aligned. No loaded models are present.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Common in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that provisions and manages nodes via YAML playbooks over SSH. |
| **apk** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **iptables** | A user-space utility for configuring Linux kernel firewall rules (packet filtering, NAT). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distros. An alternative to systemd. |
| **SeaweedFS** | An open-source distributed storage system designed for large amounts of small files, often used as a fast object store. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **sudoers** | The configuration file(s) that control which users can run which commands as superuser. |
| **TLP** | *(Not applicable here — listed for completeness in cluster docs.)* |
| **wheel** | A traditional Unix group name for administrative users; membership typically grants root-level access. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:38 AM EST.*
