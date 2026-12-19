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
- `requiretty` is disabled for `maynard` to allow non-interactive Ansible execution.

All sudoers files are validated with `visudo -cf` before deployment to prevent syntax errors that could lock out access.

### OpenRC Services

Because `appliance` runs OpenRC instead of `systemd`, service management uses the `ansible.builtin.service` module (which auto-detects the init system). The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level operations. The playbook executes in a linear sequence:

1. **Package installation** — Ensures all baseline packages are present via `apk`.
2. **Sudoers configuration** — Validates and deploys privilege escalation rules.
3. **Service enablement** — Starts and enables core OpenRC services.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on service requirements (low resource, always-on).
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

### Port & Network Notes

No services are currently registered in the node profile with defined ports. When `dnsmasq` is activated, it will bind standard DNS ports (53/UDP, 53/TCP) and optionally DHCP (67/UDP). Port availability should be verified before enabling any network-facing service, per the SOP pre-flight checklist.

### Drift Status

The node reports zero drift—defined state matches detected state. The `seaweedfs-volume` role remains in `future` status and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (analogous to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **Iptables** | A user-space utility for configuring Linux kernel packet filtering, NAT, and port forwarding rules. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update` commands. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `seaweedfs-volume` role would make this node a storage volume server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that define which users can run which commands as superuser (root). |
| **Syslog** | The system logging facility on Unix/Linux. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **SSHD** | OpenSSH Daemon — the server process that accepts incoming SSH connections for remote terminal access. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:42 AM EST.*
