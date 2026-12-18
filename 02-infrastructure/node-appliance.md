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
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the foundational services required for remote management, power management, and log visibility on a headless appliance.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or declarative content blocks, making it safe to re-run without side effects.

### Service Bringup Procedure

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, network role).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

**Important:** Because `appliance` runs OpenRC, any new service deployed here must use an OpenRC init script (placed in `/etc/init.d/` and enabled via `rc-update add <service> default`) rather than a `systemd` unit file. The `deploy_mapper.yml` playbook's `systemd`-based service installation pattern does **not** apply to this node.

### Port & Network Considerations

No services are currently registered in the node's profile with assigned ports. When adding services, verify port availability per the SOP pre-flight checklist. The node's `dnsmasq` installation suggests it may serve DNS (port 53) and/or DHCP (ports 67/68) at the network level, though these are not formally tracked in the profile's service registry.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| State | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

This clean state confirms the node matches its declared configuration with no divergence between intent and observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that lets the OS manage power events like button presses and thermal alerts. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | The difference between a node's *defined* state (what the operator intends) and its *detected* state (what the machine actually looks like). Zero drift means intent and reality match. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system. The first process started at boot that manages all other services. This cluster uses `systemd` on most nodes but OpenRC on `appliance`. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo. An alternative to `systemd`, lighter weight and script-driven. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell. A protocol for encrypted remote terminal access to a machine. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. |
| **TLP** | *(Not applicable here, but noted for cluster context)* — no TLP references found on this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:38 PM EST.*
