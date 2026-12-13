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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo. The `!requiretty` default is also set so that automated scripts and Ansible tasks can execute sudo commands without a controlling terminal.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through **OpenRC**. The playbook enables and starts three essential services:

- **`sshd`** — SSH daemon for remote access
- **`acpid`** — ACPI event daemon for power-button and hardware event handling
- **`syslog`** — system logging

No application-level services are currently registered in the node YAML (`services.defined: []`, `services.detected: []`).

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook is idempotent — it uses `community.general.apk` for package management and `ansible.builtin.copy` with `validate: "visudo -cf %s"` to syntax-check sudoers files before applying them.

### Inventory & Endpoint

The node's network details (IP address, SSH port, FQDN) are resolved from the central inventory file at `~/homelab-iac/inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). Hardware specs (model, RAM, OS, init system, Docker availability) are similarly inventory-driven.

### Service Bringup

Per the cluster's **Service Bringup SOP**, `appliance` is listed as a valid node selection when deploying new services. The standard procedure is:

1. Select `appliance` based on service requirements (CPU, RAM fit).
2. Verify port availability and memory budget.
3. Create a service directory (e.g., `/opt/<service>`).
4. Deploy service files and configure an OpenRC init script (not a systemd unit, since this node runs Alpine/OpenRC).

### Drift Status

The node reports **no drift** — its defined, detected, and future states are all `active`, and the detected role matches the defined role (`diskless-alpine-node`). No loaded models are tracked (`loaded_models: []`), consistent with its non-AI role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including top-level domain |
| **GPU** | Graphics Processing Unit — specialized processor for parallel compute, used in AI/ML workloads |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **IP** | Internet Protocol — the addressing system (e.g., `192.168.x.x`) used to identify devices on a network |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password |
| **OpenRC** | The default init system for Alpine Linux — manages system services and boot processes (replaces systemd) |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Syslog** | The system logging facility — collects and stores log messages from the OS and applications |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, GPU) |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large AI models |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:52 AM EST.*
