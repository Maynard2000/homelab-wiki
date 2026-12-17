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
| Dev tooling | `git`, `bash`, `curl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Sudo & Access

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. This mirrors the access pattern used across other cluster nodes for consistent automation.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module (which abstracts the init system). The following core services are enabled and started at boot:

- **`sshd`** — SSH daemon for remote access
- **`acpid`** — ACPI event daemon for power management
- **`syslog`** — System logging daemon

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root privileges. The playbook performs three tasks in sequence:

1. **Package installation** — Installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers configuration** — Ensures the drop-in directory is referenced and writes the passwordless sudo rules.
3. **Service enablement** — Starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements (low resource, network-focused).
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other nodes).

### Port Considerations

No services are currently registered in the node profile with assigned ports. When deploying new services, verify port availability per the SOP pre-flight checklist. The node's minimal service footprint means most ports are available by default.

### Drift Monitoring

The node's status is tracked in `profile_infra.yaml` with three-state semantics:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

The node is fully in sync with its declared configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **DNSMASQ** | Lightweight DNS forwarder and DHCP server, commonly used on small networks |
| **IPTABLES** | User-space utility for configuring Linux kernel packet filtering rules (firewall) |
| **OpenRC** | Dependency-based init system used by Alpine Linux, an alternative to systemd |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH / SSHD** | Secure Shell / SSH Daemon — encrypted remote login protocol and its server process |
| **Syslog** | System logging standard and daemon for collecting and storing log messages |
| **Systemd** | Init system and service manager used by most mainstream Linux distributions |
| **TLA** | Three-Letter Acronym — shorthand abbreviation formed from initial letters |
| **Drift** | Discrepancy between declared configuration (intent) and actual observed state (reality) |
| **Diskless** | A node that boots and runs without a local persistent disk, often from RAM or network boot |
| **SeaweedFS** | Distributed file system designed for handling large amounts of small files, planned future role for this node |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:16 PM EST.*
