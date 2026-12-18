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

### Privilege Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This mirrors the access model used on other cluster nodes while respecting Alpine's minimal defaults.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services at provisioning time:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo** — deploys `/etc/sudoers.d/wheel` with rules for `maynard` and `%wheel`.
4. **OpenRC service enablement** — starts and enables `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the cluster's Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard `ansible.builtin.systemd` module used on other nodes does not apply here; instead, `ansible.builtin.service` or `community.general.openrc` is used for service management.

### Port & Service Status

No services are currently registered in the node's profile (`services.defined: []`). The installed `dnsmasq` and `iptables` packages are available but not formally declared as managed services in the inventory. When services are brought online, they should be registered in the node YAML under `services.defined` with their port, unit name, and desired state to maintain drift detection accuracy.

### Drift & Health

The node reports `drift: none`, meaning its detected state matches its defined state exactly. Both `defined` and `detected` roles are `diskless-alpine-node`, and the status is `active` across all dimensions. No loaded models are tracked, consistent with its role as an infrastructure node rather than a compute or inference node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `pihole.local`) into IP addresses. |
| **Drift** | The difference between a node's *defined* (intended) state and its *detected* (actual) state. Zero drift means the node matches its configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including hostname and domain suffix. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The first process started at boot that manages all other processes. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **IP** | Internet Protocol — the addressing system (e.g., `192.168.1.x`) that identifies devices on a network. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux as a lighter alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH / SSHD** | Secure Shell — a protocol for encrypted remote terminal access. `sshd` is the server daemon that accepts connections. |
| **Sudo** | "Superuser DO" — allows permitted users to run commands with elevated (root) privileges. |
| **Sudoers** | The configuration file(s) that define which users or groups may run which commands as root. |
| **VRAM** | Video RAM — memory on a GPU, relevant when selecting nodes for AI/ML workloads. |
| **Wheel group** | A Unix group (`wheel`) traditionally granted administrative/sudo privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:47 AM EST.*
