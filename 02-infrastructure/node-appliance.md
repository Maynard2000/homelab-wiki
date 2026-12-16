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
| Networking & Security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Python Tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & Filesystem | `dosfstools`, `e2fsprogs` |
| System Utilities | `bash`, `curl`, `git`, `sudo` |

### Privilege & Sudo Configuration

The playbook enforces two sudo-related tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo** — Writes `/etc/sudoers.d/wheel` granting `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo access, with `!requiretty` set for `maynard`.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook runs as root and performs package installation, sudo configuration, and service management in a single pass.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. **Select node** — `appliance` chosen for infrastructure/network services.
2. **Prepare directory** — Create `/opt/<service>` on the node.
3. **Deploy service** — Install binaries, configure, and enable.

Because `appliance` runs OpenRC rather than `systemd`, service unit files must use OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `ansible.builtin.systemd` module used on other nodes does **not** apply here; instead, `ansible.builtin.service` is used, which abstracts the init system.

### Ports

No service ports are currently registered in the node profile. The `dnsmasq` service, when activated, will bind standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before any new service deployment per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init System** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via scripts in `/etc/init.d/`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines how to deploy new services across the cluster. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` node. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores system messages. |
| **TLP** | *(Not applicable here, but noted for cluster context)* — not relevant to this node. |
| **VRAM** | Video RAM — memory on a GPU. Not applicable to `appliance`, which has no accelerator. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:32 AM EST.*
