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
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **Includes directive:** Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo:** Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` set for `maynard`.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` loop enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements (lightweight, always-on).
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units).

### Ports

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before binding any new services per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all `active`. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **DNSMASQ** | Lightweight DNS forwarder and DHCP server, commonly used on small networks |
| **IPTABLES** | User-space utility for configuring Linux kernel packet filtering rules (firewall) |
| **NOPASSWD** | Sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | Dependency-based init system used by Alpine Linux, an alternative to systemd |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **Syslog** | System logging facility that collects and stores system messages |
| **Systemd** | Init system and service manager used by most mainstream Linux distributions |
| **Visudo** | Tool to validate sudoers file syntax before applying changes |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:21 AM EST.*
