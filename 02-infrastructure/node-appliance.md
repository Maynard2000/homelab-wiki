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
| System | `bash`, `curl`, `git`, `openssl`, `sudo` |
| Disk/FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is also set, allowing sudo from non-interactive sessions (e.g., Ansible over SSH).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

These are the foundational services required for remote operability and basic system health. No additional services (such as `dnsmasq` or firewall rules) are enabled by the playbook at this time—they are installed but not yet activated.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory** — ensures `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo for `maynard` and `wheel` group.
4. **Service enablement** — enables and starts `sshd`, `acpid`, and `syslog` via OpenRC.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. When adding a service (e.g., `dnsmasq`), the standard procedure applies:

1. Select `appliance` as the target node.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy configuration and enable the service via OpenRC (`rc-update add <service> default`).

Note that systemd unit files (`.service`) used on other cluster nodes do **not** apply here. OpenRC uses `/etc/init.d/` scripts and `rc.conf` configuration instead.

### Ports

No service ports are currently registered in the node profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Any future `seaweedfs-volume` role will require additional port planning per the SOP's port availability check.

### Drift Status

The node reports `drift: none`—its detected state matches its defined state exactly. Both defined and detected roles are `diskless-alpine-node`, and both defined and detected service lists are empty. The node is in a clean, stable configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **Drift** | A state where a node's actual (detected) configuration diverges from its intended (defined) configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Sudo** | "Superuser DO" — a program that allows permitted users to execute commands with elevated (root) privileges. |
| **Syslog** | The system logging facility on Unix/Linux systems. Records kernel and application messages. |
| **TTLA** | Three-Letter Acronym — a shorthand abbreviation of exactly three letters (e.g., DNS, SSH). |

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:40 PM EST.*
