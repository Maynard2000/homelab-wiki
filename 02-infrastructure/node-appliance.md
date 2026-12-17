# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` default for `maynard` (allows sudo in non-interactive sessions)

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in three phases:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers configuration** — ensures sudoers includes drop-in directory and writes the `wheel` policy file.
3. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, follow the standard procedure: select the node, prepare a directory under `/opt/<service>`, and deploy. Note that any systemd unit files from other nodes will **not** work here—OpenRC init scripts or service definitions must be used instead.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service (when activated) will bind standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). The `iptables` rules operate at the kernel level and do not require port bindings.

### Drift & State

The node's status is clean: defined, detected, and future states all read `active` with `drift: none`. No loaded models are present. The node is fully converged with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server commonly used on small networks. |
| **drift** | A state where a node's actual configuration differs from its declared intent in the profile. `drift: none` means the node matches its definition. |
| **init system** | The first process started at boot that manages all other processes. This node uses OpenRC; most other cluster nodes use `systemd`. |
| **iptables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **seaweedfs** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a future planned role as a seaweedfs volume server. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **syslog** | The system logging facility. On Alpine, the `syslog` service runs a logging daemon (typically BusyBox syslogd or syslog-ng). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:20 AM EST.*
