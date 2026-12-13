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

The playbook configures the user `maynard` with passwordless sudo access. It also grants the `wheel` group full NOPASSWD sudo. The sudoers drop-in is written to `/etc/sudoers.d/wheel` with mode `0440`, and `/etc/sudoers` is patched to include the `#includedir /etc/sudoers.d` directive. The `!requiretty` default is set for `maynard` to allow sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Three core OpenRC services are enabled and started:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

No application-level services are currently defined or detected on this node.

---

## Deployment & Wiring

### Ansible Playbook

The node is configured via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` (root escalation). The playbook performs three categories of tasks:

1. **Package installation** — uses `community.general.apk` to install all baseline packages with cache update.
2. **Sudoers hardening** — uses `lineinfile` and `copy` to configure passwordless sudo for `maynard` and `wheel`, with `visudo` validation.
3. **Service enablement** — uses `ansible.builtin.service` to enable and start `sshd`, `acpid`, and `syslog` via OpenRC.

### Ports & Network

No service ports are currently registered or detected on the `appliance` node. The node's IP and SSH port are resolved from the inventory at `${INVENTORY.appliance.ip}` and `${INVENTORY.appliance.ssh_port}`. Port availability should be verified before deploying any future services per the Service Bringup SOP.

### Service Bringup

Per the cluster's SOP, deploying a new service on `appliance` would follow the standard procedure: select the node, create a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service unit. Since this node uses OpenRC rather than systemd, service units would need to be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` files.

### Drift Status

The node reports **zero drift** — defined roles, detected roles, and future roles are consistent. No models are loaded. The node is healthy and idle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments due to its small size. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding. |
| **Drift** | In this homelab's state model, drift is the difference between what is *defined* (intended) and what is *detected* (actual). Zero drift means the node matches its intended configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses **systemd** on most nodes but **OpenRC** on Alpine-based nodes. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. An alternative to systemd, using shell-based init scripts in `/etc/init.d/`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a future role as a SeaweedFS volume server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The cluster has a Service Bringup SOP for deploying new services consistently. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser. Located at `/etc/sudoers` with drop-ins in `/etc/sudoers.d/`. |
| **VRAM** | Video RAM — memory on a GPU. Relevant for AI inference nodes but not applicable to `appliance`, which has no GPU. |
| **`!requiretty`** | A sudoers setting that allows sudo to work without an attached terminal, enabling automation tools like Ansible to escalate privileges over SSH. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:37 PM EST.*
