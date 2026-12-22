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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl`, `curl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Dev & Tooling | `bash`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| System | `sudo` |

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Unlike other cluster nodes that use `systemd` units, `appliance` manages services through **OpenRC**. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting the `appliance` host with `become: true` for root privileges. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` granting passwordless sudo to `maynard` and `wheel`.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via the `ansible.builtin.service` module (OpenRC-compatible).

### Service Bringup

Per the cluster's **Service Bringup SOP**, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Prepare the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

> **Important:** Because `appliance` uses OpenRC, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than `systemd` `.service` files. The `deploy_mapper.yml` playbook pattern (which writes `systemd` units) does **not** apply to this node.

### Ports

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, when activated, will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP). Verify port availability before binding any new service per the SOP pre-flight checklist.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node for distributed storage. This role is tracked in the profile under `roles.future` and is excluded from drift calculations until activated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **Drift** | A divergence between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `appliance.homelab.local`). |
| **Init System** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but **OpenRC** on `appliance`. |
| **IP** | Internet Protocol — the addressing and routing protocol that forms the basis of internet communication. |
| **IPtables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and Gentoo, serving the same role as `systemd` but with a different syntax and workflow. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote login. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudo** | "Superuser Do" — allows permitted users to execute commands with elevated (root) privileges. |
| **Syslog** | The system logging facility on Unix-like systems. The `syslog` daemon collects and stores log messages from the OS and applications. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files, often used for object storage in homelab clusters. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 08:45 AM EST.*
