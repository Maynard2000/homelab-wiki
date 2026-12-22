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

| Function | Packages |
|---|---|
| Networking & security | `dnsmasq`, `iptables`, `openssl` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Remote access | `openssh`, `openssh-client` |

### User & Privilege Configuration

The playbook configures a dedicated user account and establishes passwordless sudo access for administrative convenience:

- **User:** `maynard` is the primary operator account.
- **Sudoers:** The file `/etc/sudoers.d/wheel` grants `maynard` and the `wheel` group full `NOPASSWD: ALL` sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, SSH without a TTY).
- **Sudoers include:** The main `/etc/sudoers` file is ensured to include the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` under the hood. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power buttons, etc.) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes four tasks in sequence:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure all baseline packages are present.
2. **Sudoers include validation** — Ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers rule deployment** — Copies the `wheel` sudoers file with mode `0440`.
4. **OpenRC service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select the node based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure [OpenRC](/glossary#openrc) init scripts (not [systemd](/glossary#systemd) units, which are used on other nodes).

### Ports & Network

No services are currently registered in the node profile with defined ports. The `dnsmasq` service, when activated, will bind to the standard DNS port **53** (UDP/TCP) and DHCP port **67** (UDP). The `iptables` rules operate at the kernel netfilter level and do not bind user-space ports.

### Future Plans

The node's future role as a `seaweedfs-volume` node indicates planned participation in distributed object storage. This will require additional package installation, OpenRC service configuration, and network port registration in the profile.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling (e.g., sleep, shutdown on button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A state where the actual configuration of a node diverges from the defined/intended configuration in the IaC (Infrastructure as Code) source of truth. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the hostname and domain suffix. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes and services. Common examples include `systemd` and `OpenRC`. |
| **Iptables** | A user-space program to configure the Linux kernel's packet filtering rules (netfilter firewall). |
| **Netfilter** | The Linux kernel framework for packet filtering, NAT, and other packet-processing functions. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, serving as an alternative to `systemd`. |
| **SeaweedFS** | An open-source distributed file system designed for storing large amounts of small files with high throughput. |
| **Sudoers** | The configuration file(s) that define which users can run which commands as superuser (root). |
| **TTY** | Teletypewriter — in modern contexts, a text-based terminal session. `!requiretty` allows sudo without an interactive terminal. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:36 PM EST.*
