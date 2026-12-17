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
| Dev & Scripting | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `curl` |

### Privilege & Access Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. The sudoers file at `/etc/sudoers.d/wheel` grants:

- `maynard` — full NOPASSWD sudo, no TTY requirement
- `%wheel` group — full NOPASSWD sudo

### OpenRC Services

Because this node uses OpenRC rather than `systemd`, service management is handled via the `ansible.builtin.service` module (which maps to OpenRC on Alpine). The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true`. The playbook executes three logical stages:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudo configuration** — ensures sudoers includes drop-in directory and writes the wheel/maynard NOPASSWD rule.
3. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units).

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service (when activated) will use standard ports:

| Service | Port | Protocol |
|---|---|---|
| DNS | 53 | UDP/TCP |
| DHCP | 67 | UDP |
| SSH | 22 | TCP |

### Drift Status

The node reports **no drift** — defined state matches detected state. All roles, services, and status fields are aligned between the operator-authored intent and machine-observed reality.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for OS-level power management and hardware event handling |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `dnf`) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names to IP addresses |
| **Drift** | Discrepancy between defined (intended) configuration and detected (actual) state on a node |
| **NOPASSWD** | Sudoers directive allowing a user to run privileged commands without entering a password |
| **OpenRC** | Dependency-based init system used by Alpine Linux (alternative to `systemd`) |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **TTY** | Teletypewriter — in sudo context, a terminal session; `!requiretty` allows sudo without one |
| **Wheel** | Traditional Unix group name for administrative/superuser accounts |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:11 PM EST.*
