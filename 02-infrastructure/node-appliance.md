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
| Language/Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Shell/Util | `bash`, `curl` |

### Sudoers Configuration

The playbook enforces two critical sudoers settings:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure passwordless sudo.
3. **Service activation** — `ansible.builtin.service` enables and starts OpenRC services.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

### Port & Network Notes

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Verify port availability before enabling any new service per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align as `active`. The `diskless-alpine-node` role is both defined and detected, confirming configuration integrity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **OpenRC** | A dependency-based init system used by Alpine Linux, an alternative to systemd |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **TLA** | Three-Letter Acronym — shorthand abbreviation formed from initial letters |
| **drift** | Discrepancy between defined (intended) configuration and detected (actual) state |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:53 PM EST.*
