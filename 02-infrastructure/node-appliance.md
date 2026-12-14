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
| Storage/Disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Utilities | `bash`, `curl`, `git` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote automation and administrative access:

1. **`/etc/sudoers`** includes the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set to allow non-interactive Ansible runs.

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

The node is managed by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs three categories of tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures `/etc/sudoers.d` inclusion and deploys the `wheel` sudoers fragment.
3. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for deploying new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Port & Network Notes

No services are currently registered with defined ports in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any additional listeners.

### Drift Status

The node reports **no drift** — defined, detected, and future states are all aligned. The `loaded_models` list is empty, consistent with its role as a lightweight infrastructure node rather than an inference or compute host.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` or `dnf`. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, as opposed to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Syslog** | The system logging facility on Unix-like systems; collects and stores log messages from services and the kernel. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU, relevant for AI inference workloads. |
| **Wheel** | A traditional Unix group name for system administrators with elevated privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:38 PM EST.*
