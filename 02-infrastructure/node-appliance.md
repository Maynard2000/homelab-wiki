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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl` |
| System utilities | `bash`, `curl`, `git`, `sudo` |

### Privilege & Access

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures the main `/etc/sudoers` file includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This grants the operator full root access without interactive password prompts, which is essential for automated Ansible runs on a minimal system.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote operability. Notably, `dnsmasq` and `iptables` are installed but not enabled or started by the playbook—they are available for on-demand activation when DNS/DHCP or firewall rules are needed.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent: package installation uses `state: present`, sudoers configuration uses `lineinfile` and `copy` with validation, and services use `enabled: true` / `state: started` to ensure convergence without duplication.

### Service Bring-Up

Per the homelab Service Bring-Up SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (low-resource, network-focused).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).

### Key Differences from Other Nodes

| Aspect | `appliance` | Other nodes |
|---|---|---|
| Init system | OpenRC | systemd |
| Package manager | `apk` | varies (apt, dnf) |
| Service unit files | OpenRC scripts | `.service` units |
| Ansible module | `community.general.apk` | `apt`, `dnf`, etc. |

When deploying services to `appliance`, ensure that any service unit files are written as OpenRC init scripts rather than systemd units. The `deploy_mapper.yml` playbook, which installs systemd service units, is **not applicable** to this node.

### Drift Status

The node's profile shows `drift: none`—the defined state matches the detected state. Both defined and detected roles are `diskless-alpine-node`, and no services are registered in either state. The future role `seaweedfs-volume` is planned but excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for managing power states and hardware events (sleep, shutdown buttons, etc.). |
| **APK** | Alpine Package Keeper—the lightweight package manager used by Alpine Linux. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `wiki.home`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server—ideal for small networks and resource-constrained devices. |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files (e.g., Ansible playbooks) rather than manual configuration. |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall, NAT, etc.). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other minimal distributions—an alternative to systemd. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **SSHD** | Secure Shell Daemon—the background service that accepts incoming SSH connections. |
| **Syslog** | System logging—standard for message logging in Unix-like systems; `syslog` is the daemon that collects and stores log entries. |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges; on this node, all wheel members have passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:08 AM EST.*
