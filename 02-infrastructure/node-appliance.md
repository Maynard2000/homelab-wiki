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
| System utilities | `bash`, `curl`, `git`, `sudo` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a dedicated sudoers drop-in file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and the `wheel` group are granted `NOPASSWD: ALL` sudo privileges.
- `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible, SSH without a TTY).

All sudoers files are validated with `visudo -cf` before deployment to prevent syntax errors that could lock out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—re-running it will not duplicate packages or sudoers entries.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure startup.

**Important distinction:** Because `appliance` runs OpenRC, service unit files must use OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. The standard `deploy_mapper.yml` playbook pattern—which writes `.service` files to `/etc/systemd/system/` and uses `ansible.builtin.systemd`—does **not** apply to this node. Service deployment on `appliance` requires OpenRC-compatible scripts and `ansible.builtin.service` for enable/start operations.

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. When deploying new services, verify port availability per the SOP pre-flight checklist. The node's `dnsmasq` installation suggests it may serve DNS (port 53) or DHCP (ports 67/68) when configured, though these are not formally registered in the profile.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). `acpid` is the daemon that listens for these events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Idempotent** | A property of operations that produce the same result whether run once or multiple times. Critical for configuration management. |
| **Init system** | The first process started at boot that manages all other processes. `systemd` is common on most Linux distros; `OpenRC` is used on Alpine. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, bringing up new services. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future planned role as a SeaweedFS volume server. |
| **Sudoers** | The configuration file (or drop-in directory) that defines which users can run which commands as superuser. |
| **TTY** | Teletypewriter. In modern contexts, refers to a terminal session. `requiretty` forces sudo to only work from an interactive terminal. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 10:31 AM EST.*
