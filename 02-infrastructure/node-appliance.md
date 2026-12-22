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

| Function | Packages |
|---|---|
| Networking & firewall | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Filesystem & disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security & crypto | `openssl` |
| Shell & utilities | `bash`, `curl`, `git`, `sudo` |

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. The sudoers file is validated with `visudo -cf` on every change to prevent lockouts.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—every task uses state-checking modules (`apk` with `state: present`, `lineinfile`, `copy` with `validate`) to ensure safe re-runs.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services that require minimal resources. The standard procedure applies:

1. **Select node** — choose `appliance` from the inventory.
2. **Prepare directory** — create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — for OpenRC, place init scripts in `/etc/init.d/` and enable with `rc-update add <service> default`.
4. **Verify** — confirm the service is running and ports are available.

> **Note:** Because this node uses OpenRC, do **not** use `ansible.builtin.systemd` for service unit management. Use `ansible.builtin.service` or `ansible.builtin.copy` to place OpenRC init scripts, followed by `ansible.builtin.service` to enable and start them.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). If `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). Any future service registration should be reflected in the node YAML under `services.defined` with name, port, unit, and state fields.

### Drift Monitoring

The node's status is tracked across three dimensions—`defined` (operator intent), `detected` (machine reality), and `future` (planned work). Currently all three report `active` with `drift: none`, meaning the node matches its intended configuration exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the operator-defined configuration and the actual state detected on the machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a specific host (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system — the first process started at boot that manages all other processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for securely accessing and managing remote machines over a network. |
| **Sudo** | Superuser Do — a program that allows permitted users to execute commands as another user (typically root). |
| **Systemd** | A init system and service manager used by most mainstream Linux distributions; manages services via unit files. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:28 PM EST.*
