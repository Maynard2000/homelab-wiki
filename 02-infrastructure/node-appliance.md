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
| Storage/FS | `dosfstools`, `e2fsprogs` |
| Dev/Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **`/etc/sudoers`** is patched to include `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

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
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure privilege escalation rules.
3. **Service activation** — `ansible.builtin.service` enables and starts OpenRC services.

### Service Bringup

Per the Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Prepare the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, which are used on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind standard DNS (53) and DHCP (67/UDP) ports. Port availability should be verified before enabling any network-facing service per the SOP pre-flight checklist.

### Drift Status

The node reports zero drift: defined, detected, and future states are all aligned (`active`). The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Drift** | Discrepancy between defined (intended) state and detected (actual) state on a node |
| **FQDN** | Fully Qualified Domain Name — complete domain name identifying a specific host |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files |
| **OpenRC** | Dependency-based init system used by Alpine Linux, an alternative to systemd |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **Sudoers** | Configuration file controlling which users can run commands as superuser |
| **systemd** | Init system and service manager used by most modern Linux distributions |
| **TLD** | Top-Level Domain — the last segment of a domain name (e.g., `.com`, `.local`) |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:59 AM EST.*
