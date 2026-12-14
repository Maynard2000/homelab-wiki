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
| **Networking** | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| **Disk & FS** | `dosfstools`, `e2fsprogs` |
| **Language & Tooling** | `python3`, `py3-pip`, `py3-virtualenv`, `git`, `curl` |
| **Security** | `openssl`, `sudo` |
| **Shell & Utilities** | `bash` |

### Sudoers Configuration

The playbook enforces two sudoers rules:

1. **`/etc/sudoers`** — ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` set so that non-interactive sessions (e.g., Ansible, cron) work without a TTY.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` on Alpine. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting `hosts: appliance` with `become: true` for root-level access. The playbook executes three task groups in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with `update_cache: true` to ensure fresh indexes.
2. **Sudoers hardening** — `lineinfile` and `copy` modules configure sudoers, both validated with `visudo -cf %s` to prevent lockouts from syntax errors.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`, setting `enabled: true` and `state: started`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure services.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy service files** — for OpenRC, place init scripts in `/etc/init.d/` and enable with `rc-update add <service> default`.
4. **Verify port availability** — confirm no conflicts before binding.

> **Note:** Unlike systemd-based nodes, there are no `.service` unit files or `systemctl` commands here. OpenRC uses `/etc/init.d/` scripts and `rc-service` / `rc-update` for lifecycle management.

### Inventory & Drift Status

The node's inventory entry confirms:

- **Registered:** `true`
- **Defined role:** `diskless-alpine-node` (matches detected)
- **Future role:** `seaweedfs-volume` (planned, excluded from drift)
- **Drift:** `none` — defined state matches detected state exactly
- **Services defined/detected/future:** all empty — no services are formally tracked yet

The node is clean and ready for service additions. When `seaweedfs-volume` is activated, expect a new playbook or role addition to provision SeaweedFS volume server binaries and an OpenRC init script.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management; `acpid` is the daemon that listens for hardware power events (lid close, power button). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files (e.g., Ansible playbooks) rather than manual configuration. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others; an alternative to `systemd`. Services are managed via `/etc/init.d/` scripts. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **TTY** | Teletypewriter — in modern usage, a text-based terminal session. `!requiretty` in sudoers allows sudo without an interactive terminal. |
| **Wheel group** | A Unix group traditionally granted elevated (root) privileges via `sudo`. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:23 PM EST.*
