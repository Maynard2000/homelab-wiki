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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Shell & Tools | `bash`, `curl`, `git`, `sudo` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

The `dnsmasq` package provides combined DNS forwarding and DHCP serving. `iptables` handles host-level packet filtering and NAT rules. The Python toolchain (`python3`, `py3-pip`, `py3-virtualenv`) enables future service deployments that may require Python-based tooling.

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access via `/etc/sudoers.d/wheel`. The sudoers drop-in grants full NOPASSWD sudo to both the `maynard` user and the `wheel` group, with `!requiretty` to allow non-interactive sessions. The main `/etc/sudoers` file is validated with `visudo -cf` after modification to prevent syntax errors.

### OpenRC Services

Because the node uses OpenRC rather than `systemd`, service management follows the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum services required for remote management, power management, and log visibility on a headless appliance.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, an Ansible playbook targeting the `appliance` host with `become: true` for root escalation. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — `lineinfile` ensures `/etc/sudoers.d` is included; `copy` deploys the wheel sudoers drop-in.
3. **Service enablement** — `service` module loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` as the target node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, unlike other cluster nodes).

### Port Considerations

No services are currently registered in the node profile with defined ports. When deploying new services, port availability should be verified per the [SOP](/glossary#sop) pre-flight checklist. The node's minimal service footprint means most ports are available by default.

### Future Role: SeaweedFS Volume

The node has a planned future role as a `seaweedfs-volume` node. This would involve deploying SeaweedFS volume server software to provide distributed object storage across the cluster. This role is tracked in the profile under `roles.future` and is excluded from current drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) to IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **Drift** | A state-management concept: the difference between *defined* intent (what the operator wants) and *detected* reality (what the machine actually has). "No drift" means they match. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel packet filtering ruleset (firewall, NAT, etc.). |
| **NAT** | Network Address Translation — remapping IP addresses in network packets, typically for sharing one public IP across multiple private devices. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, serving the same role as `systemd` but with a different syntax and tooling. |
| **SeaweedFS** | A distributed file system optimized for storing large amounts of small files. Designed for horizontal scaling. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Not used on this node. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:47 PM EST.*
