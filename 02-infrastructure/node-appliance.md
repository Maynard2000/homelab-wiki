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
| Dev tooling | `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Shell & utils | `bash`, `curl` |

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a drop-in file at `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This grants the operator full root access without interactive password prompts—critical for automated Ansible runs on a diskless node.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root escalation. The playbook is idempotent—running it repeatedly will converge the node to the defined state without side effects.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on service requirements.
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure the init system.

Because `appliance` runs OpenRC, any new service deployed here will require an OpenRC init script (placed in `/etc/init.d/`) rather than a `systemd` unit file. This is a key operational difference from the other cluster nodes.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are formally activated, they should be registered in the profile YAML to maintain drift detection accuracy. The node's endpoint details (IP, SSH port, FQDN) are resolved from the inventory at `~/homelab-iac/inventory.json`.

### Drift Status

The node reports **no drift**: its defined, detected, and future states are all aligned. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface—standard for OS-level power management and event handling (sleep, power button, etc.). |
| **APK** | Alpine Package Keeper—the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol—automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System—translates domain names (e.g., `wiki.home`) to IP addresses. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name for a host, including the top-level domain. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure—a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym—an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format widely used for configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 10:20 AM EST.*
