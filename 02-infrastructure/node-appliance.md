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

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set.

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure passwordless sudo for `maynard` and `wheel`.
3. **Service activation** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`, enabling and starting each.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements (low-resource, always-on).
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files using **OpenRC init scripts** (not `systemd` units).

> **Note:** Because `appliance` uses OpenRC, the `deploy_mapper.yml` pattern (which writes `systemd` unit files) does **not** apply here. Service units must be authored as OpenRC scripts in `/etc/init.d/`.

### Ports

No services are currently registered in the node profile. When `dnsmasq` is activated, expect standard ports:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |

### Future Plans

The node YAML declares a future role of `seaweedfs-volume`, indicating planned participation in distributed object storage. No services, ports, or units are defined for this role yet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | Lightweight DNS forwarder and DHCP server, commonly used in small networks and homelabs. |
| **IPTABLES** | User-space utility for configuring the Linux kernel packet filtering ruleset (firewall/NAT). |
| **OpenRC** | Dependency-based init system used by Alpine Linux and others; an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Systemd** | Init system and service manager used by most mainstream Linux distributions; manages unit files. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters, read as a word (e.g., DNS, RAM). |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:29 PM EST.*
