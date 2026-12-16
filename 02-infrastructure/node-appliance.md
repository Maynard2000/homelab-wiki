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

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. The sudoers file is validated with `visudo -cf` on every write to prevent lockouts.

### OpenRC Services

Because `appliance` runs OpenRC rather than `systemd`, service management uses the `ansible.builtin.service` module (which abstracts over the platform's init system). The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting the `appliance` host with `become: true` (root escalation). The playbook executes in three phases:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudo configuration** — writes the drop-in sudoers file and ensures the main sudoers includes it.
3. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure startup.

**Important:** Because `appliance` uses OpenRC, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/` and enabled with `rc-update add`), not as `systemd` unit files. The `deploy_mapper.yml` playbook's `systemd`-based deployment pattern does **not** apply to this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package, when activated, will bind standard DNS ports (53/UDP, 53/TCP). The `iptables` package provides packet filtering rules but does not bind a port itself.

### Drift Status

The node reports **no drift** — the defined state, detected state, and future state are all aligned at `active`. The detected role matches the defined role (`diskless-alpine-node`), confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via scripts in `/etc/init.d/` and differs from `systemd` in syntax, unit format, and commands. |
| **SSH** | Secure Shell — a cryptographic protocol for remote terminal access to a machine. |
| **Sudo** | "Superuser Do" — allows permitted users to run commands as root or another user. Passwordless sudo skips the password prompt for convenience in trusted environments. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users and groups may run which commands as which user. Drop-in files in `/etc/sudoers.d/` modularize this configuration. |
| **Syslog** | The system logging facility. On Alpine, the `syslog` service collects and stores log messages from the OS and applications. |
| **Wheel group** | A Unix group (inherited from BSD) whose members are granted administrative privileges. On `appliance`, the `wheel` group has passwordless sudo access. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:38 AM EST.*
