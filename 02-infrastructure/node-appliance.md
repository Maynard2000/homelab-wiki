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
| System | `bash`, `sudo`, `acpid`, `syslog` |
| Storage/FS | `dosfstools`, `e2fsprogs` |
| Dev/Python | `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `curl` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

The following services are enabled and started at boot via the `ansible.builtin.service` module (OpenRC-compatible):

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook runs three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true`.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure passwordless sudo for `maynard` and `wheel`.
3. **Service enablement** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, which are used on other cluster nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready for DNS/DHCP configuration but has no active service registration. When services are brought online, port availability should be verified per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align at `active`. The detected role matches the defined role (`diskless-alpine-node`), confirming configuration integrity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (equivalent to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **Init** | Initialization system — the first process started at boot that manages other services. |
| **OpenRC** | A dependency-based init system used by Alpine Linux, as opposed to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing tasks. |
| **Sudoers** | The configuration file(s) that control which users can run commands as superuser (root). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |
| **TLP** | Three-Letter Protocol — similar to TLA, specifically for network protocol names. |
| **VRAM** | Video RAM — memory dedicated to a GPU, relevant for AI/ML workloads on other nodes. |
| **Wheel** | A Unix group name traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:23 PM EST.*
