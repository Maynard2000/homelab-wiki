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

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group via `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory. The `!requiretty` default is set so that Ansible and scripted tasks can execute sudo commands without an interactive terminal.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three categories of work:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache refresh.
2. **Sudo configuration** — writes the drop-in sudoers file and validates it with `visudo -cf`.
3. **Service enablement** — loops over `sshd`, `acpid`, and `syslog` to ensure they are enabled and started.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements.
2. Prepare a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, as on other nodes).

### Ports

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, if activated, would typically bind to port `53` (DNS) and potentially `67` (DHCP). The `iptables` rules operate at the kernel level and do not require user-space port binding.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying a SeaweedFS volume server to contribute distributed object storage capacity to the cluster. No services, ports, or units are defined for this role yet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint and minimal attack surface. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Commonly used in small networks and homelabs. |
| **Drift** | In this homelab's state model, drift means the machine's detected (observed) state differs from its defined (intended) state. `appliance` has no drift. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel firewall rules (packet filtering, NAT, etc.). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Often used for object storage in homelabs. |
| **Sudoers** | The configuration file(s) that control which users can run commands as root or other users. |
| **Syslog** | A system logging standard and daemon (`syslogd`) that collects and stores log messages from the OS and applications. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. Membership allows passwordless or authenticated root access. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:45 AM EST.*
