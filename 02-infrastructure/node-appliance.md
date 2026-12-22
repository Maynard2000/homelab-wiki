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

### Sudoers Configuration

The playbook enforces two sudo-related tasks to ensure remote management is frictionless:

1. **`/etc/sudoers` inclusion** — Ensures the `#includedir /etc/sudoers.d` directive is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — Grants passwordless sudo to user `maynard` and the `wheel` group. The file is set to mode `0440` (read-only, root-owned) and validated on write.

### OpenRC Services

Unlike the systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

No additional services (e.g., `dnsmasq`, `iptables`) are enabled by default in the playbook—they are installed but require manual or future playbook activation.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — Ensures `/etc/sudoers.d` inclusion and deploys the `wheel` sudoers file.
3. **Service activation** — Enables and starts `sshd`, `acpid`, and `syslog` via `ansible.builtin.service` (OpenRC-compatible).

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies:

1. Select `appliance` based on resource requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not systemd units, as on other nodes).

### Ports & Network

No service ports are currently registered in the node's profile. The `dnsmasq` service, when activated, will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service per the SOP pre-flight checklist.

### Future Plans

The node has a planned future role as a `seaweedfs-volume` node, which will add distributed storage capabilities. No services, ports, or units are defined for this role yet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` is the daemon that listens for ACPI events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IP** | Internet Protocol — the core protocol for network communication; IP addresses uniquely identify devices. |
| **iptables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, as opposed to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **sudo** | "Superuser Do" — allows permitted users to execute commands as another user (typically root). |
| **systemd** | The dominant init system and service manager on most modern Linux distributions; not used on this node. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., DNS, SSH). |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server, commonly used in small networks and homelabs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:16 AM EST.*
