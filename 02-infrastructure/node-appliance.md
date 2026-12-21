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
| System / Disk | `dosfstools`, `e2fsprogs`, `acpid` |
| Language & Tooling | `python3`, `py3-pip`, `py3-virtualenv`, `bash`, `git` |
| Security & Access | `openssl`, `sudo` |
| Utilities | `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without an attached terminal.

### OpenRC Services

Because this node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module (which abstracts the underlying init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

These are the foundational services required for remote management, hardware event awareness, and log collection. No application-level services (such as `dnsmasq` or `iptables` rules) are currently enabled via the playbook—those would be configured manually or via future automation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent: package installation uses `state: present`, sudoers configuration uses `lineinfile` and `copy` with validation, and service management uses `enabled: true` / `state: started`.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service** artifacts and configure startup.

**Important note:** Because this node runs OpenRC, any new service must use an OpenRC init script rather than a `systemd` unit file. The standard `deploy_mapper.yml` pattern (which writes `/etc/systemd/system/<service>.service`) does **not** apply here. Service unit files must be placed in `/etc/init.d/` and managed with `rc-service` or `rc-update`.

### Port & Network Considerations

No services are currently registered in the node profile with specific ports. When deploying new services, verify port availability per the SOP pre-flight checklist. The node's `dnsmasq` installation suggests it may serve DNS (port 53) and/or DHCP (port 67/UDP) when configured, but these are not formally registered in the profile at this time.

### Drift Status

The node reports **no drift**—defined state matches detected state. Both `defined` and `detected` roles are `diskless-alpine-node`, and status is `active` across all dimensions. The `seaweedfs-volume` future role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and hardware event reporting |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux (equivalent to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System—translates domain names to IP addresses |
| **Drift** | Divergence between defined (intended) state and detected (actual) state on a node |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host (e.g., `appliance.homelab.local`) |
| **Init system** | The first process started at boot that manages all other services (e.g., `systemd`, `OpenRC`) |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to `systemd` |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files—planned future role for this node |
| **SOP** | Standard Operating Procedure—documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine |
| **Syslog** | System logging standard/daemon for collecting and storing log messages |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:46 PM EST.*
