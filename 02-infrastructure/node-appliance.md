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
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudo access.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` runs OpenRC rather than `systemd`, any new service unit files must use OpenRC init scripts (placed in `/etc/init.d/` and managed via `rc-service` / `rc-update`) rather than the `systemd` unit files used on other cluster nodes.

### Port & Network Considerations

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard ports **53** (DNS) and **67/68** (DHCP). The `iptables` package provides packet filtering but requires explicit rule configuration—no firewall rules are currently codified in the playbook.

### Drift & State

The node's status is `active` across defined, detected, and future states with **zero drift**. No models are loaded. The future `seaweedfs-volume` role is planned but not yet implemented.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. Services are managed with `rc-service` and `rc-update` instead of `systemctl`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `seaweedfs-volume` future role would make this node a storage volume server. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |
| **Sudoers** | The configuration file(s) that define which users can run commands as superuser (root). Managed via `/etc/sudoers` and `/etc/sudoers.d/`. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:07 PM EST.*
