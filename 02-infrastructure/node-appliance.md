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
| Shell & tools | `bash`, `curl`, `git` |
| Networking | `dnsmasq`, `iptables` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `openssh`, `openssh-client` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Privileges | `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers` include directive** — ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group:

```
Defaults:maynard !requiretty
maynard ALL=(ALL:ALL) NOPASSWD: ALL
%wheel ALL=(ALL:ALL) NOPASSWD: ALL
```

This file is owned by `root:root` with mode `0440` and validated before deployment.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are managed via the `ansible.builtin.service` module with `enabled: true` and `state: started`.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a top-level playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook runs three tasks in sequence:

1. **Package installation** — uses `community.general.apk` to install all packages from the `appliance_packages` variable list, with `update_cache: true` to refresh the Alpine package index first.
2. **Sudoers hardening** — ensures the include directory exists and writes the wheel/maynard passwordless rule.
3. **Service enablement** — loops over `sshd`, `acpid`, `syslog` to enable and start each.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from `inventory.json` via variable interpolation (`${INVENTORY.appliance.ip}`, etc.). The node is marked `registered: true` in the inventory snapshot.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection for new service deployments. When a service is assigned to this node, the standard procedure applies:

1. Select `appliance` based on service requirements (CPU, RAM).
2. Verify memory budget and port availability.
3. Create the service directory (e.g., `/opt/<service>`).
4. Deploy service files and configure the init system.

**Important:** Since `appliance` runs OpenRC (not systemd), service units must be written as OpenRC init scripts or runit services, not systemd `.service` files. This differs from nodes like `agx-orin` or `maynard-Z170N-Gaming-5` which use systemd.

### Ports

No ports are currently registered or detected on this node. Any future service assignment (e.g., SeaweedFS volume server) will require port allocation and firewall rules via `iptables`.

### Drift Status

The node reports **no drift** — its defined state, detected state, and future state are all `active`. No models are loaded (`loaded_models: []`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press, lid close). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Common in containers and minimal installs due to its small footprint (~5 MB base). |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. No agent is required on target nodes. |
| **apk** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` (Debian) or `dnf` (Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding/resolution. |
| **drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what's actually running). Zero drift means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **init system** | The first process (PID 1) that starts on boot and manages other services. Alpine uses **OpenRC**; most other homelab nodes use **systemd**. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. Services are managed via `/etc/init.d/` scripts and the `rc-service` / `rc-update` commands. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files. The planned `seaweedfs-volume` role would turn this node into a storage volume server. |
| **sudoers** | The configuration file(s) that control which users can run commands as which users, typically at `/etc/sudoers` and `/etc/sudoers.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines how new services are deployed across the cluster. |
| **wheel group** | A Unix group traditionally granted administrative (sudo) privileges. Membership in `wheel` allows passwordless root access in this homelab's configuration. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:39 PM EST.*
