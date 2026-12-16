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
| Dev & Scripting | `bash`, `git`, `curl`, `openssl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Privilege | `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. This file is owned by `root:root` with mode `0440`.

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

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure privilege escalation.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, which are used on other nodes).

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, would typically bind to port **53** (DNS) and provide DHCP on the local segment. `iptables` operates at the kernel level and does not bind a user-space port.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned. The `drift: none` status confirms that the machine's observed reality matches the operator-authored intent in `profile_infra.yaml`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events (sleep, button presses, thermal alerts). The `acpid` daemon listens for these events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | The difference between the operator-defined desired state and the machine's actual observed state. Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It replaces `systemd` on these systems and uses different service management commands. |
| **SOP** | Standard Operating Procedure — a documented, repeatable set of steps for completing a routine operation. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users may run commands as other users (typically root) and under what conditions. |
| **Syslog** | The system logging facility — collects and stores log messages from the OS and applications for troubleshooting and auditing. |
| **TLD** | Top-Level Domain — the last segment of a domain name (e.g., `.com`, `.home`). In this wiki's context, "TLA" is used synonymously with "acronym." |

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:22 AM EST.*
