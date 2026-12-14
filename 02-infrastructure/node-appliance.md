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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting:

- `maynard` full NOPASSWD sudo
- `wheel` group full NOPASSWD sudo
- `!requiretty` default for `maynard` (allows sudo over SSH without a TTY)

All sudoers files are validated with `visudo -cf` to prevent syntax errors.

### OpenRC Services

The playbook enables and starts three essential OpenRC services on boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is managed by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root-level operations. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`
3. **Sudoers drop-in** — writes the `wheel` sudoers file with passwordless rules
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via `ansible.builtin.service`

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements
2. Prepare a service directory (e.g., `/opt/<service>`)
3. Deploy service files and configure OpenRC init scripts (not systemd units, as used on other nodes)

### Key Differences from Cluster Norms

| Aspect | `appliance` | Other Nodes |
|---|---|---|
| Init system | OpenRC | systemd |
| Package manager | `apk` | varies (apt, dnf) |
| Service units | OpenRC scripts | `.service` files |
| Ansible module | `community.general.apk` | `ansible.builtin.package` |

When deploying services to `appliance`, ensure service definitions use OpenRC conventions (`/etc/init.d/` scripts or `openrc` service files) rather than systemd unit files.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — standard for power management and hardware event reporting |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses |
| **DNSMASQ** | Lightweight DNS forwarder and DHCP server, commonly used in small networks |
| **IPTABLES** | User-space utility for configuring Linux kernel packet filtering rules (firewall) |
| **NOPASSWD** | Sudoers directive allowing a user to run commands as root without entering a password |
| **OpenRC** | Dependency-based init system used by Alpine Linux and others as an alternative to systemd |
| **SOP** | Standard Operating Procedure — documented step-by-step process for repeatable tasks |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **SSHD** | SSH Daemon — the background service that accepts incoming SSH connections |
| **Syslog** | System logging protocol and daemon for collecting and storing system messages |
| **TTY** | Teletypewriter — in modern context, a text terminal session; `!requiretty` allows sudo without one |
| **Wheel** | Traditional Unix group name for administrative/superuser privileges |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:02 AM EST.*
