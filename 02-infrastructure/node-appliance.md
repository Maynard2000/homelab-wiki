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
| Networking & security | `dnsmasq`, `iptables`, `openssl`, `openssh`, `openssh-client` |
| Filesystem & disk | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Core utilities | `bash`, `curl`, `git`, `sudo` |

### Sudoers Configuration

The playbook enforces two sudoers rules to ensure remote management is frictionless:

1. **`/etc/sudoers`** is patched to include the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** is deployed with mode `0440`, granting passwordless sudo to both the `maynard` user and the `wheel` group. It also sets `Defaults:maynard !requiretty` so that Ansible tasks can execute without a TTY.

### OpenRC Services

Unlike systemd-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes four tasks in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers include** — `ansible.builtin.lineinfile` ensures the include directive exists.
3. **Sudoers file** — `ansible.builtin.copy` deploys the wheel sudoers drop-in.
4. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service on this node, the standard procedure applies: select the node, prepare a directory under `/opt/<service>`, and deploy. However, because `appliance` uses OpenRC rather than `systemd`, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/`) rather than systemd `.service` units. The standard `ansible.builtin.systemd` module used on other nodes will not work here—use `ansible.builtin.service` with `enabled: true` and `state: started` instead.

### Ports & Network

No services are currently registered with defined ports in the node profile. The installed `dnsmasq` package will use standard DNS ports (53/UDP, 53/TCP) and DHCP (67/UDP) when activated. The `iptables` package provides kernel-level packet filtering with no dedicated port.

### Drift & State

The node's status is fully aligned: defined, detected, and future states all report `active`, with drift marked as `none`. No loaded models are associated with this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that allows the OS to manage power, sleep states, and hardware events. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution built on musl libc and BusyBox, commonly used in containers and minimal deployments. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `homelab.local`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server designed for small networks. |
| **Drift** | A divergence between the operator-defined desired state and the machine-detected actual state. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring Linux kernel packet filtering rules (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access to a machine. |
| **Sudoers** | The configuration file(s) that define which users may run commands as root or other users. |
| **TTY** | Teletypewriter — in modern usage, a text-based terminal session; `!requiretty` allows commands to run without one. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:26 AM EST.*
