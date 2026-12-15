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
| Shell & admin | `bash`, `curl`, `git`, `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers` include directive** — ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set. File permissions are `0440`, owned by `root:root`.

### OpenRC Services

The following services are enabled and started via the `ansible.builtin.service` module (OpenRC-compatible):

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is managed by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for privilege escalation. The playbook is idempotent—each task uses `state: present` or declarative content blocks, ensuring safe re-runs.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units, unlike other cluster nodes).

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are formalized as managed services, they should be added to the node YAML under `services.defined` with appropriate port and unit entries.

### Drift Status

The node reports **zero drift**: defined, detected, and future states all align at `active`. The `diskless-alpine-node` role is both defined and detected, confirming configuration integrity.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Common in containerized and minimal-footprint deployments. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **DNSMASQ** | A lightweight tool that provides DNS forwarding, DHCP, and PXE boot services in a single package. |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **PXE** | Preboot Execution Environment — a protocol for network-booting machines without a local OS. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access. |
| **sudoers** | The configuration file(s) that define which users may run commands as other users (typically root) via `sudo`. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Not used on this node. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:53 PM EST.*
