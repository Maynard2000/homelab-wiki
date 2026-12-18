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
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |

### Privilege & Access Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in sudoers fragments are respected. Both files are validated with `visudo -cf` before being committed.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands on Alpine. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Passwordless sudo rules** — deploys `/etc/sudoers.d/wheel` with NOPASSWD rules for `maynard` and `wheel`.
4. **OpenRC service enablement** — enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection for new services. The standard procedure applies: select the node, prepare a service directory under `/opt/<service>`, and deploy. However, because `appliance` runs OpenRC rather than `systemd`, any new service unit must be written as an OpenRC init script (placed in `/etc/init.d/` and registered with `rc-update add`) rather than a `systemd` unit file. The standard playbook pattern for `systemd` unit deployment does **not** apply to this node.

### Ports & Network

No services are currently registered in the node profile with defined ports. The installed `dnsmasq` package, when activated, would bind to the standard DNS port (53/UDP+TCP) and DHCP port (67/UDP). The `iptables` package provides packet filtering capabilities but does not bind any ports itself. Port availability should be verified before enabling any network-facing service on this node.

### Drift & Status

The node's status is clean: `defined: active`, `detected: active`, `drift: none`. No loaded models are present, consistent with its role as an infrastructure node rather than a compute or inference target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Known for its small footprint, making it ideal for containers and minimal appliances. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage systems over SSH. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (like `example.com`) into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Commonly used in small networks and homelabs for name resolution and address assignment. |
| **Drift** | In this homelab's state model, drift is the difference between the `defined` (operator-authored intent) and `detected` (machine-observed reality) states. `drift: none` means the node matches its intended configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (netfilter). Used for firewalling, NAT, and traffic shaping. |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other distributions. It manages system services and boot processes, serving the same role as `systemd` but with a different syntax and workflow. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **SSH / SSHD** | Secure Shell — a protocol for secure remote terminal access. `sshd` is the server daemon that accepts incoming SSH connections. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users may run which commands as superuser. Drop-in fragments in `/etc/sudoers.d/` allow modular management. |
| **Systemd** | The init system and service manager used by most mainstream Linux distributions (Debian, Fedora, Ubuntu). Uses unit files to define services. Not used on `appliance`, which runs OpenRC instead. |
| **Visudo** | A tool for validating sudoers files before they are committed, preventing syntax errors that could lock out administrative access. |
| **Wheel Group** | A traditional Unix group whose members are granted administrative (sudo) privileges. On Alpine, membership in `wheel` typically confers root-level access. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:16 AM EST.*
