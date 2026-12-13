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
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group:

```
Defaults:maynard !requiretty
maynard ALL=(ALL:ALL) NOPASSWD: ALL
%wheel ALL=(ALL:ALL) NOPASSWD: ALL
```

This allows remote Ansible execution and interactive admin access without password prompts.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook runs three tasks in sequence:

1. **Package installation** — uses `community.general.apk` module to install all baseline packages with `update_cache: true`.
2. **Sudoers hardening** — uses `ansible.builtin.lineinfile` and `ansible.builtin.copy` to enforce sudo rules.
3. **Service enablement** — uses `ansible.builtin.service` to enable and start `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. When deploying a service here, follow the standard procedure:

1. Select `appliance` as the target node.
2. Create the service directory at `/opt/<service>`.
3. Deploy service files and configure the appropriate init system.

**Important:** Since `appliance` runs OpenRC (not systemd), service units must use OpenRC init scripts or runit-style supervision, not systemd unit files. The standard systemd unit pattern used on other nodes (e.g., `deploy_mapper.yml`) does not apply here.

### Ports & Network

No services are currently registered on `appliance`, so no ports are formally allocated. The node's SSH port is defined in the inventory (`${INVENTORY.appliance.ssh_port}`). When a future service is deployed (e.g., SeaweedFS volume server), port availability must be verified per the SOP before binding.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all aligned. No loaded models are present, consistent with its utility-only role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage remote machines over SSH |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Drift** | A mismatch between defined (intended) state and detected (actual) state on a node |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation and AI inference |
| **Init system** | The first process started at boot that manages other services (e.g., systemd, OpenRC) |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distros |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for routine operations |
| **Sudoers** | Configuration file(s) controlling which users can run commands as root |
| **systemd** | The dominant init system on most modern Linux distributions; uses unit files for service management |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like DNS, GPU, or SOP |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:13 AM EST.*
