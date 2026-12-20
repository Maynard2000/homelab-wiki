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
| Utilities | `bash`, `curl`, `git`, `sudo` |

### Privilege & Sudo Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, then writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members receive `NOPASSWD: ALL` sudo access.
- `requiretty` is disabled for `maynard` to allow non-interactive Ansible runs.
- The file is validated with `visudo -cf` before deployment.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in three phases:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudo hardening** — `lineinfile` and `copy` modules configure `/etc/sudoers` and `/etc/sudoers.d/wheel`.
3. **Service activation** — `ansible.builtin.service` enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements (CPU, RAM, GPU fit).
2. Verify memory budget and port availability.
3. Create the service directory (e.g., `/opt/<service>`).
4. Deploy secrets and configuration securely.

Since the node uses OpenRC, any new service must provide an OpenRC init script rather than a `systemd` unit file. This is a critical difference from nodes like `maynard-Z170N-Gaming-5` or `agx-orin`, where `systemd` units are deployed via `ansible.builtin.copy` to `/etc/systemd/system/`.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and ready to bind to standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when configured. Port assignments should be verified against the cluster before activation to avoid conflicts.

### Drift & State

The node's status is fully aligned: `defined: active`, `detected: active`, `drift: none`. No configuration drift has been observed, meaning the live system matches the Ansible-defined intent exactly.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep, shutdown, and thermal alerts. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices joining a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `pihole.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server commonly used in small networks and homelabs. |
| **IPTABLES** | A user-space utility for configuring the Linux kernel's packet filtering rules — the foundation of firewall management on this node. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. Services are managed via `/etc/init.d/` scripts. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **SSH** | Secure Shell — an encrypted protocol for remote terminal access to a machine over a network. |
| **SUDO** | "Superuser DO" — a command that grants temporary elevated (root-level) privileges to permitted users. |
| **WHEEL** | A traditional Unix group name for administrative users; on this node, `%wheel` members receive full sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:13 AM EST.*
