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

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH without a TTY).

### OpenRC Services

Because `appliance` runs OpenRC rather than `systemd`, service management uses the `ansible.builtin.service` module, which delegates to OpenRC on Alpine. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three core tasks:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — ensures the sudoers drop-in directory exists and writes the `wheel` policy file with validation via `visudo -cf`.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` uses OpenRC, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` unit files. This is a critical operational difference—playbooks that deploy `systemd` units (such as `deploy_mapper.yml`) will **not** work on this node without adaptation.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` and `iptables` packages are installed but not yet configured as managed services in the profile. When services are brought online, port availability should be verified per the SOP pre-flight checklist.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all consistent. The defined role `diskless-alpine-node` matches the detected role, and the future role `seaweedfs-volume` is planned but not yet active.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux (equivalent to `apt` or `yum`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host (e.g., `appliance.homelab.local`). |
| **Init system** | The first process started at boot that manages other services. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **IP** | Internet Protocol — the networking protocol that provides addressing and routing for data packets. |
| **IPtables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges. |
| **Syslog** | A system logging protocol and daemon that collects and stores log messages from the OS and applications. |
| **TTY** | Teletypewriter — in modern contexts, refers to a terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **YAML** | "YAML Ain't Markup Language" — a human-readable data serialization format used for Ansible playbooks and configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:31 PM EST.*
