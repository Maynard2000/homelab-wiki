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

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` default for `maynard` (allows sudo from non-interactive sessions)

All sudoers files are validated with `visudo -cf` before deployment to prevent lockouts.

### OpenRC Services

Three essential OpenRC services are enabled and started by the playbook:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting `hosts: appliance` with `become: true` (root escalation). The playbook performs three tasks in sequence:

1. **Package installation** — uses `community.general.apk` module to install all baseline packages with cache update.
2. **Sudoers configuration** — ensures the include directive exists in `/etc/sudoers`, then writes the drop-in file for passwordless access.
3. **Service enablement** — loops over `sshd`, `acpid`, `syslog` and sets each to `enabled: true` and `state: started` via the `ansible.builtin.service` module.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. Select `appliance` based on service requirements (CPU, RAM).
2. Verify memory budget and port availability.
3. Create the service directory (e.g., `/opt/<service>`).
4. Deploy service files and configure OpenRC init scripts (not systemd units, as used on other nodes).

### Port & Network Notes

No services are currently registered or detected on `appliance`. The node's endpoint details (IP, SSH port, FQDN) are resolved from the inventory at `${INVENTORY.appliance.*}`. Since `dnsmasq` and `iptables` are installed but not yet configured as active services, no DNS or firewall ports are bound at this time.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all aligned. No loaded models are present, consistent with its non-AI role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (power button, lid close, etc.). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Common in containers and minimal deployments due to its small footprint. |
| **Ansible** | An open-source automation tool that provisions and manages nodes using YAML-based playbooks over SSH. No agent is required on target nodes. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names to IP addresses. `dnsmasq` provides lightweight DNS forwarding/caching. |
| **Drift** | The difference between a node's *defined* state (what you intend) and its *detected* state (what's actually running). Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other services. Alpine uses **OpenRC**; most other cluster nodes use **systemd**. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. Manages services via `/etc/init.d/` scripts, unlike systemd's unit files. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The planned `seaweedfs-volume` role would turn this node into a storage server. |
| **SOP** | Standard Operating Procedure — a documented step-by-step process for performing routine operations (e.g., service bringup). |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which user, typically as root. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:00 PM EST.*
